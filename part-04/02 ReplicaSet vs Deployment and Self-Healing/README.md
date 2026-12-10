# Kubernetes – ReplicaSet vs Deployment, Scaling, Rolling Updates & Rollbacks

## 1. Introduction

Kubernetes mein Pod application ka actual workload run karta hai. Lekin production mein directly Pods create karna sufficient nahi hota.

Humein aise controllers chahiye jo:

- Required number of Pods maintain karein.
- Failed Pods ko automatically replace karein.
- Application ko scale up/down karein.
- Application ke naye versions deploy karein.
- Zarurat padne par previous version par rollback karein.

Iske liye Kubernetes mein do important components hain:

1. **ReplicaSet**
2. **Deployment**

---

## 2. Restaurant Analogy – Deployment, ReplicaSet and Pods

In teeno ko samajhne ke liye restaurant example:

| Restaurant | Kubernetes |
|---|---|
| Chef | Pod |
| Restaurant Manager | ReplicaSet |
| Restaurant Owner | Deployment |

### Chef – Pod

Chef actual cooking karta hai.

Similarly, Pod actual application containers run karta hai.

### Restaurant Manager – ReplicaSet

Manager ensure karta hai ki restaurant mein required number of chefs available hon.

Similarly, ReplicaSet ensure karta hai ki specified number of Pods continuously running hon.

### Restaurant Owner – Deployment

Owner manager ko manage karta hai aur decide karta hai:

- Kab naye chefs hire karne hain.
- Kab old chefs replace karne hain.
- Kab staffing increase/decrease karni hai.
- Agar naya decision galat ho gaya toh previous arrangement par kaise return karna hai.

Similarly, Deployment ReplicaSet ko manage karta hai aur rolling updates, rollbacks aur revision history provide karta hai.

**Remember:**

Deployment → ReplicaSet → Pod

Deployment directly Pods create/delete nahi karta. ReplicaSet ke through Pods manage hote hain.

---

## 3. Why Deployment Instead of ReplicaSet?

ReplicaSet already provide karta hai:

- Self-healing.
- Desired replica count maintain karna.
- Scaling.

Lekin ReplicaSet independently convenient rollout management provide nahi karta.

Deployment additional capabilities provide karta hai:

| Feature | ReplicaSet | Deployment |
|---|---|---|
| Self-healing | Yes | Yes, through ReplicaSet |
| Scaling | Yes | Yes |
| Rolling Updates | No built-in rollout orchestration | Yes |
| Rollbacks | No built-in revision rollback | Yes |
| Revision History | No deployment revision history | Yes |
| Declarative updates | Limited | Yes |
| Production usage | Usually indirectly managed | Preferred |

**Conclusion:** Production mein stateless applications ke liye generally Deployment use karte hain. Deployment internally ReplicaSets create aur manage karta hai.

---

## 4. Deployment Manifest

Deployment manifest ka structure ReplicaSet manifest jaisa hi hota hai. Main difference `kind` mein hota hai.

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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Manifest Explanation

**apiVersion**

```yaml
apiVersion: apps/v1
```

Deployment Kubernetes ke `apps/v1` API group mein available hai.

**kind**

```yaml
kind: Deployment
```

Kubernetes ko batata hai ki hum Deployment resource create kar rahe hain.

**metadata**

```yaml
metadata:
  name: nginx-deployment
```

Deployment ka naam define karta hai.

**replicas**

```yaml
replicas: 3
```

Desired state mein 3 Pods hone chahiye.

**selector**

```yaml
selector:
  matchLabels:
    app: nginx
```

Deployment ko batata hai ki kaunse Pods uske ReplicaSet ke through manage honge.

**template**

```yaml
template:
  metadata:
    labels:
      app: nginx
```

Naye Pods create karne ke liye template provide karta hai.

Important: `selector.matchLabels` aur Pod template ke labels compatible hone chahiye.

**containers**

```yaml
containers:
  - name: nginx
    image: nginx:1.27
```

Container ka naam aur Docker image define karta hai.

---

## 5. Create Deployment

Manifest apply karne ke liye:

```bash
kubectl apply -f deployment.yaml
```

Deployment verify karo:

```bash
kubectl get deployments
```

Short command:

```bash
kubectl get deploy
```

Pods check karo:

```bash
kubectl get pods
```

ReplicaSets check karo:

```bash
kubectl get rs
```

### Deployment Output

Example:

```text
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   3/3     3            3
```

| Column | Meaning |
|---|---|
| READY | Ready Pods / Desired Pods |
| UP-TO-DATE | Latest Deployment specification ke according updated Pods |
| AVAILABLE | Available Pods |

Agar `READY 3/3` hai, toh desired 3 mein se 3 Pods ready hain.

---

