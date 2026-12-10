# Kubernetes Networking Fundamentals

> **Learning Track:** Kubernetes  
> **Topic:** Networking Fundamentals  
> **Level:** Introduction / Foundation  
> **Goal:** Samajhna ki Kubernetes mein Pods, Services, Nodes aur external users ek-doosre se kaise communicate karte hain.

---

## 1. Kubernetes Networking ki zaroorat kyun hai?

Ab tak humne Kubernetes ke workloads samjhe:

- Pods
- ReplicaSets
- Deployments
- DaemonSets
- Jobs
- CronJobs

Lekin ek important question abhi bhi baaki tha:

**Ek Pod doosre Pod se communicate kaise karta hai? Aur external user Kubernetes application ko access kaise karta hai?**

Isi problem ko solve karne ke liye Kubernetes networking model provide karta hai.

Networking ke do major questions hain:

1. **Connectivity:** Ek application doosri application tak kaise pahunchegi?
2. **Access Control:** Kaun-si application kisse communicate kar sakti hai?

Kubernetes networking in dono problems ko solve karne ke liye multiple components provide karta hai.

---

# 2. Networking ke Basic Fundamentals

Kubernetes networking samajhne se pehle IP address aur port samajhna zaroori hai.

## 2.1 IP Address kya hota hai?

IP address kisi network endpoint ko identify karne ke liye use hota hai.

Example:

```text
10.244.1.10
192.168.1.20
192.168.1.100
```

Isko ek home address ki tarah samajh sakte ho.

Agar kisi building mein parcel deliver karna hai, toh humein building ka address pata hona chahiye.

Similarly, network mein kisi destination tak pahunchne ke liye IP address use hota hai.

## 2.2 Port kya hota hai?

Ek machine par multiple applications run kar sakti hain.

Example:

```text
IP Address: 192.168.1.10

Port 80   → Nginx / HTTP
Port 443  → HTTPS
Port 8080 → Spring Boot Application
Port 5432 → PostgreSQL
```

IP address batata hai destination kahan hai.

Port batata hai us destination par kis application ke endpoint se communicate karna hai.

**Mental Model:**

```text
IP Address = Building Address
Port       = Building ka specific room/door
```

Example:

```text
192.168.1.10:8080
```

Yahan:

- `192.168.1.10` = IP address
- `8080` = Port

> Technical note: Port TCP/UDP transport endpoint ko identify karta hai. Port number akela application ki identity guarantee nahi karta; application us port par listen kar rahi honi chahiye.

## 2.3 Docker Networking se connection

Docker mein hum multiple containers ko ek Docker network par connect kar sakte hain.

Example:

```text
Container A                 Container B
-----------                 -----------
Nginx                       Client
Port 80                     curl
     |                         |
     +------ Docker Network ---+
```

Container B, Container A ko Docker network ke through access kar sakta hai.

Kubernetes bhi container networking provide karta hai, lekin uska scope bahut bada hai:

- Multiple Pods
- Multiple Nodes
- Dynamic Pod creation/deletion
- Service discovery
- External traffic routing
- Network security

Isliye Kubernetes ko cluster-wide networking model ki zaroorat hoti hai.

---

# 3. Pod Networking

Kubernetes mein Pod ko apna IP address milta hai.

Example:

```text
Pod: nginx-pod
IP:  10.244.1.10

Pod: client-pod
IP:  10.244.1.11
```

Conceptually:

```text
+-------------------+       +-------------------+
|    Client Pod     | ----> |     Nginx Pod     |
|                   |       |                   |
| IP: 10.244.1.11   |       | IP: 10.244.1.10   |
+-------------------+       +-------------------+
```

Client Pod, Nginx Pod ko uske IP aur application port ke through access kar sakta hai.

Kubernetes networking model mein normally Pods cluster network par ek-doosre se communicate kar sakte hain, subject to network configuration and policies.

## 3.1 Pod IP permanent kyun nahi hota?

Yeh Kubernetes networking ka sabse important concept hai.

Suppose humare paas teen backend Pods hain:

```text
backend-1 → 10.244.1.10
backend-2 → 10.244.1.11
backend-3 → 10.244.1.12
```

Ab maan lo `backend-2` crash ho gaya.

Kubernetes usko replace kar sakta hai:

```text
backend-1 → 10.244.1.10
backend-2 → DELETED
backend-3 → 10.244.1.12

New Pod:
backend-4 → 10.244.2.15
```

Replacement Pod ko different IP mil sakta hai.

Agar frontend ne purana IP hardcode kiya hua hai, toh communication fail ho sakta hai.

**Important principle:**

> Pods are disposable. Pod IP addresses ko permanent networking identity nahi samajhna chahiye.

Isi problem ko Kubernetes Services solve karti hain.

---

# 4. Kubernetes Service

## 4.1 Service kya hai?

Kubernetes Service Pods ke changing set ko access karne ke liye ek stable networking endpoint provide karti hai.

Example:

```text
             Frontend Pod
                  |
                  |
                  v
           Backend Service
             10.96.0.10
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Pod-1    Pod-2    Pod-3
```

Frontend ko individual Pod IPs remember karne ki zaroorat nahi.

Frontend simply Backend Service ko access karega.

Agar Pod delete hota hai aur replacement aata hai, toh Service matching Pods ke according apne backends/endpoints update kar sakti hai.

## 4.2 Service Labels aur Selectors ka use kaise karti hai?

Service automatically random Pods select nahi karti.

Service selector ke through matching labels wale Pods identify karti hai.

Pod template:

```yaml
metadata:
  labels:
    app: backend
```

Service selector:

```yaml
spec:
  selector:
    app: backend
```

Dono values match honi chahiye.

Conceptually:

```text
Service Selector:
app = backend
       |
       v
+----------------------+
| Matching Pod Labels |
+----------------------+
       |
       +---- backend-1
       |
       +---- backend-2
       |
       +---- backend-3
```

Agar selector aur Pod labels match nahi karte, toh Service ke paas usable backend endpoints nahi honge.

**Yahan labels aur selectors ka real importance samajh aata hai.**

---

# 5. Kubernetes mein IP Address ke Types

Kubernetes networking mein teen important IP concepts milenge.

## 5.1 Pod IP

- Individual Pod ko assign hota hai.
- Pod networking ke liye use hota hai.
- Pod recreate hone par IP change ho sakta hai.

Example:

```text
10.244.1.10
```

## 5.2 ClusterIP

- Service ka stable internal IP address.
- Cluster ke andar se Service access karne ke liye use hota hai.
- Service recreate hone par ClusterIP change ho sakta hai, jab tak same IP preserve karne ki configuration na ho.

Example:

```text
10.96.0.10
```

Default Service type `ClusterIP` hota hai.

## 5.3 Node IP

- Kubernetes Node ki network identity.
- Node ke network interface se associated IP.
- NodePort aur external networking scenarios mein important hota hai.

Example:

```text
192.168.1.20
```

## Comparison

| IP Type | Kiska IP? | Primary Purpose |
|---|---|---|
| Pod IP | Pod | Pod-to-Pod communication |
| ClusterIP | Service | Stable internal access |
| Node IP | Node | Node-level network access |

Mental Model:

```text
Node
 |
 +--- Pod IP
 |
 +--- Pod IP
 |
 +--- Pod IP
 |
 +--- Service ClusterIP
```

Note: Service ClusterIP kisi Node ke andar Pod ki tarah nahi hota. Yeh cluster ke Service networking mechanism ka virtual IP hota hai.

---

# 6. Port vs TargetPort vs ContainerPort

Yeh teen terms initially confusing lag sakti hain.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```

Is example mein:

| Field | Meaning |
|---|---|
| port | Service kis port par traffic accept karegi |
| targetPort | Selected Pod par traffic kis port par forward hoga |
| containerPort | Pod specification mein container ke application port ko document karta hai |

## 6.1 Request flow

```text
Client Pod
    |
    | Request: backend-service:80
    |
    v
