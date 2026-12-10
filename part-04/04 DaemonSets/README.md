# Kubernetes Deployments, ReplicaSets & DaemonSets

## 1. Kubernetes Controllers ka Core Concept

Kubernetes ka fundamental working pattern hai:

**Desired State vs Actual State + Reconciliation Loop**

Example:

- Desired state: Application ke 3 Pods running hone chahiye.
- Actual state: Cluster mein sirf 2 Pods running hain.
- Controller: Difference detect karega aur missing Pod create karne ki koshish karega.
- Result: Actual state ko desired state ke paas lekar aayega.

Ye process continuously background mein chalta rehta hai. Isko **Reconciliation Loop** kehte hain.

### Important mental model

Kubernetes mein controllers resources ko continuously observe karte hain aur desired state maintain karte hain.

| Controller | Responsibility |
|---|---|
| ReplicaSet | Required number of Pods maintain karna |
| Deployment | ReplicaSets manage karna, updates aur rollbacks |
| DaemonSet | Har eligible node par ek Pod ensure karna |

---

# Part 1 — Deployment and ReplicaSet

## 2. Kubernetes Ownership Hierarchy

Kubernetes Deployment directly Pods create nahi karta.

Actual hierarchy:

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

### Responsibilities

**Deployment**
- Application ka desired configuration manage karta hai.
- ReplicaSets create aur manage karta hai.
- Rolling updates support karta hai.
- Rollback support karta hai.
- Revision history maintain karta hai.

**ReplicaSet**
- Desired Pod count maintain karta hai.
- Missing Pod ko recreate karta hai.
- Scaling handle karta hai.

**Pod**
- Application containers run karta hai.

### Restaurant analogy

| Kubernetes | Restaurant |
|---|---|
| Pod | Chef |
| ReplicaSet | Restaurant Manager |
| Deployment | Restaurant Owner |

Restaurant owner manager ko manage karta hai. Manager ensure karta hai ki required number of chefs available hon.

Similarly, Deployment ReplicaSet ko manage karta hai aur ReplicaSet Pods ko manage karta hai.

---

## 3. Deployment YAML Manifest

Example:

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
          image: nginx:1.28
          ports:
            - containerPort: 80
```

### Important fields

| Field | Meaning |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata.name | Deployment ka naam |
| spec.replicas | Required Pod count |
| selector.matchLabels | Kaunse Pods ko manage karna hai |
| template | New Pods banane ka template |
| containers | Container configuration |
| image | Container image |
| containerPort | Container ka application port |

**Important:** `selector.matchLabels` aur `template.metadata.labels` match hone chahiye.

---

## 4. Deployment Create Karna

```bash
kubectl apply -f deployment.yaml
```

Manifest ko cluster mein create ya update karta hai.

Resources verify karo:

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

Short commands:

```bash
kubectl get deploy
kubectl get rs
kubectl get po
```

### Expected hierarchy

```text
nginx-deployment
    |
    v
nginx-deployment-<hash>
    |
    +---- nginx-deployment-<hash>-<suffix>
    +---- nginx-deployment-<hash>-<suffix>
    +---- nginx-deployment-<hash>-<suffix>
