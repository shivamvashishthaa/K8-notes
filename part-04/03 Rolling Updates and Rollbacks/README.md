# Kubernetes – Rolling Updates & Rollbacks

## 1. Introduction: Production mein application update karne ki problem

Pichhle topic mein humne padha tha:

- **Deployment** ReplicaSet ko manage karta hai.
- **ReplicaSet** desired number of Pods maintain karta hai.
- Agar koi Pod delete ho jaye, ReplicaSet automatically replacement Pod create karta hai.

Ab ek production scenario samajhte hain.

Maan lo production mein hamari application ke 3 Pods chal rahe hain:

| Pod | Application version | Status |
|---|---|---|
| Pod 1 | v1 | Running |
| Pod 2 | v1 | Running |
| Pod 3 | v1 | Running |

Users in Pods ke through application access kar rahe hain.

Ab development team ne application ka naya version v2 release kiya.

Question: Hum v1 se v2 par kaise upgrade karenge, bina unnecessary downtime create kiye?

### Wrong approach: Sabhi Pods ek saath delete karna

Agar hum pehle saare v1 Pods delete kar dein aur uske baad v2 Pods create karein, toh kuch samay ke liye application serve karne ke liye koi Pod available nahi hoga.

Isse ho sakta hai:

- API requests fail ho jayein.
- Users ko 5xx errors milen.
- Login fail ho.
- Orders aur payments fail hon.
- Customer experience aur revenue impact ho.

Is interruption ko **Downtime** kehte hain.

Production mein humein deployment ke time application availability maintain karni hoti hai.

Isi problem ko solve karne ke liye Kubernetes mein Rolling Updates use hote hain.

---

## 2. Rolling Update kya hota hai?

**Rolling Update** Kubernetes Deployment ki ek update strategy hai jisme existing Pods ko gradually naye version ke Pods se replace kiya jata hai.

Saare old Pods ek saath terminate nahi hote.

Instead:

1. Naye version ka Pod create hota hai.
2. Naya Pod ready hone ka wait kiya jata hai.
3. Uske baad old Pod ko terminate kiya ja sakta hai.
4. Ye process gradually repeat hota hai.
5. Eventually saare Pods new version par aa jate hain.

### Example: 3 replicas ka Rolling Update

Initially:

| Pod | Version |
|---|---|
| Pod 1 | v1 |
| Pod 2 | v1 |
| Pod 3 | v1 |

Update ke dauran:

| Stage | Pod 1 | Pod 2 | Pod 3 |
|---|---|---|---|
| Initial | v1 | v1 | v1 |
| Stage 1 | v2 | v1 | v1 |
| Stage 2 | v2 | v2 | v1 |
| Stage 3 | v2 | v2 | v2 |

Actual Kubernetes rollout mein temporary extra Pods bhi create ho sakte hain, depending on `maxSurge` aur `maxUnavailable` configuration.

### Hospital analogy

Maan lo hospital mein 3 doctors patients ko treat kar rahe hain.

Hospital ko teeno doctors ko ek naye medical procedure ki training deni hai.

Hospital teeno doctors ko ek saath training par nahi bhejega, kyunki patients ko treat karne ke liye koi available nahi rahega.

Instead:

- Doctor 1 training par jayega; Doctor 2 aur 3 patients ko treat karenge.
- Doctor 1 return karega; phir Doctor 2 training par jayega.
- Doctor 2 return karega; phir Doctor 3 training par jayega.

Is tarah hospital ki service continue rahegi.

Kubernetes Rolling Update bhi isi tarah old Pods ko gradually replace karta hai.

### Important clarification

Rolling Update ka objective **zero ya near-zero downtime** achieve karna hai. Lekin zero downtime automatically guaranteed nahi hota.

Iske liye readiness probes, proper rollout strategy, sufficient capacity, application compatibility aur graceful shutdown bhi important hain.

---

## 3. Rolling Update ke peeche Kubernetes architecture

Ye is topic ka sabse important concept hai.

Pehle hierarchy yaad rakho:

**Deployment → ReplicaSet → Pods**

Jab application v1 par chal rahi hoti hai:

```text
Deployment
    |
    v
ReplicaSet-v1
    |
    +---- Pod-v1
    +---- Pod-v1
    +---- Pod-v1
```

