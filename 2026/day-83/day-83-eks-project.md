# Day 83 — EKS Project: AI-BankApp Deployment

> Repository: `AI-BankApp-DevOps`  
> Branch: `feat/gitops`  
> Working directory: `D:/eks/AI-BankApp-DevOps`  
> AWS region observed: `us-east-1`  
> Shell: Windows 11, Git Bash (UCRT64)

## 1. Objective

Deploy and validate AI-BankApp on Amazon EKS. The intended stack includes Spring Boot, MySQL, Ollama, EBS-backed persistent storage, Envoy Gateway/Gateway API, HPA, and Prometheus/Grafana monitoring.

This document distinguishes verified results from work that still needs validation. It does not claim that every Day 83 task was completed.

## 2. Architecture

```mermaid
flowchart TB
    Internet((Internet))
    NLB[AWS Network Load Balancer]
    EG[Envoy Gateway]
    GW[Gateway API: Gateway and HTTPRoute]
    SVC[bankapp-service:8080]
    APP[Spring Boot BankApp Pods]
    MYSQL[MySQL Pod]
    MYSQLPVC[5Gi PVC / EBS]
    OLLAMA[Ollama Pod / TinyLlama]
    OLLAMAPVC[10Gi PVC / EBS]
    HPA[Horizontal Pod Autoscaler]
    PROM[Prometheus]
    GRAF[Grafana]
    Internet --> NLB --> EG --> GW --> SVC --> APP
    APP --> MYSQL --> MYSQLPVC
    APP --> OLLAMA --> OLLAMAPVC
    HPA -. scales .-> APP
    PROM --> APP
    GRAF --> PROM
```

Observed HTTP traffic path:

`Client → AWS NLB → Envoy Gateway → Gateway API HTTPRoute → bankapp-service:8080 → BankApp`

The NLB hostname observed from the Gateway was:

```text
acedd749af55c4fcba8ccccb2a981cc7-2031187591.us-east-1.elb.amazonaws.com
```

## 3. Environment and URL

Retrieve the current NLB hostname:

```bash
export APP_URL=$(kubectl get gateway bankapp-gateway -n bankapp \
  -o jsonpath='{.status.addresses[0].value}')
echo "AI-BankApp URL: http://$APP_URL"
```

`APP_URL` is a shell variable. Re-export it when opening a new Git Bash session. The observed region is `us-east-1`; do not use the handout's sample `us-west-2` unless the cluster is actually provisioned there.

## 4. Application deployment sequence

The Day 83 handout's suggested deployment order is:

```bash
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/pv.yml
kubectl apply -f k8s/pvc.yml

kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secrets.yml

kubectl apply -f k8s/mysql-deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ollama-deployment.yml

kubectl wait --for=condition=ready pod -l app=mysql -n bankapp --timeout=120s
kubectl wait --for=condition=ready pod -l app=ollama -n bankapp --timeout=600s

kubectl apply -f k8s/bankapp-deployment.yml
kubectl apply -f k8s/hpa.yml
kubectl wait --for=condition=ready pod -l app=bankapp -n bankapp --timeout=300s
```

Inspect current state:

```bash
kubectl get all -n bankapp
kubectl get pvc -n bankapp
kubectl get hpa -n bankapp
```

**Evidence note:** Application routing and health were verified. A complete current inventory of all pods, PVCs and HPA was not included in the captured outputs, so those items should be checked before marking the entire stack complete.

## 5. Gateway API and Envoy Gateway

Envoy Gateway v1.4.0 was installed. The Gateway API CRDs were present. The `envoy-gateway` GatewayClass used this controller name:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

The Gateway was named `bankapp-gateway` in namespace `bankapp`. Its HTTP listener used port 80 and allowed routes from all namespaces. The HTTPRoute backend was `bankapp-service:8080`.

The Gateway reported `Accepted=True` and `Programmed=True`, and an AWS NLB hostname was assigned.

### HTTPRoute hostname matching

Initially, the HTTPRoute contained:

```yaml
spec:
  hostnames:
    - 49.37.47.154.nip.io
```

That restricts route matching to requests with that hostname. A request to the NLB hostname did not match while the restriction was present.