Backend Service
    |
    | Forward to targetPort 8080
    |
    v
Backend Pod
    |
    | Application listening on 8080
    |
    v
Spring Boot Application
```

Example:

```text
Service Port = 80
Target Port  = 8080
```

Client Service ke port `80` par request karega.

Service matching Pod ke port `8080` par traffic forward karegi.

## 6.2 ContainerPort kya karta hai?

Deployment mein:

```yaml
containers:
  - name: backend
    image: my-backend:1.0
    ports:
      - name: http
        containerPort: 8080
        protocol: TCP
```

`containerPort` application ko start nahi karta aur na hi khud se external access expose karta hai.

Application ko actual mein port `8080` par listen karna chahiye.

`containerPort` Pod specification mein port information declare karta hai. Service ka `targetPort` isi port ko target kar sakta hai.

**Important:**

ContainerPort declare karna aur Service create karna alag cheezein hain.

---

# 7. Kubernetes DNS aur Service Discovery

Ab ek aur problem imagine karo.

Backend Service ka ClusterIP hai:

```text
10.96.0.10
```

Kya frontend application mein humein yeh IP hardcode karna chahiye?

Generally nahi.

Kubernetes DNS-based Service Discovery provide karta hai.

Hum Service ko uske naam se access kar sakte hain.

Example:

```text
http://backend-service
```

Same namespace ke andar Service ko uske naam se access kiya ja sakta hai.

Fully Qualified Domain Name (FQDN):

```text
backend-service.default.svc.cluster.local
```

Iska breakdown:

```text
backend-service  → Service Name
default          → Namespace
svc              → Service DNS subdomain
cluster.local    → Cluster DNS domain
```

Example architecture:

```text
Frontend Pod
     |
     | http://backend-service
     |
     v
Kubernetes DNS
     |
     | Resolves Service name
     |
     v
Backend Service
     |
     v
Backend Pods
```

**Important principle:**

Application ko individual Pod IP remember nahi karna chahiye. Application ko Service name use karna chahiye.

DNS name resolve hone ke baad Service networking mechanism traffic ko selected Pods tak pahunchata hai.

---

# 8. Hands-On: Pod-to-Pod Communication

Is practical mein hum:

1. Kubernetes cluster start karenge.
2. Nginx Pod create karenge.
3. Pod IP identify karenge.
4. Curl client Pod create karenge.
5. Nginx Pod ko access karenge.
6. Nginx Pod recreate karke IP change observe karenge.

## 8.1 Minikube Start

```bash
minikube start
```

Purpose:

Local Kubernetes cluster start karna.

Cluster status:

```bash
kubectl get nodes
```

## 8.2 Nginx Pod Create

```bash
kubectl run nginx-pod \
  --image=nginx:latest
```

Purpose:

- `kubectl run` = Pod create karna.
- `--image` = Container image specify karna.

Check:

```bash
kubectl get pods -o wide
```

`-o wide` additional information show karta hai, including Pod IP and Node.

Example:

```text
NAME       READY   STATUS    IP
nginx-pod  1/1     Running   10.244.1.10
```

## 8.3 Curl Client Pod Create

```bash
kubectl run curl-pod \
  --image=curlimages/curl:latest \
  -it \
  -- sh
```

Command explanation:

- `curl-pod` = Pod name.
- `--image` = Curl utility wali image.
- `-i` = Standard input open rakho.
- `-t` = Terminal allocate karo.
- `--` = Iske baad container command.
- `sh` = Container ke andar shell open karo.

Ab Curl Pod ke andar se Nginx Pod ko request bhejo:

```bash
curl http://10.244.1.10
```

Yahan `10.244.1.10` ko apne actual Nginx Pod IP se replace karna hai.

Expected response Nginx ka default HTML page hoga.

Isse verify hota hai ki Pod-to-Pod networking work kar rahi hai.

## 8.4 Pod Delete Karo

Shell se exit:

```bash
exit
```

Nginx Pod delete:

```bash
kubectl delete pod nginx-pod
```

Same Pod dobara create karo:

```bash
kubectl run nginx-pod \
  --image=nginx:latest
