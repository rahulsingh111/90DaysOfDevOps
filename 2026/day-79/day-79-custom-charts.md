# Day 79 — Creating a Custom Helm Chart for AI-BankApp

> Learning reference for converting the AI-BankApp Kubernetes manifests into a reusable Helm chart, deploying it to Kind on EC2, and accessing it securely from a local computer.

## 1. Objective

Package the AI-BankApp stack into one Helm chart rather than managing raw Kubernetes YAML files individually.

The stack contains:
- **BankApp:** Spring Boot banking application.
- **MySQL:** relational database.
- **Ollama:** AI chatbot/model service.
- **Kubernetes resources:** Deployments, Services, ConfigMap, Secret, PVCs, StorageClass, and HPA.

## 2. Original Kubernetes manifests

The source exercise maps the `k8s/` directory into Helm templates:

| Original file | Purpose |
|---|---|
| `namespace.yml` | Creates the `bankapp` namespace |
| `configmap.yml` | MySQL host, port, database, Ollama URL |
| `secrets.yml` | MySQL credentials |
| `pv.yml` | StorageClass configuration |
| `pvc.yml` | Persistent storage for MySQL (5Gi) and Ollama (10Gi) |
| `bankapp-deployment.yml` | BankApp Deployment, init containers, probes, environment |
| `mysql-deployment.yml` | MySQL Deployment and persistent volume mount |
| `ollama-deployment.yml` | Ollama Deployment, model pull hook, probes |
| `service.yml` | ClusterIP Services |
| `hpa.yml` | BankApp autoscaling |
| `gateway.yml` | Optional Gateway API resources |
| `cert-manager.yml` | Optional certificate issuer |


## 3. Scaffold the Helm chart

From the repository root:

```bash
mkdir -p helm-chart
cd helm-chart
helm create bankapp
rm -f bankapp/templates/*.yaml
rm -rf bankapp/templates/tests/
```

Keep `_helpers.tpl` and `NOTES.txt`, then customize them.

Expected structure:

```text
helm-chart/
└── bankapp/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── _helpers.tpl
        ├── NOTES.txt
        ├── configmap.yaml
        ├── secrets.yaml
        ├── storage.yaml
        ├── bankapp-deployment.yaml
        ├── mysql-deployment.yaml
        ├── ollama-deployment.yaml
        ├── services.yaml
        └── hpa.yaml
```


## 4. Chart metadata — `Chart.yaml`

Example:

```yaml
apiVersion: v2
name: bankapp
description: AI-BankApp - Spring Boot banking application with MySQL and Ollama AI chatbot
type: application
version: 0.1.0
appVersion: "1.0.0"
maintainers:
  - name: TrainWithShubham
    url: https://github.com/TrainWithShubham
keywords:
  - bankapp
  - spring-boot
  - mysql
  - ollama
  - ai
```

- `apiVersion: v2`: Helm 3 chart format.
- `name`: chart name.
- `type`: application chart.
- `version`: chart package version.
- `appVersion`: application version.

## 5. Configure `values.yaml`

The values file separates configuration from template logic. The project's starting values included:

```yaml
bankapp:
  replicaCount: 4
  image:
    repository: trainwithshubham/ai-bankapp-eks
    tag: "latest"
    pullPolicy: Always
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
    limits:
      memory: "512Mi"
      cpu: "500m"
  service:
    type: ClusterIP
    port: 8080
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 4
    targetCPUUtilization: 70

mysql:
  enabled: true
  image:
    repository: mysql
    tag: "8.0"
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
  image:
    repository: ollama/ollama
    tag: "latest"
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

config:
  mysqlDatabase: bankappdb
  ollamaUrl: ""

secrets:
  mysqlRootPassword: "REPLACE_WITH_A_SECRET"
  mysqlUser: root
  mysqlPassword: "REPLACE_WITH_A_SECRET"

storageClass:
  create: true
  name: gp3
  provisioner: ebs.csi.aws.com

gateway:
  enabled: false
  hostname: ""
  tls:
    enabled: false

# Added because the generated NOTES.txt referenced these paths:
httpRoute:
  enabled: false

ingress:
  enabled: false

# Also referenced by NOTES.txt in this chart:
service:
  type: ClusterIP
```

