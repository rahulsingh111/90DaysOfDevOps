# Day 80 --- Helm Project: Multi-Environment Deployment and CI/CD

**Project:** AI-BankApp DevOps\
**Repository:** `rahulsingh111/AI-BankApp-DevOps`\
**Reference branch:** `feat/gitops`

This document records the Helm learning tasks and practical deployment
lessons from deploying the AI-BankApp on an EC2-hosted Kind cluster.

## 1. Project overview

The Helm chart packages the AI-BankApp and its supporting services:

-   **BankApp:** Spring Boot application
-   **MySQL:** database with persistent storage
-   **Ollama:** AI model service with persistent storage
-   **Kubernetes resources:** Deployments, Services, ConfigMaps,
    Secrets, PVCs, Jobs, and optional HPA/Gateway resources

The core principle is **one chart, multiple environments**. Templates
remain reusable; values files define environment-specific configuration.

## 2. Typical chart structure

``` text
AI-BankApp-DevOps/
└── helm-chart/
    └── bankapp/
        ├── Chart.yaml
        ├── values.yaml
        ├── values-dev.yaml
        ├── values-staging.yaml
        ├── values-prod.yaml
        └── templates/
            ├── bankapp-deployment.yaml
            ├── bankapp-service.yaml
            ├── mysql-deployment.yaml
            ├── mysql-service.yaml
            ├── ollama-deployment.yaml
            ├── ollama-service.yaml
            ├── configmap.yaml
            ├── secret.yaml
            ├── pvc.yaml
            └── pre-install-job.yaml
```

`Chart.yaml` describes the chart, `values.yaml` provides defaults,
environment values override defaults, and `templates/` contains
Kubernetes templates.

## 3. Environment-specific configuration

The exercise's example profiles are summarized below. Actual resource
sizing and storage classes must match the target cluster.

  Setting                        Dev         Staging     Production
  ----------------------- ---------- --------------- --------------
  BankApp replicas                 1    2 (HPA 2--3)   4 (HPA 2--4)
  Image tag example         `latest`        `v1.2.0`       `v1.2.0`
  MySQL storage example          2Gi             5Gi           20Gi
  MySQL memory limit           256Mi           512Mi            1Gi
  Ollama memory limit          1.5Gi   Not specified          2.5Gi
  Autoscaling               Disabled         Enabled        Enabled
  Gateway                   Disabled        Disabled        Enabled

### Development --- `values-dev.yaml`

``` yaml
bankapp:
  replicaCount: 1
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "latest"
    pullPolicy: Always
  resources:
    requests:
      memory: "256Mi"
      cpu: "100m"
    limits:
      memory: "512Mi"
      cpu: "250m"
  autoscaling:
    enabled: false

mysql:
  enabled: true
  resources:
    requests:
      memory: "128Mi"
      cpu: "100m"
    limits:
      memory: "256Mi"
      cpu: "250m"
  persistence:
    size: 2Gi
    storageClass: standard

ollama:
  enabled: true
  model: tinyllama
  resources:
    requests:
      memory: "1Gi"
      cpu: "500m"
    limits:
      memory: "1.5Gi"
      cpu: "1000m"
  persistence:
    size: 5Gi
    storageClass: standard

storageClass:
  create: false
```

### Staging --- `values-staging.yaml`

``` yaml
bankapp:
  replicaCount: 2
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "v1.2.0"
    pullPolicy: IfNotPresent
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 3
    targetCPUUtilization: 75

mysql:
  enabled: true
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  persistence:
    size: 5Gi
    storageClass: gp3

ollama:
  enabled: true
  model: tinyllama
  persistence:
    size: 10Gi
    storageClass: gp3

# Configure credentials outside Git using a secret manager.
storageClass:
  create: true
```

### Production --- `values-prod.yaml`

``` yaml
bankapp:
  replicaCount: 4
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "v1.2.0"
    pullPolicy: IfNotPresent
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    targetCPUUtilization: 70

mysql:
  enabled: true
  resources:
    requests:
      memory: "512Mi"
      cpu: "500m"
    limits:
      memory: "1Gi"
      cpu: "1000m"
  persistence:
    size: 20Gi
    storageClass: gp3

ollama:
  enabled: true
  model: tinyllama
  resources:
    requests:
      memory: "2Gi"
      cpu: "900m"
    limits:
      memory: "2.5Gi"
      cpu: "1500m"
  persistence:
    size: 10Gi
    storageClass: gp3

storageClass:
  create: true

gateway:
  enabled: true
```

