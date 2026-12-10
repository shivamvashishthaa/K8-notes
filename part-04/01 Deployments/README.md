# Kubernetes – Deployments in Kubernetes

## 1. Introduction – Why Do We Need Deployments?

Pichhle topic mein humne Pods, Labels aur Selectors ke baare mein padha tha.

Ab question hai:

**Agar Kubernetes mein Pods already available hain, toh Deployments ki zaroorat kyun hai?**

Isko samajhne ke liye pehle Pods ke limitations samajhte hain.

### Problems with Standalone Pods

Imagine karo humne ek Nginx Pod create kiya hai.

Ab teen situations consider karo:

1. **Pod crash ho gaya:** Pod delete ya crash hone ke baad Kubernetes standalone Pod ko automatically recreate nahi karta.
2. **Traffic increase ho gaya:** Agar humein 5 Pods chahiye, toh manually multiple Pods create karne padenge.
3. **Application update karni hai:** Existing Pods ko update karte waqt downtime avoid karna difficult ho sakta hai.

Ye problems solve karne ke liye Kubernetes mein Deployments use hote hain.

## 2. Nature of Pods – Ephemeral

Pod ephemeral nature ka hota hai.

Ephemeral ka meaning hai temporary.

Agar standalone Pod delete ho jata hai:

- Pod object remove ho jata hai.
- Us Pod ka IP address release ho sakta hai.
- Pod ke andar chal raha container terminate ho jata hai.
- Kubernetes standalone Pod ko automatically recreate nahi karta.

**Important:** Pod ka IP permanent nahi hota. Naya Pod create hone par usko generally naya IP milta hai.

Isi problem ko solve karne ke liye hum Controllers use karte hain, jaise Deployment aur ReplicaSet.

## 3. What is a Deployment?

Deployment Kubernetes ka higher-level resource hai jo application ki desired state define karta hai.

Deployment Kubernetes ko batata hai:

1. Kaunsi container image run karni hai.
2. Kitne Pod replicas chahiye.
3. Pods ko identify karne ke liye kaunse labels aur selectors use karne hain.
4. Application update karne ki strategy kya hogi.

Example:

Agar hum Kubernetes ko bolte hain:

- Application: Nginx
- Replicas: 3
- Image: nginx:1.27

Toh Kubernetes ka desired state hoga ki 3 Nginx Pods available hon.

Agar ek Pod delete ho jata hai, Kubernetes automatically replacement create karne ki koshish karega.

### Deployment in simple words

Deployment Kubernetes ko instruction deta hai:

"Is application ko run karo, iski 3 copies maintain karo, agar koi Pod fail ho toh replacement create karo aur application update karte waqt controlled rollout perform karo."

## 4. Deployment Architecture

Deployment directly Pods ko manage nahi karta. Iske beech mein ReplicaSet hota hai.

Architecture:

Deployment → ReplicaSet → Pods → Containers

### Responsibility of each component

| Component | Responsibility |
|---|---|
| Deployment | ReplicaSets aur application rollout lifecycle manage karta hai |
| ReplicaSet | Desired number of Pods maintain karta hai |
| Pod | Containers ko run karta hai |
| Container | Actual application execute karta hai |

### Restaurant analogy

Imagine karo ek restaurant hai:

- Restaurant Manager = Deployment
- Staff Manager / Headcount Controller = ReplicaSet
- Chefs = Pods
- Actual cooking process = Containers mein running application

Agar ek chef restaurant chhod deta hai, manager replacement arrange karta hai.

Agar restaurant busy ho jata hai, additional chefs arrange kiye jaate hain.

Agar menu update hota hai, toh existing staff ko gradually naye process par shift kiya ja sakta hai.

Isi tarah Deployment application lifecycle manage karta hai.

## 5. Creating Deployment Using Imperative Commands

Deployment create karne ke liye:

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:latest \
  --replicas=2
```

### Command explanation

- `kubectl`: Kubernetes cluster se interact karne ka CLI.
- `create deployment`: Naya Deployment resource create karta hai.
- `nginx-deployment`: Deployment ka naam.
- `--image=nginx:latest`: Container image.
- `--replicas=2`: Desired Pod count 2.

### Verify Deployment

```bash
kubectl get deployments
```

Short form:

```bash
kubectl get deploy
```

More details:

```bash
kubectl get deployments -o wide
```

Ismein image, selector aur available replica information dekh sakte hain.

### Check ReplicaSets

```bash
kubectl get rs
```

`rs` ka meaning ReplicaSet hai.

### Check Pods

```bash
kubectl get pods
```

Ab tumhe Deployment, ReplicaSet aur Pods ka relationship dikhai dega.

## 6. Understanding Resource Naming

Example:

```text
nginx-deployment
       |
       v