Ab humein v2 deploy karna hai.

Kubernetes existing Pods ke andar running container image ko in-place replace nahi karta.

Instead, Deployment ek **new ReplicaSet** create karta hai.

```text
                 Deployment
                 /        \
                v          v
          ReplicaSet-v1  ReplicaSet-v2
                |          |
                v          v
             Old Pods    New Pods
```

### Update ke waqt kya hota hai?

1. Deployment new Pod template detect karta hai.
2. Deployment new ReplicaSet create karta hai.
3. New ReplicaSet naye version ke Pods create karta hai.
4. New Pods ready hone par old ReplicaSet gradually scale down hota hai.
5. Eventually new ReplicaSet desired replica count maintain karta hai.
6. Old ReplicaSet generally zero replicas par retain hota hai, taaki rollback possible ho.

### Pods immutable kyun kehlate hain?

Kubernetes mein Pod specification ke important fields creation ke baad generally immutable hote hain.

Isliye image version update karne ke liye existing Pod ko modify karne ke bajaye naya Pod create kiya jata hai.

**Interview point:** Deployment existing Pods ko directly update nahi karta. Deployment new ReplicaSet manage karta hai, aur ReplicaSet new Pods create karta hai.

---

## 4. Hands-on: Deployment create karna

Ab ek Deployment manifest banate hain.

### Step 1: Deployment manifest

File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  # Total desired Pods
  replicas: 3

  # Deployment kin Pods ko manage karega
  selector:
    matchLabels:
      app: nginx

  # New Pods create karne ke liye template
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

### Manifest ko samjho

| Field | Purpose |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata.name` | Deployment ka naam |
| `spec.replicas` | Desired Pods ki count |
| `selector.matchLabels` | Kaunse Pods Deployment ke scope mein hain |
| `template` | Naye Pods ka blueprint |
| `containers` | Pod ke andar chalne wale containers |
| `image` | Container image aur version |

**Important:** `selector.matchLabels` aur `template.metadata.labels` match hone chahiye.

### Step 2: Deployment create karo

```bash
kubectl apply -f deployment.yaml
```

Command explanation:

- `kubectl`: Kubernetes CLI.
- `apply`: Manifest ke desired state ko cluster mein apply karta hai.
- `-f`: File path specify karta hai.

### Step 3: Deployment verify karo

```bash
kubectl get deployments
```

Short form:

```bash
kubectl get deploy
```

### Step 4: ReplicaSet verify karo

```bash
kubectl get replicasets
```

Short form:

```bash
kubectl get rs
```

### Step 5: Pods verify karo

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl get pods -o wide
```

Expected hierarchy:

```text
1 Deployment
    |
    v
1 ReplicaSet
    |
    +---- Pod 1
    +---- Pod 2
    +---- Pod 3
```

Initially ek Deployment, ek ReplicaSet aur 3 Pods honge.

---

## 5. Rolling Update execute karna

Ab hum nginx image ko `1.27` se `1.28` mein update karenge.

### Step 1: Current state verify karo

```bash
kubectl get deploy
kubectl get rs
kubectl get pods
```

Current image verify karne ke liye:

```bash
kubectl describe deployment nginx-deployment
```

### Step 2: ReplicaSet ko watch mode mein rakho

Terminal 1:

```bash
kubectl get rs -w
```

`-w` ka matlab watch hai. Kubernetes resources mein hone wale changes continuously display honge.

### Step 3: Pods ko watch karo

Terminal 2:

```bash
kubectl get pods -w
```

### Step 4: Image update karo

Terminal 3:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

Command structure:

```bash
kubectl set image deployment/<deployment-name> <container-name>=<new-image>:<tag>
```

Yahan:

- `deployment/nginx-deployment`: Deployment ka naam.
- `nginx`: Container ka naam.
- `nginx:1.28`: New container image.

### Step 5: Changes observe karo

```bash
kubectl get rs
kubectl get pods
```

Ab generally do ReplicaSets dikhai denge:

| ReplicaSet | Image | Desired replicas |
|---|---|---:|
| Old ReplicaSet | nginx:1.27 | 0 |
| New ReplicaSet | nginx:1.28 | 3 |

