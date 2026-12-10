# Kubernetes Node Affinity & Anti-Affinity

## 1. Introduction: Running a Pod on the Right Node

Kubernetes cluster mein multiple nodes ho sakte hain, aur har node ki capabilities alag ho sakti hain:

- Node 1: High CPU capacity
- Node 2: High memory capacity
- Node 3: SSD storage
- Node 4: HDD storage

Ab maan lo kisi application ko SSD storage ki requirement hai. Hum kaise ensure karenge ki Kubernetes us Pod ko SSD wale node par hi schedule kare?

Iske liye hum `nodeSelector` use kar sakte hain. Lekin agar requirements thodi complex ho jaayein, jaise:

- Pod SSD ya HDD dono mein se kisi par bhi run kar sakta hai.
- SSD wale nodes ko avoid karna hai.
- SSD node ko first preference deni hai, lekin available na ho toh kisi doosre node par bhi schedule kar sakte hain.

Tab `Node Affinity` ka use hota hai.

**Node Affinity Kubernetes ka scheduling mechanism hai jo Node labels ke basis par decide karne mein help karta hai ki Pod kis Node par schedule hona chahiye.**

---

## 2. What is Node Affinity?

Node Affinity scheduling rules ka ek set hai jo Kubernetes Scheduler ko batata hai ki Pod ke liye kaunse Nodes suitable hain.

Ismein hum Node labels aur matching conditions ka use karte hain.

Example:

Hum apne Nodes ko labels de sakte hain:

```bash
kubectl label nodes node-1 disk-type=SSD
kubectl label nodes node-2 disk-type=HDD
```

Ab:

- `node-1` par `disk-type=SSD` label hai.
- `node-2` par `disk-type=HDD` label hai.

Pod ki requirement ke according hum scheduling rule define kar sakte hain.

Example:

Agar Pod ko SSD chahiye, toh Node Affinity mein condition define karenge:

```yaml
key: disk-type
operator: In
values:
  - SSD
```

Kubernetes Scheduler matching labels check karega aur eligible Node par Pod schedule karega.

### Node Affinity ka basic purpose

- Pod placement ko control karna.
- Node labels ke basis par scheduling karna.
- Required conditions define karna.
- Preferred Nodes define karna.
- Specific Nodes ko scheduling se exclude karna.

**Important:** Node Affinity Node labels par depend karti hai. Isliye pehle Nodes ko appropriate labels dene honge.

---

## 3. Required vs Preferred During Scheduling

Node Affinity do important scheduling options provide karti hai:

1. Required During Scheduling, Ignored During Execution
2. Preferred During Scheduling, Ignored During Execution

Dono ka difference samajhna important hai.

### 3.1 Required During Scheduling, Ignored During Execution

Iska matlab hai ki Pod ko schedule karne se pehle defined condition satisfy honi hi chahiye.

Example:

Application ko SSD Node ki requirement hai.

Hum condition define karte hain:

```yaml
key: disk-type
operator: In
values:
  - SSD
```

Ab Kubernetes kya karega?

- Scheduler SSD label wale Nodes search karega.
- Agar matching Node mil gaya, toh Pod us par schedule ho sakta hai.
- Agar matching Node nahi mila, toh Pod `Pending` state mein rahega.

Yeh hard requirement hai.

**Ignored During Execution ka meaning:**

Maan lo Pod SSD Node par successfully schedule ho gaya.

Baad mein kisi ne Node ka label change kar diya:

```bash
kubectl label nodes node-1 disk-type=HDD --overwrite
```

Ab Node par SSD label nahi raha.

Lekin already running Pod ko sirf is label change ki wajah se evict nahi kiya jayega.

Yahi meaning hai `Ignored During Execution` ka.

Canonical Kubernetes configuration:

```yaml
requiredDuringSchedulingIgnoredDuringExecution:
```

### 3.2 Preferred During Scheduling, Ignored During Execution

Is case mein hum Kubernetes ko preference dete hain, mandatory condition nahi.

Example:

Hum chahte hain ki Pod SSD Node par schedule ho.