```

Deployment ek ReplicaSet create karega aur ReplicaSet 3 Pods create karega.

Detailed information:

```bash
kubectl describe deployment nginx-deployment
kubectl describe rs <replicaset-name>
kubectl describe pod <pod-name>
```

Kubernetes mein `ownerReferences` ke through ownership relationship maintain hota hai.

- Deployment owns ReplicaSet.
- ReplicaSet owns Pods.

Agar Deployment delete karte hain, normal cascading deletion mein uske owned ReplicaSets aur Pods bhi delete ho jaate hain.

---

## 5. Scaling Deployment

Agar application ko 3 se 5 replicas par scale karna hai:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Verify:

```bash
kubectl get pods
kubectl get deployment
```

Scale down:

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

Deployment desired replica count update karega. ReplicaSet actual Pods ki count adjust karega.

**Important:** Deployment aur ReplicaSet dono scale ho sakte hain, lekin normal application management mein Deployment ko scale karna preferred hai.

---

## 6. Self-Healing Mechanism

Suppose 3 Pods running hain aur hum manually ek Pod delete kar dete hain:

```bash
kubectl get pods
kubectl delete pod <pod-name>
```

Ab actual state:

```text
Desired Pods = 3
Actual Pods  = 2
```

ReplicaSet detect karega ki ek Pod missing hai aur replacement Pod create karega.

Verify:

```bash
kubectl get pods -w
```

`-w` ka matlab watch hai. Command resource changes continuously display karegi.

**Important distinction:** Deployment directly replacement Pod create nahi karta. ReplicaSet reconciliation loop ke through Pod recreate karta hai.

---

## 7. Rolling Updates

Production mein application update karte waqt saare old Pods ek saath terminate karna risky hai.

Rolling Update mein:

1. Deployment new ReplicaSet create karta hai.
2. New ReplicaSet gradually scale up hota hai.
3. Old ReplicaSet gradually scale down hota hai.
4. New version ke Pods available hone par rollout complete hota hai.

Example:

Current image:

```text
nginx:1.27
```

New image:

```text
nginx:1.28
```

Update command:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

Command structure:

```bash
kubectl set image deployment/<deployment-name> <container-name>=<image>:<tag>
```

Yahan:
- `nginx-deployment` = Deployment name
- `nginx` = Container name
- `nginx:1.28` = New image

Rollout status:

```bash
kubectl rollout status deployment/nginx-deployment
```

ReplicaSets check:

```bash
kubectl get rs
```

Pods check:

```bash
kubectl get pods -o wide
```

### Important: Rolling Update zero-downtime guarantee nahi hai

Rolling Update availability maintain karne mein help karta hai, lekin zero downtime automatically guarantee nahi karta.

Production mein ye cheezein important hain:

- Readiness probes correctly configured hon.
- `maxSurge` aur `maxUnavailable` suitable hon.
- Application startup time consider kiya gaya ho.
- Sufficient cluster capacity available ho.
- Graceful shutdown configured ho.
- Old aur new application versions compatible hon.
- Database migrations backward-compatible hon.

Service normally ready Pods ko hi traffic ke liye eligible endpoints mein rakhti hai.

---

## 8. Rolling Update Strategy

Deployment mein rolling update strategy configure kar sakte hain:

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

### maxSurge

Desired replica count se kitne additional Pods temporarily create kiye ja sakte hain.

Example:

```yaml
replicas: 3
maxSurge: 1
```

Rollout ke time maximum 4 Pods temporarily ho sakte hain.

### maxUnavailable

Rollout ke time desired count ke comparison mein maximum kitne Pods unavailable ho sakte hain.

```yaml
maxUnavailable: 0
```

Iska purpose rollout ke dauraan available replica count ko desired count se neeche nahi jaane dena hai.

Note: Ye settings availability ko improve karti hain, lekin application ya infrastructure ki har failure condition mein zero downtime guarantee nahi karti.

---

## 9. Rollback

Suppose new application version deploy karne ke baad issue aa gaya.

Previous Deployment revision par return karne ke liye:

```bash
kubectl rollout undo deployment/nginx-deployment
```

Rollout status:

```bash
kubectl rollout status deployment/nginx-deployment
```

### Rollout history

```bash
kubectl rollout history deployment/nginx-deployment
```

Specific revision par rollback:

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

Deployment previous Pod template ko restore karta hai aur appropriate ReplicaSets ko scale karta hai.

### Revision History

Deployment previous revisions ki history maintain karta hai.

Is setting se retained old ReplicaSets ki limit control kar sakte hain:

```yaml
spec:
  revisionHistoryLimit: 10
