# Kubernetes Taints and Tolerations

## 1. Introduction: Reserving a Node for a Dedicated Application

Imagine Kubernetes cluster mein multiple nodes hain aur unmein regular applications run ho rahi hain.

Ab maan lo kisi ek node par expensive ya specialized hardware available hai, jaise:

- GPU-enabled node
- High-memory node
- Dedicated payment-processing workload
- Machine-learning application ke liye optimized node

Tum chahte ho ki is particular node par sirf selected applications hi schedule hon. Baaki normal applications us node par schedule na hon.

**Problem:** Kubernetes scheduler normally available resources aur scheduling requirements ke basis par suitable node choose karta hai. Agar dedicated node par resources available hain, toh normal Pod bhi wahan schedule ho sakta hai.

**Solution: Taints and Tolerations**

Ye Kubernetes ko batate hain ki:
- Kaunse nodes par restrictions lagani hain.
- Kaunse Pods un restrictions ko tolerate kar sakte hain.

---

## 2. How Taints and Tolerations Work

Is concept ko office ke restricted room se samjho.

Suppose office mein ek restricted room hai:

- Taint: Room ke entrance par restriction.
- Toleration: Employee ke paas required permission.
- Pod: Employee.
- Node: Restricted room.

Agar employee ke paas required permission nahi hai, toh woh restricted room mein enter nahi kar sakta.

Kubernetes mein bhi:

- **Taint node par apply hota hai.**
- **Toleration Pod ke andar define hoti hai.**
- Agar Pod ki toleration node ke taint se match karti hai, toh Pod us restriction ko tolerate kar sakta hai.

### Important: Toleration scheduling decision nahi leti

Ye bahut important distinction hai.

Toleration ka matlab hai:

> Pod is node ke taint ki wajah se reject nahi hoga.

Lekin iska matlab ye nahi hai ki Pod automatically usi node par schedule ho jayega.

Final scheduling decision Kubernetes Scheduler leta hai. Woh CPU, memory, node selectors, affinity aur doosri scheduling requirements check karta hai.

**Example:**

Cluster mein 3 nodes hain:

| Node | Taint | Available CPU |
|---|---|---:|
| Node 1 | No taint | 2 CPU |
| Node 2 | No taint | 4 CPU |
| Node 3 | Dedicated taint | 8 CPU |

Agar Pod Node 3 ke taint ko tolerate karta hai, toh woh Node 3 par schedule ho sakta hai. Lekin scheduler use Node 1 ya Node 2 par bhi schedule kar sakta hai.

Agar tumhe guarantee chahiye ki Pod Node 3 par hi jaye, toh `nodeSelector` ya Node Affinity use karna hoga.

---

## 3. Taint Syntax

Node par taint apply karne ka command:

```bash
kubectl taint nodes <node-name> <key>=<value>:<effect>
```

Example:

```bash
kubectl taint nodes taint-demo-m03 dedicated=demo:NoSchedule
```

Is command ko break karte hain:

| Part | Meaning |
|---|---|
| `kubectl taint nodes` | Node par taint apply karna |
| `taint-demo-m03` | Target node ka naam |
| `dedicated` | Taint key |
| `demo` | Taint value |
| `NoSchedule` | Taint effect |

### Key aur Value

Key-value pair tum apne requirement ke according define kar sakte ho.

Examples:

```text
dedicated=payment
dedicated=machine-learning
environment=production
hardware=gpu
```

Kubernetes in values ko application-specific meaning automatically nahi deta. Ye identifiers hain jinhe taint aur toleration mein match karna hota hai.

### Taint ke components

```text
key=value:effect
```

Example:

```text
dedicated=demo:NoSchedule
```

Iska meaning:

Node par `dedicated=demo` restriction apply hai aur uska effect `NoSchedule` hai.

---

## 4. The Three Taint Effects

Kubernetes mein three main taint effects hote hain:

1. `NoSchedule`
2. `PreferNoSchedule`
3. `NoExecute`

### 4.1 NoSchedule

<escape>`NoSchedule`</escape> ka meaning hai ki jis Pod ke paas matching toleration nahi hai, Kubernetes us Pod ko is node par newly schedule nahi karega.

Important point:

