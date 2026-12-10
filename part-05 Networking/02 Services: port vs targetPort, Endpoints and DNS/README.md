# Kubernetes Services – Complete Notes

## 1. The Problem with Ephemeral Pod IPs

Kubernetes mein Pods ke IP addresses permanent nahi hote. Jab hum Deployment create karte hain aur usmein multiple replicas define karte hain, toh har Pod ko apna individual IP address milta hai.

Example:

```text
Backend Deployment
       |
       |-- Backend Pod 1 → 10.244.0.2
       |
       |-- Backend Pod 2 → 10.244.0.3
       |
       |-- Backend Pod 3 → 10.244.0.4
```

Ab maan lo Backend Pod 2 crash ho gaya ya delete kar diya.

Deployment ka kaam hai desired state maintain karna. Agar humne 3 replicas define kiye hain, toh Kubernetes replacement Pod create karega.

```text
Before:

Pod 1 → 10.244.0.2
Pod 2 → 10.244.0.3
Pod 3 → 10.244.0.4


After Pod 2 gets deleted:

Pod 1 → 10.244.0.2
Pod 3 → 10.244.0.4
New Pod → 10.244.0.5
```

Notice karo ki replacement Pod ko naya IP address mila.

### Problem kya hai?

Agar frontend application ne backend Pod ka IP hardcode kar rakha hai:

```java
String backendUrl = "http://10.244.0.3:8080";
```

Toh jab Pod delete hoga, frontend application purane IP par request bhejti rahegi.

Result:

- Old Pod available nahi hai.
- New Pod ka IP different hai.
- Frontend ko naye IP ki information nahi hai.
- Application communication fail ho sakta hai.

**Important:** Application ko individual Pod IP addresses par depend nahi karna chahiye.

Isi problem ko solve karne ke liye Kubernetes mein Service aata hai.

---

## 2. What Exactly Is a Kubernetes Service?

Kubernetes Service ek networking abstraction hai jo Pods ke group ko ek stable network endpoint provide karti hai.

Simple words mein:

**Client ko individual Pod ka IP address yaad rakhne ki zarurat nahi hoti. Client Service ke through application ko access karta hai.**

### Real-world example

Imagine karo ek company mein Backend Team ke 3 employees hain:

```text
Backend Team
    |
    |-- Employee A
    |-- Employee B
    |-- Employee C
```

Aapko backend team ke kisi employee se baat karni hai.

Aapko employee ka individual ID yaad rakhne ki zarurat nahi hai.

Aap simply bol sakte ho:

"Please connect me to someone from the Backend Team."

Company ka reception available employee se connect karwa dega.

Kubernetes Service bhi conceptually isi tarah kaam karti hai.

```text
Frontend Application
        |
        |
        v
 Backend Service
        |
        |
        |---- Backend Pod 1
        |
        |---- Backend Pod 2
        |
        |---- Backend Pod 3
```

Frontend ko sirf Backend Service ka naam pata hona chahiye.

Service matching backend Pods tak traffic pahunchane ka mechanism provide karti hai.

### Service kya solve karti hai?

1. Pods ke changing IP addresses se client ko decouple karti hai.
2. Pods ke group ko stable access point provide karti hai.
3. Matching Pods ke endpoints automatically update hote hain.
4. Client ko Pods ki current count aur individual IPs manage nahi karne padte.

---

## 3. Service vs Pod

Ek common misconception hai ki Kubernetes Service bhi ek Pod hoti hai.

**Ye incorrect hai.**

Pod aur Service dono different Kubernetes resources hain.

| Pod | Service |
|---|---|
| Application run karta hai. | Application tak stable network access provide karti hai. |
| Container execute hota hai. | Pods ke group ko identify karti hai. |
| Pod ka IP change ho sakta hai. | ClusterIP Service ka IP stable rehta hai. |
| Application workload ka part hai. | Networking abstraction hai. |

Example:

```text
          Backend Service
                 |
        -------------------
        |        |        |
        v        v        v
      Pod 1    Pod 2    Pod 3
        |        |        |
     App Run  App Run  App Run
```

Remember:

- Pod = Jahan application run hoti hai.
- Service = Jiske through application tak reliably pahunch sakte hain.

Service khud application container execute nahi karti.

---

## 4. Kubernetes Manifest – Four Basic Building Blocks

Kubernetes resources ke YAML manifests mein generally ye four important fields hote hain:

```yaml
apiVersion:
kind:
metadata:
spec:
```

| Field | Meaning |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource ka type |
| metadata | Resource ka name aur labels jaise metadata |
| spec | Resource ki desired configuration |

Resource ki API version discover karne ke liye:

```bash
kubectl api-resources
```

Deployment ke liye:

```bash
kubectl api-resources | grep deployment
```

Service ke liye:

```bash
kubectl api-resources | grep service
```

Service ke liye:

```yaml
apiVersion: v1
kind: Service
```

Deployment ke liye:

```yaml
apiVersion: apps/v1
kind: Deployment
```

---

## 5. Hands-on: Creating an Nginx Deployment

Ab hum ek Deployment create karenge jismein 3 Nginx replicas honge.

### Step 1: Create deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 3

  # Deployment in Pods ko is label se identify karega.
  selector:
    matchLabels:
      app: nginx

  # Ye template har newly created Pod ke liye use hoga.
  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27

          ports:
            - containerPort: 80
              protocol: TCP
```

### Important fields

**replicas: 3**

Kubernetes ko 3 Pods maintain karne ke liye kehta hai.

**selector.matchLabels**

Deployment ko batata hai ki kaunse Pods uske control mein hain.

**template.metadata.labels**

Deployment ke through create hone wale har Pod ko ye labels milenge.

**containerPort: 80**

Container ke application port ko describe karta hai. Ye apne aap port expose ya publish nahi karta.

### Step 2: Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

### Step 3: Verify Deployment

```bash
kubectl get deployments
```

Expected:

```text
NAME    READY   UP-TO-DATE   AVAILABLE
nginx   3/3     3            3
```

Pods check karo:

```bash
kubectl get pods -o wide
```

`-o wide` ka purpose:

- Pod name
- Pod status
- Pod IP
- Node name

jaise additional details show karna hai.

---

## 6. Labels and Selectors – Most Important Concept

Kubernetes networking mein Labels aur Selectors bahut important role play karte hain.

### Label kya hai?

Label ek key-value pair hota hai jo Kubernetes resource ko identify ya categorize karta hai.

Example:

```yaml
labels:
  app: nginx
```

Yahan:

- Key = app
- Value = nginx

Deployment ke through create hone wale Pods par ye label apply hoga.

```text
Pod 1 → app=nginx
Pod 2 → app=nginx
Pod 3 → app=nginx
```

### Selector kya hai?

Selector ek filtering mechanism hai jo specific labels wale resources ko identify karta hai.

Example:

```yaml
selector:
  matchLabels:
    app: nginx
```

Iska meaning:

"Kubernetes, mujhe woh Pods identify karke do jinke paas app=nginx label hai."

### Label vs Selector

| Label | Selector |
|---|---|
| Resource par attach hota hai. | Labels ke basis par resource search karta hai. |
| Key-value pair hota hai. | Matching condition hoti hai. |
| Example: app=nginx | Example: app=nginx ko match karo |

### Important relationship

```text
Deployment Selector
        |
        v
   Pod Labels


Service Selector
        |
        v
   Pod Labels
```

Deployment aur Service dono selectors use karte hain.

Service selector matching Pod labels ke basis par backend Pods identify karta hai.

**Important:** Deployment ka selector aur Pod template ke labels compatible hone chahiye. Service ka selector bhi unhi Pod labels se match hona chahiye jin Pods ko Service target karna chahti hai.

---

## 7. Creating Your First Kubernetes Service

Ab hum Nginx Deployment ke liye Service create karenge.

### Step 1: Create service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  # Service matching labels wale Pods ko target karegi.
  selector:
    app: nginx

  ports:
    - protocol: TCP

      # Client Service ko is port par access karega.
      port: 80

      # Traffic Pod ke application port par jayega.
      targetPort: 80

  type: ClusterIP
```

### Important fields

**metadata.name**

Service ka naam hai. Cluster ke andar applications is naam se Service access kar sakti hain.

**selector**

Matching labels wale Pods ko identify karta hai.

**ports**

Service aur backend application ke port mapping ko define karta hai.

**type: ClusterIP**

Service ko cluster ke andar accessible banata hai.

ClusterIP Kubernetes Service ka default type hai.

### Step 2: Apply Service

```bash
kubectl apply -f service.yaml
```

### Step 3: Verify Service

```bash
kubectl get services
```

Short command:

```bash
kubectl get svc
```

Example output:

```text
NAME            TYPE        CLUSTER-IP      PORT(S)
nginx-service   ClusterIP   10.96.120.100   80/TCP
```

Yahan ek important observation hai:

Service ka apna ClusterIP hai.

Pods ke apne individual IP addresses bhi hain.

```text
Service IP → 10.96.120.100

Pod 1 IP   → 10.244.0.2
Pod 2 IP   → 10.244.0.3
Pod 3 IP   → 10.244.0.4
```

Client Service ke stable endpoint ko access karta hai, individual Pod IPs ko nahi.

**Note:** ClusterIP generally Service ke lifetime tak stable rehta hai. Service delete aur recreate karne par naya ClusterIP assign ho sakta hai.

---

## 8. ClusterIP – Basic Understanding

ClusterIP Service ko cluster ke andar ek stable virtual IP provide karta hai.

Example:

```text
             Client Pod
                 |
                 |
                 v
          Nginx Service
          ClusterIP:
          10.96.120.100
                 |
          -----------------
          |       |       |
          v       v       v
        Pod 1   Pod 2   Pod 3
```

Client ko individual Pods ka IP address yaad nahi rakhna padta.

Client Service ke ClusterIP ya DNS name se communicate kar sakta hai.

### Important distinction

| IP Type | Purpose |
|---|---|
| Pod IP | Individual Pod ka network address |
| ClusterIP | Service ka stable internal virtual IP |
| Node IP | Kubernetes Node ka network address |

Service ka ClusterIP aur Pod IP same cheez nahi hain.

---

## 9. Port vs TargetPort – Deep Understanding

Kubernetes Service mein `port` aur `targetPort` bahut important fields hain.

In dono ko confuse nahi karna chahiye.

### port kya hai?

`port` woh port hai jiske through client Service ko access karta hai.

### targetPort kya hai?

`targetPort` woh port hai jahan Service backend Pod par traffic forward karti hai.

Example:

```yaml
ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
```

Traffic flow:

```text
Client
  |
  | Request to Service Port 80
  |
  v
Kubernetes Service
  |
  | Forward to TargetPort 8080
  |
  v
Backend Pod
  |
  v
Application listening on 8080
```

### Real-world example

Imagine karo aap company ke reception par call karte ho.

- Service Port = Reception ka phone number.
- TargetPort = Internal department ka extension number.

Aap reception ko call karte ho aur reception aapko internal department se connect karwa deta hai.

### Docker Port Mapping se relation

Docker mein:

```bash
docker run -p 8080:80 nginx
```

Yahan:

- Host Port = 8080
- Container Port = 80

Kubernetes Service mein bhi conceptually port mapping hoti hai, lekin exact fields different hain:

```yaml
port: 80
targetPort: 8080
```

### Kya port aur targetPort same ho sakte hain?

Yes.

```yaml
ports:
  - port: 80
    targetPort: 80
```

Dono different bhi ho sakte hain:

```yaml
ports:
  - port: 80
    targetPort: 8080
```

### Kya targetPort ko containerPort se match karna zaroori hai?

`targetPort` ko actual application listening port se match karna chahiye.

`containerPort` field mainly container port ko describe karti hai. Ye application ko us port par listen karne ke liye force nahi karti.

Example:

```yaml
containers:
  - name: backend
    image: backend-image
    ports:
      - containerPort: 8080
```

Service:

```yaml
ports:
  - port: 80
    targetPort: 8080
```

Yahan Service port 80 par request receive karegi aur Pod ke port 8080 par forward karegi.

**Important:** Application ko actual mein port 8080 par listen karna chahiye. Sirf containerPort declare karne se application us port par start nahi hoti.

---

## 10. How Does Service Track Pods? – Endpoints

Ab important question:

**Service ko kaise pata chalta hai ki currently kaunse Pods available hain aur unke IP addresses kya hain?**

Iske liye Kubernetes Endpoints aur EndpointSlices maintain karta hai.

Service selector ke through matching Pods identify karti hai.

Kubernetes un matching backend Pods ki endpoint information maintain karta hai.

Example:

```text
Nginx Service
Selector: app=nginx
       |
       |
       v
Matching Pod Endpoints

10.244.0.2:80
10.244.0.3:80
10.244.0.4:80
```

### Endpoints check karna

```bash
kubectl get endpoints nginx-service
```

Example:

```text
NAME            ENDPOINTS
nginx-service   10.244.0.2:80,
                10.244.0.3:80,
                10.244.0.4:80
```

Yahan actual backend Pod IPs aur ports show honge.

### EndpointSlices check karna

```bash
kubectl get endpointslices
```

Specific Service ke EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

### Endpoints vs EndpointSlices

- Endpoints traditional representation hai.
- EndpointSlices scalable representation hai jo backend endpoints ko manageable slices mein organize karti hai.
- Modern Kubernetes mein EndpointSlices important mechanism hain.

**Remember:** Service selector Pods identify karta hai, aur Kubernetes EndpointSlices ke through current backend endpoint information maintain karta hai.

---

## 11. What Happens When a Pod Gets Deleted?

Ab hum actual behavior understand karte hain.

Initially 3 Pods hain:

```text
Nginx Service
     |
     |-- Pod 1 → 10.244.0.2
     |
     |-- Pod 2 → 10.244.0.3
     |
     |-- Pod 3 → 10.244.0.4
```

Ab Pod 2 delete kar dete hain:

```bash
kubectl delete pod <pod-name>
```

Deployment ka desired replica count 3 hai.

Kubernetes observe karega ki actual Pods ki count 2 ho gayi hai, jabki desired count 3 hai.

Deployment controller replacement Pod create karega.

```text
Before:

Pod 1 → 10.244.0.2
Pod 2 → 10.244.0.3
Pod 3 → 10.244.0.4


After:

Pod 1       → 10.244.0.2
Pod 3       → 10.244.0.4
New Pod     → 10.244.0.5
```

Ab Service ke endpoints bhi update honge:

```text
Old Endpoints:

10.244.0.2:80
10.244.0.3:80
10.244.0.4:80


Updated Endpoints:

10.244.0.2:80
10.244.0.4:80
10.244.0.5:80
```

Notice karo:

- Service ka ClusterIP change nahi hua.
- Service ka naam change nahi hua.
- Backend Pod IP change ho gaya.
- Endpoint information automatically update ho gayi.

**Yahi Kubernetes Service ka fundamental purpose hai.**

Client ko naye Pod IP ke baare mein kuch bhi update karne ki zarurat nahi hai.

Note: Service ke usable endpoints mein Pod readiness bhi matter karti hai. NotReady Pod normally regular Service traffic ke liye eligible endpoint nahi hota.

---

## 12. Scaling Deployment Behind a Service

Ab dekhte hain ki Deployment scale up aur scale down karne par Service ka behavior kya hota hai.

### Scale Up: 3 to 5 Replicas

Command:

```bash
kubectl scale deployment nginx --replicas=5
```

Verify:

```bash
kubectl get pods -o wide
```

Ab 5 Pods available honge.

Endpoints check karo:

```bash
kubectl get endpoints nginx-service
```

Expected behavior:

```text
Nginx Service
     |
     |-- Pod 1
     |-- Pod 2
     |-- Pod 3
     |-- Pod 4
     |-- Pod 5
```

Service YAML update karne ki zarurat nahi padi.

Kyun?

Kyunki Service ka selector abhi bhi ye hai:

```yaml
selector:
  app: nginx
```

Service matching labels wale eligible Pods ko automatically identify karegi.

### Scale Down: 5 to 2 Replicas

Command:

```bash
kubectl scale deployment nginx --replicas=2
```

Verify:

```bash
kubectl get pods -o wide
```

Endpoints:

```bash
kubectl get endpoints nginx-service
```

Ab normally 2 ready backend Pods ke endpoints honge.

### Important conclusion

Service ko ye nahi batana padta ki kitne replicas hain.

Service selector ke through matching Pods ko identify karti hai.

Deployment Pods ki desired count maintain karta hai, aur Kubernetes Service ke backend endpoint records current eligible Pods ke according update hote hain.

---

## 13. Is Kubernetes Service a Load Balancer?

Ye ek important conceptual question hai.

Service multiple backend Pods tak traffic distribute kar sakti hai.

Is sense mein Service load distribution provide karti hai.

Lekin Service ko dedicated external load balancer samajhna incorrect hoga.

ClusterIP Service ek stable virtual IP provide karti hai. Kubernetes ka Service dataplane, jaise kube-proxy ya CNI-provided equivalent, traffic ko eligible backend endpoints tak forward karta hai.

