# Kubernetes Architecture – Complete Notes

## 1. Introduction

Kubernetes Architecture samajhna Kubernetes learning ka sabse important part hai.

Kubernetes internally multiple components ke saath kaam karta hai. Har component ki apni responsibility hoti hai aur sab milkar complete Kubernetes Cluster manage karte hain.

Kubernetes Architecture ko mainly 2 parts mein divide kiya jata hai:

1. Control Plane (Master Node)
2. Worker Nodes (Data Plane)

Control Plane cluster ko manage karta hai, jabki Worker Nodes par actual application workloads run hote hain.

---

## 2. Kubernetes Cluster

### Cluster kya hota hai?

Kubernetes Cluster multiple machines ka group hota hai jo milkar containerized applications ko run aur manage karta hai.

In machines ko Nodes kaha jata hai.

Ek Kubernetes Cluster mein mainly do types ke Nodes hote hain:

- Control Plane Node
- Worker Node

### Control Plane Node

Control Plane ko Kubernetes ka brain bhi kaha jata hai.

Iski responsibility:
- Cluster manage karna.
- Cluster ki health monitor karna.
- Workloads schedule karna.
- Desired State maintain karna.
- Cluster ke components ko coordinate karna.

### Worker Node

Worker Node wo machine hoti hai jahan actual application workloads run hote hain.

Iski responsibilities:
- Pods run karna.
- Containers execute karna.
- Application workloads manage karna.
- Network communication support karna.

### Cluster Structure

```text
             Kubernetes Cluster
                     |
          +----------+----------+
          |                     |
     Control Plane         Worker Nodes
          |                     |
    Cluster Management    Application Workloads
```

**Important:** Ek cluster mein multiple Control Plane aur multiple Worker Nodes ho sakte hain.

---

## 3. Control Plane Components

Control Plane ke 4 important components hain:

1. API Server
2. etcd
3. Scheduler
4. Controller Manager

In sabki responsibilities alag-alag hain.

---

## 4. API Server – Entry Point of Kubernetes

### API Server kya hai?

API Server Kubernetes Cluster ka front door ya entry point hai.

Jab koi client Kubernetes Cluster ke saath communicate karta hai, toh request API Server ke through process hoti hai.

Client Kubernetes ke saath mainly do tarikon se interact kar sakta hai:

- CLI
- Graphical Interface

Hum mostly CLI ke liye kubectl use karenge.

### Example

```bash
kubectl get pods
kubectl get nodes
kubectl get deployments
```

Jab hum ye commands execute karte hain, toh kubectl API Server ko request bhejta hai.

API Server ki responsibilities:

1. Client se request receive karna.
2. Authentication check karna.
3. Authorization check karna.
4. Request validate karna.
5. Request process karna.
6. Cluster ke doosre components ke saath communication coordinate karna.

### Hotel Analogy

API Server ko hotel ke Receptionist ki tarah samjho.

Jab koi guest hotel mein aata hai:

- Receptionist request receive karta hai.
- Guest ki identity aur permissions verify karta hai.
- Request ko appropriate department tak pahunchata hai.

Similarly, API Server Kubernetes mein requests receive aur process karta hai.

### Important Points

- API Server Kubernetes ka entry point hai.
- kubectl API Server ke through communicate karta hai.
- Ye Kubernetes components ke beech API-based communication ka central point hai.
- API Server ke bina normal cluster management operations possible nahi honge.

---

## 5. etcd – Database and Memory of Kubernetes

### etcd kya hai?

etcd ek distributed Key-Value Database hai jo Kubernetes Cluster ka important data store karta hai.

Ismein cluster ki configuration aur state information store hoti hai.

Example:

- Pod information.
- Node information.
- Deployment configuration.
- ConfigMaps.
- Secrets.
- Cluster state.

### Key-Value Structure

etcd data ko Key-Value format mein store karta hai.

Example:

```text
Key: /cluster/pods/pod-1
Value: Pod information

Key: /cluster/nodes/node-1
Value: Node information

Key: /cluster/config
Value: Cluster configuration
```

Ye sirf samajhne ke liye simplified example hai.

### etcd ki Importance

etcd ko Kubernetes ka source of truth kaha jata hai.

Ismein cluster ki desired configuration aur state information store hoti hai.

Agar etcd ka data lose ho jaye, toh cluster ki stored state ko recover karna difficult ho sakta hai.

Isliye Production Environment mein etcd backups bahut important hote hain.

### Hotel Analogy

etcd ko hotel ke central database ki tarah samjho.

Hotel database mein information hoti hai:

- Kaunsa room occupied hai.
- Kaunsa room vacant hai.
- Guest details.
- Room reservation.
- Room status.

Similarly etcd Kubernetes Cluster ki important information store karta hai.

### Important Points