nginx-deployment-7d8f9c6b
       |
       v
nginx-deployment-7d8f9c6b-x2abc
```

Naming pattern generally:

- Deployment: `nginx-deployment`
- ReplicaSet: Deployment name + generated hash
- Pod: ReplicaSet name + generated suffix

Isse resources ka relationship samajhne mein help milti hai.

**Important:** Ye naming convention hai, ownership verify karne ka reliable method nahi. Actual ownership `ownerReferences` se verify hoti hai.

```bash
kubectl get rs -o yaml
kubectl get pods -o yaml
```

YAML output mein `metadata.ownerReferences` check karo.

## 7. Deployment Manifest – YAML Structure

Kubernetes manifest ke four basic blocks:

1. `apiVersion`
2. `kind`
3. `metadata`
4. `spec`

Deployment ke andar additional important fields:

- `replicas`
- `selector`
- `template`
- `containers`

### Complete Deployment YAML

File: `nginx-deployment.yaml`

```yaml
# Kubernetes Deployment API version
apiVersion: apps/v1

# Resource type
kind: Deployment

# Deployment metadata
metadata:
  name: nginx-deployment
  labels:
    app: nginx

# Desired state of Deployment
spec:

  # Maintain 3 Pod replicas
  replicas: 3

  # Deployment will manage Pods matching these labels
  selector:
    matchLabels:
      app: nginx

  # Blueprint used to create every Pod
  template:

    # Metadata of Pods
    metadata:
      labels:
        app: nginx

    # Pod specification
    spec:
      containers:

        # Container configuration
        - name: nginx-container
          image: nginx:1.27

          ports:
            - containerPort: 80
```

### Important YAML concepts

**A. apiVersion**

```yaml
apiVersion: apps/v1
```

Deployment resource ke liye API version define karta hai.

API version discover karne ke liye:

```bash
kubectl api-resources | grep -i deployment
```

**B. kind**

```yaml
kind: Deployment
```

Kubernetes ko batata hai ki hum kaunsa resource create kar rahe hain.

**C. metadata**

```yaml
metadata:
  name: nginx-deployment
  labels:
    app: nginx
```

Ye Deployment object ki metadata hai, Pod ki nahi.

**D. replicas**

```yaml
replicas: 3
```

Kubernetes ko instruction deta hai ki 3 Pod replicas maintain karne hain.

**E. selector**

```yaml
selector:
  matchLabels:
    app: nginx
```

Deployment ko batata hai ki woh kin Pods ko manage karega.

**F. template**

```yaml
template:
  metadata:
    labels:
      app: nginx
```

Ye Pods create karne ka blueprint hai.

Template ke andar defined labels selector se match hone chahiye.

**G. containers**

```yaml
containers:
  - name: nginx-container
    image: nginx:1.27
```

Actual container configuration yahan define hoti hai.

**Important distinction:**

- `metadata.labels` = Deployment object ke labels.
- `spec.selector.matchLabels` = Deployment kin Pods ko select karega.
- `spec.template.metadata.labels` = Create hone wale Pods ke labels.

Selector aur Pod template labels ka match hona mandatory hai.

## 8. Applying Deployment Manifest

Deployment create karne ke liye:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

Detailed information:

```bash
kubectl get deployments -o wide
```

## 9. Self-Healing – What Happens When a Pod Is Deleted?

Standalone Pod ke case mein Pod delete hone ke baad Kubernetes automatically replacement create nahi karta.

Lekin Deployment ke case mein ReplicaSet desired replica count maintain karta hai.

Example:

Desired replicas = 3

Current Pods = 3

Ab hum ek Pod delete kar dete hain:

```bash
kubectl get pods
```

Kisi ek Pod ko delete karo:

```bash
kubectl delete pod <pod-name>
```

Dobara check karo:

```bash
kubectl get pods
```

Kubernetes ka ReplicaSet controller observe karega:

```text
Desired Pods = 3
Current Pods = 2
```

Ab controller replacement Pod create karega.

Eventually:

```text
Desired Pods = 3
Current Pods = 3
```

Is process ko reconciliation kehte hain.

**Important:** Replacement Pod ka naam aur IP purane Pod se different ho sakta hai.

Self-healing ka meaning ye nahi ki same Pod restart ya restore hota hai. Generally replacement Pod create hota hai.

## 10. Understanding Reconciliation Loop

Kubernetes continuously desired state aur actual state compare karta hai.

Example:

```text
Desired State: 3 Pods
Actual State:  2 Pods
        |
        v