This request succeeded when the expected Host header was supplied:

```bash
curl -i -H "Host: 49.37.47.154.nip.io" \
  "http://$APP_URL/actuator/health"
```

For direct HTTP access through the NLB hostname, remove the `hostnames` field from the HTTPRoute and retain its `parentRefs` and `rules`. Apply the manifest:

```bash
kubectl apply -f k8s/gateway.yml
```

Then test:

```bash
curl -i "http://$APP_URL/actuator/health"
curl -i "http://$APP_URL/login"
```

The existing `BackendTrafficPolicy` targets `bankapp-route` and configures cookie-based consistent hashing:

- Cookie: `BANKAPP_AFFINITY`
- TTL: `3600s`

Successful responses included this cookie. That confirms the cookie was issued; it does not by itself prove a multi-pod failover test.

## 6. Verified HTTP results

### Actuator health

Command:

```bash
curl -i "http://$APP_URL/actuator/health"
```

Observed:

```http
HTTP/1.1 200 OK
content-type: application/vnd.spring-boot.actuator.v3+json
set-cookie: BANKAPP_AFFINITY="..."; Max-Age=3600; HttpOnly

{"status":"UP","groups":["liveness","readiness"]}
```

**Result: Passed.** Spring Boot Actuator reported `UP`.

### Home page

Command:

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" \
  -H "Host: 49.37.47.154.nip.io" "http://$APP_URL/"
```

Observed:

```text
HTTP 302
```

**Result: Passed.** The unauthenticated home-page request redirected to login.

### Login page

A request to `/login` using the matching Host header returned `HTTP/1.1 200 OK` and the BankApp login HTML. The response included `JSESSIONID` and `BANKAPP_AFFINITY` cookies.

**Result: Passed through the matching Host header.**

### Browser access

The browser returned HTTP 404 when requesting the raw NLB hostname while the HTTPRoute was restricted to `49.37.47.154.nip.io`. This was a hostname-matching issue, not an application health failure.

After removing `HTTPRoute.spec.hostnames`, direct browser access should be re-tested using:

```text
http://<current-NLB-hostname>/login
```

## 7. TLS and cert-manager findings

cert-manager v1.22.0 was installed. The controller, cainjector and webhook pods were observed running. The `letsencrypt-prod` ClusterIssuer reported `Ready=True` and had registered its ACME account.

A Certificate was created for `49.37.47.154.nip.io`. The HTTP-01 challenge initially failed because cert-manager Gateway API support was disabled. After Gateway API support was enabled, the challenge was presented, but the self-check timed out:

```text
Waiting for HTTP-01 challenge propagation:
failed to perform self check GET request
http://49.37.47.154.nip.io/.well-known/acme-challenge/...
context deadline exceeded
```

DNS lookup results:

```text
49.37.47.154.nip.io              -> 49.37.47.154
AWS NLB hostname                 -> 18.205.171.62
```

The nip.io hostname resolved to a different IP from the NLB. Let's Encrypt could not reach the challenge through the NLB using that hostname.

**TLS status: Not completed.** No valid `bankapp-tls` Secret was confirmed. There is no custom domain available for this lab. A publicly reachable DNS name resolving to the NLB is required for reliable Let's Encrypt HTTP-01 validation. Do not request a certificate for the AWS-owned `elb.amazonaws.com` hostname.

HTTP was used for successful lab routing tests. Do not send real banking credentials or production traffic over HTTP.

Check current certificate state if resuming:

```bash
kubectl get certificate,certificaterequest,order,challenge -n bankapp
kubectl get secret bankapp-tls -n bankapp
kubectl describe gateway bankapp-gateway -n bankapp
```

## 8. Prometheus and Grafana monitoring

The handout's monitoring installation command is:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=3d \
  --set prometheus.prometheusSpec.resources.requests.memory=256Mi \
  --set prometheus.prometheusSpec.resources.requests.cpu=100m \
  --wait --timeout 600s
```

Verify:

```bash
kubectl get pods -n monitoring
```

Grafana:

```bash
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80
```

Open `http://localhost:3000`. The handout specifies `admin` / `admin123` if that exact install command was used. Change the lab password and do not reuse it elsewhere.

Prometheus:

```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus \
  -n monitoring 9090:9090
```

### ServiceMonitor example

Save as `bankapp-servicemonitor.yaml`:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: bankapp-monitor
  namespace: monitoring
  labels:
    release: monitoring
spec:
  namespaceSelector:
    matchNames:
      - bankapp
  selector:
    matchLabels:
      app: bankapp
  endpoints:
    - port: "8080"
      path: /actuator/prometheus
      interval: 15s
```

Apply:

```bash
kubectl apply -f bankapp-servicemonitor.yaml
kubectl get servicemonitor -n monitoring
```

The Service must have a matching `app: bankapp` label and a named port matching the ServiceMonitor endpoint's `port` value. Adjust the endpoint port to the actual Service port name if necessary.

### PromQL examples

```promql
# JVM memory usage
jvm_memory_used_bytes{namespace="bankapp"}

# HTTP request rate
rate(http_server_requests_seconds_count{namespace="bankapp"}[5m])

# HTTP request latency, 95th percentile
histogram_quantile(
  0.95,
  rate(http_server_requests_seconds_bucket{namespace="bankapp"}[5m])
)
```

**Evidence note:** No output or screenshot confirming Prometheus/Grafana installation or successful BankApp scraping was captured. Treat monitoring as pending until verified.

## 9. End-to-end validation checklist

### Application

```bash
kubectl get pods -n bankapp
curl -s "http://$APP_URL/actuator/health"
kubectl get hpa -n bankapp
curl -s "http://$APP_URL/actuator/prometheus" | head -10
```

| Check | Status from captured evidence |
|---|---|
| Actuator health returns `UP` | **Passed** |
| Home page returns login redirect (`302`) | **Passed** |
| Login endpoint returns `200 OK` with matching Host | **Passed** |
| All BankApp pods ready | Not confirmed |
| HPA active and receiving metrics | Not confirmed |
| Prometheus scraping BankApp | Not confirmed |
| Browser registration and login | Not confirmed |
| Deposit, withdrawal and transfer | Not confirmed |
| AI chatbot | Not confirmed |
| Dark/light theme toggle | Not confirmed |

### Data layer

```bash
kubectl exec -n bankapp deploy/mysql -- \
  mysqladmin ping -h localhost -uroot -p'Test@123'

kubectl get pvc -n bankapp

kubectl exec -n bankapp deploy/ollama -- ollama list
```

| Check | Status from captured evidence |
|---|---|
| MySQL health | Not confirmed |
| MySQL PVC bound to EBS | Not confirmed |
| Ollama model loaded | Not confirmed |
| Ollama PVC bound to EBS | Not confirmed |

The password shown is the value in the task handout; use it only if it matches the deployed lab Secret. Avoid exposing real passwords in shell history or documentation.

### Infrastructure

```bash
kubectl get nodes
kubectl top nodes
kubectl get gateway -n bankapp
kubectl get httproute -n bankapp
kubectl get pods -n monitoring
```

| Check | Status from captured evidence |
|---|---|
| Gateway accepted and programmed | **Passed** |
| NLB address assigned | **Passed** |
| HTTPRoute accepted on HTTP listener | **Passed** |
| Node health and metrics | Not confirmed |
| Monitoring pods running | Not confirmed |

### Security

```bash
kubectl exec -n bankapp deploy/bankapp -- whoami
kubectl get secret bankapp-secret -n bankapp
```

Verify the actual container user. Do not print Secret values or paste them into documentation.

## 10. Troubleshooting record

| Symptom | Cause | Resolution / status |
|---|---|---|
| GatewayClass absent | GatewayClass resource not created | Created `envoy-gateway` GatewayClass |
| Raw NLB request returned 404 | HTTPRoute hostname did not match request Host header | Verified with matching Host header; remove HTTPRoute hostname restriction for direct NLB HTTP access |
| HTTPS listener invalid | `bankapp-tls` Secret missing | Certificate process started; TLS not completed |
| cert-manager reported Gateway API disabled | Gateway API solver support disabled | Enabled support; challenge became presented |
| ACME self-check timed out | nip.io resolved to a different IP from the NLB | Requires a DNS name resolving to the NLB; no custom domain available |
| `$APP_URL` empty in a new shell | Shell variables do not persist across sessions | Re-exported Gateway address |

## 11. Teardown

> **Warning: destructive.** Run only when the lab is finished and you intend to stop the associated AWS charges.

Inspect resources first:

```bash
kubectl get svc -A
kubectl get pvc -A
kubectl get gateway -A
```

If installed, remove monitoring:

```bash
helm uninstall monitoring -n monitoring
```

Delete Gateway resources:

```bash
kubectl delete -f k8s/gateway.yml
```

Delete application resources:

```bash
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

