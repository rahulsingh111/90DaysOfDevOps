# Day 81 --- Amazon EKS with Terraform: Learning & Troubleshooting Notes

> **Purpose:** Personal learning/reference material for the AI-BankApp
> DevOps project.\
> **Repository:** `AI-BankApp-DevOps`\
> **Branch:** `feat/gitops`\
> **Working directory:** `terraform/`\
> **Last updated:** 30 December 2026
>
> Replace every `[PLACEHOLDER: ...]` with your actual values, command
> output, or screenshots. Do not commit AWS credentials, private keys,
> kubeconfig files, Terraform state, or sensitive outputs.

------------------------------------------------------------------------

## 1. Learning objectives

-   Understand the architecture and responsibilities of Amazon EKS.
-   Understand the VPC, subnets, node groups, add-ons, IAM and Argo CD
    resources managed by Terraform.
-   Provision and connect to an EKS cluster.
-   Deploy and verify the AI-BankApp workloads.
-   Troubleshoot Terraform, AWS CLI, kubectl, Helm and module-version
    issues.
-   Record operational costs and clean-up steps.

## 2. Amazon EKS architecture

Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes
service.

### Managed Kubernetes: who manages what?

-   **AWS manages the EKS control plane:** Kubernetes API server and the
    control-plane components, including the scheduler and controller
    manager, plus the managed etcd/control-plane infrastructure.
-   **The customer manages workloads and data-plane capacity:** worker
    nodes, pods, applications, node-group configuration, networking
    choices, IAM permissions and add-ons (some add-ons can be
    AWS-managed).
-   AWS provides a highly available control plane across multiple
    Availability Zones. Control-plane upgrades and maintenance are
    managed through the EKS service, subject to the cluster's selected
    version and upgrade process.

### Main components

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  EKS control plane                   Hosts the Kubernetes API and
                                      control-plane services.

  Managed node group                  AWS-managed lifecycle for EC2
                                      worker nodes, including
                                      provisioning and updates.

  Self-managed nodes                  EC2 worker nodes whose lifecycle is
                                      managed by the operator.

  Fargate profile                     Runs eligible pods on serverless
                                      Fargate capacity without managing
                                      EC2 worker nodes.

  VPC and subnets                     Provide network isolation, IP
                                      addressing and connectivity across
                                      Availability Zones.

  IAM                                 Controls AWS permissions and access
                                      to the EKS cluster and AWS
                                      services.

  IRSA / Pod Identity                 Gives Kubernetes workloads scoped
                                      AWS permissions rather than sharing
                                      node credentials.

  EBS CSI driver                      Allows Kubernetes persistent
                                      volumes to use Amazon EBS.

  Metrics Server                      Supplies resource metrics used by
                                      `kubectl top` and autoscaling
                                      integrations such as HPA.
  -----------------------------------------------------------------------

### Architecture diagram

``` text
                         AWS account
┌─────────────────────────────────────────────────────────────────┐
│                           VPC                                   │
│                                                                 │
│  Public subnets              Private subnets       Intra subnets│
│  ┌──────────────┐            ┌──────────────┐      ┌───────────┐│
│  │ Internet/NLB │            │ EC2 workers  │      │ EKS       ││
│  │ NAT Gateway  │            │ Managed node │      │ control-  ││
│  │              │            │ group        │      │ plane ENIs││
│  └──────────────┘            └──────┬───────┘      └───────────┘│
│                                    │                            │
│                              Kubernetes pods                    │
│                         ┌──────────┼──────────┐                 │
│                         │          │          │                 │
│                       MySQL     Ollama     BankApp              │
│                         │          │          │                 │
│                      EBS PVCs   EBS PVCs   Services/HPA          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

       kubectl / Terraform / Helm  ───────> EKS API endpoint
       IAM roles / IRSA or Pod Identity ──> AWS service permissions
```

**Project-specific note:** The supplied Day 81 task describes three
Availability Zones, public/private/intra subnets, a managed node group,
EKS add-ons, EBS CSI integration and Argo CD installed with Helm.
Confirm the actual values in the checked-out Terraform files before
applying; the task handout's sample values may differ from the current
branch.