Kubernetes detects mismatch
        |
        v
ReplicaSet creates replacement Pod
        |
        v
Actual State: 3 Pods
```

Is continuous process ko reconciliation loop kehte hain.

### Desired State vs Actual State

| Desired State | Actual State | Action |
|---|---|---|
| 3 Pods | 3 Pods | No change required |
| 3 Pods | 2 Pods | Create 1 Pod |
| 3 Pods | 4 Pods | Remove excess Pod |
| 2 Pods | 3 Pods | Scale down to 2 |

## 11. Describing a Deployment

Command:

```bash
kubectl describe deployment nginx-deployment
```

Ye command Deployment ke baare mein detailed information deti hai.

### Important fields

**A. Name**

Deployment ka naam.

**B. Namespace**

Deployment kis namespace mein exist karta hai.

**C. Labels**

Deployment object par attached labels.

**D. Annotations**

Additional metadata.

Example:

```text
deployment.kubernetes.io/revision: 1
```

Ye annotation Deployment revision track karne mein help karta hai.

**E. Selector**

Deployment kin Pods ko manage karta hai.

**F. Replicas**

Example:

```text
Replicas: 3 desired | 3 updated | 3 total | 3 available | 0 unavailable
```

Inka meaning:

| Field | Meaning |
|---|---|
| Desired | Kitne replicas chahiye |
| Updated | Latest Deployment version par kitne replicas hain |
| Total | Total existing replicas |
| Available | Minimum availability conditions satisfy karne wale Pods |
| Unavailable | Desired replicas mein se unavailable replicas |

**G. StrategyType**

Example:

```text
StrategyType: RollingUpdate
```

Batata hai ki update ke waqt Pods ko gradually replace kiya jayega.

**H. Pod Template**

Deployment ka Pod blueprint:

- Pod labels
- Container name
- Container image
- Container ports
- Environment variables
- Volumes etc.

**I. Conditions**

Deployment ki current conditions batati hain.

Common conditions:

- `Available`: Required availability satisfy ho rahi hai ya nahi.
- `Progressing`: Deployment progress kar raha hai ya successfully complete hua hai.

**J. Events**

Deployment ke related events dikhata hai.

Example:

```text
Normal  ScalingReplicaSet
```

Events troubleshooting mein useful hote hain.

## 12. Scaling Deployments

Suppose currently 5 replicas hain aur humein 2 chahiye.

### Method 1 – Manifest Update

YAML mein:

```yaml
spec:
  replicas: 2
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

### Method 2 – Imperative Command

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

Kubernetes ReplicaSet ko 2 replicas maintain karne ka instruction dega.

**Production note:** Agar tum manifest ko source of truth maan rahe ho, toh direct `kubectl scale` ke baad YAML mein bhi replicas update karna chahiye. Warna future `kubectl apply` se purani desired count wapas aa sakti hai.

## 13. Deployment vs ReplicaSet

| Feature | Deployment | ReplicaSet |
|---|---|---|
| Pod count maintain | ReplicaSet ke through | Yes |
| Self-healing | Yes, indirectly through ReplicaSet | Yes |
| Scaling | Yes | Yes |
| Rolling updates | Yes | No built-in rollout management |
| Rollback | Yes, rollout history ke through | No equivalent Deployment rollout workflow |
| Lifecycle management | Higher-level management | Pod replica management |

**Short answer:**

ReplicaSet ka primary responsibility desired number of Pods maintain karna hai.

Deployment ReplicaSets ko manage karta hai aur application rollout, updates aur rollback provide karta hai.

## 14. What is Rolling Update?

Rolling Update ek Deployment strategy hai jisme old version ke Pods ko gradually new version ke Pods se replace kiya jata hai.

Example:

Current state:

```text
3 Pods → nginx:1.27
```

We update image:

```text
3 Pods → nginx:1.28
```

Kubernetes generally:

1. New ReplicaSet create karta hai.
2. New version ke Pods gradually create karta hai.
3. New Pods ready hone par old Pods gradually scale down karta hai.
4. Eventually new version ke 3 Pods available ho jaate hain.

Isse application update ke time downtime minimize kiya ja sakta hai.