**Security:** The exercise's original values examples contained sample
passwords. Do not commit real credentials or reuse those examples as
production passwords. Kubernetes Secret data is Base64-encoded, not
encrypted. Prefer AWS Secrets Manager with External Secrets Operator,
Sealed Secrets, or another approved secret-management system.

### Deploy and render

Run from the directory containing `bankapp/`:

``` bash
# Development
helm upgrade --install bankapp-dev bankapp/ \
  -f bankapp/values-dev.yaml \
  -n dev --create-namespace

# Render staging without deploying
helm template bankapp-staging bankapp/ \
  -f bankapp/values-staging.yaml

# Render production without deploying
helm template bankapp-prod bankapp/ \
  -f bankapp/values-prod.yaml
```

Multiple values files are merged in order; later files override earlier
ones:

``` bash
helm upgrade --install bankapp bankapp/ \
  -f bankapp/values.yaml \
  -f bankapp/values-prod.yaml \
  -n bankapp --create-namespace
```

## 4. Helm hooks and database readiness

Helm hooks are Kubernetes resources that run at defined points in a Helm
release lifecycle. The exercise proposes a Job that waits for MySQL to
accept TCP connections.

Example hook annotations:

``` yaml
metadata:
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation
```

-   `pre-install`: runs before normal release resources are installed.
-   `pre-upgrade`: runs before an upgrade.
-   `hook-weight`: orders hooks for the same event; lower weights run
    first.
-   `before-hook-creation`: deletes the previous hook resource before
    creating another.

### Important lifecycle lesson

A `pre-install` hook runs **before** normal resources in the release. If
it waits for a MySQL Service or Deployment that is also created by that
release, the database may not exist yet. The Job can wait until timeout
and block installation.

This happened during the Kind deployment. The hook annotations were
removed so the readiness Job became a normal release resource. That
allowed MySQL and the Job to be created together.

Example normal readiness Job (intentionally no hook annotations):

``` yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "bankapp.fullname" . }}-db-ready
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
spec:
  backoffLimit: 10
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: db-check
          image: busybox:1.36
          command:
            - /bin/sh
            - -c
            - |
              echo "Waiting for MySQL..."
              until nc -z {{ include "bankapp.fullname" . }}-mysql 3306; do
                echo "MySQL not ready; retrying in 3 seconds"
                sleep 3
              done
              echo "MySQL is accepting connections"
          resources:
            requests:
              memory: "32Mi"
              cpu: "50m"
            limits:
              memory: "64Mi"
              cpu: "100m"
```

A TCP check only proves the port accepts connections. It does not
validate credentials or schema readiness. The application should still
tolerate database startup delays and retry connections.

Other useful hook types:

  Hook             Typical use
  ---------------- ------------------------------------------------------
  `post-install`   Run a task after installation
  `pre-delete`     Run a task before deletion, such as a planned backup
  `test`           Run a check when `helm test` is invoked

### Helm test example

Create `templates/tests/test-connection.yaml`:

``` yaml
apiVersion: v1
kind: Pod
metadata:
  name: {{ include "bankapp.fullname" . }}-test
  namespace: {{ .Release.Namespace }}
  labels:
    {{- include "bankapp.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  restartPolicy: Never
  containers:
    - name: test
      image: busybox:1.36
      command:
        - sh
        - -c
        - wget -qO- http://{{ include "bankapp.fullname" . }}-service:8080/actuator/health
```

Run it against the installed release:

``` bash
helm test bankapp-dev -n dev
```

Confirm the Service name and health endpoint match your rendered chart
before running the test.

## 5. Lint, package, and version the chart

``` bash
helm lint bankapp/
helm package bankapp/
helm show chart bankapp/
```

Example `Chart.yaml`:

``` yaml
apiVersion: v2
name: bankapp
description: Helm chart for AI-BankApp
type: application
version: 0.2.0
appVersion: "1.1.0"
```

-   `version` is the Helm chart version; increment it when chart
    structure or templates change.
-   `appVersion` describes the application version represented by the
    chart.

Install from a packaged chart:

``` bash
helm install my-bankapp bankapp-0.2.0.tgz \
  -f bankapp/values-dev.yaml \
  -n bankapp --create-namespace
```

