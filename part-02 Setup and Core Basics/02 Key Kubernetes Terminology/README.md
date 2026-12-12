# Kubernetes Terminology

# 1. Introduction

Kubernetes seekhne se pehle uski important terminology samajhna zaroori hai.

Aage Kubernetes mein hum Deployment, ReplicaSet, Service, Node aur doosre resources ke saath kaam karenge.

Agar in terms ka purpose clear hai, toh Kubernetes ko practically samajhna kaafi easy ho jayega.

Is document mein hum Kubernetes ke important concepts ko cover karenge.

---

# 2. Kubernetes Cluster, Control Plane & Worker Nodes

## 2.1 Kubernetes Cluster

**Kubernetes Cluster** complete environment hota hai jahan hamari application run aur manage hoti hai.

Iske andar mainly do parts hote hain:

1. Control Plane
2. Worker Nodes

Example:

Ek company building imagine karo:

- Building = Kubernetes Cluster
- Managers = Control Plane
- Employees = Worker Nodes

Control Plane instructions aur decisions handle karta hai, jabki Worker Nodes par actual application workloads run hote hain.

## 2.2 Node

Node ek machine hoti hai jo Kubernetes cluster ka part hoti hai.

Node do tarah ki ho sakti hai:

- Physical Machine
- Virtual Machine (VM)

Kubernetes mein do important node roles samajhne hain:

### Control Plane Node

- Cluster ko manage karta hai.
- Decide karta hai ki application kis Worker Node par run hogi.
- Cluster ki overall state manage karta hai.

### Worker Node

- Actual application workloads run karta hai.
- Iske andar Pods run hote hain.
- Control Plane ke decisions ko execute karne mein participate karta hai.

**Example:**

Restaurant mein:

- Manager = Control Plane
- Chef = Worker Node

Manager decide karta hai kya banana hai aur kaise manage karna hai. Chef actual food prepare karta hai.

---

## 2.3 Pod

Pod Kubernetes ki **smallest deployable unit** hai.

Important:

Container Kubernetes ki smallest deployable unit nahi hai. Pod hai.

Ek Pod ke andar ho sakte hain:

- One container
- Multiple containers

Normally ek Pod mein ek application container hota hai.

Agar multiple containers ek Pod mein hain, toh woh networking aur storage resources share kar sakte hain.

**Example:**

Pod ko ek house samjho:

- House = Pod
- House ke andar rehne wale log = Containers

Ek hi house mein rehne wale log same address share karte hain. Isi tarah ek Pod ke containers networking context share karte hain.

Kubernetes application ko Pods ke through run karta hai.

---

## 2.4 Namespace

Namespace Kubernetes cluster ke andar logical separation provide karta hai.

Jaise-jaise cluster grow karta hai, resources ko organize karna zaroori ho jata hai.

Example:

Ek apartment building imagine karo:

- First floor = Development
- Second floor = Testing
- Third floor = Production

Sab ek hi building mein hain, lekin logically separated hain.

Isi tarah Kubernetes namespaces resources ko logically organize karte hain.

Common namespaces:

- `default`
- `kube-system`
- `development`
- `production`

Example command:

```bash
kubectl get namespaces
```

**Important:** Namespace logical separation provide karta hai. Yeh apne aap complete security boundary nahi hota.

---

# 3. Workload Resources

## 3.1 Deployment

Deployment Kubernetes ka ek important workload resource hai.

Deployment define karta hai:

- Kaunsi application run karni hai.
- Kitne replicas chahiye.
- Kaunsi application image use hogi.
- Application ka desired configuration kya hoga.

Example:

Agar humein apni application ke 3 Pods run karne hain, toh Deployment mein replicas ki value 3 define kar sakte hain.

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
          image: nginx:latest
          ports:
            - containerPort: 80
```

Agar ek Pod fail ho jata hai, toh Deployment ke through manage hone wala ReplicaSet replacement Pod create karne ki koshish karega.

Deployment ke important features:

### Scaling

Replicas ki count increase ya decrease kar sakte hain.

### Rolling Updates

Application ko gradually new version par update kar sakte hain.

### Rollback

Agar new version mein problem aati hai, toh previous stable revision par rollback kar sakte hain.

---

## 3.2 ReplicaSet

ReplicaSet ensure karta hai ki required number of Pods running rahen.

Example:

Agar desired replicas 3 hain:

```text
Desired Pods = 3

Pod 1 = Running
Pod 2 = Running
Pod 3 = Running
```

Agar Pod 2 fail ho jata hai:

```text
Pod 1 = Running
Pod 2 = Failed
Pod 3 = Running
```

ReplicaSet replacement Pod create karega, taaki desired count maintain rahe.

ReplicaSet ko security guard ki tarah samajh sakte hain jo required employee count maintain karta hai.

### Deployment aur ReplicaSet ka relationship

Deployment directly Pods ko manage karne ke bajaye ReplicaSets manage karta hai.

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
```