```

### Important production warning

`kubectl rollout undo` live Kubernetes cluster ki state update karta hai.

Agar project GitOps ya declarative Git-based deployment use karta hai, toh Git repository mein bhi incorrect configuration revert karni chahiye. Warna next reconciliation mein bad configuration dobara apply ho sakti hai.

Rollback automatically database migrations, data changes ya external side effects undo nahi karta.

---

## 10. Pod vs ReplicaSet vs Deployment

| Feature | Pod | ReplicaSet | Deployment |
|---|---|---|---|
| Container run | Yes | Pods ke through | Pods ke through |
| Desired Pod count | No | Yes | Yes, ReplicaSet ke through |
| Self-healing | No controller-level guarantee | Yes | Yes, ReplicaSet ke through |
| Scaling | No | Yes | Yes |
| Rolling updates | No | No convenient rollout management | Yes |
| Rollback history | No | No Deployment-style history | Yes |
| Revision management | No | No | Yes |

**Production recommendation:** Stateless applications ke liye generally Deployment use karte hain. StatefulSets, DaemonSets aur Jobs different workload requirements solve karte hain.

---

# Part 2 — DaemonSet

## 11. DaemonSet Kya Hai?

DaemonSet Kubernetes controller hai jo har **eligible node** par ek Pod ensure karta hai.

Example:

Suppose cluster mein 3 eligible worker nodes hain:

```text
Node-1
Node-2
Node-3
```

DaemonSet ensure karega:

```text
Node-1 ---> DaemonSet Pod
Node-2 ---> DaemonSet Pod
Node-3 ---> DaemonSet Pod
```

Agar cluster mein ek naya eligible node join hota hai, DaemonSet automatically us node par bhi Pod schedule karne ki koshish karega.

### Important

DaemonSet mein hum normally `replicas` define nahi karte.

Kyun?

Kyunki Pod count kisi manually configured replica number se control nahi hota. Ye eligible nodes ki count aur scheduling constraints par depend karta hai.

**DaemonSet ka mental model: One Pod per eligible node.**

---

## 12. Deployment vs DaemonSet

| Feature | Deployment | DaemonSet |
|---|---|---|
| Pod count | `replicas` se controlled | Eligible nodes se determined |
| New node join | Automatically extra Pod nahi | Eligible node par Pod schedule hota hai |
| Primary purpose | Application replicas | Node-level services |
| Typical use | APIs, microservices, web apps | Logging, monitoring, networking agents |
| Scaling | Replicas change karke | Eligible nodes change hone se |
| Pod placement | Scheduler ke rules ke according | Har eligible node par one Pod ensure karna |

### Example

Deployment:

```text
replicas: 3

Node-1: 2 Pods
Node-2: 1 Pod
Node-3: 0 Pods
```

DaemonSet:

```text
Node-1: 1 Pod
Node-2: 1 Pod
Node-3: 1 Pod
```

Deployment replica count maintain karta hai.

DaemonSet node coverage maintain karta hai.

**Correction:** DaemonSet literally har cluster node par Pod chalaye, ye zaroori nahi. Node selectors, affinity, taints aur tolerations ki wajah se kuch nodes eligible nahi ho sakte.

---

## 13. DaemonSet Kab Use Karte Hain?

DaemonSet tab useful hai jab koi service ya agent har node par locally run hona zaroori ho.

Major production use cases:

1. Log collection
2. Node-level monitoring
3. Container networking
4. Security agents
5. Storage-related node agents

---

## 14. Use Case 1 — Log Collection

Suppose production Kubernetes cluster mein 50 worker nodes hain.

Har node par:
- Application logs
- Container logs
- System logs
- Error logs

generate ho rahe hain.

Agar manually har machine par log collector install karenge toh configuration maintain karna difficult hoga.

Solution: **DaemonSet**

Example log collection agents:

- Fluent Bit
- Fluentd

### Architecture

```text
Node-1                  Node-2                  Node-3
  |                       |                       |
  v                       v                       v
Fluent Bit              Fluent Bit              Fluent Bit
  |                       |                       |
  +-----------------------+-----------------------+
                          |
                          v
                 Centralized Logging
                          |
                 +--------+--------+
                 |        |        |
               Loki   Elasticsearch  Other Backend
```

Har node par Fluent Bit Pod run karega.

Ye local node ke container/system logs read karega aur centralized logging backend ko forward karega.

### HostPath

Log collector ko node ke local log directories access karne ki zaroorat ho sakti hai.

Iske liye `hostPath` volume use kiya ja sakta hai.

Conceptual example:

```yaml
volumes:
  - name: varlog
    hostPath:
      path: /var/log
      type: Directory
```

Container mein volume mount karke agent host ke logs read kar sakta hai.

**Security note:** `hostPath` powerful access deta hai. Production mein sirf required paths mount karo aur agent ko minimum required permissions do.

---

## 15. Use Case 2 — Node-Level Monitoring

Kubernetes cluster ki har node ke metrics collect karne hote hain:

- CPU usage
- Memory usage
- Disk usage
- Disk pressure
- Network statistics

Is purpose ke liye **Node Exporter** commonly use hota hai.

### Architecture

```text
Node-1                 Node-2                 Node-3
  |                      |                      |
  v                      v                      v
Node Exporter          Node Exporter          Node Exporter
  |                      |                      |
  +----------------------+----------------------+
                         |
                         v
                     Prometheus
                         |
                         v
                   Time Series DB
                         |
                         v
                      Grafana
