# Day 78 --- Introduction to Helm and Chart Basics

## 1. Learning objectives

-   Understand Helm, charts, releases, repositories, and values.
-   Install Helm and connect it to a Kubernetes cluster.
-   Deploy MySQL using a public Helm chart.
-   Customize chart configuration with a values file.
-   Understand chart structure and templates.
-   Manage releases with install, upgrade, history, rollback, and
    uninstall.
-   Record troubleshooting lessons from the AI-BankApp deployment.

## 2. Helm concepts

Helm is a package manager for Kubernetes. It packages Kubernetes
resources into reusable, versioned units called **charts**.

  -----------------------------------------------------------------------
  Concept                             Meaning
  ----------------------------------- -----------------------------------
  Chart                               Package containing Kubernetes
                                      templates and default
                                      configuration.

  Release                             Installed instance of a chart in a
                                      cluster. A chart can have multiple
                                      releases.

  Repository                          Location where Helm charts are
                                      published and shared.

  Values                              Configuration used to customize the
                                      rendered Kubernetes resources.

  Revision                            Numbered release history entry
                                      created by install, upgrade, or
                                      rollback.
  -----------------------------------------------------------------------

### Why Helm instead of only raw YAML?

The AI-BankApp repository has multiple Kubernetes manifests under
`k8s/`, including Deployments, Services, ConfigMaps, Secrets, storage
resources, HPA, and gateway/certificate configuration.

Helm helps through:

-   **Templating:** one chart can serve development, staging, and
    production with different values.
-   **Repeatability:** configuration can be stored in version-controlled
    values files.
-   **Versioning:** chart versions and release revisions can be tracked.
-   **Rollback:** a release can be rolled back to an earlier revision.
-   **Dependencies:** a chart can declare dependencies such as MySQL.
-   **Reuse:** community charts provide packaged configurations for
    common applications.

Helm complements Kubernetes and Git; it does not replace either.

## 3. Install Helm and verify the cluster

Install Helm on Linux:

``` bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

``` bash
helm version
kubectl cluster-info
kubectl get nodes
helm list
```

The active kubeconfig context must point to the intended Kubernetes
cluster.

## 4. Create the Kind cluster

The AI-BankApp Kind configuration creates one control-plane node and two
worker nodes.

``` bash
git clone -b feat/gitops https://github.com/TrainWithShubham/AI-BankApp-DevOps.git
cd AI-BankApp-DevOps
kind create cluster --config setup-k8s/kind-config.yml
```

Check before creating or deleting a cluster:

``` bash
kind get clusters
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

If a cluster with the configured name already exists, inspect and reuse
it if it is the intended environment.

### Docker permission issue

Kind uses Docker nodes. If Docker reports permission denied for
`/var/run/docker.sock`, check the daemon and user permissions:

``` bash
sudo systemctl status docker
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Log out and reconnect so group membership refreshes, then verify:

``` bash
docker ps
docker info
```

**Security note:** membership in the `docker` group grants
root-equivalent privileges. Add only trusted users.

## 5. Add the Bitnami chart repository

``` bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/mysql
helm show chart bitnami/mysql
helm show values bitnami/mysql
```

Pin chart versions when reproducibility matters. Chart values can change
between versions.

## 6. Deploy MySQL with Helm

The Day 78 exercise uses the Bitnami MySQL chart. Replace the
placeholder with a securely supplied password:

``` bash
helm install bankapp-mysql bitnami/mysql \
  --set auth.rootPassword='<SET_A_SECURE_PASSWORD>' \
  --set auth.database=bankappdb \
  --set primary.resources.requests.memory=256Mi \
  --set primary.resources.requests.cpu=250m \
  --set primary.resources.limits.memory=512Mi \
  --set primary.resources.limits.cpu=500m \
  --set primary.persistence.size=5Gi