## 3. Project repository and Terraform files

Clone and enter the project:

``` bash
git clone -b feat/gitops https://github.com/TrainWithShubham/AI-BankApp-DevOps.git
cd AI-BankApp-DevOps/terraform
```

Expected Terraform files:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `variables.tf`                      Declares configurable inputs.

  `terraform.tfvars`                  Supplies values for the variables.
                                      Check region, cluster name/version
                                      and node sizing.

  `provider.tf`                       Configures Terraform providers and
                                      local values.

  `vpc.tf`                            Creates the VPC, subnets, routing
                                      and NAT/internet gateways.

  `eks.tf`                            Creates the EKS cluster, node
                                      groups, add-ons and EBS CSI IAM
                                      integration.

  `argocd.tf`                         Installs Argo CD using the Helm
                                      provider.

  `outputs.tf`                        Exposes useful cluster details and
                                      helper commands.
  -----------------------------------------------------------------------

### Project settings to record

``` text
AWS region:             [PLACEHOLDER: e.g. us-west-2]
EKS cluster name:       [PLACEHOLDER]
Kubernetes version:     [PLACEHOLDER]
Node instance type:     [PLACEHOLDER]
Desired node count:     [PLACEHOLDER]
Maximum node count:     [PLACEHOLDER]
Terraform version:      [PLACEHOLDER]
AWS CLI version:        [PLACEHOLDER]
kubectl version:        [PLACEHOLDER]
Helm version:           [PLACEHOLDER]
```

### VPC and subnet design

The task handout describes:

-   Public subnets for internet-facing load balancers and ingress/egress
    infrastructure.
-   Private subnets for worker nodes and internal workloads.
-   Intra subnets for EKS control-plane network interfaces.
-   Subnet tags used by Kubernetes/AWS load-balancer integrations.
-   NAT Gateway routing for private-subnet resources that need outbound
    internet access.

Record the actual CIDR blocks and AZs from `vpc.tf` and Terraform
outputs:

``` text
VPC CIDR: [PLACEHOLDER]
Availability Zones: [PLACEHOLDER]
Public subnet CIDRs: [PLACEHOLDER]
Private subnet CIDRs: [PLACEHOLDER]
Intra subnet CIDRs: [PLACEHOLDER]
NAT Gateway mode/count: [PLACEHOLDER]
```

### EKS add-ons described by the task

  -----------------------------------------------------------------------
  Add-on                              What it does
  ----------------------------------- -----------------------------------
  `coredns`                           DNS discovery and resolution inside
                                      the cluster.

  `kube-proxy`                        Implements Kubernetes Service
                                      network forwarding rules.

  `vpc-cni`                           Assigns VPC IP addresses to pods
                                      and integrates pod networking with
                                      the VPC.

  `eks-pod-identity-agent`            Supports EKS Pod Identity
                                      credential delivery to pods.

  `aws-ebs-csi-driver`                Provisions and attaches EBS-backed
                                      persistent volumes.

  `metrics-server`                    Provides CPU/memory metrics for
                                      `kubectl top` and HPA resource
                                      metrics.
  -----------------------------------------------------------------------

**IAM terminology:** IRSA (IAM Roles for Service Accounts) and EKS Pod
Identity are distinct mechanisms. The project may configure IRSA for the
EBS CSI service account while also installing the Pod Identity Agent
add-on. Verify which mechanism each workload actually uses.

## 4. Install and verify local tools on Windows

The workstation used for this lab is Windows 11 with Git Bash (UCRT64).
The commands below distinguish Windows PowerShell from Git Bash.

### Terraform installed from ZIP

The new Terraform executable was extracted to:

``` text
C:\Terraform\terraform.exe
```

Check the file from Git Bash:

``` bash
ls -l /c/Terraform/terraform.exe
```

Add it to Git Bash's PATH:

``` bash
echo 'export PATH="/c/Terraform:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Verify:

``` bash
which terraform
terraform --version
```

Expected executable path:

``` text
/c/Terraform/terraform
```

If the Chocolatey-managed Terraform is no longer wanted, uninstall it
from **Administrator PowerShell**:

``` powershell
choco uninstall terraform -y
```

Then open a new terminal and verify:

``` powershell
where.exe terraform
terraform --version
```

`where.exe terraform` reports matching executable locations; it does not
change PATH. Windows generally uses the first matching executable found
in PATH. Keep `C:\Terraform` before other Terraform locations.

### Verify all tools

Run in Git Bash:

``` bash
terraform --version
aws --version
kubectl version --client
helm version
```

Recorded environment from the troubleshooting session:

``` text
Terraform: [PLACEHOLDER: record current version]
AWS CLI:   2.32.6
kubectl:   v1.35.0
Helm:      v4.1.3
```

**Compatibility reminder:** The Terraform Helm provider in the project
was constrained to `~> 2.17`. Helm CLI v4 and the Terraform Helm
provider are separate products, but chart/repository behaviour can still
differ. Check the provider's supported configuration and the project's
lock file rather than assuming a Helm CLI fix changes the provider's
behaviour.

## 5. AWS credentials and cluster access

Configure credentials interactively:

``` bash
aws configure
```

Enter the access key, secret key, default region and output format.
Prefer an approved IAM role, IAM Identity Center or another short-lived
credential method where available. Never put credentials in Git.

Verify the active identity:

``` bash
aws sts get-caller-identity
```

Record non-secret information:

``` text
AWS account alias/label: [PLACEHOLDER]
AWS region:              [PLACEHOLDER]
Caller ARN (redact if needed): [PLACEHOLDER]
```

Initialize and review:

``` bash
terraform init
terraform validate
terraform plan
```

Read the plan carefully before applying. Provisioning an EKS cluster can
create billable resources.

``` bash
terraform apply
```

After successful provisioning, inspect outputs:

``` bash
terraform output
```

Update kubeconfig using the actual cluster name and region:

``` bash
aws eks update-kubeconfig --name [CLUSTER_NAME] --region [AWS_REGION]
```

Verify:

``` bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl get daemonsets -n kube-system
kubectl top nodes
```

Expected node count/status should be checked against the configured
desired capacity. Do not assume there will always be exactly three
nodes; autoscaling and the actual Terraform variables determine the
result.


**Screenshot placeholder:**\
`![alt text](image-2.png)`

## 6. Terraform troubleshooting log

This section records the issues encountered during this lab and the
checks used to resolve them.

### 6.1 Terraform command not found in Git Bash

**Symptom**

``` text
bash: terraform: command not found
```

**Cause:** Terraform was extracted to `C:\Terraform`, but Git Bash did
not include that directory in its PATH.

**Fix**

``` bash
echo 'export PATH="/c/Terraform:$PATH"' >> ~/.bashrc
source ~/.bashrc
which terraform
terraform --version
```

### 6.2 AWS provider deprecation warning

**Symptom**

``` text
Warning: Deprecated value used
data.aws_region.current.name
name is deprecated. Use region instead.
```

**Meaning:** A downloaded module was using the deprecated AWS provider
region data-source attribute `.name`; the replacement is `.region`.

**Investigation**

``` bash
terraform providers
```

The warning identified the `ebs_csi_irsa` module. The project initially
used IAM module v5:

``` hcl
module "ebs_csi_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"
  version = "~> 5.0"
}
```

The module was upgraded to v6:

``` hcl
version = "~> 6.0"
```

A module upgrade can change submodule paths, input names and outputs. Do
not assume a major-version upgrade is drop-in compatible.

### 6.3 IAM module subdirectory not found

**Symptom**

``` text
Error: Unreadable module subdirectory
The target submodule modules/iam-role-for-service-accounts-eks does not exist
```

**Cause:** IAM module v6.12.0 did not contain the old
`iam-role-for-service-accounts-eks` subdirectory.

**Check the downloaded module's actual contents:**

``` bash
ls .terraform/modules/ebs_csi_irsa/modules/
```

Observed directories included:

``` text
iam-account/
iam-group/
iam-oidc-provider/
iam-policy/
iam-read-only-policy/
iam-role/
iam-role-for-service-accounts/
iam-user/
```

**Updated module source:**

``` hcl
module "ebs_csi_irsa" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts"
  version = "~> 6.0"

  name                  = "${local.name}-ebs-csi"
  attach_ebs_csi_policy = true

  oidc_providers = {
    main = {
      provider_arn               = module.eks.oidc_provider_arn
      namespace_service_accounts = ["kube-system:ebs-csi-controller-sa"]
    }
  }

  tags = local.tags
}
```

**Important:** The registry module source syntax uses three module
address components and a double slash before the subdirectory:

``` text
NAMESPACE/MODULE/PROVIDER//SUBMODULE
```

For example:

``` hcl
source = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts"
```

Do not remove the double slash.

If Terraform continues to report a stale module path after editing the
source, inspect the file first:

``` bash
grep -n -A 15 'module "ebs_csi_irsa"' eks.tf
```

Then, if appropriate, remove only the downloaded module cache and
reinitialize:

``` bash
rm -rf .terraform/modules
terraform init -upgrade
```

This removes downloaded module files, not the Terraform state. Do not
delete `.terraform/terraform.tfstate` or the remote state.

### 6.4 Unsupported IAM module output

**Symptom**

``` text
Error: Unsupported attribute
module.ebs_csi_irsa has no attribute named "iam_role_arn"
```

**Cause:** The root configuration referenced an output name that was not
exposed by the selected v6 submodule.

**Inspect the downloaded module outputs:**

``` bash
grep -n 'output "' \
  .terraform/modules/ebs_csi_irsa/modules/iam-role-for-service-accounts/outputs.tf