Lekin agar SSD Node available nahi hai, toh Kubernetes kisi doosre suitable Node ko bhi consider kar sakta hai.

Yeh soft preference hai.

Ismein:

- Scheduler pehle preferred matching Nodes ko consider karta hai.
- Agar preferred Node available nahi hai, toh doosre feasible Nodes par bhi Pod schedule ho sakta hai.
- Agar koi feasible Node nahi hai, toh Pod Pending rahega.

Canonical Kubernetes configuration:

```yaml
preferredDuringSchedulingIgnoredDuringExecution:
```

Ismein `weight` bhi define karna hota hai, jiska range `1–100` hota hai.

Example:

```yaml
preferredDuringSchedulingIgnoredDuringExecution:
  - weight: 80
    preference:
      matchExpressions:
        - key: disk-type
          operator: In
          values:
            - SSD
```

Higher weight ka matlab higher preference hai, lekin yeh guarantee nahi karta ki Pod wahi schedule hoga.

### 3.3 Required vs Preferred – Comparison

| Feature | Required | Preferred |
|---|---|---|
| Nature | Hard requirement | Soft preference |
| Matching Node | Required | Preferred |
| Match nahi mila | Pod Pending ho sakta hai | Other feasible Node consider hoga |
| Scheduling decision | Condition satisfy honi chahiye | Preference ko priority milegi |
| Execution ke time label change | Existing Pod evict nahi hota | Existing Pod evict nahi hota |

**Important:** Dono options `IgnoredDuringExecution` hain. Node label change hone par Node Affinity ke basis par existing Pod automatically evict nahi hota.

---

## 4. Affinity vs Anti-Affinity

Affinity ka simple meaning hai kisi particular location par placement ko prefer ya require karna.

Anti-Affinity ka meaning hai kisi particular location ya condition ko avoid karna.

Node Affinity ke through hum specific Nodes ko avoid kar sakte hain.

Pod Anti-Affinity ke through hum similar Pods ko ek hi failure domain par concentrate hone se rok sakte hain.

### 4.1 Node Anti-Affinity using NotIn

Maan lo hum nahi chahte ki koi Pod SSD Node par schedule ho.

Hum `NotIn` operator use kar sakte hain.

Example:

```yaml
key: disk-type
operator: NotIn
values:
  - SSD
```

Iska meaning:

- Jis Node ka `disk-type=SSD` hai, woh condition match nahi karega.
- Jis Node ka `disk-type=HDD` hai, woh condition match kar sakta hai.
- Is condition ke according SSD Node avoid hoga.

**Important:** `NotIn` ka use Node Affinity ke matching expressions mein hota hai. Yeh Pod Anti-Affinity se alag concept hai.

Ek aur important detail: `NotIn` ke saath agar kisi Node par `disk-type` label missing hai, toh woh bhi condition match kar sakta hai. Agar label ka present hona mandatory hai, toh additional `Exists` condition use karni chahiye.

### 4.2 Pod Anti-Affinity

Ab maan lo hamare application ke 3 replicas hain:

```text
Application
    |
    |--- Pod 1
    |--- Pod 2
    |--- Pod 3
```

Agar teeno Pods ek hi Node par schedule ho gaye aur woh Node down ho gaya, toh teeno replicas unavailable ho sakte hain.

Is problem ko reduce karne ke liye Pod Anti-Affinity use kar sakte hain.

Pod Anti-Affinity ka purpose hai matching Pods ko ek hi topology domain mein schedule hone se prevent ya discourage karna.

Example:

- Pod 1 → Node 1
- Pod 2 → Node 2
- Pod 3 → Node 3

Isse single Node failure ka impact reduce ho sakta hai.

Lekin Pod Anti-Affinity automatically har situation mein Pods ko alag Nodes par distribute nahi karti. Iske liye correct topology key aur required/preferred rule configure karna hota hai.

Example configuration:

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app
              operator: In
              values:
                - nginx-demo
        topologyKey: kubernetes.io/hostname