Agar koi Pod pehle se node par running hai aur baad mein `NoSchedule` taint apply kiya jata hai, toh existing Pod automatically evict nahi hota.

**Example:**

```bash
kubectl taint nodes node-3 dedicated=demo:NoSchedule
```

| Pod | Matching toleration? | Result |
|---|---|---|
| Pod A | No | New scheduling blocked |
| Pod B | Yes | Scheduling allowed |
| Existing Pod C | No | Running reh sakta hai |

### 4.2 PreferNoSchedule

`PreferNoSchedule` ek soft restriction hai.

Kubernetes koshish karega ki aise node par Pod schedule na ho jiske taint ko Pod tolerate nahi karta.

Lekin agar doosre suitable nodes available nahi hain, toh scheduler is node ko consider kar sakta hai.

**Example:**

```bash
kubectl taint nodes node-3 dedicated=demo:PreferNoSchedule
```

Difference:

- `NoSchedule`: Strict scheduling restriction.
- `PreferNoSchedule`: Scheduling avoid karne ki preference.

### 4.3 NoExecute

`NoExecute` sabse different effect hai.

Ye do kaam karta hai:

1. Matching toleration ke bina naye Pods ko node par schedule nahi hone deta.
2. Node par already running non-tolerating Pods ko evict kar sakta hai.

**Example:**

```bash
kubectl taint nodes node-3 dedicated=demo:NoExecute
```

| Pod | Matching toleration? | Result |
|---|---|---|
| New Pod A | No | Schedule nahi hoga |
| New Pod B | Yes | Schedule ho sakta hai |
| Existing Pod C | No | Evict ho sakta hai |
| Existing Pod D | Yes | Remain kar sakta hai |

`NoExecute` toleration mein optional `tolerationSeconds` bhi use kar sakte hain. Isse matching toleration wala Pod taint lagne ke baad specified duration tak node par reh sakta hai.

Example:

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "demo"
    effect: "NoExecute"
    tolerationSeconds: 60
```

Iska matlab matching Pod taint tolerate karega, lekin taint lagne ke baad 60 seconds tak hi node par rehne ki permission hogi.

### Three effects ka comparison

| Effect | New non-tolerating Pod | Existing non-tolerating Pod |
|---|---|---|
| `NoSchedule` | Blocked | Remains |
| `PreferNoSchedule` | Avoid karne ki koshish | Remains |
| `NoExecute` | Blocked | Evicted |

---

## 5. What Is a Toleration?

Toleration Pod specification ke andar define hoti hai.

Suppose node par ye taint apply hai:

```text
dedicated=demo:NoSchedule
```

Ab Pod mein matching toleration define karenge:

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "demo"
    effect: "NoSchedule"
```

### Toleration fields

| Field | Meaning |
|---|---|
| `key` | Taint ki key |
| `operator` | Key-value matching ka rule |
| `value` | Taint ki expected value |
| `effect` | Taint effect jise tolerate karna hai |

### Operator: Equal

```yaml
operator: "Equal"
```

Iska matlab key aur value dono match hone chahiye.

Example:

```text
Taint:      dedicated=demo:NoSchedule
Toleration: dedicated=demo:NoSchedule
```

Ye match karega.

Lekin:

```text
Taint:      dedicated=production:NoSchedule
Toleration: dedicated=demo:NoSchedule
```

Ye match nahi karega.

### Operator: Exists

`Exists` ka matlab hai key exist honi chahiye, value match karna required nahi hai.

Example:

```yaml
tolerations:
  - key: "dedicated"
    operator: "Exists"
    effect: "NoSchedule"
```

Ye `dedicated` key ke kisi bhi value wale `NoSchedule` taint ko tolerate kar sakta hai.

Agar `key` omit karke `operator: Exists` use karte ho, toh matching effect ke liye all keys tolerate ho sakti hain. Is tarah ki broad toleration carefully use karni chahiye.

### Important: Toleration does not guarantee placement

Ye concept yaad rakhna:

**Toleration = Permission to use a tainted node.**

**Node Selector = Node selection requirement.**

Dono ko combine karne se hum dedicated node par Pod schedule kar sakte hain.

---

## 6. Create a 3-Node Minikube Cluster