**Important:** Rolling Update zero downtime guarantee nahi karta. Proper readiness probes, sufficient replicas, application compatibility aur availability configuration bhi important hain.

Rolling Update ki detailed working next topic mein cover karenge.

## 15. Rolling Update – maxSurge and maxUnavailable

Deployment rolling update mein do important settings hoti hain.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

### maxSurge

Desired replicas ke upar kitne additional Pods temporarily create ho sakte hain.

Example:

Desired replicas = 4

`maxSurge: 25%`

Maximum 1 extra Pod create ho sakta hai.

Maximum temporary Pods = 5.

### maxUnavailable

Update ke time desired replicas mein se maximum kitne Pods unavailable ho sakte hain.

Example:

Desired replicas = 4

`maxUnavailable: 25%`

Maximum 1 Pod unavailable ho sakta hai.

**Note:** Percentage values Kubernetes rounding rules ke according calculate hoti hain. Defaults generally `maxSurge: 25%` aur `maxUnavailable: 25%` hote hain.

## 16. Important Interview Questions

### Q1. Why should we not use standalone Pods in production?

Standalone Pods do not provide automatic replacement, replica management or controlled application rollout. Deployments provide these capabilities through ReplicaSets and rollout management.

### Q2. What is the difference between Deployment and ReplicaSet?

ReplicaSet maintains the desired number of Pods, whereas Deployment manages ReplicaSets and provides rollout, update and rollback capabilities.

### Q3. What happens when a Pod managed by a Deployment crashes?

The ReplicaSet controller detects that the actual number of Pods is lower than the desired number and creates a replacement Pod.

### Q4. What is Desired State?

Desired State is the configuration declared by the user, such as the required number of replicas and container image.

Kubernetes continuously reconciles the actual cluster state with this desired state.

### Q5. What is a Reconciliation Loop?

It is the continuous process in which Kubernetes controllers compare desired state with actual state and take corrective actions when they differ.

### Q6. Does Deployment directly manage Pods?

No. Deployment manages ReplicaSets, and ReplicaSets manage Pods.

### Q7. What happens when we update the container image in a Deployment?

A new ReplicaSet is generally created and Kubernetes gradually replaces old Pods with new Pods according to the configured rollout strategy.

### Q8. Does Rolling Update guarantee zero downtime?

No. It helps minimize downtime, but zero downtime also depends on readiness probes, application behavior, replica availability and correct configuration.

---

## 17. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl create deployment nginx-deployment --image=nginx:latest --replicas=2` | Create Deployment |
| `kubectl get deployments` | List Deployments |
| `kubectl get deploy -o wide` | Deployment details |
| `kubectl get rs` | List ReplicaSets |
| `kubectl get pods` | List Pods |
| `kubectl describe deployment nginx-deployment` | Detailed Deployment information |
| `kubectl apply -f nginx-deployment.yaml` | Apply manifest |
| `kubectl scale deployment nginx-deployment --replicas=2` | Scale Deployment |
| `kubectl delete pod <pod-name>` | Delete a Pod for testing self-healing |
| `kubectl rollout status deployment/nginx-deployment` | Check rollout status |
| `kubectl rollout history deployment/nginx-deployment` | View rollout history |

## 18. Learning Checklist

- [ ] Why standalone Pods are insufficient for production.
- [ ] What ephemeral means.
- [ ] What a Deployment is.
- [ ] Deployment → ReplicaSet → Pod → Container architecture.
- [ ] Create Deployment using imperative command.
- [ ] Create Deployment using YAML manifest.
- [ ] Understand `replicas`, `selector` and `template`.
- [ ] Understand Deployment self-healing.
- [ ] Understand desired state and actual state.
- [ ] Understand reconciliation loop.
- [ ] Read `kubectl describe deployment` output.
- [ ] Scale Deployment.
- [ ] Understand Deployment vs ReplicaSet.
- [ ] Understand Rolling Update, `maxSurge` and `maxUnavailable`.

## 19. Next Learning Topic

**Deployment – Rolling Updates, Rollbacks and Revision History**

Iske andar hum detail mein samjhenge:

1. Image update karne par new ReplicaSet kaise create hota hai.
2. Old aur new ReplicaSets kaise work karte hain.
3. Rolling Update ka actual lifecycle.
4. `kubectl rollout history`
5. `kubectl rollout undo`
6. Failed deployment ko rollback kaise karte hain.

Pehle current Deployment topic ka understanding test complete karenge, uske baad next topic par move karenge.
