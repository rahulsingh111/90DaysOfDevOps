# Day 82 – EKS Networking with Gateway API and Persistent Storage

> **Lab notes and troubleshooting reference**  
> Project: `AI-BankApp-DevOps` · Branch: `feat/gitops`  
> Environment: Amazon EKS · AWS region observed in the cluster: `us-east-1`  
> Envoy Gateway version observed: `v1.4.0`

This document explains the Day 82 topics and records the commands, results, and troubleshooting completed in this lab. It distinguishes verified work from tasks that still need to be completed. Do not treat a section marked **Pending** as a successful deployment.

---

## 1. Day 82 goals

The lab moves the AI-BankApp from basic Kubernetes Services towards a more complete networking and storage setup.

The main topics are:

1. Kubernetes Gateway API and how it differs from Ingress.
2. Envoy Gateway as the Gateway API implementation on EKS.
3. GatewayClass, Gateway, HTTPRoute, and Envoy-specific BackendTrafficPolicy.
4. HTTPS certificate automation with cert-manager and Let's Encrypt.
5. Persistent storage using Amazon EBS through the EBS CSI driver.
6. Pod scaling and resource capacity.

Expected application traffic flow:

```text
Internet
   |
AWS Network Load Balancer (NLB)
   |
Envoy proxy
   |
Gateway: bankapp-gateway
   |-- HTTP listener :80
   |-- HTTPS listener :443 (TLS termination)
   |
HTTPRoute: bankapp-route
   |
Service: bankapp-service :8080
   |
AI-BankApp pods
```

The NLB is the external entry point. Envoy receives the traffic and applies the Gateway and route configuration. The Kubernetes Service sends requests to the application pods.

---

## 2. Gateway API and Ingress

Ingress is the older, widely used Kubernetes HTTP routing API. Gateway API provides a more expressive and role-oriented model.

| Area | Ingress | Gateway API |
|---|---|---|
| Main resources | `Ingress` | `GatewayClass`, `Gateway`, `HTTPRoute`, and other route types |
| Controller integration | Usually controller-specific annotations and configuration | Explicit controller selection through `GatewayClass` |
| Role separation | Commonly configured in one Ingress resource | Infrastructure, listener, and application routing can be managed separately |
| Traffic splitting | Often controller-specific | Weighted backend references are part of the API |
| Header matching | Commonly controller-specific | Supported by HTTPRoute rules |
| TLS | Usually configured on Ingress | TLS is configured on Gateway listeners |
| Advanced policies | Usually implementation-specific | Policies can be provided by a Gateway implementation, such as Envoy Gateway |

Gateway API does not mean that every advanced feature is automatically portable across all implementations. For example, `BackendTrafficPolicy` is an Envoy Gateway resource, not a standard Gateway API resource.

### The three main roles

- **Platform / infrastructure:** provides the GatewayClass and the Gateway implementation.
- **Cluster / network operator:** configures a Gateway and its listeners.
- **Application team:** configures HTTPRoutes to connect hostnames and paths to Services.

This separation can make ownership and access control clearer in a larger Kubernetes environment.

---

## 3. Envoy Gateway installation and verification

The lab instructions install Envoy Gateway with Helm:

```bash
helm install envoy-gateway oci://docker.io/envoyproxy/gateway-helm \
  --version v1.4.0 \
  -n envoy-gateway-system --create-namespace \
  --wait
```

Useful checks:

```bash
helm list -n envoy-gateway-system
kubectl get pods -n envoy-gateway-system
kubectl get deployment -n envoy-gateway-system
kubectl get svc -n envoy-gateway-system
```

### Verified in this lab

The controller pod was observed as running and ready:

```text
NAME                            READY   STATUS    RESTARTS
envoy-gateway-fb99d8647-9t8r4   1/1     Running   0
```

The deployment showed image:

```text
docker.io/envoyproxy/gateway:v1.4.0
```

The controller service was:

```text
NAME            TYPE        CLUSTER-IP       EXTERNAL-IP
envoy-gateway   ClusterIP   172.20.112.109   <none>
```

This `ClusterIP` service is the Envoy Gateway **controller** service. It is not the public application endpoint. The data-plane Envoy proxy Service is created separately when a Gateway is reconciled and should be checked after applying a Gateway.

### Gateway API CRDs