```

Yahan:

- `podAntiAffinity`: Pod Anti-Affinity define karta hai.
- `labelSelector`: Kaunse Pods ko identify karna hai.
- `app`: Pod label key.
- `nginx-demo`: Matching label value.
- `topologyKey`: Kis topology domain ke andar separation enforce karni hai.
- `kubernetes.io/hostname`: Same hostname wale Node par matching Pod schedule nahi hoga.

**Node Anti-Affinity aur Pod Anti-Affinity ko confuse mat karna:**

| Concept | Purpose |
|---|---|
| Node Affinity | Node labels ke basis par suitable Node select karna |
| Node avoidance using `NotIn` | Specific Node label values ko exclude karna |
| Pod Anti-Affinity | Matching Pods ko same topology domain mein schedule hone se rokna |

---

## 5. Hands-on: Create a 3-Node Minikube Cluster

Ab practical implementation start karte hain.

Humein 3-node Minikube cluster create karna hai.

Command:

```bash
minikube start --nodes 3 --profile affinity-demo --driver=docker
```

Command explanation:

| Argument | Meaning |
|---|---|
| `start` | Minikube cluster start/create karta hai |
| `--nodes 3` | 3-node cluster create karta hai |
| `--profile affinity-demo` | Cluster ka profile name |
| `--driver=docker` | Docker ko virtualization/container driver ke roop mein use karta hai |

Yeh command us machine par run hogi jahan Minikube aur Docker installed hain.

Cluster create hone ke baad context select karo:

```bash
kubectl config use-context affinity-demo
```

Nodes verify karo:

```bash
kubectl get nodes
```

Detailed information:

```bash
kubectl get nodes -o wide
```

Expected node names video demonstration mein:

```text
affinity-demo
affinity-demo-m02
affinity-demo-m03
```

**Important:** Actual Node names verify karna zaroori hai. Apne environment mein bina check kiye in names ko assume mat karna.

---

## 6. Label the Nodes

Ab hum do Nodes ko labels assign karenge.

Video demonstration ke according:

- First Node → SSD
- Second Node → HDD
- Third Node → No disk-type label

### 6.1 First Node ko SSD Label

```bash
kubectl label nodes affinity-demo disk-type=SSD
```

Meaning:

- `kubectl label`: Kubernetes resource par label add karta hai.
- `nodes`: Resource type Node hai.
- `affinity-demo`: Target Node.
- `disk-type=SSD`: Label key-value pair.

### 6.2 Second Node ko HDD Label

```bash
kubectl label nodes affinity-demo-m02 disk-type=HDD
```

### 6.3 Labels Verify Karna

```bash
kubectl get nodes --show-labels
```

Sirf specific label column dekhne ke liye:

```bash
kubectl get nodes -L disk-type
```

Expected conceptual output:

```text
NAME                DISK-TYPE
affinity-demo       SSD
affinity-demo-m02   HDD
affinity-demo-m03   <none>
```

Actual output mein Kubernetes ke default labels bhi present honge.

---

## 7. Create a Pod with Node Affinity

Ab hum ek Pod create karenge jo sirf SSD label wale Node par schedule ho sake.

Requirement:

```text
Pod: affinity-pod
Node requirement: disk-type=SSD
Operator: In
Affinity type: Required
```

### 7.1 Create Manifest

File create karo:

```bash
vim pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: affinity-pod
  labels:
    app: affinity-demo
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disk-type
                operator: In
                values:
                  - SSD

  containers:
    - name: demo-pod
      image: nginx:1.27
      ports:
        - containerPort: 80