**Important values notes**

1. `bankapp.service.type` and top-level `service.type` are different paths. The top-level `service.type` was added because the generated `NOTES.txt` referenced `.Values.service.type`.
2. `httpRoute.enabled` and `ingress.enabled` were added as `false` because `NOTES.txt` referenced those paths. If NOTES.txt is rewritten, those values may not be needed.
3. Never commit real passwords. Use Kubernetes Secrets populated securely or a secrets manager. Base64 is encoding, not encryption.
4. `storageClass.create` controls StorageClass creation. PVCs must still use a StorageClass that exists in the cluster.


## 6. Convert raw YAML into templates

Templates use Go template expressions to insert values and conditionally create resources.

### ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "bankapp.fullname" . }}-config
  namespace: {{ .Release.Namespace }}
data:
  MYSQL_HOST: {{ include "bankapp.fullname" . }}-mysql
  MYSQL_PORT: "3306"
  MYSQL_DATABASE: {{ .Values.config.mysqlDatabase | quote }}
  OLLAMA_URL: {{ default (printf "http://%s-ollama:11434" (include "bankapp.fullname" .)) .Values.config.ollamaUrl | quote }}
  SERVER_FORWARD_HEADERS_STRATEGY: "native"
```

### Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "bankapp.fullname" . }}-secret
  namespace: {{ .Release.Namespace }}
type: Opaque
data:
  MYSQL_ROOT_PASSWORD: {{ .Values.secrets.mysqlRootPassword | b64enc | quote }}
  MYSQL_USER: {{ .Values.secrets.mysqlUser | b64enc | quote }}
  MYSQL_PASSWORD: {{ .Values.secrets.mysqlPassword | b64enc | quote }}
```

`b64enc` encodes strings as Base64. Base64 is not encryption.

### Storage and PVCs

The StorageClass is conditional:

```yaml
{{- if .Values.storageClass.create }}
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: {{ .Values.storageClass.name }}
provisioner: {{ .Values.storageClass.provisioner }}
parameters:
  type: gp3
  fsType: ext4
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
{{- end }}
```

The chart also creates PVCs for MySQL and Ollama. Their sizes and StorageClass names come from `values.yaml`.

### Deployments

The BankApp Deployment template preserves:
- Application image, pull policy, ports, resource requests and limits.
- ConfigMap and Secret references.
- Init containers waiting for MySQL and Ollama.
- Readiness and liveness probes at `/actuator/health`.
- Replica handling that leaves replica management to HPA when autoscaling is enabled.

The MySQL Deployment mounts its PVC at `/var/lib/mysql` and reads credentials from the Secret.

The Ollama Deployment mounts its PVC at `/root/.ollama`, pulls the configured model in a lifecycle hook, and checks model availability in its readiness probe.

### Services and HPA

The chart creates internal ClusterIP Services:
- BankApp: `8080`
- MySQL: `3306`
- Ollama: `11434`

The HPA targets the BankApp Deployment with a minimum of 2 replicas, maximum of 4, and target CPU utilization of 70%.


## 7. Go template syntax cheat sheet

| Syntax | Purpose |
|---|---|
| `{{ .Values.key }}` | Reads a value from `values.yaml` |
| `{{ .Release.Name }}` | Current Helm release name |
| `{{ .Release.Namespace }}` | Release namespace |
| `{{ if ... }}` / `{{ end }}` | Conditional template block |
| `{{ range ... }}` | Iterates over a list or map |
| `{{ with ... }}` | Changes context within a block |
| `{{ include "name" . }}` | Calls a named helper and returns its output |
| `toYaml` | Converts an object to YAML |
| `nindent N` | Adds a newline and indents output |
| `b64enc` | Base64-encodes a string |
| `quote` | Wraps a value in quotes |
| `default A B` | Uses A when B is empty or unset |