Check that the required API types are installed:

```bash
kubectl get crds | grep gateway.networking.k8s.io
```

The following CRDs were present in this lab:

- `gatewayclasses.gateway.networking.k8s.io`
- `gateways.gateway.networking.k8s.io`
- `httproutes.gateway.networking.k8s.io`
- `referencegrants.gateway.networking.k8s.io`
- `backendtlspolicies.gateway.networking.k8s.io`
- `grpcroutes.gateway.networking.k8s.io`
- `tcproutes.gateway.networking.k8s.io`
- `tlsroutes.gateway.networking.k8s.io`
- `udproutes.gateway.networking.k8s.io`

CRDs install the API types. They do not, by themselves, create a GatewayClass or a Gateway resource.

---

## 4. GatewayClass: controller registration

A GatewayClass identifies the controller that manages Gateways of that class.

The project uses:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

Apply and inspect it:

```bash
kubectl apply -f gatewayclass.yaml
kubectl get gatewayclass
kubectl describe gatewayclass envoy-gateway
```

### Troubleshooting recorded

Initially:

```bash
kubectl get gatewayclass
```

returned:

```text
No resources found
```

The Envoy Gateway controller pod was nevertheless running. The controller logs showed it starting its provider and Gateway API controller. The relevant repeated log message was:

```text
no accepted gatewayclass
```

The Gateway API CRDs were present, so the issue was not that the GatewayClass CRD was missing. A GatewayClass resource was then created using the YAML above.

### Verified result

`kubectl describe gatewayclass envoy-gateway` showed:

```text
Spec:
  Controller Name: gateway.envoyproxy.io/gatewayclass-controller
Status:
  Conditions:
    Message: Valid GatewayClass
    Reason:  Accepted
    Status:  True
    Type:    Accepted
```

This confirms that Envoy Gateway accepted the GatewayClass. It does **not** confirm that the BankApp Gateway, HTTPRoute, or external LoadBalancer has been created.

---

## 5. Gateway: listeners and entry points

A Gateway references a GatewayClass and defines the listeners through which traffic can enter the cluster.

The project's Gateway is named `bankapp-gateway` in the `bankapp` namespace. The intended configuration has:

- HTTP listener on port `80`.
- HTTPS listener on port `443`.
- TLS termination at Envoy Gateway for HTTPS.
- A reference to the Kubernetes TLS Secret `bankapp-tls`.

A simplified example of the listener structure is:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: bankapp-gateway
  namespace: bankapp
spec:
  gatewayClassName: envoy-gateway
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
    - name: https
      protocol: HTTPS
      port: 443
      hostname: <PUBLIC_IP>.nip.io
      tls:
        mode: Terminate
        certificateRefs:
          - name: bankapp-tls
      allowedRoutes:
        namespaces:
          from: Same
```

`<PUBLIC_IP>` is a placeholder. Replace it with the actual value selected for the hostname. Do not leave a sample IP in the manifest.

### Listener fields

- `name`: unique listener name within the Gateway; HTTPRoutes can refer to it using `sectionName`.
- `protocol`: HTTP or HTTPS.
- `port`: port exposed by the listener.
- `hostname`: optional hostname restriction for traffic accepted by the listener.
- `tls.mode: Terminate`: Envoy terminates TLS and handles the encrypted client connection.
- `certificateRefs`: identifies the Secret containing the certificate and private key.
- `allowedRoutes`: controls which namespaces can attach routes to the listener.

`from: Same` allows routes from the Gateway's own namespace. `from: All` permits routes from any namespace, subject to the other Gateway API attachment rules. Use the broadest scope only when it is required.

### Important hostname note

The HTTPS listener hostname and the HTTPRoute hostname must match. For nip.io, the intended pattern is:

```yaml
hostname: <PUBLIC_IP>.nip.io
```

and:

```yaml
hostnames:
  - <PUBLIC_IP>.nip.io
```

The project manifest contained `52.43.73.130.nip.io` as an example value. That value was identified as a dummy value and must be replaced in both locations.

Also, AWS LoadBalancers commonly publish a DNS hostname rather than one fixed IP. A nip.io hostname is based on an IP address, so do not assume that an NLB DNS hostname can be used in the `<PUBLIC_IP>` position. First inspect the actual Gateway address and decide on a DNS approach that matches the endpoint provided by AWS.

---

## 6. HTTPRoute: routing to the application

An HTTPRoute defines how HTTP requests are matched and forwarded to backend Services.

The project route is named `bankapp-route` and targets:

```yaml
backendRefs:
  - name: bankapp-service
    port: 8080