- etcd distributed Key-Value Database hai.
- Cluster state store karta hai.
- Kubernetes ka source of truth hai.
- Production mein etcd backup important hai.

---

## 6. Scheduler – Pod Placement Decision Maker

### Scheduler kya hai?

Kubernetes Scheduler decide karta hai ki newly created Pod ko kis Worker Node par run karna chahiye.

Maan lo hamare cluster mein 3 Worker Nodes hain.

```text
Worker Node 1
Worker Node 2
Worker Node 3
```

Ab ek naya Pod create karna hai.

Scheduler suitable Node select karega jahan Pod ko schedule kiya ja sake.

### Scheduler kin factors ko consider karta hai?

- Available CPU.
- Available Memory.
- Node Health.
- Resource Requests.
- Scheduling Constraints.
- Node Affinity.
- Taints and Tolerations.

### Hotel Analogy

Scheduler ko Hotel Room Allocator ki tarah samjho.

Jab koi guest room maangta hai:

- Room availability check hoti hai.
- Guest ki requirements check hoti hain.
- Suitable room allocate hota hai.

Similarly Scheduler suitable Worker Node select karta hai.

### Important Points

- Scheduler Pod placement decide karta hai.
- Ye khud containers run nahi karta.
- Ye suitable Worker Node select karta hai.
- Actual execution Worker Node par hota hai.

---

## 7. Controller Manager – Desired State Management

### Controller Manager kya hai?

Controller Manager Control Plane ka important component hai.

Ismein multiple controllers run karte hain jo cluster ki actual state ko desired state ke saath match karne ki koshish karte hain.

### Example

Maan lo humne declare kiya:

```yaml
spec:
  replicas: 3
```

Iska matlab humein application ke 3 replicas chahiye.

Ab maan lo:

```text
Desired Replicas = 3
Actual Replicas  = 2
```

Kisi reason se ek Pod fail ho gaya.

Controller system mismatch detect karta hai aur missing replica create karne ki koshish karta hai.

Eventually:

```text
Desired Replicas = 3
Actual Replicas  = 3
```

Is process ko Self-Healing kehte hain.

### Controller Manager ki Responsibilities

- Cluster state monitor karna.
- Desired aur Actual State reconcile karna.
- Node Controller run karna.
- ReplicaSet Controller run karna.
- Required corrective actions lena.

### Hotel Analogy

Controller Manager ko hotel ke Supervisor ki tarah samjho.

Maan lo hotel mein 3 housekeeping employees required hain, lekin abhi sirf 2 available hain.

Supervisor ensure karega ki required staff available ho.

Similarly Kubernetes controllers desired replica count maintain karne ki koshish karte hain.

### Important Points

- Controller Manager multiple controllers run karta hai.
- Desired State maintain karne mein help karta hai.
- Failed Pods ke replacement mein controllers important role play karte hain.
- Self-Healing Kubernetes ki important capability hai.

---

## 8. Worker Node Components

Worker Node par actual application workloads run hote hain.

Video mein 3 important components explain kiye gaye hain:

1. Kubelet
2. kube-proxy
3. Container Runtime

Inke alawa Worker Node par Pods bhi run hote hain.

---

## 9. Kubelet – Kubernetes Node Agent

### Kubelet kya hai?

Kubelet ek Node Agent hai jo har Worker Node par run karta hai.

Iski responsibility hai ensure karna ki assigned Pods aur unke containers properly run ho rahe hain.

### Kubelet ki Responsibilities

1. API Server se Pod specifications aur instructions observe karna.
2. Container Runtime ke saath communicate karna.
3. Required containers start karwana.
4. Container health monitor karna.
5. Node aur Pod status report karna.
6. Control Plane ko status information provide karna.

### Kubelet ka Working Flow

```text
Control Plane
      |
   API Server
      |
    Kubelet
      |
Container Runtime
      |
    Container
```

### Hotel Analogy

Kubelet ko Hotel ke Floor Manager ki tarah samjho.

Har floor par ek Floor Manager hota hai jo ensure karta hai:

- Rooms properly maintained hain.
- Services properly work kar rahi hain.
- Guests ko required facilities mil rahi hain.

Similarly Kubelet Worker Node par Pods aur containers ko manage karta hai.

### Important Points

- Kubelet har Worker Node par run karta hai.
- Ye Kubernetes Node Agent hai.
- Container Runtime ke saath communicate karta hai.
- Pod status aur Node status report karta hai.

---

## 10. kube-proxy – Kubernetes Networking

### kube-proxy kya hai?

kube-proxy Kubernetes ke Service Networking mein important role play karta hai.

Ye networking rules manage karta hai jinke through traffic appropriate Pod endpoints tak pahunchta hai.

### Responsibilities

- Service networking.
- Traffic forwarding.
- Service-based load distribution.
- Networking rules maintain karna.