```

Naya IP check karo:

```bash
kubectl get pods -o wide
```

New Pod ko different IP mil sakta hai.

**Learning:** Direct Pod IP par depend karna reliable service discovery strategy nahi hai.

> Note: Is standalone Pod ko hum manually recreate kar rahe hain. Real applications mein Deployment ya doosra controller desired replicas maintain karta hai.

---

# 9. Hands-On: Deployment aur Service Create Karna

Ab hum direct Pod ki jagah Deployment use karenge.

## 9.1 Deployment YAML

File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
              protocol: TCP
```

### Important fields

| Field | Purpose |
|---|---|
| apiVersion | Kubernetes API group/version |
| kind | Resource type |
| metadata.name | Deployment name |
| replicas | Desired Pod count |
| selector.matchLabels | Pods select karne ka rule |
| template.metadata.labels | Created Pods ke labels |
| containerPort | Container application port declaration |

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

Expected architecture:

```text
Deployment
    |
    v
ReplicaSet
    |
    +------ Pod 1
    |
    +------ Pod 2
    |
    +------ Pod 3
```

## 9.2 Service YAML

File: `service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
```

### Important fields

- `type: ClusterIP`: Internal cluster access.
- `selector.app: nginx`: `app=nginx` labels wale Pods select karo.
- `port: 80`: Service port.
- `targetPort: 80`: Selected Pod ka destination port.

Apply:

```bash
kubectl apply -f service.yaml
```

Check:

```bash
kubectl get services
```

Short form:

```bash
kubectl get svc
```

Detailed information:

```bash
kubectl describe service nginx-service
```

## 9.3 Service Endpoints Verify Karo

```bash
kubectl get endpoints nginx-service
```

Modern Kubernetes mein EndpointSlices inspect karna bhi useful hai:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

Yahan selected Pod IPs aur ports verify kar sakte ho.

Agar Service ke paas endpoints nahi hain, toh sabse pehle selector aur Pod labels match check karo.

## 9.4 Service ke through Request Bhejo

Temporary Curl Pod:

```bash
kubectl run curl-pod \
  --image=curlimages/curl:latest \
  -it \
  --rm \
  -- sh
```

Inside the Pod:

```bash
curl http://nginx-service
```

Yahan hum Pod IP use nahi kar rahe.

Hum Service name use kar rahe hain.

DNS Service name resolve karega aur Service traffic ko selected Pod tak forward karegi.

---

# 10. Service Types: ClusterIP, NodePort, LoadBalancer

Kubernetes Services ke multiple types hote hain.

## 10.1 ClusterIP

- Default Service type.
- Cluster ke andar internal access.
- Backend services aur internal APIs ke liye useful.

```yaml
spec:
  type: ClusterIP
```

## 10.2 NodePort

- Service ko har eligible Node ke IP par ek port ke through expose karta hai.
- Default NodePort range generally `30000-32767` hoti hai.
- External access cluster networking aur firewall configuration par depend karta hai.

```yaml
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080
```

Conceptually:

```text
Client
   |
   v
Node IP : 30080
   |
   v
Service
   |
   v
Pod : 8080
```

## 10.3 LoadBalancer

- Cloud/provider-supported external load balancing infrastructure ke through Service expose kar sakta hai.
- Cloud environment mein external IP ya hostname provision ho sakta hai.
- Local clusters mein additional configuration ki zaroorat ho sakti hai.

```yaml
spec:
  type: LoadBalancer
```

Comparison:

| Type | Access |
|---|---|
| ClusterIP | Internal cluster |
| NodePort | Node IP + NodePort |
| LoadBalancer | External load balancer |

---

# 11. Ingress

Imagine karo humari application mein:

```text
example.com       → Frontend
example.com/api   → Backend
```

Hum HTTP/HTTPS traffic ko hostname aur URL path ke basis par different Services tak route karna chahte hain.

Yahan Ingress ka concept aata hai.

## 11.1 Ingress kya karta hai?