Ab practical implementation start karte hain.

Is demonstration mein hum 3-node Minikube cluster create karenge:

- Node 1: Regular workloads.
- Node 2: Regular workloads.
- Node 3: Dedicated workload ke liye reserved.

### 6.1 Create Minikube profile

```bash
minikube start --nodes=3 --profile=taint-demo --driver=docker
```

Command explanation:

| Option | Meaning |
|---|---|
| `minikube start` | Minikube cluster start/create |
| `--nodes=3` | Three-node cluster |
| `--profile=taint-demo` | Separate cluster profile |
| `--driver=docker` | Docker ko virtualization driver ke roop mein use karna |

Profile create karne ka benefit ye hai ki existing Minikube environment se separate cluster milta hai.

### 6.2 Switch context

```bash
kubectl config use-context taint-demo
```

Current context verify karo:

```bash
kubectl config current-context
```

Expected:

```text
taint-demo
```

### 6.3 Verify nodes

```bash
kubectl get nodes
```

Detailed output:

```bash
kubectl get nodes -o wide
```

Expected node names generally is pattern mein honge:

```text
taint-demo
taint-demo-m02
taint-demo-m03
```

Actual names apne command output se verify karna.

**Important:** Minikube mein profile ke first node ko control-plane node banaya ja sakta hai. Scheduler aur control-plane taints ki wajah se regular workload placement affect ho sakta hai. Isliye node details aur taints check karna zaroori hai.

---

## 7. Taint the Third Node

Pehle node list check karo:

```bash
kubectl get nodes
```

Ab third node par taint apply karenge:

```bash
kubectl taint nodes taint-demo-m03 dedicated=demo:NoSchedule
```

Expected output:

```text
node/taint-demo-m03 tainted
```

Ab third node par restriction apply ho chuki hai.

### Verify the taint

```bash
kubectl describe node taint-demo-m03
```

Output mein `Taints` section dekho.

Expected:

```text
Taints: dedicated=demo:NoSchedule
```

Ab Node 3 par `NoSchedule` restriction hai.

---

## 8. Deploy Without Tolerations

Ab ek Deployment create karenge jisme 3 replicas honge.

Is Deployment mein hum koi toleration define nahi karenge.

### 8.1 Create deployment manifest

File: `nginx-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-demo

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx-demo

  template:
    metadata:
      labels:
        app: nginx-demo

    spec:
      containers:
        - name: nginx
          image: nginx:latest
```

### 8.2 Understand the manifest

| Field | Meaning |
|---|---|
| `apiVersion: apps/v1` | Deployment API version |
| `kind: Deployment` | Deployment resource |
| `metadata.name` | Deployment name |
| `replicas: 3` | Three Pods maintain karne hain |
| `selector.matchLabels` | Deployment kis label wale Pods manage karega |
| `template` | Pod create karne ka template |
| `containers` | Container configuration |
| `image` | Nginx container image |

Deployment ReplicaSet manage karega aur ReplicaSet desired number of Pods maintain karega.

### 8.3 Apply deployment

```bash
kubectl apply -f nginx-deployment.yaml
```

Deployment verify karo:

```bash
kubectl get deployments
```

Pods verify karo:

```bash
kubectl get pods
```

Agar Pods kisi aur namespace mein create kiye hain toh `-n` use karna.

### 8.4 Check Pod placement

```bash
kubectl get pods -o wide
```

Output mein `NODE` column dekho.

Expected behavior:

- Three replicas create honge.
- Node 3 par `NoSchedule` taint hai.
- Deployment Pods ke paas matching toleration nahi hai.
- Isliye Node 3 par naye Pods schedule nahi honge.
- Suitable untainted nodes par Pods schedule honge.

**Important correction:** Scheduler ko 3 replicas ke liye 3 alag nodes use karna compulsory nahi hai. Ek node par multiple Pods schedule ho sakte hain. Ye available resources aur doosri scheduling constraints par depend karta hai.

Agar suitable untainted nodes par resources available nahi hain, toh Pod `Pending` bhi reh sakta hai.

---

## 9. Create a Pod with Toleration + Node Selector

Ab hum ek separate Pod create karenge.

Is Pod mein do important configurations hongi:

1. Toleration
2. Node Selector

### 9.1 Why both are required?

**Toleration:**

Node ke taint ko tolerate karne ki permission deta hai.

**Node Selector:**

Pod ko specific node par schedule karne ki requirement deta hai.

Sirf toleration use karne par Pod kisi doosre suitable node par bhi schedule ho sakta hai.

Node Selector use karne par hum scheduler ko specific node select karne ki requirement dete hain.

### 9.2 Get the node name

```bash
kubectl get nodes
```

Third node ka exact naam copy karo.

### 9.3 Create Pod manifest

File: `toleration-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-toleration-pod

spec:
  # Matching taint ko tolerate karne ki permission
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "demo"
      effect: "NoSchedule"

  # Pod ko isi particular node par schedule karna hai
  nodeSelector:
    kubernetes.io/hostname: taint-demo-m03

  containers:
    - name: nginx
      image: nginx:latest
```

**Note:** `taint-demo-m03` ko apne actual third node name se replace karna.

### 9.4 Understand the toleration

```yaml
tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "demo"
    effect: "NoSchedule"
```

Ye node ke taint se match karta hai:

```text
dedicated=demo:NoSchedule
```

Isliye Pod taint ki wajah se reject nahi hoga.

### 9.5 Understand the nodeSelector

```yaml
nodeSelector:
  kubernetes.io/hostname: taint-demo-m03
```

`kubernetes.io/hostname` Kubernetes ka commonly available node label hai.

Iska meaning hai ki Pod ko us node par schedule karna hai jiska hostname label `taint-demo-m03` hai.

Node labels check karne ke liye:

```bash
kubectl get nodes --show-labels
```

Specific node ke labels:

```bash
kubectl get node taint-demo-m03 --show-labels
```

### 9.6 Apply Pod manifest

```bash
kubectl apply -f toleration-pod.yaml
```

Verify:

```bash
kubectl get pods
```

Detailed placement:

```bash
kubectl get pods -o wide
```

Expected:

`nginx-toleration-pod` third node `taint-demo-m03` par schedule hona chahiye, provided node Ready hai aur baaki scheduling requirements satisfy hoti hain.

---

## 10. Verify the Scheduling

Ab hum confirm karenge ki Pod actually dedicated node par schedule hua hai.

### 10.1 Check all Pods and their nodes

```bash
kubectl get pods -o wide
```

Output mein `NODE` column check karo.

Expected behavior:

| Pod | Expected node |
|---|---|
| nginx-demo replica 1 | Node 1 or Node 2 |
| nginx-demo replica 2 | Node 1 or Node 2 |
| nginx-demo replica 3 | Node 1 or Node 2 |
| nginx-toleration-pod | Node 3 |

Actual placement scheduler decide karega, lekin `nginx-toleration-pod` ke liye nodeSelector Node 3 enforce karta hai.

### 10.2 Describe the Pod

```bash
kubectl describe pod nginx-toleration-pod
```

Output mein ye section dekho:

```text
Node: taint-demo-m03
```

Events section mein successful scheduling event bhi check kar sakte ho.

### 10.3 Verify the node taint

```bash
kubectl describe node taint-demo-m03
```

Taints section:

```text
Taints: dedicated=demo:NoSchedule
```

### 10.4 Verify node labels

```bash
kubectl get node taint-demo-m03 --show-labels
```

Ensure:

```text
kubernetes.io/hostname=taint-demo-m03
```

Agar actual hostname label different hai, toh Pod manifest mein actual value use karo.

---

## 11. Important Difference: Taints vs Node Selector

Ye dono concepts alag problems solve karte hain.

| Feature | Taints & Tolerations | Node Selector |
|---|---|---|
| Apply kahan hota hai? | Taint node par, toleration Pod par | Pod specification |
| Purpose | Unwanted Pods ko node se repel karna | Pod ko matching node par constrain karna |
| Scheduling allow karta hai? | Matching Pod ko taint tolerate karne deta hai | Matching label wale node ko select karne ki requirement deta hai |
| Placement guarantee? | No | Matching node select karne ki requirement |
| Main use case | Dedicated node protect karna | Specific node par workload place karna |

### Real-world example