```

A simplified example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bankapp-route
  namespace: bankapp
spec:
  hostnames:
    - <PUBLIC_IP>.nip.io
  parentRefs:
    - name: bankapp-gateway
      sectionName: http
    - name: bankapp-gateway
      sectionName: https
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: bankapp-service
          port: 8080
```

### How this route works

1. `parentRefs` attaches the route to `bankapp-gateway`.
2. `sectionName` identifies the listener to which the route attaches.
3. `hostnames` restricts the route to the configured hostname.
4. `PathPrefix: /` matches requests whose path begins with `/`.
5. `backendRefs` sends matching requests to `bankapp-service` on port `8080`.

Before applying, verify that the backend Service exists:

```bash
kubectl get svc bankapp-service -n bankapp
kubectl get endpointslice -n bankapp
```

A route can exist but still fail to serve traffic if the backend Service has no ready endpoints or the Service port is wrong.

---

## 7. BackendTrafficPolicy: cookie-based session persistence

The project uses an Envoy Gateway `BackendTrafficPolicy` to configure consistent hashing based on a cookie.

Example from the project:

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: BackendTrafficPolicy
metadata:
  name: bankapp-session
  namespace: bankapp
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: HTTPRoute
      name: bankapp-route
  loadBalancer:
    type: ConsistentHash
    consistentHash:
      type: Cookie
      cookie:
        name: BANKAPP_AFFINITY
        ttl: 3600s
```

### Why the policy is used

The AI-BankApp uses Spring Security and form-based login. If application session state is held in memory in individual pods, requests from the same browser may need to reach the same pod. Otherwise, a later request may reach a different pod that does not have the original in-memory session.

The policy configures Envoy to use a cookie named `BANKAPP_AFFINITY` for consistent hashing. The configured TTL is one hour.

This is session persistence at the load-balancing layer. It is not the same as making application session data durable in a database or shared session store. If the selected pod is terminated, a cookie-based routing policy alone cannot preserve that pod's in-memory session.

---

## 8. External address and LoadBalancer troubleshooting

The controller Service and the data-plane proxy Service are different resources.

Check all Services:

```bash
kubectl get svc -A | grep envoy
```

Check the Gateway:

```bash
kubectl get gateway -n bankapp
kubectl describe gateway bankapp-gateway -n bankapp
```

Watch for status conditions such as:

- `Accepted`: the Gateway configuration has been accepted.
- `Programmed`: the implementation has programmed the data plane.
- `Listeners`: listener status and any attached route counts.

The external address can also be inspected with:

```bash
kubectl get gateway bankapp-gateway -n bankapp \
  -o jsonpath='{.status.addresses[*].value}'
```

If no Gateway exists, there is no BankApp Gateway status to inspect. If a Gateway exists but is not programmed, inspect its conditions and events before troubleshooting the AWS LoadBalancer.

### Do not confuse the Argo CD endpoint with the BankApp endpoint

The cluster previously showed an Argo CD LoadBalancer hostname:

```text
a2a2eee97dc304b3cbe4e62fc328ea3b-1468563277.us-east-1.elb.amazonaws.com
```

That hostname belongs to the Argo CD Service. It is not the BankApp Envoy Gateway endpoint.

The Envoy controller Service previously showed `ClusterIP`. That is expected for the controller and is not the public endpoint. Look for the generated Envoy proxy Service after the BankApp Gateway is applied and programmed.

---

## 9. cert-manager and Let's Encrypt

The intended design uses cert-manager to request and renew a TLS certificate from Let's Encrypt.

The lab's installation command is:

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  -n cert-manager --create-namespace \
  --set crds.enabled=true \
  --wait
```

Verify:

```bash
kubectl get pods -n cert-manager
kubectl get crds | grep cert-manager.io
```

The project ClusterIssuer uses the ACME production server and an HTTP-01 solver configured for Gateway API:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: <YOUR_EMAIL>
    privateKeySecretRef:
      name: letsencrypt-account-key
    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - group: gateway.networking.k8s.io
                kind: Gateway
                name: bankapp-gateway
                namespace: bankapp