```

Never commit real passwords to Git or expose them in screenshots, shell
history, or shared logs. Prefer a Kubernetes Secret or the chart's
supported existing-secret mechanism.

Verify the release and resources:

``` bash
helm list
helm status bankapp-mysql
kubectl get all -l app.kubernetes.io/instance=bankapp-mysql
kubectl get pvc -l app.kubernetes.io/instance=bankapp-mysql
kubectl get secret -l app.kubernetes.io/instance=bankapp-mysql
```

## 7. Customize the chart with a values file

For real projects, a values file is easier to review and version-control
than a long command with many `--set` options.

Example `mysql-values.yaml` for non-secret configuration:

``` yaml
auth:
  database: bankappdb
  # Supply credentials through a Kubernetes Secret.
  # Do not commit a real password.

primary:
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi
  persistence:
    size: 5Gi

metrics:
  enabled: true
  serviceMonitor:
    enabled: false
```

Test a second release:

``` bash
helm install bankapp-mysql-v2 bitnami/mysql -f mysql-values.yaml
helm list
helm uninstall bankapp-mysql-v2
```

Inspect supported settings before using them:

``` bash
helm show values bitnami/mysql | less
```

The values file must match the chart version being installed.

## 8. Helm release management

### Install

``` bash
helm install <release-name> <repository>/<chart> -f values.yaml
```

### Upgrade

``` bash
helm upgrade <release-name> <repository>/<chart> -f values.yaml
```

Use `--reuse-values` when the intention is to retain previously supplied
release values and layer on specific overrides. Review the rendered
manifest before changing a stateful workload.

### Install if missing, otherwise upgrade

``` bash
helm upgrade --install <release-name> <repository>/<chart> -f values.yaml
```

### Inspect status and history

``` bash
helm status bankapp-mysql
helm history bankapp-mysql
helm get values bankapp-mysql -o yaml
helm get manifest bankapp-mysql
```

### Roll back

``` bash
helm rollback bankapp-mysql <revision>
helm history bankapp-mysql
```

A rollback creates a new revision that restores the selected previous
release configuration. Verify the result with `helm status` and
`kubectl`.

### Uninstall

``` bash
helm uninstall <release-name>
```

Uninstalling a release removes its Helm-managed Kubernetes resources.
PersistentVolumeClaims and underlying storage may have separate
retention behavior. Inspect PVCs and backups before uninstalling a
stateful application.

## 9. Understand the chart directory

Download and unpack a chart:

``` bash
helm pull bitnami/mysql --untar
find mysql -maxdepth 3 -type f | sort
```

A chart commonly contains:

``` text
mysql/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── primary/
    │   ├── statefulset.yaml
    │   └── svc.yaml
    ├── _helpers.tpl
    ├── NOTES.txt
    └── secrets.yaml
```

  -----------------------------------------------------------------------
  File/directory                      Purpose
  ----------------------------------- -----------------------------------
  `Chart.yaml`                        Chart metadata, including chart
                                      version and application version.

  `values.yaml`                       Default configuration values.

  `charts/`                           Packaged chart dependencies.

  `templates/`                        Kubernetes manifests containing Go
                                      template expressions.

  `_helpers.tpl`                      Reusable template helpers.

  `NOTES.txt`                         Instructions displayed after
                                      install or upgrade.
  -----------------------------------------------------------------------

Example template expressions:

``` yaml
replicas: {{ .Values.primary.replicaCount }}
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

The expressions are rendered using chart values. A value passed with
`--set` overrides the corresponding default.

### Chart version vs application version

In `Chart.yaml`:

-   `version` identifies the version of the Helm chart package.
-   `appVersion` identifies the application version the chart is
    intended to deploy.

They are not necessarily the same. Pin chart versions when
reproducibility matters.

## 10. Raw YAML vs Helm

  -----------------------------------------------------------------------
  Area                    Raw Kubernetes YAML     Helm chart
  ----------------------- ----------------------- -----------------------
  Configuration           Values are written      Defaults and override
                          directly into           values configure
                          manifests.              templates.

  Environments            Often requires          One chart can use
                          copying/editing         different values files.
                          manifests.              

  Dependencies            Managed separately.     Can be declared by
                                                  charts.

  Release history         Usually handled through Helm records release
                          Git/deployment tooling. revisions.

  Rollback                Reapply manifests or    `helm rollback`.
                          revert Git.             
  -----------------------------------------------------------------------