```

### 7.2 YAML Explanation

**`apiVersion: v1`**

Pod resource ke liye Kubernetes API version.

**`kind: Pod`**

Kubernetes ko batata hai ki Pod resource create karna hai.

**`metadata.name`**

Pod ka naam `affinity-pod` hai.

**`spec.affinity`**

Pod ke scheduling affinity rules define karta hai.

**`nodeAffinity`**

Node labels ke basis par scheduling rules define karta hai.

**`requiredDuringSchedulingIgnoredDuringExecution`**

Matching condition mandatory hai. Condition match na hone par Pod schedule nahi hoga.

**`nodeSelectorTerms`**

Node selection ke liye terms define karta hai.

**`matchExpressions`**

Label matching condition define karta hai.

**`key: disk-type`**

Node par `disk-type` label check hoga.

**`operator: In`**

Node ka label value given values list mein hona chahiye.

**`values: SSD`**

Sirf SSD value match karni hai.

### 7.3 Apply Manifest

```bash
kubectl apply -f pod.yaml
```

Pods check karo:

```bash
kubectl get pods
```

Node placement verify karo:

```bash
kubectl get pods -o wide
```

Detailed information:

```bash
kubectl describe pod affinity-pod
```

Expected result:

```text
NAME           READY   STATUS    NODE
affinity-pod   1/1     Running   affinity-demo
```

Actual Node name aur status environment ke according verify karna hai.

### Practical Understanding

Humne kya kiya?

1. Node par `disk-type=SSD` label add kiya.
2. Pod manifest mein Node Affinity define ki.
3. `In` operator use kiya.
4. SSD value required banayi.
5. Kubernetes Scheduler ne matching Node ko eligible consider kiya.

---

## 8. Avoid a Node Using NotIn Operator

Ab second practical scenario:

Pehle example mein humne SSD Node select kiya tha.

Ab hum chahte hain ki Pod SSD Node par schedule na ho.

Requirement:

```text
Pod: avoid-affinity-pod
Node requirement: disk-type must not be SSD
Operator: NotIn
Affinity type: Required
```

### 8.1 Create Manifest

```bash
vim node-avoid.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: avoid-affinity-pod
  labels:
    app: avoid-affinity-demo
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disk-type
                operator: NotIn
                values:
                  - SSD

  containers:
    - name: demo-pod
      image: nginx:1.27
      ports:
        - containerPort: 80
```

### 8.2 Important Difference

Previous example:

```yaml
operator: In
values:
  - SSD
```

Meaning:

Node par `disk-type=SSD` hona chahiye.

Current example:

```yaml
operator: NotIn
values:
  - SSD
```

Meaning:

Node par `disk-type=SSD` nahi hona chahiye.

### 8.3 Apply Manifest

```bash
kubectl apply -f node-avoid.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

Nodes ke labels check karo:

```bash
kubectl get nodes -L disk-type
```

Expected conceptual result:

```text
NAME                 DISK-TYPE
affinity-demo        SSD
affinity-demo-m02    HDD
affinity-demo-m03    <none>
```

`avoid-affinity-pod` SSD Node par schedule nahi hona chahiye.

Woh HDD Node ya unlabeled Node par schedule ho sakta hai, provided baaki scheduling requirements satisfy hoti hain.

**Important:** `NotIn` condition missing label ko bhi match kar sakti hai. Isliye agar requirement specifically HDD Node par schedule karna hai, toh `In` operator aur `HDD` value use karo.

---

## 9. Remove a Node Label

Ab maan lo kisi Node se label remove karna hai.

Command:

```bash
kubectl label nodes affinity-demo-m02 disk-type-
```

Yahan:

- `kubectl label`: Label operation.
- `nodes`: Node resource.
- `affinity-demo-m02`: Target Node.
- `disk-type-`: `-` suffix label remove karta hai.

Verify:

```bash
kubectl get nodes -L disk-type
```

Ab `affinity-demo-m02` par `disk-type` label nahi dikhna chahiye.

**Important:** Node label remove karne se already running Pod automatically evict nahi hota, kyunki humare examples mein `IgnoredDuringExecution` use hua hai.

---

## 10. Important Node Affinity Operators

Node Affinity ke `matchExpressions` mein commonly used operators:

| Operator | Meaning |
|---|---|
| `In` | Label value given values mein hona chahiye |
| `NotIn` | Label value given values mein nahi hona chahiye |
| `Exists` | Label key present honi chahiye |
| `DoesNotExist` | Label key present nahi honi chahiye |
| `Gt` | Label value numeric comparison mein greater than honi chahiye |
| `Lt` | Label value numeric comparison mein less than honi chahiye |

Examples:

**In**

```yaml
- key: disk-type
  operator: In
  values:
    - SSD
```

**NotIn**