Normally hum directly ReplicaSet create karne ke bajaye Deployment use karte hain.

Deployment rolling updates aur rollback jaise features provide karta hai.

---

## 3.4 StatefulSet

StatefulSet stateful applications ko manage karne ke liye use hota hai.

Pehle do terms samjho:

### 3.4.1 Stateless Application

Aisi application jise apna previous request context ya session state maintain karne ki zaroorat nahi hoti.

Example:

- Stateless REST API
- Product listing service

### 3.3.2 Stateful Application

Aisi application jise stable identity, persistent data ya previous state ki zaroorat hoti hai.

Example:

- PostgreSQL
- MySQL
- MongoDB
- Cassandra

### 3.4.3 StatefulSet kya karta hai?

StatefulSet stateful applications ke Pods ko stable identity aur persistent storage ke saath manage karne mein help karta hai.

Example:

```text
postgres-0
postgres-1
postgres-2
```

Har Pod ki stable identity hoti hai.

Pod restart ya reschedule hone par bhi uski identity maintain rehti hai.

StatefulSet ko classroom ke students ki tarah samjho:

Har student ka unique roll number hota hai. Student classroom se bahar jaye ya wapas aaye, uska roll number change nahi hota.

**Use cases:**

- Databases
- Distributed databases
- Stateful distributed systems

---

## 3.5 DaemonSet

DaemonSet ensure karta hai ki har eligible Node par ek Pod run ho.

Example:

Agar cluster mein 3 Worker Nodes hain:

```text
Worker Node 1 -> Monitoring Pod
Worker Node 2 -> Monitoring Pod
Worker Node 3 -> Monitoring Pod
```

Agar ek naya eligible Node cluster mein join karta hai, toh DaemonSet us Node par bhi Pod create kar sakta hai.

Common use cases:

- Monitoring agents
- Logging agents
- Security agents

Example:

Company ke har computer par antivirus install karna.

Isi tarah DaemonSet cluster ke Nodes par required agent run karwata hai.

---

# 4. Networking and Access

## 4.1 Service

Kubernetes mein Pods temporary hote hain.

Pod recreate hone par uska IP address change ho sakta hai.

Ab problem yeh hai:

Agar ek application doosre Pod se communicate kar rahi hai, toh changing Pod IP ko kaise handle karein?

Yahan **Service** ka use hota hai.

Service Pods ke group ke liye stable network endpoint provide karti hai.

Application directly individual Pod IP par depend karne ke bajaye Service ke through communicate kar sakti hai.

Service matching Pods tak traffic route karti hai.

Example:

```text
             Service
                |
       -----------------
       |       |       |
     Pod 1   Pod 2   Pod 3
```

Customer care number ki tarah samjho:

Employees change ho sakte hain, lekin customer care ka number same rehta hai.

## 4.2 ClusterIP

ClusterIP Service ka default type hai.

Iska use cluster ke andar internal communication ke liye hota hai.

```text
Application Pod
       |
       v
ClusterIP Service
       |
       v
Backend Pods
```

External users normally ClusterIP ko directly access nahi kar sakte.

Use case:

- Order Service se Payment Service communication.
- Product Service se Database-related internal application communication.

## 4.3 NodePort

NodePort Service har Node ke ek specific port par application expose karti hai.

External client Node IP aur NodePort ke through application access kar sakta hai.

```text
http://NODE_IP:NODE_PORT
```

Example:

```text
http://192.168.10.30:30080
```

Use cases:

- Learning
- Testing
- Basic external access

NodePort port range default configuration mein 30000–32767 hoti hai.

## 4.4 LoadBalancer

LoadBalancer Service cloud environment mein external load balancer provision karne ke liye use hoti hai.

```text
External Traffic
       |
       v
Cloud Load Balancer
       |
       v
Kubernetes Service
       |
   -----------
   |    |    |
  Pod  Pod  Pod
```

Cloud provider external load balancer create kar sakta hai aur traffic Service ke through backend Pods tak pahunchta hai.

Use case:

Production application ko external users ke liye expose karna.

---

# 4.5 Ingress

Imagine karo hamare paas multiple applications hain:

- User Service
- Product Service
- Payment Service

Har Service ke liye alag LoadBalancer create karna expensive aur difficult ho sakta hai.

Yahan Ingress ka use hota hai.

Ingress incoming HTTP/HTTPS traffic ko routing rules ke according different Kubernetes Services tak direct karta hai.

Example:

```text
             shop.com
                 |
                 v
              Ingress
                 |
       ---------------------
       |         |         |
       v         v         v
   /users    /products  /payment
       |         |         |
       v         v         v
  User Svc  Product Svc Payment Svc
```

Example URLs:

```text
https://shop.com/users
https://shop.com/products
https://shop.com/payment
```

Ingress rules decide karte hain ki incoming request kis Service tak jayegi.

**Important:** Ingress resource routing rules define karta hai. Actual traffic handle karne ke liye Ingress Controller required hota hai.

---

# 5. Configuration and Secrets

## 5.2 ConfigMap

Application ko configuration ki zaroorat hoti hai.

Example:

- Application environment
- Feature flags
- Non-sensitive application settings
- Configuration properties

In values ko directly application code ya container image mein hardcode karne ke bajaye ConfigMap use kar sakte hain.

ConfigMap non-sensitive configuration data store karta hai.

Pod ConfigMap ki values ko:

- Environment variables
- Mounted files

ke through consume kar sakta hai.

Example:

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: shop-config

data:
  APP_ENV: production
  LOG_LEVEL: INFO
```

ConfigMap ko application ki external settings file ki tarah samjho.

---

## 5.2 Secrets

Application ko sensitive information ki bhi zaroorat hoti hai.

Example:

- Database password
- API keys
- Certificates
- Credentials

Sensitive information ko application code mein hardcode nahi karna chahiye.

Kubernetes Secrets sensitive configuration ko store aur Pods tak provide karne ke liye use hote hain.

Example:

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: db-secret

type: Opaque

stringData:
  DB_USERNAME: shop_user
  DB_PASSWORD: change-me
```

Pod Secret ko environment variables ya mounted files ke through consume kar sakta hai.

**Important Security Points:**

- Base64 encoding encryption nahi hoti.
- Secrets ke liye proper RBAC permissions configure karo.
- Encryption at rest enable karna important hai.
- Production credentials ko Git repository mein commit mat karo.

---

# 6. Security and Metadata

## 6.1 RBAC (Role-Based Access Control)

RBAC ka full form hai:

**Role-Based Access Control**

RBAC define karta hai ki cluster mein kaun kya action perform kar sakta hai.

Example:

| User | Permission |
|---|---|
| Developer | Application deploy karna |
| Admin | Cluster manage karna |
| Viewer | Resources dekhna |

Company analogy:

Har employee ko uske role ke according permissions milti hain.

Kubernetes RBAC ke important resources:

- Role
- ClusterRole
- RoleBinding
- ClusterRoleBinding

Basic difference:

**Role:** Ek specific namespace ke andar permissions define karta hai.

**ClusterRole:** Cluster-level ya reusable permissions define karta hai.

**RoleBinding:** Kisi namespace mein Role ya ClusterRole ki permissions user/group/service account ko assign karta hai.

**ClusterRoleBinding:** Cluster level par ClusterRole permissions assign karta hai.

---

# 6.2 Annotations

Annotations Kubernetes objects ke saath additional metadata attach karne ke liye use hoti hain.

Yeh key-value pairs hoti hain.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: shop-pod

  annotations:
    build-version: "1.0.5"
    team: "backend"
    description: "Shop application pod"
```

Annotations mein additional information store kar sakte hain:

- Build information
- Version details
- Deployment notes
- Tool-specific configuration

### Labels vs Annotations

| Labels | Annotations |
|---|---|
| Objects ko identify aur select karne mein use hote hain | Additional metadata store karte hain |
| Selectors ke saath use ho sakte hain | Normally selectors ke liye use nahi hote |
| Resource grouping mein useful | Extra information store karne mein useful |

---

# 7. Important Relationships – Quick Revision

Kubernetes resources ko individually yaad karne ke bajaye unka relationship samajhna important hai.

## Deployment Relationship

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Containers
```

## Service Relationship

```text
Client
  |
  v
Service
  |
  v
Matching Pods
```

## External Traffic Relationship

```text
External User
      |
      v
Ingress / LoadBalancer
      |
      v
Service
      |
      v
Pods
```

## Configuration Relationship

```text
ConfigMap ----\
               \
                v
              Pod
                ^
               /
Secret --------/
```

## Stateful Application

```text
StatefulSet
     |
     v
Stateful Pods
     |
     v
Persistent Storage
```

---

# 8. Interview Questions & Answers

### Q1. What is a Kubernetes Cluster?

A Kubernetes Cluster is a group of machines that work together to run and manage containerized applications.

### Q2. What is a Node?

A Node is a physical or virtual machine that participates in a Kubernetes cluster.

### Q3. What is the smallest deployable unit in Kubernetes?

Pod is the smallest deployable unit in Kubernetes.

### Q4. What is a Namespace?

A Namespace provides logical isolation and organization of resources within a Kubernetes cluster.

### Q5. What is a Deployment?

A Deployment manages application releases and desired Pod replicas. It supports rolling updates and rollbacks.

### Q6. What is a ReplicaSet?

A ReplicaSet ensures that the desired number of Pod replicas are running.

### Q7. What is the difference between Deployment and ReplicaSet?