## 11. Troubleshooting notes from the AI-BankApp practice deployment

These are observed symptoms from the practice session. They do **not**
establish that the MySQL deployment was fully repaired.

### 11.1 Kind cluster already exists

Observed message:

``` text
node(s) already exist for a cluster with the name "tws-cluster"
```

Meaning: Kind already has nodes for a cluster with that name.

Check first:

``` bash
kind get clusters
kubectl get nodes
kubectl get pods -A
```

Reuse the existing cluster if it is the intended environment. Do not
delete it just to clear this message.

### 11.2 MySQL pod stuck in ImagePullBackOff

Observed pod status:

``` text
bankapp-mysql-0   0/1   Init:ImagePullBackOff
```

Pod Events reported `NotFound` for this image reference:

``` text
docker.io/bitnami/mysql:9.4.0-debian-12-r1
```

The failing init container was named `preserve-logs-symlinks`.
StatefulSet inspection showed the same image in both:

-   Init container: `preserve-logs-symlinks`
-   Main container: `mysql`

Useful diagnostics:

``` bash
kubectl describe pod bankapp-mysql-0

kubectl get pod bankapp-mysql-0 \
  -o jsonpath='{range .spec.initContainers[*]}INIT: {.name} = {.image}{"\n"}{end}{range .spec.containers[*]}MAIN: {.name} = {.image}{"\n"}{end}'

kubectl get events --sort-by=.lastTimestamp
```

A registry `NotFound` means the requested image reference was not found.
Verify the repository and tag before changing the workload. Check both
init and main container images. Do not assume a replacement or legacy
tag exists without verifying it.

### 11.3 Identify the Helm-managed StatefulSet

The command:

``` bash
kubectl get statefulset bankapp-mysql -o yaml
```

showed:

``` yaml
annotations:
  meta.helm.sh/release-name: bankapp-mysql
  meta.helm.sh/release-namespace: default
labels:
  app.kubernetes.io/managed-by: Helm
  helm.sh/chart: mysql-14.0.3
```

This identifies Helm release `bankapp-mysql` as the owner. The
StatefulSet was rendered by the MySQL Helm chart, not defined as a
StatefulSet in `k8s/mysql-deployment.yml`.

Inspect the release through Helm:

``` bash
helm list -A
helm status bankapp-mysql
helm get values bankapp-mysql -o yaml
helm get manifest bankapp-mysql
helm history bankapp-mysql
```

Editing an unrelated raw YAML file will not update a Helm-managed
StatefulSet.

### 11.4 Helm upgrade failed because of an immutable StatefulSet field

Observed error:

``` text
UPGRADE FAILED: cannot patch "bankapp-mysql" with kind StatefulSet:
StatefulSet.apps "bankapp-mysql" is invalid:
spec: Forbidden: updates to statefulset spec for fields other than
'replicas', 'ordinals', 'template', 'updateStrategy',
'revisionHistoryLimit', 'persistentVolumeClaimRetentionPolicy'
and 'minReadySeconds' are forbidden
```

Kubernetes restricts changes to several StatefulSet specification fields
after creation. An upgrade can fail if the newly rendered StatefulSet
differs in one of those immutable fields.

Do not repeatedly retry upgrades with guessed values. Compare the
deployed release, its values, and the candidate chart output:

``` bash
helm history bankapp-mysql
helm get values bankapp-mysql --revision 2 -o yaml
helm get manifest bankapp-mysql --revision 2
helm status bankapp-mysql
kubectl get statefulset bankapp-mysql -o yaml
kubectl get pvc
helm template bankapp-mysql bitnami/mysql --version 14.0.3 -f mysql-values.yaml
```