```

Use a real email address in place of `<YOUR_EMAIL>` before applying the issuer.

### Certificate flow

1. cert-manager receives a Certificate request.
2. cert-manager contacts Let's Encrypt using ACME.
3. Let's Encrypt asks for an HTTP-01 challenge.
4. cert-manager creates a temporary HTTPRoute to serve the challenge.
5. Let's Encrypt validates the hostname.
6. cert-manager stores the certificate and private key in a Kubernetes TLS Secret.
7. The Gateway HTTPS listener references that Secret.

The Gateway annotation in the project manifest is:

```yaml
cert-manager.io/cluster-issuer: letsencrypt-prod
```

The certificate request and resulting Secret still depend on cert-manager being installed and the ClusterIssuer being valid.

### Gateway API support

The cert-manager version and configuration must support the Gateway API HTTP-01 solver. Follow the cert-manager instructions for enabling Gateway API support for the version being installed. Installing cert-manager CRDs alone does not prove that the Gateway API solver is enabled.

### Verified status in this lab

These commands were run:

```bash
kubectl get pods -A | grep cert-manager
kubectl get secret bankapp-tls -n bankapp
kubectl get clusterissuer
```

Observed results:

- No cert-manager pods were returned.
- The `bankapp-tls` Secret was not found.
- Kubernetes reported that the `clusterissuer` resource type was unavailable.

Therefore, cert-manager and HTTPS were **not installed or verified** at the time of these checks. The HTTPS listener cannot be considered ready until the certificate Secret exists and the listener accepts it.

---

## 10. EBS persistent storage on EKS

Kubernetes persistent storage separates the lifetime of application data from the lifetime of an individual pod.

Typical flow:

```text
StorageClass (gp3)
       |
PersistentVolumeClaim (PVC)
       |
PersistentVolume (PV)
       |
Amazon EBS volume
       |
Pod mounts the volume
```

### StorageClass

The StorageClass describes how storage should be provisioned. The lab uses `gp3`.

Check it:

```bash
kubectl get storageclass gp3
kubectl describe storageclass gp3
```

### PersistentVolumeClaim

A PVC is the application's request for storage. The Day 82 brief specifies:

- MySQL: `5Gi`
- Ollama: `10Gi`

Check claims:

```bash
kubectl get pvc -n bankapp
```

A PVC with status `Bound` has been matched with a PersistentVolume.

### PersistentVolume

The PV represents the provisioned storage resource:

```bash
kubectl get pv
```

Inspect a particular volume:

```bash
kubectl describe pv <PV_NAME>
```

### Important EBS concepts

- **gp3:** SSD-backed EBS volume type.
- **ReadWriteOnce (RWO):** the volume can be mounted read-write by one node at a time. It does not mean only one process or one pod on that node can ever use it.
- **WaitForFirstConsumer:** delays volume provisioning/binding until a pod is scheduled, helping select a volume availability zone compatible with the consumer.
- **Availability Zone:** an EBS volume is tied to an AZ and cannot be attached as a normal EBS volume to a node in a different AZ.
- **allowVolumeExpansion:** when enabled by the StorageClass, a PVC may be expanded subject to the storage driver and filesystem support.

MySQL and Ollama use persistent volumes so their data can survive pod replacement. The pod can be recreated while the EBS volume remains, provided the PVC/PV are retained and the volume is successfully reattached.

### Inspect EBS volumes in AWS

The Day 82 task brief includes this example command with `us-west-2`. The cluster in this lab showed an ELB hostname in `us-east-1`, so use the actual cluster region rather than blindly copying the sample region:

```bash
aws ec2 describe-volumes \
  --filters "Name=tag:kubernetes.io/created-by,Values=ebs.csi.aws.com" \
  --query "Volumes[*].{ID:VolumeId,Size:Size,AZ:AvailabilityZone,State:State}" \
  --output table \
  --region us-east-1
```

The filter may not match every EBS CSI volume depending on the tags used. If it returns no volumes, inspect the PVC/PV and the volume handle, then search the EC2 console or AWS CLI using the actual volume ID.

### Persistence test

The task brief suggests checking MySQL data before and after deleting its pod:

```bash
kubectl exec -n bankapp deploy/mysql -- \
  mysql -uroot -p'<MYSQL_ROOT_PASSWORD>' \
  -e "SHOW DATABASES;"