```yaml
- key: disk-type
  operator: NotIn
  values:
    - SSD
```

**Exists**

```yaml
- key: disk-type
  operator: Exists
```

**DoesNotExist**

```yaml
- key: disk-type
  operator: DoesNotExist
```

`Gt` aur `Lt` ke liye numeric string values use hoti hain:

```yaml
- key: cpu-generation
  operator: Gt
  values:
    - "5"
```

---

## 11. NodeSelector vs Node Affinity

Dono Node labels ke basis par Pod scheduling control karte hain, lekin flexibility alag hai.

| Feature | NodeSelector | Node Affinity |
|---|---|---|
| Basic label matching | Yes | Yes |
| `In` / `NotIn` expressions | No | Yes |
| Required scheduling | Yes | Yes |
| Preferred scheduling | No | Yes |
| Complex conditions | Limited | More flexible |
| Configuration | Simple | More expressive |

### NodeSelector Example

```yaml
spec:
  nodeSelector:
    disk-type: SSD
```

Iska meaning:

Pod sirf us Node par schedule ho sakta hai jahan `disk-type=SSD` label hai.

### Node Affinity Example

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: disk-type
                operator: In
                values:
                  - SSD
                  - HDD
```

Iska meaning:

Pod SSD ya HDD dono type ke Nodes par schedule ho sakta hai.

**Conclusion:** Simple matching ke liye `nodeSelector` sufficient hai. Complex scheduling conditions aur preferences ke liye Node Affinity better option hai.

---

## 12. Important Scheduling Rules

Node Affinity samajhne ke baad kuch practical points yaad rakhna zaroori hai.

### 12.1 Required Affinity Failure

Agar required condition kisi bhi Node par match nahi karti:

```text
Pod Status: Pending
```

Kubernetes Pod ko forcefully kisi unsuitable Node par schedule nahi karega.

### 12.2 Preferred Affinity Failure

Agar preferred Node available nahi hai, toh Scheduler doosre feasible Nodes ko consider kar sakta hai.

Lekin agar koi feasible Node nahi mila, toh Pod Pending hi rahega.

### 12.3 Node Label Change

`IgnoredDuringExecution` ka meaning hai ki existing Pod ko label change hone par automatically evict nahi kiya jayega.

### 12.4 Multiple NodeSelectorTerms

`nodeSelectorTerms` ke beech OR logic hota hai.

Example:

```yaml
nodeSelectorTerms:
  - matchExpressions:
      - key: disk-type
        operator: In
        values:
          - SSD

  - matchExpressions:
      - key: environment
        operator: In
        values:
          - production
```

Meaning:

```text
disk-type=SSD
        OR
environment=production
```

### 12.5 Multiple MatchExpressions

Ek hi `nodeSelectorTerm` ke andar multiple expressions ke beech AND logic hota hai.

Example:

```yaml
nodeSelectorTerms:
  - matchExpressions:
      - key: disk-type
        operator: In
        values:
          - SSD

      - key: environment
        operator: In
        values:
          - production
```

Meaning:

```text
disk-type=SSD
        AND