Suppose cluster mein GPU node hai.

Node par taint:

```bash
kubectl taint nodes gpu-node-1 hardware=gpu:NoSchedule
```

GPU application ke Pod mein:

```yaml
spec:
  tolerations:
    - key: "hardware"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"

  nodeSelector:
    hardware: gpu
```

Node par required label bhi hona chahiye:

```bash
kubectl label node gpu-node-1 hardware=gpu
```

Ab:
- Taint normal Pods ko GPU node se repel karega.
- Toleration GPU workload ko entry allow karega.
- Node Selector GPU node ko target karega.

**Production insight:** Taints aur tolerations ke saath node affinity bhi use kar sakte ho. Complex scheduling requirements ke liye Node Affinity, Node Selector se zyada flexible hota hai.

---

## 12. Troubleshooting

### Problem 1: Pod Pending state mein hai

Command:

```bash
kubectl get pods -o wide
kubectl describe pod nginx-toleration-pod
```

Events mein check karo:
- `node(s) had untolerated taint`
- `node(s) didn't match Pod's node affinity/selector`
- Insufficient CPU
- Insufficient memory

### Problem 2: Toleration ke baad bhi Pod schedule nahi ho raha

Possible reasons:

1. Taint key incorrect.
2. Taint value incorrect.
3. Operator incorrect.
4. Effect mismatch.
5. Node Ready nahi hai.
6. NodeSelector label match nahi kar raha.
7. Node par sufficient resources available nahi hain.

Verify:

```bash
kubectl describe node taint-demo-m03
```

### Problem 3: Pod wrong node par schedule ho gaya

Agar sirf toleration define ki hai, toh ye expected behavior ho sakta hai.

Toleration placement force nahi karti.

Specific node target karne ke liye:

```yaml
nodeSelector:
  kubernetes.io/hostname: taint-demo-m03
```

### Problem 4: Pod Pending because of nodeSelector

Check labels:

```bash
kubectl get nodes --show-labels
```

NodeSelector ki value actual node label se match honi chahiye.

### Problem 5: Existing Pods remove nahi hue

Agar tumne `NoSchedule` use kiya hai, toh existing Pods evict nahi honge.

Existing non-tolerating Pods ko evict karne wala effect `NoExecute` hai.

### Problem 6: Deployment ke Pods third node par chale gaye

Verify karo:

```bash
kubectl describe node taint-demo-m03
kubectl get pods -o wide
```

Possible reasons:
- Taint apply nahi hua.
- Wrong node par taint apply hua.
- Pod ke paas matching toleration already hai.
- Pod pehle se running tha aur effect `NoSchedule` hai.

---

## 13. Useful Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `kubectl get nodes` | Nodes list |
| `kubectl get nodes -o wide` | Detailed node information |
| `kubectl describe node NODE` | Node details and taints |
| `kubectl get nodes --show-labels` | Node labels |
| `kubectl taint nodes NODE key=value:NoSchedule` | Taint apply |
| `kubectl taint nodes NODE key=value:NoSchedule-` | Specific taint remove |
| `kubectl get pods -o wide` | Pod placement |
| `kubectl describe pod POD` | Pod scheduling details |
| `kubectl get events --sort-by=.metadata.creationTimestamp` | Recent events |
| `kubectl config current-context` | Current cluster context |

### Remove the taint

Agar taint remove karna ho:

```bash
kubectl taint nodes taint-demo-m03 dedicated=demo:NoSchedule-
```

Command ke end mein `-` ka meaning hai ki specified taint remove karna hai.

Verify:

```bash
kubectl describe node taint-demo-m03
```

---

## 14. Cleanup

Demo complete hone ke baad resources delete kar sakte ho:

```bash
kubectl delete -f toleration-pod.yaml
kubectl delete -f nginx-deployment.yaml
```

Agar poora isolated Minikube cluster delete karna hai:

```bash
minikube delete --profile=taint-demo
```

**Warning:** Ye command `taint-demo` profile ka cluster aur uska data delete kar dega.

---

## 15. Interview Questions and Answers

### Q1. What are taints and tolerations in Kubernetes?

Taints are applied to nodes to repel Pods that do not have matching tolerations. Tolerations are defined in Pod specifications and allow Pods to be scheduled on nodes with matching taints.