```

Delete the MySQL pod:

```bash
kubectl delete pod -n bankapp -l app=mysql
```

Watch the replacement pod:

```bash
kubectl get pods -n bankapp -l app=mysql -w
```

Then run the database query again:

```bash
kubectl exec -n bankapp deploy/mysql -- \
  mysql -uroot -p'<MYSQL_ROOT_PASSWORD>' \
  -e "SHOW DATABASES;"
```

Use the actual label selector and password configured in the deployment. Avoid committing real passwords to Git. The database check should be performed only after confirming the new pod is ready.

**This persistence test has not been recorded as completed in this lab session.**

---

## 11. HPA and node capacity

The task brief describes an HPA that scales the BankApp between 2 and 4 pods based on CPU.

Check the HPA:

```bash
kubectl get hpa -n bankapp
```

Check node and pod resource usage:

```bash
kubectl top nodes
kubectl top pods -n bankapp
```

The Day 82 brief gives this planning estimate for three `t3.medium` nodes:

| Component | CPU request | Memory request | Instances |
|---|---:|---:|---:|
| BankApp | 250m | 256Mi | 2–4 pods |
| MySQL | 250m | 256Mi | 1 pod |
| Ollama | 900m | 2Gi | 1 pod |
| Init containers | 50m | 32Mi | Temporary |
| System pods | ~500m | ~500Mi | Per node |

These are planning figures from the lab brief, not a measurement of actual usage. Actual scheduling depends on node allocatable resources, pod requests and limits, DaemonSets, system workloads, and current placement.

Ollama has a relatively large resource request in this example. When increasing BankApp replicas, check both CPU and memory requests and the remaining capacity on the nodes.

---

## 12. Troubleshooting record

### Issue A: GatewayClass was missing

**Symptom:**

```bash
kubectl get gatewayclass
```

returned:

```text
No resources found
```

**Checks performed:**

```bash
kubectl get pods -n envoy-gateway-system
kubectl get crds | grep gateway.networking.k8s.io
kubectl logs -n envoy-gateway-system deployment/envoy-gateway --tail=80
```

The controller pod was ready, the Gateway API CRDs existed, and the logs contained:

```text
no accepted gatewayclass
```

**Resolution performed:**

Created and applied the `envoy-gateway` GatewayClass with controller name:

```text
gateway.envoyproxy.io/gatewayclass-controller
```

**Verified outcome:** GatewayClass condition became `Accepted=True`, with message `Valid GatewayClass`.

### Issue B: No Envoy proxy LoadBalancer was visible

The following command showed only the controller Service:

```bash
kubectl get svc -n envoy-gateway-system
```

At that point, the output contained `envoy-gateway` with type `ClusterIP`.

A subsequent check showed:

```bash
kubectl get gateway -n bankapp
```

returned:

```text
No resources found in bankapp namespace.
```

The BankApp Gateway had not yet been created. Therefore, there was no BankApp Gateway status or generated proxy Service to inspect at that time.

**Next check:** Apply the intended Gateway manifest, then inspect Gateway status and all Envoy Services. Do not use the controller Service as the public application endpoint.

### Issue C: cert-manager and TLS Secret were missing

**Commands:**

```bash
kubectl get pods -A | grep cert-manager
kubectl get secret bankapp-tls -n bankapp
kubectl get clusterissuer
```

**Observed outcome:** no cert-manager pods, no `bankapp-tls` Secret, and no ClusterIssuer API type.

**Conclusion:** HTTPS certificate automation was not ready. cert-manager installation and ClusterIssuer configuration remain to be done.

### Issue D: Dummy nip.io IP in the manifest

The project YAML contained:

```yaml
hostname: 49.37.47.154.nip.io
```

and an example HTTPRoute hostname:

```yaml
hostnames:
  - 49.37.47.154.nip.io