## 6. What Happens Behind the Scenes?

Jab Deployment create hota hai:

1. Kubernetes Deployment create karta hai.
2. Deployment automatically ReplicaSet create karta hai.
3. ReplicaSet required number of Pods create karta hai.
4. Pods ke andar containers run hote hain.

Hierarchy:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pod 1
Pod 2
Pod 3
```

Kubernetes ownership references maintain karta hai:

- ReplicaSet ka owner Deployment hota hai.
- Pod ka owner ReplicaSet hota hai.

In relationships ko inspect karne ke liye:

```bash
kubectl describe deployment nginx-deployment
```

```bash
kubectl get rs
```

```bash
kubectl describe rs <replicaset-name>
```

```bash
kubectl describe pod <pod-name>
```

**Important:** Resource names mein aksar Deployment ka naam ReplicaSet mein aur ReplicaSet ka naam Pod mein recognizable hota hai. Lekin actual ownership verify karne ke liye `ownerReferences` inspect karna zyada reliable hai.

---

## 7. Scaling a Deployment

Scaling ka matlab desired Pods ki quantity change karna hai.

### Scale Up – 3 to 5 Pods

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Kya hoga?

1. Deployment desired replica count ko 5 update karega.
2. Deployment managed ReplicaSet ko scale karega.
3. ReplicaSet 2 additional Pods create karega.
4. Final desired count 5 ho jayega.

Verify:

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

### Scale Down – 5 to 2 Pods

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

ReplicaSet extra Pods terminate karega aur desired count 2 maintain karega.

**Remember:** Deployment ReplicaSet manage karta hai. ReplicaSet Pods manage karta hai.

---

## 8. Self-Healing – Manually Delete a Pod

Suppose Deployment ke through 2 Pods running hain.

Agar hum manually ek Pod delete kar dein:

```bash
kubectl delete pod <pod-name>
```

Toh kya hoga?

1. Pod terminate ho jayega.
2. ReplicaSet observe karega ki actual Pods 1 hain.
3. Desired Pods 2 hain.
4. ReplicaSet replacement Pod create karega.

Verify:

```bash
kubectl get pods -w
```

`-w` ka meaning hai watch mode. Ye resource changes continuously display karta hai.

**Interview Point:** Pod delete hone ke baad replacement create karne ki immediate responsibility ReplicaSet ki hoti hai, Deployment ki directly nahi.

---

## 9. Deleting a Deployment

Command:

```bash
kubectl delete deployment nginx-deployment
```

Normally Kubernetes cascading deletion ke through:

- Deployment delete hota hai.
- Uska owned ReplicaSet delete hota hai.
- ReplicaSet ke owned Pods delete hote hain.

Verify:

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
```

Note: Kubernetes deletion propagation policy change ki ja sakti hai. Upar wala behavior normal cascading deletion ko represent karta hai.

---

# 10. Rolling Updates

Rolling Update Deployment ka sabse important production feature hai.

### Problem Without Rolling Updates

Suppose production application version `v1` par running hai aur humein `v2` deploy karna hai.

Agar hum:

1. Saare old Pods terminate kar dein.
2. Uske baad naye Pods create karein.

Toh beech mein application unavailable ho sakti hai.

Isse downtime ho sakta hai.

### Rolling Update Solution

Deployment gradually old Pods ko new Pods se replace karta hai.

Example:

Initial state:

```text
Pod 1 -> v1
Pod 2 -> v1
Pod 3 -> v1
```

Update ke during:

```text
Pod 1 -> v2
Pod 2 -> v1
Pod 3 -> v1
```

Next:

```text
Pod 1 -> v2
Pod 2 -> v2
Pod 3 -> v1
```

Final:

```text
Pod 1 -> v2
Pod 2 -> v2
Pod 3 -> v2
```

Users application access karte reh sakte hain, provided sufficient healthy Pods available hon.

### Important Technical Clarification

Rolling Update mein Kubernetes existing Pods ka image in-place change nahi karta.

Instead:

1. Deployment new ReplicaSet create karta hai.
2. New ReplicaSet ke Pods gradually create hote hain.
3. Old ReplicaSet ke Pods gradually scale down hote hain.
4. Final state mein new ReplicaSet desired replicas maintain karta hai.

Old ReplicaSet usually zero replicas par retained rehta hai, taaki rollback possible ho.

### Is It Always Zero Downtime?

Nahi. Rolling Update alone zero-downtime guarantee nahi karta.

Reliable rollout ke liye important factors:

- Readiness probes.
- Appropriate `maxSurge`.
- Appropriate `maxUnavailable`.
- Application startup time.
- Backward-compatible application changes.
- Sufficient cluster capacity.

---

## 11. Update Image Using kubectl set image

Suppose current image:

```yaml
image: nginx:1.27
```

Ab humein `nginx:1.28` par update karna hai.

Command:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

Command breakdown:

| Part | Meaning |
|---|---|
| `kubectl set image` | Container image update karna |
| `deployment/nginx-deployment` | Target Deployment |
| `nginx` | Container name |
| `nginx:1.28` | New image and tag |

**Important:** `nginx` container name hai, Deployment ka naam nahi.

### Verify Rollout

```bash
kubectl rollout status deployment/nginx-deployment
```

Expected output:

```text
deployment "nginx-deployment" successfully rolled out
```

Pods check:

```bash
kubectl get pods
```

Image inspect:

```bash
kubectl describe pod <pod-name>
```

Ya:

```bash
kubectl get deployment nginx-deployment -o yaml
```

---

## 12. What Happens During Image Update?

Suppose old image `nginx:1.27` hai.

Jab image `nginx:1.28` mein update karte hain:

```text
Deployment
    |
    |---- Old ReplicaSet
    |        |
    |        |---- Old Pods (nginx:1.27)
    |
    |---- New ReplicaSet
             |
             |---- New Pods (nginx:1.28)
```

Deployment new ReplicaSet create karta hai.

Gradually:

- New ReplicaSet scale up hota hai.
- Old ReplicaSet scale down hota hai.
- Old Pods retire hote hain.
- New Pods application serve karte hain.

Verify:

```bash
kubectl get rs
```

```bash
kubectl get pods
```

**Key Point:** Har new Deployment revision ke liye updated Pod template ke according new ReplicaSet create ho sakta hai.

---

# 13. Rollback a Deployment

Suppose humne image update karke `nginx:1.28` deploy kiya.

Lekin production mein naye version mein bug aa gaya.

Ab humein previous stable version `nginx:1.27` par return karna hai.

Deployment rollback provide karta hai.

### Rollout History

```bash
kubectl rollout history deployment/nginx-deployment
```

Is command se Deployment ki available revisions inspect kar sakte hain.

Specific revision details:

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

### Rollback

```bash
kubectl rollout undo deployment/nginx-deployment
```

Kubernetes previous revision par return karega.

Verify:

```bash
kubectl rollout status deployment/nginx-deployment
```

```bash
kubectl get rs
```

```bash
kubectl get pods
```

Image verify:

```bash
kubectl describe pod <pod-name>
```

### Rollback Internally Kaise Work Karta Hai?

Suppose:

```text
Revision 1 -> nginx:1.27
Revision 2 -> nginx:1.28
```

Revision 2 mein issue aaya.

Rollback command:

```bash
kubectl rollout undo deployment/nginx-deployment
```

Ab Deployment previous Pod template restore karega.

Previous ReplicaSet ko scale up kiya ja sakta hai aur current ReplicaSet ko scale down kiya jayega.

Ye bhi rolling update mechanism use karta hai.

### Rollback to Specific Revision

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

**Important:** Rollback available revision history par depend karta hai. Deployment ki revision history limit configure ki ja sakti hai.

---

## 14. Declarative Configuration vs Imperative Commands

Deployment update ke do common approaches:

**Imperative command:**

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

**Declarative approach:**

Manifest mein image update karo:

```yaml
image: nginx:1.28
```

Phir:

```bash
kubectl apply -f deployment.yaml
```

Production mein manifests ko Git mein maintain karna better approach hai.

Ek important warning: `kubectl rollout undo` live Deployment ko change karta hai, lekin zaroori nahi ki aapki Git manifest ya last-applied configuration bhi update ho.

Isliye Git-based deployment workflow mein desired configuration ko source of truth maintain karo. Rollback ke baad Git manifest ko bhi intended stable version ke saath synchronize karo.

---

# 15. ReplicaSet vs Deployment – Final Comparison

| Responsibility | ReplicaSet | Deployment |
|---|---|---|
| Desired Pods maintain karna | Yes | Through ReplicaSet |
| Failed Pod replace karna | Yes | Through ReplicaSet |
| Scaling | Yes | Yes |
| Rolling Update orchestration | No | Yes |
| Rollback | No built-in revision rollback | Yes |
| Revision history | No | Yes |
| New ReplicaSet create karna | No | Yes |
| Direct Pod management | Yes | No |

### One-Line Summary

- **Pod:** Container run karta hai.
- **ReplicaSet:** Desired number of Pods maintain karta hai.
- **Deployment:** ReplicaSets manage karta hai aur rollout/rollback provide karta hai.

---

# 16. Deployment Best Practices

1. **Stateless applications ke liye Deployment prefer karo.**

2. **Meaningful labels use karo.**

   Example:

   ```yaml
   labels:
     app: order-service
     environment: production
   ```