```text
             Client
               |
               v
         Nginx Service
               |
        -----------------
        |       |       |
        v       v       v
      Pod 1   Pod 2   Pod 3
```

**Important distinction:**

- Service = Stable access aur backend traffic forwarding.
- Deployment = Pods ki desired count aur lifecycle management.
- External LoadBalancer Service = Cloud/provider integration ke through external load balancer provision karne ka mechanism.

Actual distribution algorithm aur behavior cluster ke networking implementation par depend kar sakta hai.

---

## 14. Kubernetes DNS for Services

Ab ek aur important concept hai: DNS.

Agar Service ka ClusterIP hai, toh kya client ko woh IP manually remember karna padega?

Nahi.

Kubernetes cluster ke andar Service discovery ke liye DNS provide karta hai.

Example Service:

```yaml
metadata:
  name: nginx-service
```

Client Pod generally Service ko uske DNS name se access kar sakta hai:

```bash
curl http://nginx-service:80
```

Agar client aur Service same namespace mein hain, toh short Service name normally sufficient hota hai.

### Fully Qualified Domain Name (FQDN)

Kubernetes Service ka general DNS format:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
nginx-service.default.svc.cluster.local
```

Access:

```bash
curl http://nginx-service.default.svc.cluster.local:80
```

### Namespace kya hota hai?

Namespace Kubernetes resources ko logically separate environments mein organize karta hai.

Example:

```text
Development Namespace
    |
    |-- backend-service


Production Namespace
    |
    |-- backend-service
```

Dono namespaces mein same Service name ho sakta hai.

Lekin dono Services different resources hongi, kyunki unka namespace different hai.

### Cross-namespace communication

Agar frontend Pod `development` namespace mein hai aur backend Service `production` namespace mein hai, toh frontend fully qualified DNS name use kar sakta hai:

```bash
curl http://backend-service.production.svc.cluster.local:8080
```

**Remember:**

- Same namespace → Service name generally sufficient.
- Different namespace → Namespace-qualified Service DNS use karo.
- DNS name → Service ko identify karta hai, individual Pod ko hardcode nahi karta.

---

## 15. Common Mistake: Selector and Label Mismatch

Kubernetes Service troubleshoot karte waqt sabse common problems mein se ek hai selector-label mismatch.

Example:

Deployment Pod labels:

```yaml
labels:
  app: nginx-temp
```

Service selector:

```yaml
selector:
  app: nginx
```

Yahan mismatch hai.

Service `app=nginx` wale Pods search karegi.

Lekin actual Pods par label `app=nginx-temp` hai.

Result:

```text
Service exists
       |
       v
Selector: app=nginx
       |
       v
No matching Pods
       |
       v
No usable Endpoints
```

### Isko kaise verify karein?

Pods ke labels:

```bash
kubectl get pods --show-labels
```

Service inspect:

```bash
kubectl describe service nginx-service
```

Yahan selector check karo:

```text
Selector: app=nginx
```

Endpoints check:

```bash
kubectl get endpoints nginx-service
```

Agar selector match nahi karega, toh normally endpoints empty honge.

### Correct configuration

Deployment:

```yaml
template:
  metadata:
    labels:
      app: nginx
```

Service:

```yaml
spec:
  selector:
    app: nginx
```

Dono same key-value pair use kar rahe hain.

**Important:** Service selector aur Pod labels ka match hona zaroori hai.

---

## 16. Troubleshooting: Kubernetes Service Not Working

Agar Service ke through application access nahi ho rahi, toh random changes karne ke bajaye systematic debugging karo.

### Step 1: Pods running hain ya nahi?

```bash
kubectl get pods
```

Agar Pods Pending, CrashLoopBackOff ya Error state mein hain, toh pehle Pod issue solve karo.

### Step 2: Pod labels check karo

```bash
kubectl get pods --show-labels
```

Expected label present hona chahiye:

```text
app=nginx
```

### Step 3: Service exists karti hai ya nahi?

```bash
kubectl get svc
```

### Step 4: Service selector inspect karo

```bash
kubectl describe svc nginx-service
```

Check:

```text
Selector: app=nginx
```

Ye selector Pod labels se match hona chahiye.

### Step 5: Endpoints check karo

```bash
kubectl get endpoints nginx-service
```

Ya EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

Agar endpoints empty hain, toh ye check karo:

- Selector mismatch toh nahi?
- Matching Pods exist karte hain?
- Pods Ready hain?
- Service aur Pods same namespace mein hain?

### Step 6: Port mapping verify karo

Service:

```yaml
ports:
  - port: 80
    targetPort: 8080