`_helpers.tpl` centralizes repeated naming and labels. For example, `{{ include "bankapp.fullname" . }}` keeps resource names consistent.

## 8. Validate the chart

Run these commands from `helm-chart/`, the directory containing `bankapp/`.

### Lint

```bash
helm lint bankapp/
```

Successful result:

```text
1 chart(s) linted, 0 chart(s) failed
```

The chart icon recommendation is informational, not a lint failure.


### Render templates

```bash
helm template my-bankapp bankapp/
```

Try overrides:

```bash
helm template my-bankapp bankapp/ \
  --set bankapp.image.tag=abc1234 \
  --set bankapp.replicaCount=2 \
  --set ollama.enabled=false
```

When the templates use the appropriate conditionals, `ollama.enabled=false` removes the Ollama Deployment, Service, PVC, and the BankApp init container waiting for Ollama.

### Dry-run

```bash
helm install my-bankapp bankapp/ \
  --dry-run --debug \
  --namespace bankapp \
  --create-namespace
```

A dry-run renders and validates the proposed installation. It does not deploy resources.

**Screenshot 6 — Dry-run output**

![alt text](image-3.png)

## 9. Deploy to the existing Kind cluster

For this EC2-hosted Kind setup, the chart was installed using the existing `standard` StorageClass instead of creating the chart's AWS EBS `gp3` StorageClass:

```bash
helm install my-bankapp bankapp/ \
  --namespace bankapp \
  --create-namespace \
  --set storageClass.create=false \
  --set mysql.persistence.storageClass=standard \
  --set ollama.persistence.storageClass=standard
```

Explanation:
- `storageClass.create=false`: do not create the chart's `gp3` StorageClass in this Kind environment.
- `mysql.persistence.storageClass=standard`: use the existing `standard` class for MySQL.
- `ollama.persistence.storageClass=standard`: use it for Ollama too.

Check that the StorageClass exists first:

```bash
kubectl get storageclass
```

Successful installation reports a release named `my-bankapp`, namespace `bankapp`, and status `deployed`.

**Screenshot 7 — Successful Helm install**

![alt text](image-2.png)

## 10. Verify the deployment

```bash
helm list -n bankapp
helm status my-bankapp -n bankapp
kubectl get pods -n bankapp -o wide
kubectl get deployments -n bankapp
kubectl get services -n bankapp
kubectl get pvc -n bankapp
kubectl get hpa -n bankapp
kubectl get configmap,secret -n bankapp
```

In the completed run for this exercise:
- BankApp: 2 replicas, both Ready.
- MySQL: 1 pod, Ready.
- Ollama: 1 pod, Ready.
- MySQL PVC: 5Gi, `Bound`, StorageClass `standard`.
- Ollama PVC: 10Gi, `Bound`, StorageClass `standard`.
- Services: BankApp `8080`, MySQL `3306`, Ollama `11434`.
- HPA: configured for 2–4 replicas and 70% CPU target.

The HPA can temporarily show `cpu: <unknown>/70%` if the Metrics API is unavailable or has not reported metrics. Check `kubectl top pods -n bankapp` and the metrics-server before treating that as an application failure.

**Screenshot 8 — All pods Ready**

![alt text](<Screenshot 2026-12-28 124412.png>)

**Screenshot 9 — Deployments, Services, PVCs, HPA**

![alt text](<Screenshot 2026-12-28 124412-1.png>)

## 11. Access the application from your computer

### Why the EC2 public IP does not work directly

The application Service is `ClusterIP`, for example:

```text
NAME                 TYPE        PORT(S)
my-bankapp-service   ClusterIP   8080/TCP
```

A ClusterIP Service is reachable inside Kubernetes. It is not automatically exposed on the EC2 public IP.

### Terminal 1 — Port-forward on EC2

On the EC2 instance, run:

```bash
kubectl port-forward --address 127.0.0.1 \
  --namespace bankapp \
  svc/my-bankapp-service 8081:8080
```

Expected output:

```text
Forwarding from 127.0.0.1:8081 -> 8080
```

Keep this terminal open. `kubectl port-forward` runs in the foreground to maintain the connection. Pressing `Ctrl+C` or closing the terminal stops it.

**Port already in use?** Choose another free local port, such as `8082`. The left-side port is the EC2 listening port; the right-side port is the Kubernetes Service port.

**Screenshot 10 — Active EC2 port-forward**

![alt text](image-1.png)

### Terminal 2 — SSH tunnel from Windows

On your Windows computer, open a second PowerShell or Git Bash terminal:

```bash
ssh -i "C:\path\to\your-key.pem" \
  -L 8081:127.0.0.1:8081 \
  ubuntu@YOUR_EC2_PUBLIC_IP
```

Replace the key path and public IP with your actual values. Keep this SSH session open while testing.

This forwards your computer's local port `8081` through SSH to EC2's `127.0.0.1:8081`.

**Screenshot 11 — SSH tunnel connected**

![alt text](image.png)

### Open the application

On your local computer, browse to:

```text
http://localhost:8081
```

Traffic path:

```text
Local browser: localhost:8081
  -> SSH tunnel
  -> EC2 localhost:8081
  -> kubectl port-forward
  -> Kubernetes Service: my-bankapp-service:8080
  -> BankApp pod
```

**Why are two terminal windows required?**

1. The EC2 terminal runs `kubectl port-forward` and keeps the connection from EC2 localhost into Kubernetes open.
2. The local terminal runs SSH and keeps the secure connection from your computer to EC2 open.

Both commands run in the foreground, so both terminals must remain open during testing. This is a temporary development/testing access method.

**Screenshot 12 — AI-BankApp in browser**

![alt text](<Screenshot 2026-12-28 124108.png>)

### Test from EC2

With the EC2 port-forward still running, use another EC2 shell:

```bash
curl -i http://127.0.0.1:8081
```

If it fails, inspect endpoints and application logs:

```bash
kubectl get endpoints my-bankapp-service -n bankapp
kubectl logs deployment/my-bankapp -n bankapp --tail=50
kubectl describe svc my-bankapp-service -n bankapp
```

## 12. Common errors and fixes

| Symptom | Likely cause | What to do |
|---|---|---|
| Browser connection refused at EC2 public IP `:8080` | ClusterIP/port-forward is not exposed on the public interface | Use the SSH tunnel method |
| `bind: address already in use` | Another process owns the chosen local port | Use a free port such as `8081`, or stop the old port-forward |
| `services "my-bankapp-bankapp-service" not found` | Incorrect Service name | Run `kubectl get svc -n bankapp`; use the actual name |
| Browser cannot connect to `localhost:8081` | One tunnel stopped or ports do not match | Keep both terminals open and check port numbers |
| `curl` reaches the app but returns an error | Application or dependency issue | Inspect BankApp logs, probes, and service endpoints |

The actual Service name in this deployment is:

```text
my-bankapp-service
```

Use:

```bash
kubectl port-forward -n bankapp svc/my-bankapp-service 8081:8080
```

Do not assume the Service name by combining the release name and chart name; check `kubectl get svc -n bankapp`.

## 13. ClusterIP, NodePort, and LoadBalancer

| Service type | Reachability | Typical use |
|---|---|---|
| `ClusterIP` | Inside the cluster | Internal service-to-service communication |
| `NodePort` | Node IP and allocated port, if routing permits | Basic external access/testing |
| `LoadBalancer` | External load balancer when supported by infrastructure | Cloud application exposure |

This environment is **Kind running on EC2**, not EKS. Kind worker nodes run as containers, so a Kubernetes NodePort is not automatically reachable through the EC2 public IP. Host port mappings, routing, firewall/security-group rules, or a reverse proxy may also be required.