kube-proxy networking rules implement karne ke liye iptables ya IPVS jaise mechanisms use kar sakta hai.

### Example

Maan lo hamare paas 3 application Pods hain:

```text
             Kubernetes Service
                      |
           +----------+----------+
           |          |          |
         Pod 1      Pod 2      Pod 3
```

Client Service ko access karta hai.

Service ke available endpoints mein traffic distribute ho sakta hai.

### Hotel Analogy

kube-proxy ko Hotel Navigation System ki tarah samjho.

Jab kisi guest ko particular room ya service tak pahunchna hota hai, toh navigation system usse correct destination tak guide karta hai.

Similarly kube-proxy Service traffic ko appropriate Pod endpoints tak route karne ke liye networking rules manage karta hai.

### Important Points

- kube-proxy Service Networking implement karne mein help karta hai.
- Ye traffic forwarding rules manage karta hai.
- iptables aur IPVS use kar sakta hai.
- Har Kubernetes cluster mein kube-proxy ka use mandatory nahi hai; kuch networking implementations alternatives provide karte hain.

---

## 11. Container Runtime

### Container Runtime kya hai?

Container Runtime wo software hai jo containers ko actually execute karta hai.

Kubernetes ko containers run karne ke liye Container Runtime ki zaroorat hoti hai.

Examples:

- containerd
- CRI-O

Kubernetes Kubelet ke through Container Runtime ke saath communicate karta hai.

### Working Flow

```text
API Server
    |
  Kubelet
    |
Container Runtime
    |
  Container
```

### Important Points

- Container Runtime containers execute karta hai.
- Kubelet Runtime ke saath communicate karta hai.
- containerd aur CRI-O common container runtimes hain.
- Docker Engine specifically required nahi hai.

---

## 12. Kubernetes Architecture – Complete Diagram

![Kubernetes_Architecture](../images/K8s\Architescture.png)

Actual Kubernetes architecture mein multiple Worker Nodes ho sakte hain aur Control Plane components bhi highly available configuration mein multiple instances par run ho sakte hain.

---

## 13. How Kubernetes Components Work Together

Ab samajhte hain ki jab hum Kubernetes mein application deploy karte hain toh internally kya hota hai.

### Step-by-Step Workflow

**Step 1: Client Request**

User kubectl command execute karta hai.

```bash
kubectl apply -f deployment.yaml
```

kubectl API Server ko request bhejta hai.

**Step 2: API Server**

API Server:
- Request receive karta hai.
- Authentication aur Authorization check karta hai.
- Configuration validate karta hai.
- Request process karta hai.

**Step 3: etcd**

API Server accepted configuration ko etcd mein persist karta hai.

etcd cluster ki desired configuration aur state information store karta hai.

**Step 4: Scheduler**

Agar Deployment ke through naye Pods create hone hain, toh Scheduler un Pods ke liye suitable Worker Nodes select karta hai.

**Step 5: Controller Manager**

Controllers continuously desired aur actual state compare karte hain.

Agar required replicas missing hain, toh controllers unhe create karne ki process initiate karte hain.

**Step 6: Kubelet**

Selected Worker Node ka Kubelet API Server se Pod specification observe karta hai.

**Step 7: Container Runtime**

Kubelet Container Runtime ke through required containers start karwata hai.

**Step 8: kube-proxy**

Service networking ke rules ke according traffic appropriate Pod endpoints tak pahunchta hai.

### Complete Workflow

```text
User
 |
 | kubectl apply
 |
 v
API Server
 |
 | Validate Request
 |
 v
etcd
 |
 | Store Desired Configuration
 |
 v
Controller Manager
 |
 | Ensure Required Pods
 |
 v
Scheduler
 |
 | Select Worker Node
 |
 v
Worker Node
 |
 v
Kubelet
 |
 v
Container Runtime
 |
 v
Pod
 |
 v
Application Container

Service Traffic
      |
      v
  kube-proxy
      |
      v
 Available Pod Endpoints
```

**Note:** Ye conceptual workflow hai. Kubernetes ke internal controllers aur API interactions continuously aur asynchronously work karte hain. Har operation ek strict linear sequence mein execute nahi hota.

---

## 14. Hotel Analogy – Complete Kubernetes Architecture

Kubernetes Architecture ko samajhne ke liye complete Hotel example use karte hain.

Maan lo ek bada Hotel hai.

Hotel mein:
- Receptionist.
- Database.
- Room Allocator.
- Supervisor.
- Floor Managers.
- Navigation System.
- Rooms.

Sabki alag responsibility hai.

### Component Mapping