### Q2. Where do we apply taints?

Taints are applied to Kubernetes nodes.

### Q3. Where do we define tolerations?

Tolerations are defined inside the Pod specification.

### Q4. Does toleration guarantee that a Pod will be scheduled on a particular node?

No. Toleration only allows the Pod to tolerate a matching taint. The scheduler can still choose another suitable node. Node Selector or Node Affinity can be used to target specific nodes.

### Q5. What are the three taint effects?

- `NoSchedule`
- `PreferNoSchedule`
- `NoExecute`

### Q6. Difference between NoSchedule and NoExecute?

`NoSchedule` prevents new non-tolerating Pods from being scheduled but does not evict existing Pods.

`NoExecute` prevents new non-tolerating Pods and evicts existing non-tolerating Pods.

### Q7. What is PreferNoSchedule?

It is a soft scheduling restriction. Kubernetes tries to avoid scheduling non-tolerating Pods on that node but may use it if necessary.

### Q8. Can a Pod run on a tainted node without toleration?

Normally, a Pod without matching toleration cannot be newly scheduled on a node with a `NoSchedule` taint. Special cases include Pods that were already running before the taint was applied.

### Q9. Why do we use Node Selector with tolerations?

Toleration allows a Pod to use a tainted node, while Node Selector constrains it to a node with a particular label.

### Q10. Can multiple taints exist on one node?

Yes. A node can have multiple taints. A Pod must tolerate the relevant taints to be scheduled there, subject to the effects and other scheduling constraints.

### Q11. What is tolerationSeconds?

It is an optional field used with `NoExecute` tolerations. It specifies how long a Pod can remain on a node after the matching taint is applied.

### Q12. What is the difference between taints and node affinity?

Taints repel Pods from nodes unless they tolerate the taint. Node affinity attracts or constrains Pods toward nodes based on their labels.

---

## 16. Practical Checklist

- [ ] Create a separate 3-node Minikube profile.
- [ ] Verify all three nodes.
- [ ] Apply `NoSchedule` taint on the third node.
- [ ] Verify taint using `kubectl describe node`.
- [ ] Deploy three Nginx replicas without tolerations.
- [ ] Verify that Pods do not schedule on the tainted node.
- [ ] Create a separate Pod with matching toleration.
- [ ] Add Node Selector to target the third node.
- [ ] Apply the Pod manifest.
- [ ] Verify placement using `kubectl get pods -o wide`.
- [ ] Understand the difference between all three effects.
- [ ] Remove the taint and clean up the cluster.

---

## 17. Final Cheat Sheet

| Concept | Remember |
|---|---|
| Taint | Node par restriction |
| Toleration | Pod ko restriction tolerate karne ki permission |
| NoSchedule | New non-tolerating Pods blocked |
| PreferNoSchedule | Non-tolerating Pods ko avoid karne ki preference |
| NoExecute | New Pods blocked + existing non-tolerating Pods evicted |
| Node Selector | Matching node label wale node ko target karta hai |
| Node Affinity | Advanced node selection rules |

## 18. Final Mental Model

Is poore concept ko ek flow mein samjho:

1. Tumhare cluster mein multiple nodes hain.
2. Ek node dedicated application ke liye reserve karna hai.
3. Us node par taint apply karte ho.
4. Normal Pods ke paas matching toleration nahi hoti, isliye woh `NoSchedule` node par schedule nahi hote.
5. Dedicated application ke Pod mein matching toleration add karte ho.
6. Ab Pod taint ko tolerate kar sakta hai.
7. Lekin toleration placement guarantee nahi karti.
8. Specific node par schedule karne ke liye Node Selector ya Node Affinity use karte ho.

**One-line interview answer:**

Taints and tolerations control which Pods are allowed to be scheduled on particular nodes, while node selectors or node affinity help determine which nodes a Pod should run on.

---

## 19. Next Topic

Next Kubernetes topic: **Resource Requests and Limits**

Ismein hum samjhenge:
- CPU and Memory Requests
- CPU and Memory Limits
- Scheduler resource allocation
- CPU throttling
- OOMKilled
- Resource management in production workloads