```

DaemonSet har eligible node par Node Exporter Pod ensure kar sakta hai.

Node Exporter node-level metrics expose karta hai.

Prometheus un endpoints ko scrape karta hai aur time-series data store karta hai.

Grafana stored metrics ko visualize kar sakta hai.

### Important correction

Prometheus metrics collect karta hai, logs nahi.

- Prometheus = Metrics monitoring
- Loki / Elasticsearch = Log storage and querying
- Grafana = Metrics aur logs visualization

---

## 16. Use Case 3 — CNI Networking

CNI ka full form hai:

**Container Network Interface**

Kubernetes Pods ke beech networking provide karne ke liye CNI plugins use karta hai.

Examples:

- Calico
- Flannel
- Cilium

Pod networking node-level configuration par depend karti hai.

Har node par networking setup, routing aur network policy enforcement ki zaroorat ho sakti hai.

Kuch CNI implementations apne node-level agents ko DaemonSet ke through run karti hain.

### Simplified architecture

```text
Kubernetes Cluster

Node-1              Node-2              Node-3
  |                   |                   |
  v                   v                   v
CNI Agent           CNI Agent           CNI Agent
  |                   |                   |
  +-------------------+-------------------+
                      |
                Pod Networking
```

**Important:** Har CNI plugin ka architecture identical nahi hota. Lekin node-level agent ko har relevant node par run karna ek common pattern hai.

---

## 17. kube-proxy — DaemonSet Example

Kubernetes cluster mein `kube-proxy` commonly `kube-system` namespace mein DaemonSet ke through run hota hai.

Check:

```bash
kubectl get daemonsets -A
```

`-A` ka meaning hai all namespaces.

Specific namespace:

```bash
kubectl get daemonsets -n kube-system
```

kube-proxy ka role:

- Kubernetes Service networking implement karne mein help karta hai.
- Service virtual IP aur backend Pod endpoints ke beech traffic routing rules configure karta hai.
- Linux par iptables ya IPVS jaise mechanisms use kar sakta hai.

**Important:** Har Kubernetes cluster mein kube-proxy hona compulsory nahi. Kuch networking implementations ise replace ya bypass kar sakti hain.

---

# Part 3 — DaemonSet Scheduling Controls

## 18. nodeSelector

Kabhi-kabhi DaemonSet ko har node par run nahi karna hota.

Example:

Cluster mein kuch nodes SSD storage use karte hain aur kuch HDD.

Agar storage agent sirf SSD nodes par run karna hai, toh `nodeSelector` use kar sakte hain.

### Step 1: Node ko label dena

```bash
kubectl label nodes worker-1 disk-type=ssd
```

Is command se `worker-1` node par label add hoga.

### Step 2: Node labels check karna

```bash
kubectl get nodes --show-labels
```

### Step 3: DaemonSet mein nodeSelector

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: storage-agent

spec:
  selector:
    matchLabels:
      app: storage-agent

  template:
    metadata:
      labels:
        app: storage-agent

    spec:
      nodeSelector:
        disk-type: ssd

      containers:
        - name: storage-agent
          image: nginx:1.28
```

Ab DaemonSet sirf un nodes par Pod schedule karega jahan:

```text
disk-type=ssd
```

label present hai.

**Note:** Yahan nginx sirf YAML example ke liye hai. Real storage agent ke liye appropriate agent image aur permissions configure karni hongi.

---

## 19. Taints and Tolerations

Kubernetes mein control-plane nodes ko generally taint kiya jata hai.

Purpose:

Normal application workloads ko control-plane node par schedule hone se rokna.

Control plane par important components run karte hain, jaise:

- API Server
- Scheduler
- Controller Manager
- etcd

Unnecessary application workloads ko in components ke resources compete nahi karne dena chahiye.

### Taint

Taint node par restriction lagata hai.

Example concept:

```text
Control-plane node
        |
        v
      Taint
        |
        v
Normal Pods scheduling se restricted
```

### Toleration

Toleration Pod ko batata hai ki woh particular taint tolerate kar sakta hai.

**Important:** Toleration Pod ko kisi node par forcefully schedule nahi karta. Sirf taint ki wajah se reject hone se bachata hai.

### DaemonSet ke saath relation

Suppose monitoring agent ko control-plane node par bhi run karna hai.

Toh uske DaemonSet Pod template mein appropriate toleration configure kar sakte hain.

DaemonSet ke default tolerations kuch common node conditions ke liye hote hain, lekin custom taints ke liye additional tolerations ki zaroorat pad sakti hai.