Ingress HTTP/HTTPS traffic ko Kubernetes Services tak route karne ke rules define karta hai.

Example:

```text
                 External User
                       |
                       v
                  Ingress
                       |
              +--------+--------+
              |                 |
              v                 v
       Frontend Service   Backend Service
              |                 |
              v                 v
         Frontend Pods     Backend Pods
```

Example routing:

```text
example.com/      → frontend-service
example.com/api   → backend-service
```

## 11.2 Ingress Resource vs Ingress Controller

Yeh difference bahut important hai.

**Ingress Resource:**

Routing rules define karta hai.

**Ingress Controller:**

Un rules ko implement karke actual traffic routing handle karta hai.

Sirf Ingress YAML create karne se traffic automatically route nahi hota. Cluster mein compatible Ingress Controller installed aur configured hona chahiye.

> Ingress API primarily HTTP/HTTPS routing ke liye hai. Yeh generic TCP/UDP service exposure ka replacement nahi hai.

---

# 12. Network Policies

Ab tak humne discuss kiya ki applications communicate kaise karti hain.

Lekin ek security question bhi hai:

**Kaun-si application ko kis application se communicate karne ki permission honi chahiye?**

Suppose architecture:

```text
Frontend
    |
    v
Backend
    |
    v
Database
```

Expected communication:

- Frontend → Backend: Allowed
- Backend → Database: Allowed
- Frontend → Database: Not allowed

Is requirement ko NetworkPolicy ke through express kar sakte hain.

## 12.1 Network Policy kya hai?

NetworkPolicy Pods ke beech network traffic ko control karne ke rules define karti hai.

Example conceptual flow:

```text
Frontend Pod
     |
     | Allowed
     v
Backend Pod
     |
     | Allowed
     v
Database Pod

Frontend Pod ----------X----------> Database Pod
                  Not Allowed
```

NetworkPolicy ke rules:

- Ingress: Pod ke andar aane wala traffic.
- Egress: Pod se bahar jaane wala traffic.

Important correction:

NetworkPolicy resource define karne se har cluster mein automatically traffic block nahi hota.

Cluster ka CNI/network plugin NetworkPolicy enforcement support karta hona chahiye.

Agar CNI implementation NetworkPolicy enforce nahi karta, toh rules expected effect nahi denge.

---

# 13. Complete Kubernetes Networking Request Flow

Ab saare concepts ko ek architecture mein combine karte hain.

```text
                  External User
                        |
                        v
                 Ingress Controller
                        |
                        v
                  Ingress Rules
                        |
                        v
                 Frontend Service
                        |
                        v
                   Frontend Pod
                        |
                        | DNS: backend-service
                        v
                  Backend Service
                        |
                        v
                   Backend Pod
                        |
                        | DNS: database-service
                        v
                 Database Service
                        |
                        v
                  Database Pod
```

Network Policies decide kar sakti hain ki kaun-se Pods ek-doosre ke saath communicate kar sakte hain.

Service selectors matching Pod labels identify karte hain.

Kubernetes DNS Service names resolve karta hai.

Pod IP actual Pod networking ke liye use hota hai.

Ingress HTTP/HTTPS traffic ko Services tak route karta hai.

**Yahi Kubernetes networking ka basic mental model hai.**

---

# 14. Problem-Based Learning: Kaunsa Component Kab Use Hoga?

| Problem | Kubernetes Component |
|---|---|
| Pod ko doosre Pod se communicate karna hai | Pod Networking |
| Pod IP change ho raha hai | Service |
| Application ko Service ka IP yaad nahi rakhna | Kubernetes DNS |
| Internal stable endpoint chahiye | ClusterIP |
| Node ke IP aur port se access chahiye | NodePort |
| External load balancer se expose karna hai | LoadBalancer |
| HTTP/HTTPS hostname/path routing chahiye | Ingress |
| Pod-to-Pod communication restrict karna hai | NetworkPolicy |

---

# 15. Common Mistakes

## Mistake 1: Pod IP ko permanent samajhna

Wrong:

```text
Backend application → 10.244.1.10
```

Better:

```text
Backend application → backend-service
```

Reason: Pod recreate hone par IP change ho sakta hai.

## Mistake 2: ContainerPort ko external exposure samajhna

```yaml
ports:
  - containerPort: 8080
```

Yeh declaration khud se application ko external network par expose nahi karti.

Service ya kisi appropriate exposure mechanism ki zaroorat hoti hai.

## Mistake 3: Service Selector mismatch

Pod:

```yaml
labels:
  app: backend
```

Service:

```yaml
selector:
  app: frontend
```

Result: Service intended backend Pod ko select nahi karegi.

## Mistake 4: Port aur TargetPort confuse karna

```yaml
ports:
  - port: 80
    targetPort: 8080
```

- `port` = Service ka port.
- `targetPort` = Pod ka destination port.

## Mistake 5: Ingress ko Service ka replacement samajhna

Ingress HTTP/HTTPS routing rules define karta hai.

Service selected Pods ko stable access provide karti hai.

Dono ka role different hai.

## Mistake 6: NetworkPolicy automatically enforce hone ki assumption

NetworkPolicy enforcement CNI support par depend karta hai.

---

# 16. Important Kubernetes Networking Commands

| Command | Purpose |
|---|---|
| `kubectl get pods -o wide` | Pod IP aur Node details |
| `kubectl get svc` | Services list |
| `kubectl describe svc nginx-service` | Service details |
| `kubectl get endpoints nginx-service` | Service endpoints |
| `kubectl get endpointslices` | EndpointSlices list |
| `kubectl get nodes -o wide` | Node IP details |
| `kubectl get ingress` | Ingress resources |
| `kubectl get networkpolicy` | Network Policies |
| `kubectl get pods --show-labels` | Pod labels |
| `kubectl get svc nginx-service -o yaml` | Service YAML |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Recent cluster events |

---

# 17. Production Engineering Perspective

Production environment mein Kubernetes networking configure karte waqt kuch important points consider karne chahiye:

- Application communication ke liye stable Service DNS names use karo.
- Pod IP hardcode mat karo.
- Service selectors aur Pod labels verify karo.
- Service ports aur targetPorts accurately configure karo.
- External traffic exposure carefully design karo.
- Ingress Controller ki availability aur configuration monitor karo.
- NetworkPolicies ke through least-privilege communication enforce karo.
- CNI networking failures ko troubleshoot karna seekho.
- DNS failures aur Service endpoint failures ko separately investigate karo.

## Production troubleshooting sequence

Suppose frontend backend API access nahi kar paa raha.

Investigation:

**Step 1: Backend Pods**

```bash
kubectl get pods -o wide
```

Pods Running aur Ready hain?

**Step 2: Service**

```bash
kubectl get svc
kubectl describe svc backend-service
```

Service correctly configured hai?

**Step 3: Labels and Selectors**

```bash
kubectl get pods --show-labels
```

Service selector aur Pod labels match karte hain?

**Step 4: Endpoints**

```bash
kubectl get endpoints backend-service
```

Kya Service ke paas ready backends hain?

**Step 5: DNS**

Client Pod se:

```bash
nslookup backend-service
```

**Step 6: Application Port**

```bash
curl -v http://backend-service:80
```

Application actual mein expected port par listen kar rahi hai?

**Step 7: Network Policy**

```bash
kubectl get networkpolicy
```

Kya traffic kisi NetworkPolicy ke through block ho raha hai?

**Step 8: CNI / Cluster Networking**

Agar configuration correct hai lekin connectivity fail hai, toh CNI, routing, firewall aur cluster networking implementation investigate karo.

---

# 18. Interview Questions

### Q1. Why do we need Kubernetes Services?

Pods are ephemeral and their IP addresses can change. A Service provides a stable endpoint to access a dynamic set of Pods.

### Q2. What is the difference between Pod IP and ClusterIP?

Pod IP identifies an individual Pod, whereas ClusterIP is the stable virtual IP assigned to a Kubernetes Service for internal cluster access.

### Q3. What is the difference between port and targetPort?