```

Application actual mein Pod ke andar port 8080 par listen kar rahi honi chahiye.

Application logs aur container configuration verify karo.

### Step 7: Client Pod se connectivity test karo

Temporary curl Pod:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  -it \
  --rm \
  -- sh
```

Iske andar:

```bash
curl -v http://nginx-service:80
```

DNS resolve karne ke liye:

```bash
nslookup nginx-service
```

Agar DNS tool available nahi hai, toh suitable debugging image use karo.

### Troubleshooting flow

```text
Service Not Working
        |
        v
   Pods Running?
        |
        v
   Pod Labels Correct?
        |
        v
   Service Selector Matches?
        |
        v
   Endpoints Available?
        |
        v
   Port / TargetPort Correct?
        |
        v
   DNS Resolution Working?
        |
        v
   Network Connectivity Working?
```

Agar phir bhi issue hai, toh NetworkPolicy, CNI, application listening address aur Kubernetes events inspect karo.

---

## 17. Pod vs Deployment vs Service vs Ingress

In chaar resources ka responsibility alag hai.

| Resource | Responsibility |
|---|---|
| Pod | Application container run karta hai. |
| Deployment | Pods ki desired count aur lifecycle manage karta hai. |
| Service | Pods ko stable network access provide karti hai. |
| Ingress | HTTP/HTTPS traffic ko host/path ke basis par Services tak route karta hai. |

### Deployment vs Service

Deployment ka question:

"Kitne Pods hone chahiye aur unhe kaise manage karna hai?"

Service ka question:

"Main un Pods ko reliably access kaise kar sakta hoon?"

### Service vs Ingress

Service:

```text
Client
   |
   v
Service
   |
   v
Pods
```

Ingress:

```text
Internet
   |
   v
Ingress Controller
   |
   v
Service
   |
   v
Pods
```

Ingress HTTP/HTTPS routing handle karta hai.

Service backend Pods tak stable access provide karti hai.

**Important:** Ingress, Service ka replacement nahi hai. Ingress traffic ko route karne ke liye backend Service ka use karta hai. Ingress resource ko implement karne ke liye cluster mein Ingress Controller bhi required hota hai.

---

## 18. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `kubectl get pods` | Pods list karna |
| `kubectl get pods -o wide` | Pod IP aur Node details dekhna |
| `kubectl get deployments` | Deployments check karna |
| `kubectl get svc` | Services list karna |
| `kubectl describe svc nginx-service` | Service details inspect karna |
| `kubectl get endpoints nginx-service` | Service endpoints dekhna |
| `kubectl get endpointslices` | EndpointSlices list karna |
| `kubectl get pods --show-labels` | Pod labels check karna |
| `kubectl scale deployment nginx --replicas=5` | Deployment scale karna |
| `kubectl delete pod <pod-name>` | Pod delete karna |
| `kubectl api-resources` | Kubernetes resource API information dekhna |

---

## 19. Important Interview Questions

### Q1. Why do we need Kubernetes Service?

Pods are ephemeral resources. Their IP addresses can change when Pods are recreated. Kubernetes Service provides a stable network endpoint to access a group of Pods without depending on their individual IP addresses.

### Q2. Is Service a Pod?

No. A Service is a networking abstraction, not an application workload. The application runs inside Pods, while the Service provides stable access to those Pods.

### Q3. How does a Service identify its backend Pods?

A Service uses label selectors to identify matching Pods. Kubernetes maintains backend endpoint information through Endpoints and EndpointSlices.

### Q4. What happens when a Pod behind a Service gets deleted?

If a Deployment manages that Pod, the Deployment controller attempts to create a replacement to maintain the desired replica count. Kubernetes updates the Service's backend endpoint information to reflect the currently eligible Pods.

### Q5. What is the difference between port and targetPort?

`port` is the port exposed by the Service. `targetPort` is the port on the backend Pod where traffic is forwarded.

### Q6. Can port and targetPort be different?

Yes. For example, a Service can expose port 80 and forward traffic to application port 8080.

### Q7. What is ClusterIP?

ClusterIP is the default Service type. It provides a stable virtual IP address for accessing a Service from within the cluster.

### Q8. How does Kubernetes Service discover Pods?