Optional chart repository index for GitHub Pages:

``` bash
mkdir -p chart-repo
cp bankapp-*.tgz chart-repo/
helm repo index chart-repo/ \
  --url https://YOUR-GITHUB-USERNAME.github.io/helm-charts/
cat chart-repo/index.yaml
```

Publish the directory through a configured GitHub Pages site before
adding it as a Helm repository.

## 6. Helm in the GitOps CI/CD pipeline

### Raw-manifest flow (exercise reference)

``` text
Developer pushes code
  -> GitHub Actions builds Docker image
  -> Image is tagged with Git commit SHA
  -> Workflow updates image tag in Kubernetes manifest
  -> Workflow commits manifest change
  -> Argo CD detects Git change and syncs the cluster
```

### Helm-based flow

``` text
Developer pushes code
  -> GitHub Actions builds Docker image
  -> Image is tagged with Git commit SHA
  -> Workflow updates image.tag in an environment values file
  -> Workflow commits values-file change
  -> Argo CD detects Git change
  -> Argo CD renders the Helm chart and applies desired resources
```

Example GitHub Actions steps (adapt to the actual workflow and ensure
`yq` is installed):

``` yaml
- name: Update Helm values with new image tag
  env:
    IMAGE_TAG: ${{ steps.tag.outputs.sha_short }}
  run: |
    yq -i '.bankapp.image.tag = strenv(IMAGE_TAG)' \
      helm-chart/bankapp/values-prod.yaml

- name: Commit updated Helm values
  run: |
    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add helm-chart/bankapp/values-prod.yaml
    git diff --staged --quiet || \
      git commit -m "ci: update BankApp image tag [skip ci]"
    git push
```

Argo CD Application source for raw manifests:

``` yaml
source:
  path: k8s
```

Argo CD Application source for Helm:

``` yaml
source:
  path: helm-chart/bankapp
  helm:
    valueFiles:
      - values-prod.yaml
```

Argo CD supports Helm natively: it renders the chart and manages the
resulting Kubernetes resources. In a GitOps-managed environment, Git
should remain the source of truth. Prefer reverting the Git change and
letting Argo CD reconcile rather than making untracked manual changes.

**Advantages:** reusable templates, environment-specific values, less
duplicated YAML, reviewable configuration changes, and consistent
deployment definitions.

## 7. Safe Helm upgrade and rollback

A common upgrade/install pattern:

``` bash
helm upgrade --install my-bankapp bankapp/ \
  -f bankapp/values-prod.yaml \
  --set bankapp.image.tag="$GIT_SHA" \
  -n bankapp --create-namespace \
  --wait --timeout 300s
```

-   `upgrade --install`: upgrade if present, install if missing.
-   `-f`: load environment configuration.
-   `--set`: override a value, such as the image tag.
-   `--wait`: wait for supported resources to become ready.
-   `--timeout`: set the wait timeout.

`--atomic` can automatically roll back a failed install or upgrade. It
does not fix the cause of a failure and can remove a failed
installation. Use it only when that behavior is understood and
appropriate.

Inspect before making changes:

``` bash
helm list -A
helm status my-bankapp -n bankapp
helm history my-bankapp -n bankapp
helm get values my-bankapp -n bankapp
kubectl get pods,svc,pvc -n bankapp
```

Rollback only after identifying a known-good revision from
`helm history`:

``` bash
helm rollback my-bankapp REVISION -n bankapp --wait --timeout 300s
```

Preview a change with Helm Diff:

``` bash
helm plugin install https://github.com/databus23/helm-diff

helm diff upgrade my-bankapp bankapp/ \
  -f bankapp/values-prod.yaml \
  -n bankapp
```

Review changes to PVCs, Secrets, Services, and selectors before applying
an upgrade.

## 8. Practical troubleshooting from the Kind deployment

This project ran on an EC2 VM with a **Kind** cluster. Kind runs
Kubernetes nodes as containers; it is not Amazon EKS.

### 8.1 Verify release, namespace, pods, and services

The working release in this deployment was `my-bankapp` in namespace
`bankapp`.

``` bash
helm list -A
kubectl get pods -n bankapp
kubectl get svc -n bankapp
```

Avoid creating a second full stack on a small VM with limited memory.

### 8.2 Spring Boot startup and probes