`port` is the port exposed by the Service. `targetPort` is the destination port on the selected Pod.

### Q4. Does containerPort expose a Pod externally?

No. Declaring containerPort does not create an external network endpoint. A Service or another appropriate exposure mechanism is required.

### Q5. How does a Service identify its Pods?

A Service uses label selectors to identify matching Pods.

### Q6. What is Kubernetes DNS?

Kubernetes DNS provides name resolution for cluster resources, especially Services, allowing applications to communicate using Service names instead of hardcoded IP addresses.

### Q7. What is the difference between ClusterIP, NodePort and LoadBalancer?

- ClusterIP: Internal cluster access.
- NodePort: Access through a Node IP and allocated port.
- LoadBalancer: External load balancing integration where supported.

### Q8. What is Ingress?

Ingress defines HTTP/HTTPS routing rules to Kubernetes Services. An Ingress Controller is needed to implement those rules.

### Q9. What is a NetworkPolicy?

NetworkPolicy defines rules controlling ingress and egress traffic for selected Pods, provided the cluster networking implementation enforces those policies.

### Q10. What happens when a Pod behind a Service is deleted?

The Pod is removed from the Service's usable endpoints when its endpoint state is updated. A replacement Pod can be selected if its labels match the Service selector and it becomes ready.

---

# 19. Quick Revision Cheat Sheet

| Concept | Remember This |
|---|---|
| IP Address | Where is the network endpoint? |
| Port | Which transport/application endpoint? |
| Pod IP | Individual Pod address |
| ClusterIP | Stable internal Service address |
| Node IP | Kubernetes Node address |
| Service | Stable access to changing Pods |
| Selector | Selects Pods using labels |
| Port | Service listening port |
| TargetPort | Pod destination port |
| ContainerPort | Container port declaration |
| Kubernetes DNS | Service discovery by name |
| NodePort | Exposes Service through Node port |
| LoadBalancer | External load balancing integration |
| Ingress | HTTP/HTTPS routing rules |
| Ingress Controller | Implements Ingress rules |
| NetworkPolicy | Controls allowed network traffic |

---

# 20. Final Mental Model

Kubernetes networking ko ratne ki zaroorat nahi hai. Request flow samajhna hai.

```text
External User
     |
     v
Ingress / External Exposure
     |
     v
Service
     |
     v
Pod
     |
     v
Container Application
```

Internal application communication:

```text
Frontend Pod
     |
     | backend-service
     v
Backend Service
     |
     v
Backend Pods
```

Security:

```text
NetworkPolicy
     |
     v
Controls Allowed Communication
```

### Workload aur Networking ka Connection

| Kubernetes Resource | Responsibility |
|---|---|
| Deployment | Application Pods maintain karna |
| ReplicaSet | Desired Pod replicas maintain karna |
| Service | Pods ko stable network endpoint dena |
| DNS | Service ko name se discover karna |
| Ingress | HTTP/HTTPS routing |
| NetworkPolicy | Network communication control karna |

**Golden Rule:**

> Pod IP temporary ho sakta hai, lekin application communication ke liye Service DNS name ko stable abstraction ki tarah use karna chahiye.

---

## Learning Checklist

- [ ] IP Address vs Port
- [ ] Pod Networking
- [ ] Pod IP dynamic kyun hota hai
- [ ] Kubernetes Service
- [ ] Labels and Selectors
- [ ] Pod IP vs ClusterIP vs Node IP
- [ ] Port vs TargetPort vs ContainerPort
- [ ] Kubernetes DNS
- [ ] Pod-to-Pod communication practical
- [ ] Deployment + Service YAML practical
- [ ] ClusterIP / NodePort / LoadBalancer
- [ ] Ingress and Ingress Controller
- [ ] NetworkPolicy fundamentals
- [ ] Networking troubleshooting commands

**Topic Status:** Fundamentals Notes Completed

**Next learning sequence:** Service Deep Dive → ClusterIP → NodePort → LoadBalancer → Ingress → NetworkPolicy → Kubernetes DNS troubleshooting.