Optional: `helm diff upgrade ...` requires the Helm Diff plugin. Review
the rendered diff before applying.

Observed Helm history:

  ------------------------------------------------------------------------
               Revision Chart            Status           Result
  --------------------- ---------------- ---------------- ----------------
                      1 mysql-14.0.3     superseded       Initial install
                                                          completed.

                      2 mysql-14.0.3     deployed         Upgrade
                                                          completed.

                      3 mysql-14.0.3     failed           Upgrade rejected
                                                          due to immutable
                                                          StatefulSet
                                                          spec.
  ------------------------------------------------------------------------

Revision 2 was the last successful revision shown. Revision 3 was a
failed attempt. Inspect the current release status before deciding
whether rollback is necessary.

### 11.5 Check persistent storage separately

The StatefulSet used a volume claim template named `data` and requested
5Gi. Image-pull and storage failures are separate concerns.

``` bash
kubectl get pvc
kubectl get pv
kubectl get storageclass
kubectl describe pvc <claim-name>
```

Do not delete PVCs or uninstall the database as a first troubleshooting
step. Confirm backups and retention requirements.

### 11.6 Correct command for pod logs

Incorrect:

``` bash
kubectl get logs bankapp-mysql-0
```

Correct:

``` bash
kubectl logs bankapp-mysql-0
kubectl logs bankapp-mysql-0 -c <container-name>
```

For an init-container failure, specify its name with `-c`. Use
`kubectl describe pod` and Events to identify the failing container
first.

## 12. Practical troubleshooting checklist

1.  Check release status: `helm status <release>`.
2.  Check release history: `helm history <release>`.
3.  Check pods: `kubectl get pods -o wide`.
4.  Inspect the failing pod: `kubectl describe pod <pod>`.
5.  Read the correct container logs:
    `kubectl logs <pod> -c <container>`.
6.  Check image names and tags in both init containers and application
    containers.
7.  Confirm the image reference exists and is compatible with the chart.
8.  Inspect release values and rendered manifests before upgrading.
9.  For StatefulSets, check PVCs and immutable fields before changing
    the chart.
10. Preserve database storage and backups; do not delete PVCs as a first
    response.

## 13. Key takeaways

-   A chart is a package; a release is an installed instance.
-   Values files make configuration repeatable.
-   Chart version and application version are different.
-   Helm tracks revisions and supports rollback.
-   Change Helm-managed resources through chart/release configuration.
-   StatefulSets have immutable fields; not every chart upgrade can
    patch an existing StatefulSet.
-   Diagnose image-pull failures from Events and exact image references.
-   Persistent storage and application startup are separate concerns.
-   Never commit real credentials to Git.

## 14. Day 78 documentation checklist

-   [x] Explain Helm concepts: chart, release, repository, values.
-   [x] Compare raw YAML and Helm.
-   [x] Include an example MySQL values file.
-   [x] Explain chart directory structure.
-   [x] Document install, upgrade, history, rollback, and uninstall.
-   [x] Record AI-BankApp troubleshooting observations.
-   [ ] Add a screenshot of `helm list` from the working cluster.
-   [ ] Add a screenshot of `helm history bankapp-mysql`.
-   [ ] Verify the final MySQL image and pod status after remediation.

## References

-   [Helm documentation](https://helm.sh/docs/)
-   [Helm chart
    repositories](https://helm.sh/docs/topics/chart_repository/)
-   [Helm values
    files](https://helm.sh/docs/chart_template_guide/values_files/)
-   [Helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
-   [Helm rollback](https://helm.sh/docs/helm/helm_rollback/)
-   [Kubernetes
    StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
-   [AI-BankApp DevOps
    repository](https://github.com/rahulsingh111/AI-BankApp-DevOps)

------------------------------------------------------------------------

**Learning status:** Helm concepts and troubleshooting are documented.
The MySQL image-pull issue and StatefulSet upgrade failure were
observed; final database recovery still needs verification.
