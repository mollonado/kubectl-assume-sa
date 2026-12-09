# kubectl-assume-sa

A kubectl plugin that allows you to assume a Kubernetes ServiceAccount by extracting its token from a running pod and generating a kubeconfig for direct access.

## What does it do?

This script:

1. **Extracts the ServiceAccount token** from a running pod (from `/var/run/secrets/kubernetes.io/serviceaccount/token`)
2. **Retrieves cluster information** including the real API server endpoint and CA certificate
3. **Generates a kubeconfig file** that allows you to authenticate as that ServiceAccount
4. **Optionally launches kubie** for an isolated shell session with the ServiceAccount context

This is useful for:
- Testing ServiceAccount permissions
- Debugging RBAC issues
- Understanding what a pod can/cannot do in the cluster
- Development and troubleshooting

## Prerequisites

### System Requirements

**Required Command-Line Utilities:**
- `kubectl` - Kubernetes command-line tool
- `bash` (version 4.0+) - Shell interpreter
- `curl` - For AWS STS API calls (when using `--sts` flag)
- `grep` - Text search
- `sed` - Stream editor for parsing
- `awk` - Text processing
- `base64` - Base64 encoding/decoding
- `mktemp` - Temporary file creation

**Optional Tools:**
- [kubie](https://github.com/sbstp/kubie) - For isolated context switching and better namespace management (highly recommended)

### Kubernetes Cluster Requirements

**Cluster Compatibility:**
- This tool has been developed and tested against **AWS EKS clusters**
- May work with other Kubernetes distributions but is not guaranteed
- Requires access to specific ConfigMaps that may not exist in non-EKS clusters

**Required RBAC Permissions:**

You must have the following permissions in your Kubernetes cluster:

```yaml
# Pods - exec and get access
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kubectl-assume-sa-user
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["pods/exec"]
  verbs: ["create"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get"]
  resourceNames: ["kube-proxy", "kube-root-ca.crt"]
```

**Verify your permissions:**
```bash
# Check if you can exec into pods
kubectl auth can-i create pods/exec

# Check if you can get pods
kubectl auth can-i get pods

# Check ConfigMap access in kube-system
kubectl auth can-i get configmaps --namespace=kube-system

# Check ConfigMap access in kube-public
kubectl auth can-i get configmaps --namespace=kube-public
```

### AWS Prerequisites (for --sts flag)

If using the `--sts` flag to assume AWS IAM roles:

- The target pod must have [IAM Roles for Service Accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) configured
- Pod must have environment variables:
  - `AWS_ROLE_ARN` - The IAM role to assume
  - `AWS_WEB_IDENTITY_TOKEN_FILE` - Path to the OIDC token
- Your local machine needs network access to AWS STS endpoints

## Installation

### Install as kubectl plugin (via krew)

```bash
kubectl krew install assume-sa
```

### Manual installation

Download the script and make it executable:

```bash
curl -LO https://raw.githubusercontent.com/mollonado/kubectl-assume-sa/main/kubectl-assume_sa
chmod +x kubectl-assume_sa
sudo mv kubectl-assume_sa /usr/local/bin/
```

## Usage

```bash
kubectl assume-sa <pod> [outfile] [--sts|--assume-role-with-webidentity [region]] [--profile <name>]
```

### Arguments

- `<pod>` - Name of the pod to extract the ServiceAccount token from
- `[outfile]` - (Optional) Path where the kubeconfig file should be saved. If not specified, defaults to `~/.kube/assume-sa-<serviceaccount>-<namespace>.yaml`
- `--sts` or `--assume-role-with-webidentity` - (Optional) Also assume the pod's AWS IAM role via STS AssumeRoleWithWebIdentity
- `[region]` - (Optional) AWS region for STS calls (default: us-east-1)
- `--profile <name>` - (Optional, with `--sts`) Also write the temporary credentials to `~/.aws/credentials` under `[<name>]` (region and expiry go to `~/.aws/config`), so any shell can use them with `AWS_PROFILE=<name>` or `aws --profile <name>`. Inside a kubie shell this happens by default, see below.

## Examples

### Basic usage - Assume ServiceAccount from a pod

```bash
kubectl assume-sa my-app-pod
```

This will:
1. Extract the ServiceAccount token from `my-app-pod`
2. Generate a kubeconfig at `~/.kube/assume-sa-<serviceaccount>-<namespace>.yaml`
3. Launch kubie (if installed) with the new context

### Specify custom output file

```bash
kubectl assume-sa my-app-pod /tmp/my-kubeconfig.yaml
```

### Assume AWS IAM role (IRSA)

For pods with [IAM Roles for Service Accounts (IRSA)](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html):

```bash
kubectl assume-sa my-app-pod --sts
```

This will also:
- Extract the AWS role ARN from the pod's environment
- Call AWS STS AssumeRoleWithWebIdentity
- Load temporary AWS credentials into your shell

### Specify AWS region for STS

```bash
kubectl assume-sa my-app-pod --sts us-west-2
```

### Running inside a kubie shell

`--sts` exports the credentials into the plugin's own process, and they reach your shell only when `kubie ctx` starts a new shell from it. Inside an existing kubie shell (`KUBIE_ACTIVE=1`), `kubie ctx` switches the context in place instead, so the exported variables are lost when the plugin exits.

In that case the plugin writes the credentials to a profile named `sa-<role>-<account>` (or the name given with `--profile`) and prints how to use it:

```bash
kubectl assume-sa my-app-pod --sts
# AWS credentials written to profile: sa-my-app-role-123456789012
export AWS_PROFILE=sa-my-app-role-123456789012
aws sts get-caller-identity
```

The profile holds temporary STS credentials (about one hour); running the plugin again overwrites them.

### Use the generated kubeconfig manually

If kubie is not installed:

```bash
kubectl assume-sa my-app-pod
export KUBECONFIG=~/.kube/assume-sa-<serviceaccount>-<namespace>.yaml
kubectl get pods
```

### Test ServiceAccount permissions

```bash
# Assume the ServiceAccount
kubectl assume-sa my-restricted-pod

# In the new shell, test what you can do
kubectl get pods
kubectl get secrets  # May fail if ServiceAccount lacks permissions
kubectl auth can-i list pods --all-namespaces
```

### Verify ServiceAccount identity with kubectl whoami

Once you've assumed the ServiceAccount, you can verify your identity using the [kubectl whoami plugin](https://github.com/rajatjindal/kubectl-whoami):

```bash
# Assume the ServiceAccount
kubectl assume-sa my-app-pod

# Verify you're running as the ServiceAccount
kubectl whoami
```

**Example output:**
```
Kubernetes Identity:
Username: system:serviceaccount:default:app-sa

Groups:
  • system:serviceaccounts
  • system:serviceaccounts:default
  • system:authenticated

Current Context:
my-cluster-prod-us-east-1
```

The `Username` field confirms you're authenticated as `system:serviceaccount:default:app-sa`, and the groups show you're part of the ServiceAccount groups rather than user groups.

## How It Works

```
 kubectl-assume-sa    K8s API Server    Target Pod      ConfigMaps        AWS STS
      (Script)                                           (kube-system)    (Optional)
         │                   │                │              │               │
         │                   │                │              │               │
    ┌────┴────┐              │                │              │               │
    │ Start:  │              │                │              │               │
    │ kubectl │              │                │              │               │
    │ assume-sa my-pod       │                │              │               │
    └────┬────┘              │                │              │               │
         │                   │                │              │               │
         │                   │                │              │               │
    ╔════╧═══════════════════════════════════════════════════════════════════╗
    ║ PHASE 1: Kubernetes ServiceAccount Setup                               ║
    ╚════╤═══════════════════════════════════════════════════════════════════╝
         │                   │                │              │               │
         │  1. Get namespace │                │              │               │
         │──────────────────>│                │              │               │
         │  (kubectl config) │                │              │               │
         │<──────────────────│                │              │               │
         │  "default"        │                │              │               │
         │                   │                │              │               │
         │  2. Get pod info  │                │              │               │
         │──────────────────>│                │              │               │
         │                   │                │              │               │
         │<──────────────────│                │              │               │
         │  ServiceAccount: "app-sa"          │              │               │
         │                   │                │              │               │
         │  3. Copy SA token │                │              │               │
         │───────────────────┼───────────────>│              │               │
         │  (kubectl cp)     │                │              │               │
         │<──────────────────┼────────────────│              │               │
         │  token content    │                │              │               │
         │                   │                │              │               │
         │  4. Get API endpoint               │              │               │
         │───────────────────┼────────────────┼─────────────>│               │
         │  (kube-proxy)     │                │              │               │
         │<──────────────────┼────────────────┼──────────────│               │
         │  server: https://xxx.eks.amazonaws.com            │               │
         │                   │                │              │               │
         │  5. Get CA cert   │                │              │               │
         │───────────────────┼────────────────┼─────────────>│               │
         │  (kube-root-ca.crt)                │              │               │
         │<──────────────────┼────────────────┼──────────────│               │
         │  CA certificate   │                │              │               │
         │                   │                │              │               │
    ┌────┴────┐              │                │              │               │
    │ Create  │              │                │              │               │
    │ kubeconfig file:       │                │              │               │
    │ ~/.kube/assume-sa-     │                │              │               │
    │   app-sa-default.yaml  │                │              │               │
    └────┬────┘              │                │              │               │
         │                   │                │              │               │
         │                   │                │              │               │
    ╔════╧═══════════════════════════════════════════════════════════════════════╗
    ║ PHASE 2: AWS IAM Role Assumption (Optional --sts flag)                     ║
    ╚════╤═══════════════════════════════════════════════════════════════════════╝
         │                   │                │              │               │
         │  6. Get AWS role ARN               │              │               │
         │───────────────────┼───────────────>│              │               │
         │  (printenv AWS_ROLE_ARN)           │              │               │
         │<──────────────────┼────────────────│              │               │
         │  arn:aws:iam::123456789012:role/my-app-role       │               │
         │                   │                │              │               │
         │  7. Get token path│                │              │               │
         │───────────────────┼───────────────>│              │               │
         │  (printenv AWS_WEB_IDENTITY_TOKEN_FILE)           │               │
         │<──────────────────┼────────────────│              │               │
         │  /var/run/secrets/eks.amazonaws.com/              │               │
         │                   │ serviceaccount/token          │               │
         │                   │                │              │               │
         │  8. Extract OIDC token             │              │               │
         │───────────────────┼───────────────>│              │               │
         │  (cat token file) │                │              │               │
         │<──────────────────┼────────────────│              │               │
         │  JWT token        │                │              │               │
         │                   │                │              │               │
         │  9. AssumeRoleWithWebIdentity      │              │               │
         │─────────────────────────────────────────────────────────────────> │
         │  (curl STS API)   │                │              │               │
         │                   │                │              │               │
         │<───────────────────────────────────────────────────────────────── │
         │  AWS Credentials: │                │              │               │
         │  - AccessKeyId    │                │              │               │
         │  - SecretAccessKey│                │              │               │
         │  - SessionToken   │                │              │               │
         │  - Expiration     │                │              │               │
         │                   │                │              │               │
    ┌────┴────┐              │                │              │               │
    │ Export  │              │                │              │               │
    │ AWS credentials        │                │              │               │
    │ to environment         │                │              │               │
    └────┬────┘              │                │              │               │
         │                   │                │              │               │
         │                   │                │              │               │
    ╔════╧═══════════════════════════════════════════════════════════════════╗
    ║ PHASE 3: Context Activation                                            ║
    ╚════╤═══════════════════════════════════════════════════════════════════╝
         │                   │                │              │               │
    ┌────┴────┐              │                │              │               │
    │ Launch  │              │                │              │               │
    │ kubie shell            │                │              │               │
    │    OR                  │                │              │               │
    │ export KUBECONFIG      │                │              │               │
    └────┬────┘              │                │              │               │
         │                   │                │              │               │
         ▼                   │                │              │               │
    ┌───────────────────────────────────────────────────────────────────────┐
    │ ✓ Ready: You now have:                                                │
    │   • Kubernetes access as ServiceAccount "app-sa"                      │
    │   • (Optional) Temporary AWS IAM credentials                          │
    └───────────────────────────────────────────────────────────────────────┘
```

### Process Overview

The tool operates in three distinct phases:

#### Phase 1: Kubernetes ServiceAccount Setup (Steps 1-5)

1. **Namespace Resolution** - Determines the current or default namespace
2. **Pod Inspection** - Retrieves pod metadata to identify the ServiceAccount name  
3. **Token Extraction** - Copies the ServiceAccount token from the pod's mounted secret volume
4. **API Server Discovery** - Fetches the real cluster API endpoint from kube-proxy ConfigMap
5. **CA Certificate Retrieval** - Obtains the cluster CA certificate for secure communication

**Output**: A complete kubeconfig file (`~/.kube/assume-sa-<serviceaccount>-<namespace>.yaml`) with:
- Cluster endpoint and CA certificate
- ServiceAccount token for authentication
- Namespace context

#### Phase 2: AWS IAM Role Assumption (Optional - requires `--sts` flag)

6. **IAM Role Discovery** - Extracts the `AWS_ROLE_ARN` from pod environment variables
7. **Token Path Discovery** - Gets the path to the OIDC web identity token  
8. **OIDC Token Extraction** - Retrieves the JWT token from the pod
9. **STS API Call** - Exchanges the OIDC token for temporary AWS credentials using AssumeRoleWithWebIdentity

**Output**: Temporary AWS credentials exported to your shell environment:
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_SESSION_TOKEN`
- `AWS_DEFAULT_REGION`

#### Phase 3: Context Activation

The tool launches an isolated shell session using `kubie` (if available) or provides instructions to export the `KUBECONFIG` environment variable manually.

**Result**: You can now execute kubectl commands with the permissions of the target ServiceAccount, and optionally make AWS API calls with the assumed IAM role.

## Troubleshooting

### Permission denied when copying token

Ensure you have permissions to:
```bash
kubectl auth can-i create pods/exec
kubectl auth can-i get configmaps --namespace=kube-system
kubectl auth can-i get configmaps --namespace=kube-public
```

### kubie not found

Install kubie for better context switching:
```bash
# macOS
brew install kubie

# Linux
curl -LO https://github.com/sbstp/kubie/releases/latest/download/kubie-linux-amd64
chmod +x kubie-linux-amd64
sudo mv kubie-linux-amd64 /usr/local/bin/kubie
```

### AWS STS errors

Make sure the pod has IRSA properly configured with:
- `AWS_ROLE_ARN` environment variable
- `AWS_WEB_IDENTITY_TOKEN_FILE` environment variable
- Valid service account annotation: `eks.amazonaws.com/role-arn`

## License

MIT