A Service uses its selector to match Pod labels. Kubernetes maintains the corresponding backend endpoint information.

### Q9. What happens if Service selector doesn't match Pod labels?

The Service won't select those Pods. Consequently, the Service may have no usable endpoints, and requests won't reach those Pods.

### Q10. What are EndpointSlices?

EndpointSlices represent backend network endpoints associated with a Service. They provide a scalable way to organize endpoint information.

### Q11. How can one Service access another Service?

Applications can use Kubernetes DNS names. For cross-namespace access, the Service's namespace can be included in the DNS name.

### Q12. What is the difference between Deployment and Service?

Deployment manages the desired state and lifecycle of Pods. Service provides stable network access to matching Pods.

### Q13. What is the difference between Service and Ingress?

Service provides stable access to backend Pods. Ingress handles HTTP/HTTPS routing based on host and path rules through an Ingress Controller.

### Q14. Is Kubernetes Service a load balancer?

A Service can distribute traffic across eligible backend endpoints. However, a ClusterIP Service is primarily a stable virtual network endpoint with traffic forwarding, not the same thing as a dedicated external load balancer.

---

## 20. Practical Exercises

In exercises ko khud perform karna. Sirf YAML read karne se concept properly clear nahi hoga.

- [ ] Create an Nginx Deployment with 3 replicas.
- [ ] Verify all 3 Pods and their IP addresses.
- [ ] Create a ClusterIP Service for the Deployment.
- [ ] Verify the Service ClusterIP.
- [ ] Check Service endpoints.
- [ ] Delete one Pod and observe its replacement.
- [ ] Verify that the replacement Pod gets a new IP.
- [ ] Check whether Service endpoints update automatically.
- [ ] Scale Deployment from 3 to 5 replicas.
- [ ] Verify that Service endpoints increase.
- [ ] Scale Deployment from 5 to 2 replicas.
- [ ] Verify that Service endpoints decrease.
- [ ] Intentionally create a selector-label mismatch.
- [ ] Verify that Service has no matching endpoints.
- [ ] Correct the labels and verify endpoint discovery.
- [ ] Access the Service using its DNS name from another Pod.

### Cleanup

```bash
kubectl delete service nginx-service
kubectl delete deployment nginx
```

---

## 21. Final Summary

Is video mein humne Kubernetes Service ka complete fundamental workflow samjha.

1. Pods ephemeral hote hain aur unke IP addresses change ho sakte hain.
2. Hardcoded Pod IP application communication ko unreliable bana deta hai.
3. Kubernetes Service stable network endpoint provide karti hai.
4. Service khud application run nahi karti; application Pods mein run hoti hai.
5. Service selectors ke through Pod labels match karti hai.
6. `port` Service ka port hai aur `targetPort` backend Pod ka destination port hai.
7. Kubernetes Endpoints aur EndpointSlices ke through backend endpoint information maintain karta hai.
8. Pod delete hone par Deployment replacement create kar sakta hai aur endpoint information update hoti hai.
9. Deployment scale up/down hone par Service ke matching endpoints automatically adjust hote hain.
10. Kubernetes DNS ke through Service ko name se access kar sakte hain.
11. Selector-label mismatch Service connectivity fail hone ka common reason hai.
12. Ingress HTTP/HTTPS routing karta hai, jabki Service backend Pods tak stable access provide karti hai.

### One-line Mental Model

**Deployment Pods ko manage karta hai, Pods application run karte hain, aur Service un Pods tak stable network access provide karti hai.**

---

## 22. Quick Revision Cheat Sheet

```text
Pod
 |
 | Application runs here
 |
 v
Deployment
 |
 | Maintains desired Pod replicas
 |
 v
Pods
 |
 | Labels identify Pods
 |
 v
Service Selector
 |
 | Matches Pod labels
 |
 v
Endpoints / EndpointSlices
 |
 | Maintains backend endpoint information
 |
 v
Service
 |
 | Stable ClusterIP + DNS access
 |
 v
Client Application
```

### Three Questions to Ask When Reading a Service YAML

**1. Which Pods will this Service select?**

Check:

```yaml
selector:
  app: nginx
```

**2. Which port will the client access?**

Check:

```yaml
port: 80
```

**3. Where will the traffic be forwarded?**

Check:

```yaml
targetPort: 8080
```

Agar ye three questions clear hain, toh aap Kubernetes Service YAML ka major part samajh chuke ho.