| Hotel Component | Kubernetes Component |
|---|---|
| Complete Hotel | Kubernetes Cluster |
| Management Office | Control Plane |
| Hotel Floors | Worker Nodes |
| Receptionist | API Server |
| Hotel Database | etcd |
| Room Allocator | Scheduler |
| Supervisor | Controller Manager |
| Floor Manager | Kubelet |
| Navigation System | kube-proxy |
| Actual Room | Pod |
| Room Services / Execution | Container Runtime |

### Complete Example

Maan lo ek guest hotel mein room book karna chahta hai.

1. Guest Receptionist ke paas jata hai.
2. Receptionist request receive karta hai.
3. Database mein availability check hoti hai.
4. Room Allocator suitable room select karta hai.
5. Supervisor ensure karta hai ki required facilities available hain.
6. Floor Manager room prepare karta hai.
7. Navigation System guest ko correct room tak pahunchata hai.

Similarly Kubernetes ke components milkar application deployment aur management handle karte hain.

---

## 15. Important Interview Questions

### Q1. What is Kubernetes Cluster?

Kubernetes Cluster multiple Nodes ka group hai jo containerized applications ko deploy aur manage karta hai.

### Q2. What are the main components of Kubernetes Architecture?

Kubernetes Architecture ke do major parts hain:

1. Control Plane
2. Worker Nodes

Control Plane mein API Server, etcd, Scheduler aur Controller Manager hote hain.

Worker Nodes par Kubelet, kube-proxy, Container Runtime aur Pods hote hain.

### Q3. What is API Server?

API Server Kubernetes ka central communication component hai jo cluster ki API requests receive, authenticate, authorize aur validate karta hai.

### Q4. What is etcd?

etcd ek distributed Key-Value Database hai jo Kubernetes Cluster ki configuration aur state information store karta hai.

### Q5. What is Kubernetes Scheduler?

Scheduler newly created Pods ke liye suitable Worker Node select karta hai based on available resources aur scheduling constraints.

### Q6. What is Controller Manager?

Controller Manager multiple controllers run karta hai jo actual cluster state ko desired state ke saath reconcile karte hain.

### Q7. What is Kubelet?

Kubelet ek Node Agent hai jo har Worker Node par run karta hai aur ensure karta hai ki assigned Pods aur containers properly execute ho rahe hain.

### Q8. What is kube-proxy?

kube-proxy Kubernetes Service Networking ke liye networking rules implement karta hai aur traffic forwarding mein help karta hai.

### Q9. What is Container Runtime?

Container Runtime wo software hai jo containers ko actually execute karta hai. Examples: containerd aur CRI-O.

### Q10. What happens when a Pod fails?

Agar Pod kisi Deployment ke through manage ho raha hai, toh ReplicaSet Controller desired replica count aur actual replica count compare karta hai.

Agar koi replica missing hai, toh replacement Pod create kiya jata hai.

### Q11. What is the difference between Scheduler and Kubelet?

Scheduler decide karta hai ki Pod kis Worker Node par run hoga.

Kubelet selected Worker Node par Pod ko run karwane ke liye Container Runtime ke saath communicate karta hai.

### Q12. Why is etcd backup important?

etcd mein cluster ki important configuration aur state information store hoti hai. Isliye etcd backup cluster recovery ke liye important hai.

---

## 16. Quick Revision Table

| Component | Main Responsibility |
|---|---|
| API Server | Cluster communication aur API requests |
| etcd | Cluster state aur configuration store karna |
| Scheduler | Pod ke liye suitable Node select karna |
| Controller Manager | Desired State maintain karna |
| Kubelet | Worker Node par Pods manage karna |
| kube-proxy | Service Networking aur traffic forwarding |
| Container Runtime | Containers execute karna |

---

## 17. Learning Progress Tracker

- [x] Kubernetes Cluster
- [x] Control Plane
- [x] Worker Nodes
- [x] API Server
- [x] etcd
- [x] Scheduler
- [x] Controller Manager
- [x] Kubelet
- [x] kube-proxy
- [x] Container Runtime
- [x] Complete Architecture Workflow
- [x] Hotel Analogy
- [x] Interview Questions

---

## 18. Final Takeaway

Kubernetes Architecture ko samajhne ka sabse easy tareeka hai har component ki responsibility clear rakhna.

- **API Server:** Communication handle karta hai.
- **etcd:** Cluster information store karta hai.
- **Scheduler:** Pod placement decide karta hai.
- **Controller Manager:** Desired State maintain karta hai.
- **Kubelet:** Worker Node par Pods manage karta hai.
- **kube-proxy:** Service Networking handle karta hai.
- **Container Runtime:** Containers execute karta hai.

### One-Line Summary

Kubernetes Control Plane cluster ko manage karta hai aur Worker Nodes actual application workloads run karte hain.

**Architecture samajh aa gayi toh Kubernetes ke internal working concepts samajhna kaafi easy ho jayega.**