Deployment manages ReplicaSets and provides rollout and rollback capabilities. ReplicaSet maintains the desired number of Pods.

### Q8. What is a StatefulSet?

StatefulSet manages stateful applications that require stable Pod identities and persistent storage.

### Q9. What is a DaemonSet?

DaemonSet ensures that a Pod runs on every eligible Node.

### Q10. Why do we need a Service?

A Service provides a stable network endpoint for accessing a group of Pods.

### Q11. What is the difference between ClusterIP and NodePort?

ClusterIP provides internal cluster access, whereas NodePort exposes a Service through a port on each Node.

### Q12. What is LoadBalancer Service?

It exposes a Service externally through a load balancer, generally provisioned by a supported cloud provider.

### Q13. What is Ingress?

Ingress defines HTTP/HTTPS routing rules to expose multiple Services through a common entry point. An Ingress Controller implements those rules.

### Q14. What is ConfigMap?

ConfigMap stores non-sensitive application configuration separately from application code.

### Q15. What is Secret?

Secret stores sensitive information such as passwords, tokens and certificates.

### Q16. What is RBAC?

RBAC controls who can perform which actions on Kubernetes resources.

### Q17. What is the difference between Labels and Annotations?

Labels identify and select Kubernetes objects, while annotations store additional metadata.

---

# 9. Quick Revision Table

| Term | Purpose |
|---|---|
| Cluster | Complete Kubernetes environment |
| Node | Physical or virtual machine |
| Control Plane | Cluster management |
| Worker Node | Application workloads run karta hai |
| Pod | Smallest deployable unit |
| Namespace | Logical resource separation |
| Deployment | Application rollout aur replica management |
| ReplicaSet | Desired Pod count maintain karta hai |
| StatefulSet | Stable identity wale stateful workloads |
| DaemonSet | Har eligible Node par Pod |
| Service | Stable networking endpoint |
| ClusterIP | Internal communication |
| NodePort | Node IP + Port se external access |
| LoadBalancer | External load balancer |
| Ingress | HTTP/HTTPS routing rules |
| ConfigMap | Non-sensitive configuration |
| Secret | Sensitive configuration |
| RBAC | Access control |
| Annotation | Additional metadata |

---

# 10. Learning Progress Tracker

- [ ] Kubernetes Cluster
- [ ] Control Plane
- [ ] Worker Node
- [ ] Node
- [ ] Pod
- [ ] Namespace
- [ ] Deployment
- [ ] ReplicaSet
- [ ] StatefulSet
- [ ] DaemonSet
- [ ] Service
- [ ] ClusterIP
- [ ] NodePort
- [ ] LoadBalancer
- [ ] Ingress
- [ ] ConfigMap
- [ ] Secrets
- [ ] RBAC
- [ ] Annotations

---

# 11. Important Takeaways

1. Kubernetes Cluster complete environment hai.
2. Control Plane cluster ko manage karta hai.
3. Worker Nodes application workloads run karte hain.
4. Pod Kubernetes ki smallest deployable unit hai.
5. Deployment ReplicaSet ko manage karta hai.
6. ReplicaSet desired Pod count maintain karta hai.
7. StatefulSet stable identity wale stateful workloads manage karta hai.
8. DaemonSet har eligible Node par Pod run karwata hai.
9. Service Pods ke liye stable network endpoint provide karti hai.
10. Ingress HTTP/HTTPS routing rules define karta hai.
11. ConfigMap non-sensitive configuration store karta hai.
12. Secrets sensitive information store karte hain.
13. RBAC permissions control karta hai.
14. Labels selection ke liye aur Annotations additional metadata ke liye use hote hain.


---

## 📝 Additional Notes

### 1. Explore from Your Terminal

Tum apne terminal se Kubernetes resources aur unki details explore kar sakte ho.

Cluster mein available saare resource types ki list dekhne ke liye:

```bash
kubectl api-resources
```

Kisi particular resource ke fields aur structure ko samajhne ke liye:

```bash
kubectl explain <resource>
```

Example:

```bash
kubectl explain pod
kubectl explain deployment
kubectl explain service
```

### 2. Look Up a Term

Kisi bhi Kubernetes terminology ko detail mein samajhne ke liye neeche di gayi official Kubernetes Glossary refer kar sakte ho.

Is glossary mein short definitions available hain aur tum core Kubernetes terms ko filter bhi kar sakte ho.

## 📖 Official Documentation

Kubernetes ke baare mein aur detail mein seekhne ke liye official documentation refer karo:

- [Kubernetes Glossary](https://kubernetes.io/docs/reference/glossary/)
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)


---

**Next Learning Topic:** Kubernetes Deployment – Practical Implementation

Iske baad hum YAML file ke through Deployment create karenge aur replicas, Pods aur ReplicaSets ko practically observe karenge.