```

The numeric value was a placeholder, not a confirmed endpoint for this cluster. The hostname in the Gateway HTTPS listener and the HTTPRoute must be updated to the same intended hostname.

Do not invent or reuse the example IP. First confirm what endpoint is actually available and whether it is suitable for nip.io.

---

## 13. Commands quick reference

| Purpose | Command |
|---|---|
| Envoy controller pods | `kubectl get pods -n envoy-gateway-system` |
| Envoy controller deployment | `kubectl get deployment -n envoy-gateway-system` |
| Envoy controller logs | `kubectl logs -n envoy-gateway-system deployment/envoy-gateway --tail=80` |
| Gateway API CRDs | `kubectl get crds \| grep gateway.networking.k8s.io` |
| GatewayClasses | `kubectl get gatewayclass` |
| Gateway status | `kubectl get gateway -n bankapp` |
| Gateway details | `kubectl describe gateway bankapp-gateway -n bankapp` |
| HTTPRoutes | `kubectl get httproute -n bankapp` |
| Envoy Services | `kubectl get svc -A \| grep envoy` |
| cert-manager pods | `kubectl get pods -n cert-manager` |
| ClusterIssuers | `kubectl get clusterissuer` |
| BankApp PVCs | `kubectl get pvc -n bankapp` |
| PersistentVolumes | `kubectl get pv` |
| HPA | `kubectl get hpa -n bankapp` |
| Node usage | `kubectl top nodes` |
| BankApp pod usage | `kubectl top pods -n bankapp` |

---

## 14. Current progress

| Area | Status at time of writing |
|---|---|
| Envoy Gateway v1.4.0 controller | **Verified running** |
| Gateway API CRDs | **Verified present** |
| `envoy-gateway` GatewayClass | **Verified accepted** |
| BankApp Gateway | **Not yet verified as created** |
| HTTPRoute | **Not yet verified as created** |
| Envoy proxy LoadBalancer | **Not yet verified** |
| cert-manager | **Not installed at last check** |
| `bankapp-tls` Secret | **Missing at last check** |
| Let's Encrypt ClusterIssuer | **Not configured at last check** |
| EBS PVC/PV status | **Not recorded in this session** |
| Persistence test | **Not recorded as completed** |
| HPA/resource checks | **Not recorded in this session** |

### Next steps

1. Apply the intended `k8s/gateway.yml` after correcting the placeholder hostname where appropriate.
2. Verify Gateway and HTTPRoute status.
3. Find the generated Envoy proxy LoadBalancer Service and confirm its external address.
4. Decide on the hostname/DNS approach based on the actual AWS endpoint.
5. Install cert-manager with Gateway API support and configure the ClusterIssuer.
6. Verify the `bankapp-tls` Secret and HTTPS listener.
7. Check PVC/PV status and perform the MySQL persistence test.
8. Review HPA and resource usage.

---

## 15. What I learned

- Gateway API splits traffic management across GatewayClass, Gateway, and route resources.
- Envoy Gateway is the controller that implements the Gateway API in this cluster.
- Installing Gateway API CRDs is not the same as creating a GatewayClass.
- A GatewayClass must be accepted before the controller can program Gateways that use it.
- The controller Service is not the same as the Envoy proxy LoadBalancer Service.
- The Gateway listener hostname and HTTPRoute hostname need to agree.
- HTTPS requires a valid certificate Secret; the cert-manager annotation alone is not enough.
- EBS-backed PVCs allow data to outlive a pod, but EBS volumes are AZ-scoped and have attachment constraints.
- Cookie-based consistent hashing can help route a browser consistently to an application pod, but it does not replace shared or durable session storage.

## 16. What I would improve next time

- Check the Gateway API CRDs, controller pod, and GatewayClass before applying the application Gateway.
- Confirm the Gateway and HTTPRoute status before investigating the AWS LoadBalancer.
- Use the actual endpoint returned by the cluster rather than copying example IP values from a task file.
- Complete HTTP routing first, then add TLS once the hostname and certificate workflow are ready.
- Verify PVC binding and data persistence independently from networking.
- Record command output and screenshots only after each resource has reached its expected status.

---

## References

- Lab repository: https://github.com/TrainWithShubham/AI-BankApp-DevOps
- Branch: `feat/gitops`
- Project manifests: `k8s/gateway.yml`, `k8s/cert-manager.yml`, `k8s/pv.yml`, `k8s/pvc.yml`
- Kubernetes Gateway API: https://gateway-api.sigs.k8s.io/
- Envoy Gateway documentation: https://gateway.envoyproxy.io/
- cert-manager documentation: https://cert-manager.io/docs/
- Amazon EKS EBS CSI driver: https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html