Is tarah monitoring agent control-plane node par bhi schedule ho sakta hai, provided baaki scheduling requirements satisfy hoti hain.

---

# Part 4 — DaemonSet Updates and Troubleshooting

## 20. DaemonSet Update Kaise Hota Hai?

DaemonSet bhi Deployment ki tarah update strategies support karta hai.

Common strategies:

- RollingUpdate
- OnDelete

### RollingUpdate

New Pod template ke according Pods gradually replace hote hain.

### OnDelete

Existing Pods automatically replace nahi hote. Existing Pod delete hone par replacement new template ke according create hota hai.

Image update example:

```bash
kubectl set image daemonset/<daemonset-name> <container-name>=<image>:<tag>
```

Rollout status:

```bash
kubectl rollout status daemonset/<daemonset-name>
```

History:

```bash
kubectl rollout history daemonset/<daemonset-name>
```

Rollback:

```bash
kubectl rollout undo daemonset/<daemonset-name>
```

---

## 21. DaemonSet Troubleshooting

Agar expected node par DaemonSet Pod create nahi ho raha, toh step-by-step check karo.

### Step 1: DaemonSet status

```bash
kubectl get daemonsets -A
```

Important columns:

- DESIRED
- CURRENT
- READY
- UP-TO-DATE
- AVAILABLE

Ye batate hain ki DaemonSet kitne eligible nodes par Pods ensure kar raha hai aur kitne ready hain.

### Step 2: Pods check

```bash
kubectl get pods -n <namespace> -o wide
```

`-o wide` se node placement bhi dikhega.

### Step 3: DaemonSet describe

```bash
kubectl describe daemonset <daemonset-name> -n <namespace>
```

Events aur scheduling-related errors check karo.

### Step 4: Node labels

```bash
kubectl get nodes --show-labels
```

Check karo ki `nodeSelector` required label se match kar raha hai ya nahi.

### Step 5: Pod describe

```bash
kubectl describe pod <pod-name> -n <namespace>
```

Events mein possible errors:

- FailedScheduling
- Insufficient CPU
- Insufficient memory
- Untolerated taint
- ImagePullBackOff
- FailedMount

### Step 6: Container logs

```bash
kubectl logs <pod-name> -n <namespace>
```

Agar Pod ke andar multiple containers hain:

```bash
kubectl logs <pod-name> -c <container-name> -n <namespace>
```

### Troubleshooting decision flow

```text
DaemonSet Pod missing?
        |
        v
DaemonSet status check
        |
        v
Node eligibility check
        |
        v
nodeSelector / Affinity check
        |
        v
Taints and Tolerations check
        |
        v
Resource availability check
        |
        v
Events and Pod description
        |
        v
Container logs / Volume mounts
```

---

# Part 5 — Important Interview Questions

## Q1. What problem does a ReplicaSet solve?

A ReplicaSet ensures that a specified number of matching Pods are running at any given time. If a Pod is deleted or becomes unavailable, the ReplicaSet attempts to create a replacement Pod.

## Q2. Why do we use Deployment instead of directly using ReplicaSet?

Deployment provides declarative application updates, rolling updates, rollback capabilities and revision history. It manages ReplicaSets internally, making application lifecycle management easier.

## Q3. Can Deployment directly create Pods?

No. A Deployment manages ReplicaSets, and ReplicaSets create and maintain Pods.

## Q4. Explain Deployment → ReplicaSet → Pod hierarchy.

Deployment manages ReplicaSets. ReplicaSet ensures the desired number of Pods. Pods run application containers.

## Q5. What is a Rolling Update?

A Rolling Update gradually replaces old application Pods with new Pods using a new ReplicaSet, instead of replacing all Pods simultaneously.

## Q6. Does Rolling Update guarantee zero downtime?

No. It helps maintain availability, but zero downtime depends on readiness probes, rollout strategy, application startup, graceful shutdown, capacity and backward compatibility.

## Q7. What is a DaemonSet?

A DaemonSet ensures that one Pod runs on every eligible node in a Kubernetes cluster.

## Q8. Why doesn't DaemonSet normally require replicas?

Because its Pod placement is determined by eligible nodes rather than a manually configured replica count.

## Q9. What happens when a new node joins a cluster?

If the new node is eligible for the DaemonSet, Kubernetes attempts to schedule a matching DaemonSet Pod on it.