The Spring Boot application took around 90 seconds to start. A liveness
probe that began too early restarted the container before the
application was ready.

Use a `startupProbe` to give the application time to start. Kubernetes
does not begin liveness/readiness probing until the startup probe
succeeds.

Example inside the BankApp container:

``` yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 30

readinessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 3

livenessProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  periodSeconds: 10
  failureThreshold: 5
```

Adjust endpoint and thresholds to actual startup behavior. Readiness
controls whether the pod receives Service traffic; liveness can trigger
a restart.

### 8.3 StorageClass and PVC persistence

The existing Kind PVCs were:

-   MySQL: 2Gi, StorageClass `standard`
-   Ollama: 5Gi, StorageClass `standard`

The production example used `gp3`, an AWS EBS StorageClass not
automatically available in a default Kind cluster.

For the existing Kind claims, the compatible values were:

``` bash
--set storageClass.create=false \
--set mysql.persistence.storageClass=standard \
--set mysql.persistence.size=2Gi \
--set ollama.persistence.storageClass=standard \
--set ollama.persistence.size=5Gi
```

Lessons:

-   A PVC's StorageClass is generally immutable after creation.
-   Expansion depends on the StorageClass/provisioner supporting it.
-   Never delete a PVC just to clear an upgrade error unless a verified
    backup exists and data deletion is intentional.
-   Keep values aligned with existing claims when reusing Kind volumes.
-   For EKS, configure the EBS CSI driver and an appropriate
    StorageClass before using `gp3`.

### 8.4 MySQL password versus persisted database data

MySQL initializes its root password when its data directory is first
initialized. That directory was stored on a PVC.

Changing a password in Helm values or a Kubernetes Secret does not
automatically change the password inside an existing MySQL database. The
application Secret and actual MySQL account password must match.

An authentication mismatch can produce an error like:

``` text
Access denied for user 'root'@'...' (using password: YES)
```

Rotate credentials deliberately: change the database account password
and update the Kubernetes Secret/application configuration together. Do
not delete the database PVC as a shortcut.

### 8.5 Image tag must exist

A missing registry tag can cause `ErrImagePull` or `ImagePullBackOff`.

``` bash
kubectl describe pod POD_NAME -n bankapp
```

Check the exact image and tag in the pod description and ensure that tag
was pushed to the registry. Prefer immutable commit-SHA tags over
`latest`.

A `docker pull` on the EC2 host does not automatically load the image
into Kind nodes. Kind nodes must be able to pull from the registry, or
the image must be explicitly loaded into the Kind cluster.

### 8.6 Memory pressure

The EC2 VM used for the exercise had approximately 3.7GiB RAM. Running
multiple full stacks can exhaust memory. `OOMKilled` (often exit code
137) indicates the container was killed due to memory pressure.

``` bash
kubectl describe pod POD_NAME -n bankapp
kubectl logs POD_NAME -n bankapp --previous
```

Use realistic resource requests/limits and avoid running multiple copies
of BankApp, MySQL, and Ollama on a small host.

## 9. Access the app from a local browser

The BankApp Service is a `ClusterIP` Service on port `8080`. It is
reachable inside Kubernetes, not directly from your laptop browser.

### Step 1 --- Run port-forward on EC2

Run on EC2 and leave the command running:

``` bash
kubectl port-forward svc/my-bankapp-service 8081:8080 -n bankapp
```

Expected output:

``` text
Forwarding from 127.0.0.1:8081 -> 8080
Forwarding from [::1]:8081 -> 8080
```

### Step 2 --- Create an SSH tunnel from your local computer

Open a second terminal on your own computer (for example, PowerShell):

``` bash
ssh -L 8081:127.0.0.1:8081 -i "PATH_TO_YOUR_KEY.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace the key path and public IP with the values used for your normal
EC2 SSH connection. Keep this SSH session open.

### Step 3 --- Browse to the app

Open this URL on your local computer:

``` text
http://localhost:8081
```

Connection path:

``` text
Local browser :8081
  -> Local SSH tunnel
  -> Encrypted SSH connection to EC2
  -> EC2 localhost:8081
  -> kubectl port-forward
  -> Kubernetes Service :8080
  -> BankApp Pod :8080