3. **Specific image tags use karo.**

   Better:

   ```yaml
   image: nginx:1.28
   ```

   Avoid:

   ```yaml
   image: nginx:latest
   ```

4. **Rollout status verify karo.**

   ```bash
   kubectl rollout status deployment/nginx-deployment
   ```

5. **Production se pehle lower environment mein test karo.**

6. **Readiness aur liveness probes configure karo.**

7. **Resource requests and limits define karo.**

8. **Rolling update strategy ko workload ke according configure karo.**

9. **Deployment manifests Git mein maintain karo.**

10. **Rollback ke liye revision history aur previous configuration available rakho.**

---

# 17. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `kubectl apply -f deployment.yaml` | Deployment create/update |
| `kubectl get deploy` | Deployments list |
| `kubectl describe deploy <name>` | Deployment details |
| `kubectl get rs` | ReplicaSets list |
| `kubectl get pods` | Pods list |
| `kubectl scale deployment/<name> --replicas=5` | Scale up/down |
| `kubectl set image deployment/<name> <container>=<image>` | Image update |
| `kubectl rollout status deployment/<name>` | Rollout status |
| `kubectl rollout history deployment/<name>` | Revision history |
| `kubectl rollout undo deployment/<name>` | Previous revision par rollback |
| `kubectl rollout undo deployment/<name> --to-revision=1` | Specific revision rollback |
| `kubectl delete deployment <name>` | Deployment delete |
| `kubectl get pods -w` | Pods watch mode |

---

# 18. Interview Questions and Answers

### Q1. Why are Pods not directly used in production?

A bare Pod does not have a controller to maintain its desired availability. If it gets deleted or fails, Kubernetes does not automatically recreate that standalone Pod.

In production, we generally use Deployments for stateless workloads so Kubernetes can maintain the desired number of application replicas.

### Q2. What is a ReplicaSet?

A ReplicaSet is a Kubernetes controller responsible for maintaining a specified number of identical Pods.

It continuously compares the desired state with the actual state and creates or deletes Pods to reconcile the difference.

### Q3. What problem does ReplicaSet solve?

It solves the Pod self-healing and replica management problem.

If a Pod gets deleted, the ReplicaSet creates a replacement to maintain the desired replica count.

### Q4. Why are Deployments preferred over ReplicaSets?

A Deployment manages ReplicaSets and provides declarative application updates, rolling updates, rollbacks and revision history.

A ReplicaSet alone does not provide this complete rollout orchestration.

### Q5. Explain Deployment, ReplicaSet and Pod architecture.

Deployment is the top-level controller. It manages ReplicaSets.

ReplicaSet maintains the desired number of Pods.

Pods run the application containers.

The ownership hierarchy is:

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
```

### Q6. Can a Deployment create Pods directly?

No. A Deployment creates and manages ReplicaSets. The ReplicaSet is responsible for creating and maintaining Pods.

### Q7. What is a Rolling Update?

Rolling Update is a Deployment strategy in which the application is gradually upgraded from an old version to a new version.

Deployment creates a new ReplicaSet and gradually scales it up while scaling down the old ReplicaSet.

This helps maintain application availability during updates.

### Q8. How do you rollback a Deployment?

First inspect history:

```bash
kubectl rollout history deployment/nginx-deployment
```

Then execute:

```bash
kubectl rollout undo deployment/nginx-deployment
```

For a specific revision:

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

---

# 19. Practical Learning Checklist

- [ ] Understand Pod, ReplicaSet and Deployment hierarchy.
- [ ] Create a Deployment manifest.
- [ ] Apply the Deployment using kubectl.
- [ ] Verify automatically created ReplicaSet.
- [ ] Verify Pods created by ReplicaSet.
- [ ] Scale Deployment from 3 to 5.
- [ ] Scale Deployment from 5 to 2.
- [ ] Manually delete one Pod and observe self-healing.
- [ ] Update container image using `kubectl set image`.
- [ ] Observe old and new ReplicaSets.
- [ ] Verify rollout status.
- [ ] Inspect rollout history.
- [ ] Rollback to previous revision.
- [ ] Understand why rolling updates do not automatically guarantee zero downtime.

---

# 20. Final Revision

Kubernetes Deployment architecture ko ek sentence mein yaad rakho:

**Deployment manages ReplicaSets, ReplicaSets manage Pods, and Pods run containers.**

Deployment production mein important hai because it provides:

- Declarative management.
- Scaling through ReplicaSets.
- Rolling Updates.
- Rollbacks.
- Revision History.

ReplicaSet application ki required replica count maintain karta hai, while Deployment application version lifecycle ko manage karta hai.

**Next Learning Step:** Deployment understanding test, followed by practical implementation and production-oriented rollout scenarios.