For a longer-lived AWS deployment, use an appropriate Ingress/Gateway or cloud load-balancer design. For temporary testing, SSH plus port-forwarding is a simple, safer option.

## 14. Troubleshooting notes from this deployment

### Helm lint could not find `Chart.yaml`

The command was first run from inside `bankapp/templates/`. Helm expects `Chart.yaml` at the chart root. Run lint from the directory containing `bankapp/`:

```bash
cd ~/AI-BankApp-DevOps/helm-chart
helm lint bankapp/
```

### Missing values referenced by `NOTES.txt`

The generated NOTES template referenced:
- `.Values.httpRoute.enabled`
- `.Values.ingress.enabled`
- `.Values.service.type`

These paths were missing from `values.yaml`, so disabled/default values were added:

```yaml
httpRoute:
  enabled: false

ingress:
  enabled: false

service:
  type: ClusterIP
```

The chart then passed lint:

```text
1 chart(s) linted, 0 chart(s) failed
```

`helm lint` evaluates templates including `NOTES.txt`. Define each referenced `.Values.*` path or update the template.

### Pods temporarily not Ready

During startup, BankApp pods showed `Init:1/2`, and Ollama was initially Running but not Ready. BankApp init containers wait for MySQL and Ollama. After dependencies initialized, all four pods became Ready.

Useful commands:

```bash
kubectl get pods -n bankapp -w
kubectl describe pod POD_NAME -n bankapp
kubectl logs POD_NAME -n bankapp
```

### Port-forward port occupied

```text
bind: address already in use
```

Use another local port:

```bash
kubectl port-forward --address 127.0.0.1 \
  -n bankapp svc/my-bankapp-service 8081:8080
```

### Protect application data

Do not uninstall the Helm release or delete PVCs just to troubleshoot browser access. PVCs may contain database data or downloaded model files. Inspect the release and resources before cleanup.

## 15. Useful Helm lifecycle commands

```bash
# List releases
helm list -n bankapp

# Show release status
helm status my-bankapp -n bankapp

# Show user-supplied values
helm get values my-bankapp -n bankapp

# Render without installing
helm template my-bankapp bankapp/

# Upgrade after changing chart files
helm upgrade my-bankapp bankapp/ -n bankapp

# Inspect revisions before rollback
helm history my-bankapp -n bankapp
helm rollback my-bankapp REVISION -n bankapp

# Uninstall (review PVC/data implications first)
helm uninstall my-bankapp -n bankapp
```

## 16. Completion checklist

- [ ] Custom Helm chart scaffolded.
- [ ] `Chart.yaml` configured.
- [ ] `values.yaml` populated.
- [ ] ConfigMap and Secret templates created.
- [ ] Storage and PVC templates created.
- [ ] BankApp, MySQL, and Ollama Deployment templates created.
- [ ] Services and HPA templates created.
- [ ] Init containers, probes, and Ollama lifecycle hook preserved.
- [ ] `helm lint bankapp/` passes.
- [ ] `helm template my-bankapp bankapp/` renders successfully.
- [ ] Dry-run reviewed.
- [ ] Helm release installed in `bankapp`.
- [ ] All pods Ready and PVCs Bound.
- [ ] Service and endpoints verified.
- [ ] Application opened through SSH tunnel.
- [ ] Screenshots added and secrets redacted.
- [ ] Documentation committed to the repository.


## Key takeaways

1. Helm turns raw Kubernetes manifests into reusable, configurable chart templates.
2. `values.yaml` separates environment-specific settings from template logic.
3. `helm lint` checks chart/template issues; `helm template` renders manifests without deploying.
4. A successful Helm install does not prove browser reachability. Verify pods, Services, endpoints, and network access.
5. A ClusterIP Service is internal to Kubernetes. For this EC2-hosted Kind setup, SSH plus `kubectl port-forward` provides a temporary secure access path.
6. Keep both the EC2 port-forward and local SSH tunnel running while testing.