## Q10. Deployment vs DaemonSet?

Deployment maintains a configured number of application replicas. DaemonSet ensures node-level Pod coverage across eligible nodes.

## Q11. Give production use cases of DaemonSet.

- Fluent Bit for log collection.
- Node Exporter for node-level metrics.
- CNI agents such as Calico or Cilium.
- Node-level security and monitoring agents.

## Q12. How does DaemonSet help in log collection?

It runs a log collector on every eligible node. The collector reads local node/container logs and forwards them to a centralized logging backend.

## Q13. What is nodeSelector?

It restricts Pod scheduling to nodes that have the specified labels.

## Q14. What is the difference between taint and toleration?

A taint restricts scheduling on a node. A toleration allows a Pod to tolerate a matching taint, but does not guarantee placement on that node.

## Q15. How can you check DaemonSets across all namespaces?

```bash
kubectl get daemonsets -A
```

## Q16. How do you troubleshoot a DaemonSet that is not scheduling?

Check DaemonSet status, node eligibility, labels, nodeSelector, affinity, taints, tolerations, available resources and Pod events.

---

# Part 6 — Practical Hands-on Checklist

## Deployment and ReplicaSet

- [ ] Deployment YAML create karna.
- [ ] `kubectl apply` se Deployment create karna.
- [ ] Deployment, ReplicaSet aur Pods verify karna.
- [ ] Deployment scale up karna.
- [ ] Deployment scale down karna.
- [ ] Ek Pod manually delete karke self-healing observe karna.
- [ ] Image update karke rolling update observe karna.
- [ ] `kubectl rollout status` check karna.
- [ ] Rollout history inspect karna.
- [ ] Previous revision par rollback karna.

## DaemonSet

- [ ] DaemonSet YAML create karna.
- [ ] DaemonSet apply karna.
- [ ] `kubectl get daemonsets -A` se verify karna.
- [ ] Pods kis node par run ho rahe hain, check karna.
- [ ] Ek DaemonSet Pod delete karke replacement observe karna.
- [ ] Eligible node add hone par DaemonSet behavior samajhna.
- [ ] Node labels inspect karna.
- [ ] `nodeSelector` se selected nodes par DaemonSet restrict karna.
- [ ] DaemonSet image update karna.
- [ ] DaemonSet rollout status aur history inspect karna.
- [ ] DaemonSet rollback karna.
- [ ] Scheduling failure ko describe aur events se troubleshoot karna.

### Useful commands cheat sheet

| Task | Command |
|---|---|
| Deployments | `kubectl get deploy` |
| ReplicaSets | `kubectl get rs` |
| Pods | `kubectl get pods -o wide` |
| DaemonSets | `kubectl get ds -A` |
| Node labels | `kubectl get nodes --show-labels` |
| Deployment details | `kubectl describe deploy <name>` |
| DaemonSet details | `kubectl describe ds <name>` |
| Scale Deployment | `kubectl scale deploy <name> --replicas=5` |
| Update Deployment image | `kubectl set image deployment/<name> <container>=<image>` |
| Update DaemonSet image | `kubectl set image daemonset/<name> <container>=<image>` |
| Rollout status | `kubectl rollout status deployment/<name>` |
| Rollout history | `kubectl rollout history deployment/<name>` |
| Rollback | `kubectl rollout undo deployment/<name>` |
| Watch Pods | `kubectl get pods -w` |
| Pod events/details | `kubectl describe pod <pod-name>` |

---

# Final Mental Model

```text
Deployment
    |
    | Manages application rollout and revisions
    v
ReplicaSet
    |
    | Maintains desired Pod count
    v
Pods
```

```text
DaemonSet
    |
    +---- Node-1 ---> One eligible Pod
    |
    +---- Node-2 ---> One eligible Pod
    |
    +---- Node-3 ---> One eligible Pod
    |
    +---- New eligible node ---> New Pod
```

**Yaad rakhne wali 3 lines:**

1. Deployment = Application lifecycle, rolling updates aur rollback.
2. ReplicaSet = Desired number of Pods maintain karna.
3. DaemonSet = Har eligible node par ek Pod ensure karna.

Kubernetes ka common foundation in sabke peeche Reconciliation Loop hai: controller actual state observe karta hai aur desired state maintain karne ki koshish karta hai.

**Production takeaway:** Application replicas ke liye Deployment, aur node-level agents ke liye DaemonSet ko consider karo. Dono alag problems solve karte hain.