Rollout ke dauran dono ReplicaSets temporarily active replicas rakh sakte hain.

### Important observation

Old ReplicaSet immediately delete nahi hota. Generally uske replicas zero ho jate hain aur Deployment usse revision history ke liye retain karta hai.

---

## 6. Rollout status monitor karna

Deployment trigger karne ke baad humein verify karna chahiye ki update successfully complete hua ya nahi.

Command:

```bash
kubectl rollout status deployment/nginx-deployment
```

Expected output:

```text
deployment "nginx-deployment" successfully rolled out
```

Ye command rollout complete hone ka wait karti hai aur result report karti hai.

### CI/CD mein iska importance

Production CI/CD pipeline mein sirf `kubectl apply` execute karna sufficient nahi hai.

Pipeline ko rollout status bhi verify karna chahiye.

Example:

```bash
kubectl apply -f deployment.yaml

kubectl rollout status deployment/nginx-deployment --timeout=5m
```

Agar rollout timeout ya failure hota hai, pipeline ko deployment failure report karna chahiye.

**Remember:** `kubectl apply` successful hone ka matlab ye nahi hai ki application successfully deploy bhi ho gayi.

---

## 7. Deployment Revision History

Ab maan lo humne v1.27 se v1.28 par update kar diya.

Lekin kuch time baad v1.28 mein serious bug milta hai.

- Users login nahi kar pa rahe.
- Application crash ho rahi hai.
- APIs expected response nahi de rahi hain.

Aise case mein humein previous stable version par return karna hoga.

Kubernetes Deployment revision history maintain karta hai.

### Revision kya hoti hai?

Deployment ke Pod template mein jab relevant changes hote hain, jaise:

- Container image update.
- Environment variables update.
- Pod template labels update.
- Container configuration update.

Toh Deployment ek new revision create karta hai.

Har revision ek Pod template state represent karti hai aur normally ek corresponding ReplicaSet se associated hoti hai.

Example:

| Revision | Image |
|---|---|
| Revision 1 | nginx:1.27 |
| Revision 2 | nginx:1.28 |
| Revision 3 | nginx:1.29 |

Note: Har configuration change revision create nahi karta. Revision primarily Pod template changes ke basis par increment hoti hai.

### Step 1: Revision history check karo

```bash
kubectl rollout history deployment/nginx-deployment
```

Possible output:

```text
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

### Step 2: Specific revision ki details dekho

```bash
kubectl rollout history deployment/nginx-deployment --revision=1
```

Isse us revision ka Pod template aur image configuration inspect kar sakte ho.

Revision 2:

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

### Change-Cause kya hota hai?

`CHANGE-CAUSE` ek optional description hai jo batata hai ki deployment change kyun kiya gaya.

Modern Kubernetes workflows mein `kubectl apply --record` use karna recommended nahi hai; ye purana/deprecated approach hai.

Instead, annotation explicitly set kar sakte ho:

```bash
kubectl annotate deployment nginx-deployment \
  kubernetes.io/change-cause="Upgrade nginx to 1.28"
```

Production mein Git commit history aur deployment pipeline metadata bhi change ka reason track karne ke liye useful hain.

### Current revision inspect karna

```bash
kubectl describe deployment nginx-deployment
```

Output mein annotations ke andar revision information dekh sakte ho.

---

## 8. Rollback kya hota hai?

Rollback ka matlab Deployment ko kisi previous revision ke Pod template par restore karna hai.

Maan lo:

```text
Revision 1 = nginx:1.27  (Stable)
Revision 2 = nginx:1.28  (Buggy)
```

Humein Revision 1 par wapas jaana hai.

### Step 1: Previous revision par rollback

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

Agar specific revision specify nahi karte:

```bash
kubectl rollout undo deployment/nginx-deployment
```

Toh Kubernetes previous revision par rollback karne ki koshish karta hai.

### Step 2: Rollback status verify karo

```bash
kubectl rollout status deployment/nginx-deployment
```

### Step 3: Image verify karo

```bash
kubectl describe deployment nginx-deployment
```

Ya:

```bash
kubectl get pods
```

Specific Pod ki image check karne ke liye:

```bash
kubectl describe pod <pod-name>
```

### Important: Rollback bhi Rolling Update use kar sakta hai

Rollback ka matlab saare Pods ko delete karke application scratch se recreate karna nahi hai.

Deployment previous ReplicaSet ko scale up karta hai aur current ReplicaSet ko gradually scale down karta hai, configured rollout strategy ke according.

Example:

```text
Before rollback:

ReplicaSet-v1 = 0 Pods
ReplicaSet-v2 = 3 Pods

After rollback:

ReplicaSet-v1 = 3 Pods
ReplicaSet-v2 = 0 Pods
```

Rollback ke baad Deployment ki revision history mein ek nayi revision bhi create ho sakti hai. Isliye rollback ka matlab revision numbering ko reverse karna nahi hai.

---

## 9. Rollback warning: kubectl apply aur Git configuration

Rollback ke time kabhi-kabhi ye warning mil sakti hai:

```text
Warning: resource was previously managed with kubectl apply.
Rolling back will not update the last-applied-configuration annotation.
```

Iska meaning hai:

- `kubectl rollout undo` live cluster state ko previous revision par restore karta hai.
- Lekin tumhari original YAML file automatically update nahi hoti.
- `last-applied-configuration` annotation bhi rollback ke saath necessarily synchronize nahi hota.

### Production mein kya karna chahiye?

Agar tum Git-based deployment workflow use karte ho:

1. Git mein previous stable configuration restore karo.
2. Change ko commit karo.
3. Updated manifest apply karo.
4. Rollout status verify karo.

Example:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/nginx-deployment
```

**Architect-level point:** Agar tum sirf cluster mein rollback karoge lekin Git mein faulty configuration rakhi rahegi, toh next deployment ya GitOps reconciliation faulty version dobara apply kar sakta hai.

Isliye cluster state aur source-of-truth configuration ko synchronize rakhna important hai.

---

## 10. Important Kubernetes misconceptions

| Misconception | Correct understanding |
|---|---|
| Rolling update existing Pods ko modify karta hai. | New Pods create hote hain; old Pods gradually terminate hote hain. |
| Deployment pehle saare Pods delete karta hai. | RollingUpdate strategy mein Pods gradually replace hote hain. |
| Old ReplicaSet update ke baad disappear ho jata hai. | Old ReplicaSet usually zero replicas ke saath retained hota hai. |
| Rollback application ko scratch se create karta hai. | Deployment previous ReplicaSet configuration reuse kar sakta hai. |
| Rolling update always zero downtime guarantee karta hai. | Availability probes, strategy, capacity aur application behavior par depend karti hai. |
| Har Deployment configuration change revision create karta hai. | Revision primarily Pod template changes par create hoti hai. |

---

## 11. Rolling Update Strategy: maxSurge aur maxUnavailable

Production mein Rolling Update ko control karne ke liye do important parameters hote hain.

### maxSurge

Desired replicas ke alawa maximum kitne additional Pods temporarily create kiye ja sakte hain.

### maxUnavailable

Update ke dauran desired replicas mein se maximum kitne Pods unavailable ho sakte hain.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0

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

Is configuration mein:

- Desired replicas = 3.
- `maxSurge: 1` means rollout ke dauran maximum 4 Pods ho sakte hain.
- `maxUnavailable: 0` means Deployment desired count se neeche availability reduce karne ki permission nahi rakhta.

Actual rollout progress readiness aur cluster resources par depend karegi.

### Default values

Kubernetes Deployment ke RollingUpdate strategy mein commonly:

- `maxSurge: 25%`
- `maxUnavailable: 25%`

Ye defaults percentage values hain. Inka actual integer calculation desired replicas par depend karta hai.

---

## 12. Production best practices

### 1. Image tag pin karo

Avoid:

```yaml
image: nginx:latest
```

Prefer:

```yaml
image: nginx:1.28
```

Aur stronger reproducibility ke liye immutable image digest use kar sakte ho.

### 2. Readiness probe configure karo