```

Observed output names:

``` text
arn
name
path
unique_id
iam_policy_arn
iam_policy
```

The EKS configuration had:

``` hcl
service_account_role_arn = module.ebs_csi_irsa.iam_role_arn
```

It was changed to:

``` hcl
service_account_role_arn = module.ebs_csi_irsa.arn
```

Then validate:

``` bash
terraform validate
```


### 6.5 Invalid registry module source address

**Symptom**

``` text
Error: Invalid registry module source address
A module registry source address must have either three or four slash-separated components.
```

**Cause:** The module source was written with a single slash before
`modules`, rather than the required `//` submodule separator.

**Correct form:**

``` hcl
source = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts"
```

Verify the actual source in the file:

``` bash
grep -n 'source.*terraform-aws-modules/iam' eks.tf
```

### 6.6 Helm chart download: missing cached repository index

**Symptom**

``` text
Error: could not download chart: no cached repo found.
(try 'helm repo update'):
open C:\Users\Rahul\AppData\Local\Temp\helm\repository\bitnami-index.yaml:
The system cannot find the file specified.
```

The inspected `argocd.tf` used the official Argo CD chart repository
directly:

``` hcl
resource "helm_release" "argocd" {
  name             = "argocd"
  repository       = "https://argoproj.github.io/argo-helm"
  chart            = "argo-cd"
  namespace        = "argocd"
  create_namespace = true

  values = [
    yamlencode({
      server = {
        service = {
          type = "LoadBalancer"
        }
      }
      configs = {
        params = {
          "server.insecure" = true
        }
      }
    })
  ]

  depends_on = [module.eks]
}
```

**Important diagnostic point:** The error mentions `bitnami-index.yaml`,
while the displayed resource specifies the Argo repository URL. Do not
change the chart to Bitnami. First check whether another Helm release,
stale configuration, repository configuration, or provider cache is
involved.

Useful checks:

``` bash
helm repo list
helm env
helm repo add argo https://argoproj.github.io/argo-helm --force-update
helm repo update
helm search repo argo/argo-cd
helm pull argo/argo-cd --destination .
```

Search Terraform files for Bitnami references (Git Bash):

``` bash
grep -R -n "bitnami" --include="*.tf" .
```

Check the Terraform Helm provider version and lock file:

``` bash
grep -n -A 8 'provider "helm"' *.tf
grep -n -A 5 'registry.terraform.io/hashicorp/helm' .terraform.lock.hcl
```

If clearing a Helm cache is necessary, first inspect the paths reported
by `helm env`. Avoid deleting unrelated Helm configuration or repository
data. Then retry:

``` bash
terraform validate
terraform plan
```

**Status:**
`![alt text](image-1.png)`

------------------------------------------------------------------------

## 7. Argo CD verification

After Terraform successfully installs Argo CD:

``` bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

Retrieve the initial admin password:

``` bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Retrieve the LoadBalancer hostname:

``` bash
kubectl get svc -n argocd argocd-server \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Record:

``` text
Argo CD URL:        [PLACEHOLDER]
Argo CD pod status: [PLACEHOLDER]
Login verified:     [PLACEHOLDER: Yes/No]
```

Do not commit the Argo CD admin password. The `server.insecure = true`
setting means Argo CD server does not enforce TLS itself; use an
appropriate secure ingress/TLS setup for production.

**Screenshot placeholder:**\
`![alt text](image.png)`

## 8. Deploy and verify AI-BankApp

From the repository root, apply the manifests in the order required by
the project:

``` bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml
kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
```

Watch pods:

``` bash
kubectl get pods -n bankapp -w
```

Inspect persistent storage:

``` bash
kubectl get pvc -n bankapp
kubectl get pv
```

Inspect autoscaling:

``` bash
kubectl get hpa -n bankapp
```

Port-forward the application:

``` bash
kubectl port-forward svc/bankapp-service -n bankapp 8080:8080
```

Then open:

``` text
http://localhost:8080
```

### Accessing port-forward from a Windows laptop

`kubectl port-forward` normally binds to localhost on the machine where
kubectl is running. If kubectl runs on a remote EC2 host,
`localhost:8080` on your Windows laptop is a different machine.

Use an SSH tunnel from Windows PowerShell:

``` powershell
ssh -i "C:\path\to\your-key.pem" -L 8080:localhost:8080 ubuntu@[EC2_PUBLIC_IP]
```

Keep the SSH session open, and open `http://localhost:8080` on the
laptop. Alternatively, run kubectl locally on the laptop with a
correctly configured kubeconfig and AWS credentials.

**Screenshot placeholders:**

-   `[PLACEHOLDER: kubectl get pods -n bankapp]`
-   `[PLACEHOLDER: kubectl get pvc -n bankapp]`
-   `[PLACEHOLDER: AI-BankApp login page or dashboard]`

## 9. Cost awareness and cleanup

The Day 81 task handout gives approximate lab costs. These are estimates
only; actual charges depend on region, instance pricing, EKS
version/pricing, NAT Gateway usage, data transfer, storage, load
balancers and time running.

  Component                                                      Handout estimate
  ---------------------------- --------------------------------------------------
  EKS control plane                                  \~\$0.10/hour (\~\$73/month)
  Three `t3.medium` nodes                                      \~\$91/month total
  NAT Gateway                    \~\$0.045/hour plus data transfer (\~\$33/month)
  EBS volumes (15 GiB total)                                       \~\$1.50/month
  Argo CD LoadBalancer                              \~\$0.025/hour (\~\$18/month)
  **Handout total**                                 **\~\$220/month (\~\$7/day)**

**Why NAT Gateway can be expensive:** It has an hourly charge while
provisioned, plus per-GB data processing charges and potentially
cross-AZ/data-transfer costs. A NAT Gateway can continue billing even
when the application is idle. Check current AWS pricing for the selected
region before estimating a real bill.

### Remove only the application workloads

The task handout suggests deleting workload manifests while retaining
the cluster for later learning days. Confirm the namespace and resources
before deletion. Example:

``` bash
kubectl delete -f k8s/hpa.yml
kubectl delete -f k8s/bankapp-deployment.yml
kubectl delete -f k8s/ollama-deployment.yml
kubectl delete -f k8s/mysql-deployment.yml
kubectl delete -f k8s/service.yml
kubectl delete -f k8s/secrets.yml
kubectl delete -f k8s/configmap.yml
kubectl delete -f k8s/pvc.yml
kubectl delete -f k8s/pv.yml
kubectl delete -f k8s/namespace.yml
```