```

**Common mistake:** `localhost` means the machine running the browser.
Running `kubectl port-forward` on EC2 alone does not expose that port on
your laptop. The SSH tunnel connects your laptop's local port to EC2's
forwarded port.

## 10. Helm vs raw manifests vs Kustomize

  -----------------------------------------------------------------------
  Approach                Best suited for         AI-BankApp example
  ----------------------- ----------------------- -----------------------
  Raw manifests           Simple deployments with A straightforward
                          limited variation       `k8s/` directory

  Helm                    Reusable applications   BankApp, MySQL, Ollama,
                          with environment values HPA, and values files
                          and dependencies        

  Kustomize               Overlays and patches    Patching existing
                          without a template      Kubernetes manifests
                          engine                  per environment
  -----------------------------------------------------------------------

Choose the simplest approach that meets the project's configuration and
deployment needs.

## 11. Production readiness checklist

-   [ ] Use immutable image tags, such as Git commit SHAs.
-   [ ] Keep real credentials out of Git.
-   [ ] Use a secret manager or approved secret synchronization
    solution.
-   [ ] Configure persistent storage for the target cluster.
-   [ ] Back up MySQL and test restores.
-   [ ] Configure startup, readiness, and liveness probes.
-   [ ] Set resource requests and limits based on measured workload.
-   [ ] Review changes with `helm diff` before upgrades.
-   [ ] Use a controlled rollback strategy.
-   [ ] Validate with `helm lint` and `helm template`.
-   [ ] Verify the application health endpoint and database connection.
-   [ ] Keep environments isolated.
-   [ ] Let Argo CD reconcile Git as the source of truth in GitOps
    environments.

## 12. Command reference

``` bash
# Helm
helm lint bankapp/
helm template my-bankapp bankapp/ -f bankapp/values-dev.yaml
helm package bankapp/
helm list -A
helm status my-bankapp -n bankapp
helm history my-bankapp -n bankapp
helm get values my-bankapp -n bankapp
helm rollback my-bankapp REVISION -n bankapp

# Kubernetes
kubectl get pods -n bankapp
kubectl get svc -n bankapp
kubectl get pvc -n bankapp
kubectl describe pod POD_NAME -n bankapp
kubectl logs POD_NAME -n bankapp
kubectl logs POD_NAME -n bankapp --previous
kubectl port-forward svc/my-bankapp-service 8081:8080 -n bankapp

# Kind
kind get clusters
kubectl get nodes
```

## 13. Three-day Helm learning summary

  -----------------------------------------------------------------------
  Day                     Concept                 AI-BankApp connection
  ----------------------- ----------------------- -----------------------
  Day 78                  Helm installation,      Deployed supporting
                          repositories, values,   services and learned
                          upgrades, rollback      release operations

  Day 79                  Custom chart and Go     Converted Kubernetes
                          templates               resources into a
                                                  reusable Helm chart

  Day 80                  Multi-environment       Configured environment
                          values, hooks,          profiles and mapped
                          packaging, CI/CD        Helm into GitOps
  -----------------------------------------------------------------------

### Key takeaways

1.  Helm templates make Kubernetes deployments reusable.
2.  Values files allow one chart to support multiple environments.
3.  A pre-install hook must not wait for resources that have not yet
    been installed.
4.  Persistent volumes preserve data across pod replacement; plan
    storage and credential changes carefully.
5.  Probes must reflect the real application startup time.
6.  Argo CD can render and deploy Helm charts directly from Git.
7.  Pod readiness alone is not complete validation; also verify
    Services, application health, and database connectivity.

## 14. Submission and evidence

Save this file in the repository at:

``` text
2026/day-80/day-80-helm-project.md
```

Add evidence from your own cluster before submission:

``` bash
helm list -A
kubectl get pods -n bankapp
kubectl get svc -n bankapp
helm test RELEASE_NAME -n NAMESPACE
```

Only report a Helm test result if the test template was installed and
the test actually ran. Add a screenshot of the real `helm list -A`
output if required.


## References

-   [AI-BankApp DevOps
    repository](https://github.com/TrainWithShubham/AI-BankApp-DevOps)
    --- exercise reference, `feat/gitops` branch.
-   [Helm documentation](https://helm.sh/docs/)
-   [Helm chart best
    practices](https://helm.sh/docs/chart_best_practices/)
-   [Kubernetes
    probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
-   [Kubernetes Persistent
    Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
-   [Argo CD ---
    Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