If no longer needed:

```bash
helm uninstall envoy-gateway -n envoy-gateway-system
helm uninstall cert-manager -n cert-manager
```

Check for remaining resources:

```bash
kubectl get svc -A | grep LoadBalancer
kubectl get pvc -A
kubectl get gateway -A
```

Then destroy Terraform-managed infrastructure:

```bash
cd terraform
terraform plan -destroy
terraform destroy
```

Review the plan before confirming. Verify in AWS that the EKS cluster, worker nodes, load balancers, EBS volumes and VPC resources have been removed. Kubernetes-created load balancers or retained EBS volumes may require separate cleanup.

**Teardown status:** Not confirmed as completed. Do not claim resources were destroyed until Terraform and AWS-side verification succeed.

## 12. Three-day EKS learning summary

| Day | Focus | Project connection |
|---|---|---|
| Day 81 | EKS provisioning with Terraform and cluster access | EKS cluster, networking, IAM and Kubernetes access |
| Day 82 | Gateway API, Envoy, TLS, EBS and session persistence | External routing, persistent data and session affinity |
| Day 83 | Full application deployment, monitoring and validation | BankApp, MySQL, Ollama, HPA, Prometheus and Grafana |

### Key takeaways

1. Terraform provisions cloud infrastructure; Kubernetes manages application workloads.
2. Gateway API separates listener and route configuration. Hostname matching affects routing.
3. An NLB hostname is not the same as an application hostname. A route with a hostname restriction only matches compatible Host headers.
4. EBS-backed PVCs provide persistent storage for stateful workloads.
5. HPA needs resource metrics and suitable resource requests to make scaling decisions.
6. Cookie affinity can help keep browser sessions on the same backend pod when sessions are stored in memory.
7. cert-manager HTTP-01 validation requires the certificate hostname to resolve publicly to the reachable Gateway.
8. A healthy Actuator endpoint does not prove every database, AI, monitoring or user workflow has been validated.
9. Verify Prometheus scrape targets and metrics, not just Helm installation.
10. During teardown, check load balancers, PVCs and EBS volumes for leftovers.

## 13. Cost report

No AWS billing export or Cost Explorer report was captured. Therefore, actual lab spend is **unknown** and should not be invented.

Check AWS Cost Explorer for the dates the lab resources were running. Include:

- EKS control plane
- EC2 worker nodes
- EBS volumes and snapshots
- NAT Gateway and data processing
- Network Load Balancer hours and data processing
- Public IPv4 address charges
- CloudWatch and monitoring charges

The task handout estimates USD 15–25 for the lab, but actual charges depend on region, resource sizes, uptime and network usage.

## 14. Final status

### Confirmed

- Envoy Gateway installed.
- GatewayClass accepted.
- Gateway accepted and programmed.
- AWS NLB address assigned.
- HTTPRoute routed requests when the expected Host header was supplied.
- Actuator returned `200 OK` and `status: UP`.
- Home page returned `302` to the login flow.
- Login endpoint returned `200 OK` and BankApp HTML.
- `BANKAPP_AFFINITY` cookie appeared in successful responses.
- The browser 404 cause was identified as HTTPRoute hostname matching.

### Pending or not evidenced

- Re-test direct browser access after removing the HTTPRoute hostname restriction.
- Complete browser registration, login, banking operations and chatbot tests.
- Verify MySQL and Ollama health and persistent volumes.
- Verify HPA operation.
- Verify Prometheus/Grafana and BankApp metrics scraping.
- HTTPS certificate issuance remains incomplete because the nip.io name resolved to the wrong IP and no custom domain was available.
- Complete teardown and actual AWS cost report remain unverified.