PVC/PV deletion can result in data loss depending on reclaim policy.
Back up anything important first.

### Destroy Terraform-managed infrastructure

Only when the cluster is no longer needed:

``` bash
terraform plan -destroy
terraform destroy
```

Review the destroy plan carefully. This can delete the EKS cluster, node
groups, VPC resources, IAM resources and Helm-managed Argo CD release.
Check for retained EBS volumes, snapshots, load balancers and other
billable resources after destruction.

## 10. Useful command reference

``` bash
# Terraform
terraform fmt -recursive
terraform init
terraform init -upgrade
terraform providers
terraform validate
terraform plan
terraform output

# AWS
aws --version
aws sts get-caller-identity
aws eks update-kubeconfig --name [CLUSTER_NAME] --region [AWS_REGION]

# Kubernetes
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get pods -n kube-system
kubectl get svc -A
kubectl get pvc -A
kubectl describe pod [POD_NAME] -n [NAMESPACE]
kubectl logs [POD_NAME] -n [NAMESPACE]

# Helm
helm version
helm repo list
helm repo update
helm search repo argo/argo-cd
helm list -A
helm get values argocd -n argocd
```

## 11. Day 81 completion checklist

-   [ ] Terraform, AWS CLI, kubectl and Helm versions recorded.
-   [ ] AWS identity and region verified.
-   [ ] Terraform files reviewed and documented.
-   [ ] `terraform init` completed successfully.
-   [ ] `terraform validate` completed successfully.
-   [ ] `terraform plan` reviewed.
-   [ ] EKS cluster provisioned.
-   [ ] kubectl connected to the intended cluster.
-   [ ] Nodes are Ready.
-   [ ] EKS add-ons checked.
-   [ ] EBS CSI driver and storage verified.
-   [ ] Argo CD pods and service checked.
-   [ ] Argo CD web login verified.
-   [ ] AI-BankApp deployed and tested.
-   [ ] Screenshots added.
-   [ ] Cost and cleanup plan recorded.
-   [ ] No secrets, state files or credentials committed.



## 13. Personal lab notes / final results

Drafted from the troubleshooting performed during this lab. Confirm remaining items and replace placeholders with final command output before treating the lab as complete.

`What I learned`
1. PATH is shell-specific on Windows. Installing Terraform on Windows does not automatically make it available in every shell. Git Bash needed /c/Terraform added to its PATH and the shell configuration reloaded.
2. Terraform module upgrades can require code changes. Moving the IAM module from v5 to v6 changed the EBS CSI submodule path and the module's input/output interface; updating only the version constraint was not sufficient.
3. Inspect module contents and outputs instead of guessing. Listing the downloaded module directory and checking outputs.tf revealed the available submodule and the arn output.
4. Helm CLI repositories and the Terraform Helm provider are related but distinct. A missing cached bitnami-index.yaml error should be traced to the actual release/provider configuration and Helm environment rather than blindly changing the Argo CD chart repository.
5. A successful terraform init is not the same as successful validation or deployment. Run terraform validate and review terraform plan before considering infrastructure changes complete.