Readiness probe Kubernetes ko batata hai ki container traffic receive karne ke liye ready hai ya nahi.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
```

Readiness probe fail hone par Pod ko Service ke ready endpoints se remove kiya jata hai.

### 3. Liveness aur startup probes bhi samjho

- **Readiness:** Kya application traffic serve karne ke liye ready hai?
- **Liveness:** Kya application healthy hai ya restart ki zarurat hai?
- **Startup:** Kya application ka initial startup complete hua?

In teeno probes ka purpose alag hai.

### 4. Resources define karo

Production workloads mein CPU aur memory requests/limits define karna useful hai.

### 5. Rollout monitor karo

```bash
kubectl rollout status deployment/nginx-deployment
```

### 6. Deployment stages mein karo

Development → Testing → Staging → Production.

### 7. Rollback plan ready rakho

Deploy karne se pehle identify karo:

- Previous stable revision kaunsi hai?
- Rollback command kya hoga?
- Application aur database backward compatible hain?
- Monitoring mein kaunse signals check karne hain?

### 8. Database migrations ka dhyan rakho

Kubernetes Deployment rollback automatically database schema ya data migration rollback nahi karta.

Isliye database changes backward-compatible rakhna important hai.

Example: Expand-and-contract migration approach use karna.

---

## 13. Troubleshooting: Rolling Update stuck ho jaye toh?

Agar rollout complete nahi ho raha, blindly rollback karne ke bajaye pehle problem identify karo.

### Step 1: Deployment status

```bash
kubectl get deployment nginx-deployment
```

### Step 2: Rollout status

```bash
kubectl rollout status deployment/nginx-deployment
```

### Step 3: Deployment events

```bash
kubectl describe deployment nginx-deployment
```

### Step 4: ReplicaSets

```bash
kubectl get rs
```

### Step 5: Pods

```bash
kubectl get pods -o wide
```

### Step 6: Pod details

```bash
kubectl describe pod <pod-name>
```

### Step 7: Container logs

```bash
kubectl logs <pod-name>
```

Agar container crash ho chuka hai aur restart hua hai:

```bash
kubectl logs <pod-name> --previous
```

Possible problems:

- ImagePullBackOff
- CrashLoopBackOff
- Readiness probe failure
- Insufficient CPU/memory
- Application startup failure
- Incorrect configuration
- Insufficient cluster capacity

---

## 14. Complete practical command reference

| Task | Command |
|---|---|
| Deployment create/update | `kubectl apply -f deployment.yaml` |
| Deployment list | `kubectl get deploy` |
| ReplicaSet list | `kubectl get rs` |
| Pods list | `kubectl get pods` |
| Detailed Pods | `kubectl get pods -o wide` |
| Deployment details | `kubectl describe deployment nginx-deployment` |
| Image update | `kubectl set image deployment/nginx-deployment nginx=nginx:1.28` |
| Watch ReplicaSets | `kubectl get rs -w` |
| Watch Pods | `kubectl get pods -w` |
| Rollout status | `kubectl rollout status deployment/nginx-deployment` |
| Revision history | `kubectl rollout history deployment/nginx-deployment` |
| Revision details | `kubectl rollout history deployment/nginx-deployment --revision=1` |
| Rollback | `kubectl rollout undo deployment/nginx-deployment` |
| Specific revision rollback | `kubectl rollout undo deployment/nginx-deployment --to-revision=1` |

---

## 15. Interview Questions and Answers

### Q1. What is a Rolling Update in Kubernetes?

A Rolling Update is a Deployment strategy in which old Pods are gradually replaced with new Pods instead of terminating all existing Pods at once. It helps maintain application availability during deployments.

### Q2. Why does Kubernetes not update existing Pods directly?

Pods are designed to be largely immutable. Instead of modifying the existing Pod specification, Kubernetes creates new Pods with the updated configuration and gradually terminates the old Pods.

### Q3. What is the role of ReplicaSet during a Rolling Update?

During a Rolling Update, Deployment creates a new ReplicaSet for the updated Pod template. The new ReplicaSet creates new Pods, while the old ReplicaSet is gradually scaled down. Old ReplicaSets may be retained for rollback.

### Q4. How do you check whether a rollout is successful?

```bash
kubectl rollout status deployment/<deployment-name>
```

It waits for the rollout to complete and reports its status.

### Q5. How do you rollback a Deployment?

```bash
kubectl rollout undo deployment/<deployment-name>
```

For a specific revision:

```bash
kubectl rollout undo deployment/<deployment-name> --to-revision=1
```

### Q6. Why are old ReplicaSets retained?

Deployment retains previous ReplicaSets to support revision history and rollback. Retention is controlled by `revisionHistoryLimit`.

### Q7. What is the difference between Rolling Update and Recreate strategy?

**RollingUpdate:**
- Gradually replaces old Pods.
- Can maintain availability during deployment.
- Old and new versions may temporarily coexist.

**Recreate:**
- Terminates existing Pods before creating new Pods.
- Can cause downtime.
- Useful when simultaneous old and new versions are not compatible.

### Q8. Does Rolling Update guarantee zero downtime?

No. It aims to minimize downtime, but actual availability depends on readiness probes, rollout parameters, capacity, application startup, graceful shutdown, Service configuration and compatibility between versions.

### Q9. What is the difference between maxSurge and maxUnavailable?

- `maxSurge`: Maximum additional Pods allowed above desired replicas.
- `maxUnavailable`: Maximum Pods allowed to be unavailable during the rollout.

### Q10. Does rollback reverse database migrations?

No. Kubernetes Deployment rollback restores the previous Pod template. It does not automatically reverse database schema changes or data migrations.

### Q11. What happens if the new Pod never becomes Ready?

The rollout may remain stuck because Kubernetes cannot safely progress according to its rollout constraints. We should inspect Pod events, readiness probe results, logs and Deployment conditions.

### Q12. How would you explain Rolling Updates in a production interview?

We deploy application versions through Kubernetes Deployments using the RollingUpdate strategy. When a new image is deployed, the Deployment creates a new ReplicaSet, which gradually creates new Pods while the old ReplicaSet scales down. We configure readiness probes and rollout parameters to protect availability. We monitor deployment completion using `kubectl rollout status`. If the new version causes issues, we can restore the previous Pod template using `kubectl rollout undo`, while also reconciling the source configuration in Git.

---

## 16. Practical Lab Checklist

Is topic ko complete karne ke liye ye exercises perform karni hain.

- [ ] `deployment.yaml` create karo.
- [ ] Deployment apply karo.
- [ ] Deployment, ReplicaSet aur Pods verify karo.
- [ ] Current image version verify karo.
- [ ] `kubectl get rs -w` execute karo.
- [ ] `kubectl get pods -w` execute karo.
- [ ] Image v1.27 se v1.28 update karo.
- [ ] Rolling Update ka behavior observe karo.
- [ ] `kubectl rollout status` execute karo.
- [ ] Revision history check karo.
- [ ] Revision 1 aur Revision 2 ki details inspect karo.
- [ ] Previous revision par rollback karo.
- [ ] Rollback ke baad image version verify karo.
- [ ] `maxSurge` aur `maxUnavailable` configure karke behavior observe karo.

Cleanup (sirf lab complete hone ke baad):

```bash
kubectl delete -f deployment.yaml
```

---

## 17. Final Concept Summary

```text
Deployment
    |
    | Manages
    v
ReplicaSet-v1          ReplicaSet-v2
    |                       |
    v                       v
Old Pods                New Pods
    |                       |
    | Gradually scale down  |
    |                       |
    +------ Rolling Update -+

If new version fails:

Previous ReplicaSet scales up
Faulty ReplicaSet scales down

Result: Previous Pod template restored
```

### Sabse important 6 points

1. Deployment ReplicaSet ko manage karta hai.
2. ReplicaSet Pods ko manage karta hai.
3. Rolling Update old Pods ko gradually new Pods se replace karta hai.
4. Deployment new Pod template ke liye new ReplicaSet create karta hai.
5. Old ReplicaSets revision history aur rollback ke liye retain kiye ja sakte hain.
6. Rollback `kubectl rollout undo` se perform hota hai.

**Golden Interview Line:**

"Kubernetes Deployment does not update existing Pods in place. It creates a new ReplicaSet for the updated Pod template and gradually replaces old Pods with new Pods using the RollingUpdate strategy. If the new version fails, we can roll back to a previous revision using the retained ReplicaSet."

---

**End of Notes – Kubernetes: Rolling Updates & Rollbacks**