environment=production
```

Yeh distinction interview aur production troubleshooting dono ke liye important hai.

---

## 13. Troubleshooting

### Problem 1: Pod Pending State Mein Hai

Command:

```bash
kubectl describe pod affinity-pod
```

Events section check karo.

Possible reasons:

- Required Node Affinity match nahi ho rahi.
- Node par expected label missing hai.
- Label key ya value incorrect hai.
- Node NotReady hai.
- Node par sufficient resources nahi hain.
- Koi additional scheduling constraint conflict kar rahi hai.

### Problem 2: Pod Wrong Node Par Schedule Ho Gaya

Check:

```bash
kubectl get pods -o wide
kubectl get nodes -L disk-type
kubectl describe pod <pod-name>
```

Possible reasons:

- Preferred Affinity use ki gayi hai, Required nahi.
- `nodeSelectorTerms` mein OR/AND logic incorrectly samjha gaya.
- `NotIn` ke case mein unlabeled Node bhi eligible ho sakta hai.
- Node label expected value se different hai.

### Problem 3: YAML Apply Karne Par Error

Command:

```bash
kubectl apply -f pod.yaml
```

Possible reasons:

- `requiredDuringSchedulingIgnoredDuringExecution` spelling incorrect.
- `nodeSelectorTerms` spelling incorrect.
- `matchExpressions` indentation incorrect.
- `operator` value invalid.
- YAML indentation incorrect.

YAML validate karne ke liye:

```bash
kubectl apply --dry-run=client -f pod.yaml
```

### Problem 4: Node Label Add Nahi Ho Raha

Current labels check karo:

```bash
kubectl get nodes --show-labels
```

Existing label update karna ho:

```bash
kubectl label nodes <node-name> disk-type=SSD --overwrite
```

### Problem 5: Pod Anti-Affinity Ke Baad Pod Pending

Possible reason:

Agar required Pod Anti-Affinity define hai aur available topology domains mein matching Pods already present hain, toh naye Pod ko schedule karne ke liye eligible domain nahi mil sakta.

Check:

```bash
kubectl describe pod <pod-name>
kubectl get pods -o wide --show-labels
kubectl get nodes --show-labels
```

---

## 14. Useful Commands Cheat Sheet

```bash
# Create 3-node Minikube cluster
minikube start --nodes 3 --profile affinity-demo --driver=docker

# Select context
kubectl config use-context affinity-demo

# List nodes
kubectl get nodes

# List nodes with labels
kubectl get nodes --show-labels

# Show a particular label
kubectl get nodes -L disk-type

# Add SSD label
kubectl label nodes <node-name> disk-type=SSD

# Add HDD label
kubectl label nodes <node-name> disk-type=HDD

# Update existing label
kubectl label nodes <node-name> disk-type=SSD --overwrite

# Remove label
kubectl label nodes <node-name> disk-type-

# Apply Pod manifest
kubectl apply -f pod.yaml

# Check Pod placement
kubectl get pods -o wide

# Describe Pod
kubectl describe pod <pod-name>

# Validate manifest
kubectl apply --dry-run=client -f pod.yaml
```

---

## 15. Interview Questions & Answers

### Q1. What is Node Affinity in Kubernetes?

Node Affinity is a scheduling mechanism that allows us to constrain or influence Pod placement based on Node labels.

### Q2. What are the two types of Node Affinity?

1. `requiredDuringSchedulingIgnoredDuringExecution`
2. `preferredDuringSchedulingIgnoredDuringExecution`

### Q3. What is the difference between Required and Preferred Node Affinity?

Required Node Affinity is a hard scheduling constraint. If no Node satisfies the condition, the Pod remains Pending.

Preferred Node Affinity is a soft scheduling preference. Kubernetes tries to schedule the Pod on matching Nodes but can choose another feasible Node if necessary.

### Q4. What happens if a Node label changes after a Pod is scheduled?

For both `IgnoredDuringExecution` types, the existing Pod is not automatically evicted just because the label no longer matches.

### Q5. What is the difference between In and NotIn operators?

- `In`: Node label value must match one of the specified values.
- `NotIn`: Node label value must not match any of the specified values.

### Q6. What is Pod Anti-Affinity?

Pod Anti-Affinity allows us to prevent or discourage matching Pods from being scheduled within the same topology domain.

It is useful for improving application availability by distributing replicas across Nodes or other failure domains.

### Q7. What is the difference between Node Affinity and Pod Anti-Affinity?

Node Affinity selects Nodes based on Node labels.

Pod Anti-Affinity selects placement based on the presence of other matching Pods within a topology domain.

### Q8. What is the difference between NodeSelector and Node Affinity?

NodeSelector supports simple label matching, whereas Node Affinity supports advanced expressions, required constraints, and preferred scheduling rules.

### Q9. What happens if Required Node Affinity cannot find a matching Node?

The Pod remains Pending until a suitable Node becomes available or its scheduling requirements change.

### Q10. Does Preferred Node Affinity guarantee that a Pod will run on a preferred Node?

No. It only influences scheduling preference. The Scheduler can select another feasible Node.

### Q11. What is topologyKey in Pod Anti-Affinity?

`topologyKey` identifies the Node label used to define a topology domain.

For example, `kubernetes.io/hostname` defines a Node-level topology domain.

### Q12. How can you schedule a Pod on SSD or HDD Nodes?

Use Node Affinity with the `In` operator and both values:

```yaml
- key: disk-type
  operator: In
  values:
    - SSD
    - HDD