`Issues I encountered`
`Issue	Root cause identified	Fix / current status`
`bash: terraform: command not found in Git Bash	C:\Terraform was not on Git Bash's PATH.	"Added export PATH=""/c/Terraform:$PATH"" to ~/.bashrc, then ran source ~/.bashrc. Verified the executable exists at /c/Terraform/terraform.exe."`
`AWS provider deprecation warning for data.aws_region.current.name	The warning originated in the older EBS CSI IAM module.	Upgraded the IAM module constraint from ~> 5.0 to ~> 6.0; verify with a fresh plan whether the warning is gone.`
`IAM module subdirectory not found	IAM module v6.12.0 did not contain the old iam-role-for-service-accounts-eks subdirectory.	Changed the source to terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts. Confirmed this directory exists in the downloaded module.`
`Invalid registry module source address	The source address had a single slash before modules, not the required // submodule separator.	Corrected the source address and verified it with grep.`
`Unsupported attribute iam_role_arn	The selected IAM v6 submodule exposes arn, not iam_role_arn.	Changed the EKS reference to module.ebs_csi_irsa.arn, after checking the module's outputs.tf.`
`Helm chart download error referring to bitnami-index.yaml	The error refers to a missing Helm repository index cache, although argocd.tf points to the official Argo chart repository. The precise reason Bitnami is being referenced is not yet confirmed.	Still under investigation. Check helm repo list, helm env, Terraform Helm provider configuration/lock version, and search all .tf files for bitnami. Do not record this as fixed until a successful Terraform plan/apply confirms it.`

`What worked`
- Confirmed the ZIP-extracted Terraform executable exists at C:\Terraform\terraform.exe.
- Confirmed AWS CLI, kubectl and Helm were available in Git Bash:
  - AWS CLI: 2.32.6
  - kubectl client: v1.35.0
  - Helm CLI: v4.1.3
- Used terraform providers to identify provider requirements and the module associated with the deprecation warning.
- Used ls .terraform/modules/ebs_csi_irsa/modules/ to inspect the actual IAM v6.12.0 submodule directories.
- Used the module's outputs.tf to confirm that arn is an available output.
- Verified the corrected IAM module source in eks.tf with:
grep -n 'source.*terraform-aws-modules/iam' eks.tf
Expected/current source:
source = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts"
- Validation/deployment status: [PLACEHOLDER: record whether terraform init -upgrade, terraform validate and terraform plan all complete successfully. Add relevant redacted output.]
- EKS cluster status: [PLACEHOLDER: record whether the cluster was provisioned and kubectl can connect.]

`What I would improve next time`
1. Pin and review module versions deliberately. Read major-version upgrade notes before changing a module constraint. Record the selected module version and inspect changed inputs, outputs and submodule paths.
2. Keep provider and module versions reproducible. Commit .terraform.lock.hcl, review provider constraints and avoid unnecessary -upgrade operations during routine runs.
3. Validate in small steps. After changing a module source or output, run terraform init, terraform validate and terraform plan before making another change.
4. Improve IAM security. Prefer narrowly scoped workload roles, use IRSA or EKS Pod Identity intentionally, and avoid broad permissions or long-lived access keys.
5. Add cost controls. Set AWS Budgets and billing alerts, monitor NAT Gateway and load balancer costs, and destroy lab infrastructure when it is no longer needed.
6. Improve Helm troubleshooting. Record helm env, repository configuration and the Terraform Helm provider version before clearing caches or changing chart sources.
7. Protect state and secrets. Use a secure remote Terraform backend with state locking and encryption; never commit state files, credentials, private keys or secret values.
8. Automate checks. Add terraform fmt -check, terraform validate, plan review and configuration checks to a CI workflow before applying infrastructure.

**Final cluster details:**

``` text
Cluster name:       [bankapp-eks]
AWS region:         [us-east-1]
Kubernetes version: [1.37]
Node count:         [3]
Argo CD URL:        [http://a2a2eee97dc304b3cbe4e62fc328ea3b-1468563277.us-east-1.elb.amazonaws.com/applications]
Application URL:    [http://localhost:8080/]
```

## References

-   [AI-BankApp-DevOps
    repository](https://github.com/TrainWithShubham/AI-BankApp-DevOps)
    --- branch `feat/gitops`
-   [Amazon EKS documentation](https://docs.aws.amazon.com/eks/)
-   [Terraform AWS EKS
    module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)
-   [Terraform AWS VPC
    module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
-   [Terraform AWS IAM
    module](https://registry.terraform.io/modules/terraform-aws-modules/iam/aws/latest)
-   [Argo Helm charts](https://github.com/argoproj/argo-helm)
-   [Terraform Helm
    provider](https://registry.terraform.io/providers/hashicorp/helm/latest/docs)