```

### Q13. How can you avoid SSD Nodes?

Use Node Affinity with the `NotIn` operator:

```yaml
- key: disk-type
  operator: NotIn
  values:
    - SSD
```

Remember that a missing label can also satisfy `NotIn`.

---

## 16. Practical Checklist

- [ ] Create a 3-node Minikube cluster.
- [ ] Verify the active Kubernetes context.
- [ ] Add `disk-type=SSD` label to the first Node.
- [ ] Add `disk-type=HDD` label to the second Node.
- [ ] Verify labels using `kubectl get nodes -L disk-type`.
- [ ] Create a Pod with Required Node Affinity.
- [ ] Use `In` operator to select SSD Node.
- [ ] Verify Pod placement using `kubectl get pods -o wide`.
- [ ] Create another Pod with `NotIn` operator.
- [ ] Verify that it avoids the SSD Node.
- [ ] Remove a Node label using `kubectl label nodes <node> disk-type-`.
- [ ] Understand Required vs Preferred scheduling.
- [ ] Understand Node Affinity vs Pod Anti-Affinity.
- [ ] Understand OR logic between `nodeSelectorTerms`.
- [ ] Understand AND logic between expressions in a single term.

---

## 17. Quick Revision Cheat Sheet

| Requirement | Solution |
|---|---|
| Pod must run on SSD Node | Required Node Affinity + `In` |
| Pod should prefer SSD Node | Preferred Node Affinity |
| Pod must avoid SSD Node | Required Node Affinity + `NotIn` |
| Pod can run on SSD or HDD | `In` with both values |
| Pod must run where label exists | `Exists` |
| Pod must run where label is absent | `DoesNotExist` |
| Matching Pods should avoid same Node | Pod Anti-Affinity |
| Simple Node label matching | NodeSelector |

---

## 18. Final Mental Model

Node Affinity ko is tarah yaad rakho:

```text
Node Labels
    |
    v
Node Affinity Rules
    |
    v
Kubernetes Scheduler
    |
    v
Matching Nodes
    |
    v
Pod Scheduling
```

- **Node labels:** Node ki properties describe karte hain.
- **Node Affinity:** Pod ki placement requirements define karti hai.
- **Required:** Condition satisfy hona mandatory hai.
- **Preferred:** Condition ko preference milti hai, guarantee nahi.
- **In:** Specified value match honi chahiye.
- **NotIn:** Specified value match nahi honi chahiye.
- **Pod Anti-Affinity:** Matching Pods ko same topology domain mein place hone se rokta ya discourage karta hai.

Ek production example:

Maan lo ShopSphere mein Order Service ke 3 replicas hain.

Agar teeno replicas ek hi Node par run kar rahe hain aur woh Node fail ho gaya, toh service availability impact ho sakti hai.

Pod Anti-Affinity ke through hum replicas ko different Nodes par distribute kar sakte hain.

Agar kisi service ko SSD storage ki requirement hai, toh Node Affinity ke through usko SSD-labeled Nodes par schedule kar sakte hain.

**Final difference yaad rakho:**

- Node Affinity = Pod ko kis Node par place karna hai.
- Node Anti-Affinity through `NotIn` = Kis Node label ko avoid karna hai.
- Pod Anti-Affinity = Similar Pods ko ek hi topology domain mein place hone se rokna hai.

---

## 19. Next Topic

**Recommended next topic: Pod Affinity vs Pod Anti-Affinity – Advanced Scheduling**

Ismein hum detail mein samjhenge:

- Pod Affinity ka use case.
- Pod Anti-Affinity ka practical use.
- `topologyKey` ka role.
- Required vs Preferred Pod Anti-Affinity.
- Application replicas ko multiple Nodes par distribute karna.

