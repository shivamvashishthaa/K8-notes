# Kubernetes Persistent Volume Claims (PVC)

## 1. Introduction

Previous lesson mein humne **Persistent Volume (PV)** ke baare mein padha tha.

Persistent Volume Kubernetes cluster mein available storage resource ko represent karta hai.

Ab ek important question aata hai:

Agar Kubernetes cluster mein Persistent Volume available hai, toh application us storage ko request kaise karegi?

Yahin par **Persistent Volume Claim (PVC)** ka role aata hai.

### What is a Persistent Volume Claim?

Persistent Volume Claim (PVC) Kubernetes mein user ya application ki taraf se ki gayi persistent storage ki request hoti hai.

Simple words mein:

- **PV:** Storage provide karta hai.
- **PVC:** Storage request karta hai.
- **Pod:** PVC ka use karke storage consume karta hai.

Kubernetes suitable PV ko PVC ke saath bind karta hai.

### Basic Relationship

```text
        Persistent Volume (PV)
          Storage Provider
                 |
                 |
                 v
       Persistent Volume Claim
              (PVC)
          Storage Request
                 |
                 |
                 v
                Pod
          Storage Consumer
```

Is lesson mein hum samjhenge:

- PVC ki requirement kyun hoti hai.
- PV aur PVC mein difference.
- Kubernetes PV aur PVC ko kaise match karta hai.
- PVC ko Pod ke saath kaise attach karte hain.
- Pod delete hone ke baad bhi data kaise persist rehta hai.
- PVC protection mechanism kaise kaam karta hai.

---

## 2. Why Do We Need PVCs?

Imagine karo Kubernetes cluster mein ek Persistent Volume available hai.

```text
Persistent Volume
Available Storage: 10 GB
```

Ab application ko 5 GB persistent storage chahiye.

Question ye hai:

Kya application developer ko pata hona chahiye ki:

- Storage kis disk par available hai?
- Storage kis node par present hai?
- Underlying storage ka implementation kya hai?

**Nahi.**

Application developer ko simply ye batana chahiye:

"Mujhe 5 GB persistent storage chahiye."

Application ki ye request PVC represent karti hai.

### Parking Space Example

PVC ko samajhne ke liye parking space ka example lete hain.

Imagine karo ek building mein multiple parking spaces available hain:

```text
Parking Space A
Parking Space B
Parking Space C
```

Building manager ke paas ye parking spaces available hain.

Ab tumhe parking chahiye.

Tum building manager ko ye nahi bataoge ki mujhe specifically Parking Space A hi chahiye.

Tum simply request karoge:

"Mujhe ek parking space chahiye."

Building manager tumhari requirement ke according suitable parking space assign karega.

Kubernetes mein bhi similar concept hai:

| Parking Example | Kubernetes |
|---|---|
| Available parking space | Persistent Volume |
| Parking request | Persistent Volume Claim |
| Parking space manager | Kubernetes control plane matching process |
| Person using parking | Pod |

**Important:** PV available storage ko represent karta hai, jabki PVC us storage ke liye request represent karta hai.

---

## 3. PV vs PVC Explained

PV aur PVC dono storage se related resources hain, lekin dono ka responsibility different hai.

| Persistent Volume (PV) | Persistent Volume Claim (PVC) |
|---|---|
| Available storage resource represent karta hai. | Storage ki request represent karta hai. |
| Storage provider hai. | Storage requester hai. |
| Capacity define karta hai. | Required capacity request karta hai. |
| Access modes define karta hai. | Required access modes specify karta hai. |
| Storage class define karta hai. | Required storage class specify karta hai. |
| Cluster-level resource hai. | Namespace-scoped resource hai. |

### Example

Persistent Volume:

```yaml
capacity:
  storage: 10Gi
```

Persistent Volume Claim:

```yaml
resources:
  requests:
    storage: 5Gi
```

Yahan PV 10Gi storage provide kar raha hai aur PVC 5Gi storage request kar raha hai.

Kubernetes is request ke liye suitable PV find kar sakta hai.

### Important Rule

PVC ki requested storage capacity PV ki available capacity se greater nahi honi chahiye.

Valid example:

```text
PV Capacity  = 10Gi
PVC Request  = 5Gi

Result = Valid Match
```

Invalid example:

```text
PV Capacity  = 5Gi
PVC Request  = 10Gi

Result = No Match
```

---

## 4. Reviewing the Persistent Volume Setup

Is practical mein hum previous lesson mein banaye gaye static Persistent Volume ko reuse karenge.

### 4.1 Existing PV Configuration

File: `persistent-volume.yaml`

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: demo-pv

spec:
  capacity:
    storage: 1Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /data/pv-demo
    type: Directory
```

### Configuration Explanation

| Property | Meaning |
|---|---|
| `apiVersion: v1` | Core Kubernetes API version. |
| `kind: PersistentVolume` | Persistent Volume resource create karta hai. |
| `metadata.name` | PV ka name define karta hai. |
| `capacity.storage` | Available storage capacity define karta hai. |
| `volumeMode` | Storage ko Filesystem mode mein expose karta hai. |
| `accessModes` | Storage ka access pattern define karta hai. |
| `persistentVolumeReclaimPolicy` | PVC release hone ke baad PV ke saath kya hoga, ye define karta hai. |
| `storageClassName` | Storage class identify karta hai. |
| `hostPath.path` | Minikube node par storage directory ka path. |
| `hostPath.type` | Existing directory expect karta hai. |

### 4.2 Verify Minikube

```bash
minikube status
```

### 4.3 Check Existing Storage Directory

```bash
minikube ssh -- ls -la /data/pv-demo
```

Is command se Minikube node ke andar storage directory check hoti hai.

Agar previous demonstration se files present hain, toh PV ka status `Released` ho sakta hai.

Clean demonstration ke liye directory empty honi chahiye.

### 4.4 Apply Persistent Volume

```bash
kubectl apply -f persistent-volume.yaml
```

### 4.5 Verify PV

```bash
kubectl get pv
```

Expected initial status:

```text
NAME      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
demo-pv   1Gi        RWO            Retain           Available
```

**Available:** PV storage available hai aur abhi kisi PVC ke saath bound nahi hai.

---

## 5. Creating Your First Persistent Volume Claim

Ab hum PV ke liye PVC create karenge.

File: `demo-pvc.yaml`

### 5.1 PVC Manifest

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: demo-pvc

spec:
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 1Gi

  storageClassName: manual
```

### 5.2 YAML Explanation

**1. apiVersion**

```yaml
apiVersion: v1
```

PVC Kubernetes Core API group ka resource hai.

**2. kind**

```yaml
kind: PersistentVolumeClaim
```

Kubernetes ko batata hai ki hum PVC resource create kar rahe hain.

**3. metadata.name**

```yaml
metadata:
  name: demo-pvc
```

PVC ka name define karta hai.

**4. accessModes**

```yaml
accessModes:
  - ReadWriteOnce
```

PVC jis access mode ki requirement rakhta hai, woh define karta hai.

**5. resources.requests.storage**

```yaml
resources:
  requests:
    storage: 1Gi
```

PVC kitni storage request kar raha hai, woh define karta hai.

Yahan hum 1Gi storage request kar rahe hain.

**6. storageClassName**

```yaml
storageClassName: manual
```

Kubernetes ko batata hai ki PVC kis StorageClass ke saath compatible storage request kar raha hai.

Hamare PV mein bhi:

```yaml
storageClassName: manual
```

Isliye storage class ke perspective se dono compatible hain.

### 5.3 Important YAML Structure

PVC mein storage request ka correct structure:

```yaml
resources:
  requests:
    storage: 1Gi
```

Incorrect structure:

```yaml
resources:
  storage: 1Gi
```

Similarly, correct property hai:

```yaml
accessModes:
```

Not:

```yaml
accessMode:
```

Kubernetes YAML strict decoding follow karta hai. Incorrect field names aur indentation ki wajah se manifest reject ho sakta hai.

### 5.4 Verify API Resource

Agar kisi resource ka API version check karna ho:

```bash
kubectl api-resources | grep -i persistent
```

Isse PersistentVolume aur PersistentVolumeClaim ke API resource details mil sakte hain.

### 5.5 Apply PVC

```bash
kubectl apply -f demo-pvc.yaml
```

### 5.6 Verify PVC

```bash
kubectl get pvc
```

Detailed information:

```bash
kubectl describe pvc demo-pvc
```

---

## 6. Understanding PVC Storage Requirements

PVC mein humne kuch important requirements define ki hain.

### 6.1 Access Modes

```yaml
accessModes:
  - ReadWriteOnce
```

PVC storage ke liye required access mode specify karta hai.

Common access modes:

| Access Mode | Meaning |
|---|---|
| `ReadWriteOnce (RWO)` | Volume ek node se read-write mount ho sakta hai. |
| `ReadOnlyMany (ROX)` | Volume multiple nodes se read-only mount ho sakta hai. |
| `ReadWriteMany (RWX)` | Volume multiple nodes se read-write mount ho sakta hai. |
| `ReadWriteOncePod (RWOP)` | Volume ek time par ek Pod ke through read-write mount ho sakta hai. |

**Important clarification:** ReadWriteOnce ka matlab strictly ek Pod nahi hai. Iska meaning ek node se read-write access hai. Same node par multiple Pods ke mount scenarios possible ho sakte hain, storage driver aur Kubernetes restrictions ke according.

### 6.2 Storage Request

```yaml
resources:
  requests:
    storage: 1Gi
```

Ye application ki storage requirement represent karta hai.

Conceptually:

- Pod CPU aur memory request karta hai.
- PVC persistent storage request karta hai.

### 6.3 StorageClass Name

```yaml
storageClassName: manual
```

PV aur PVC ke StorageClass names compatible hone chahiye.

Example:

```text
PV StorageClass  = manual
PVC StorageClass = manual

Result = Compatible
```

Agar StorageClass requirement match nahi karti, toh PV aur PVC bind nahi honge.

---

## 7. Understanding PV and PVC Binding

PVC create hone ke baad Kubernetes suitable PV find karne ki koshish karta hai.

Kubernetes matching ke liye relevant requirements check karta hai:

1. Requested storage capacity.
2. Access modes.
3. StorageClass.
4. Volume mode.
5. Other applicable scheduling and binding constraints.

### 7.1 Successful Binding

Agar suitable PV mil jata hai, toh Kubernetes PV aur PVC ko bind kar deta hai.

Expected PVC status:

```text
STATUS: Bound
```

PV status bhi:

```text
STATUS: Bound
```

Commands:

```bash
kubectl get pv
kubectl get pvc
```

Example:

```text
PV:
NAME      STATUS
demo-pv   Bound

PVC:
NAME      STATUS
demo-pvc   Bound
```

### What Does Bound Mean?

Bound ka matlab:

PVC successfully ek suitable PV ke saath associate ho chuka hai.

**Important:** Ek PV ek time par sirf ek PVC ke saath bound hota hai. PV aur PVC ka binding relationship one-to-one hota hai.

### 7.2 What Happens If No Matching PV Exists?

Suppose:

```text
Available PV:  5Gi
PVC Request:  10Gi
```

Koi suitable PV available nahi hai.

Expected PVC status:

```text
STATUS: Pending
```

Pending ka matlab Kubernetes broken nahi hai.

Iska matlab hai ki abhi PVC ki requirements satisfy karne wala suitable PV available nahi hai.

Kubernetes suitable PV available hone par baad mein bhi binding kar sakta hai.

### 7.3 Binding Process

```text
       PVC Created
            |
            v
   Kubernetes Checks PVC
       Requirements
            |
            v
    Search Suitable PV
            |
       +----+----+
       |         |
       v         v
    Match     No Match
       |         |
       v         v
     Bound    Pending
       |
       v
  Pod Can Consume
  Claimed Storage
```

---

## 8. Mounting Persistent Storage to a Pod

Ab hum PVC ko Pod ke saath connect karenge.

Important distinction:

- PV actual storage resource represent karta hai.
- PVC storage request aur binding represent karta hai.
- Pod PVC ko reference karke storage use karta hai.

### 8.1 Pod Manifest

File: `demo-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: pv-demo-pod

spec:
  containers:
    - name: app
      image: busybox

      command:
        - sh
        - -c
        - sleep 3600

      volumeMounts:
        - name: persistent-storage
          mountPath: /data

  volumes:
    - name: persistent-storage
      persistentVolumeClaim:
        claimName: demo-pvc
```

### 8.2 YAML Explanation

**volumeMounts**

```yaml
volumeMounts:
  - name: persistent-storage
    mountPath: /data
```

Container ke andar volume kis directory par mount hoga, woh define karta hai.

Yahan storage `/data` par available hoga.

**volumes**

```yaml
volumes:
  - name: persistent-storage
```

Pod-level volume define karta hai.

**persistentVolumeClaim**

```yaml
persistentVolumeClaim:
  claimName: demo-pvc
```

Pod ko batata hai ki woh `demo-pvc` naam ke PVC ka use karega.

### 8.3 Apply Pod

```bash
kubectl apply -f demo-pod.yaml
```

### 8.4 Verify Pod

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl describe pod pv-demo-pod
```

Pod status `Running` hone ka wait karein.

---

## 9. Writing and Reading Data Inside Pod

Ab hum Pod ke andar file create karenge.

### 9.1 Create a File

```bash
kubectl exec pv-demo-pod -- sh -c 'echo "This is from PV" > /data/message.txt'
```

Explanation:

- `kubectl exec`: Running Pod ke andar command execute karta hai.
- `pv-demo-pod`: Target Pod.
- `--`: Kubernetes arguments ke baad actual container command start karta hai.
- `sh -c`: Shell ke through command execute karta hai.
- `echo`: Text generate karta hai.
- `/data/message.txt`: Mounted storage par file create karta hai.

### 9.2 Read the File

```bash
kubectl exec pv-demo-pod -- cat /data/message.txt
```

Expected output:

```text
This is from PV
```

Ab humne confirm kar liya ki Pod mounted storage mein data write aur read kar sakta hai.

---

## 10. Proving Data Persistence After Pod Deletion

Ab sabse important practical test karte hain.

Question:

Agar hum Pod delete kar dein aur same configuration se naya Pod create karein, toh kya purana data available rahega?

### 10.1 Delete Pod

```bash
kubectl delete pod pv-demo-pod
```

### 10.2 Verify PV and PVC

```bash
kubectl get pv
kubectl get pvc
```

Expected:

```text
PV:
demo-pv   Bound

PVC:
demo-pvc  Bound
```

Pod delete hone ke baad bhi PV aur PVC ka binding intact reh sakta hai.

Reason:

Storage ka lifecycle original Pod ke lifecycle se independent hai.

### 10.3 Recreate Pod

```bash
kubectl apply -f demo-pod.yaml
```

### 10.4 Verify Pod

```bash
kubectl get pods
```

Pod Running hone ke baad file read karein:

```bash
kubectl exec pv-demo-pod -- cat /data/message.txt
```

Expected output:

```text
This is from PV
```

<details>
<summary>What did we prove?</summary>

1. Original Pod mein file create ki.
2. Original Pod delete kiya.
3. PV aur PVC ka status verify kiya.
4. Same PVC use karke naya Pod create kiya.
5. Naye Pod se purani file read ki.

Result: Data Pod deletion ke baad bhi available raha.

Iska reason ye hai ki data Persistent Volume ke underlying storage mein tha, Pod ke temporary writable filesystem mein nahi.

</details>

### Important Concept

**PVC itself disk nahi hai.**

PVC storage request aur PV ke saath binding ko represent karta hai.

Actual data underlying storage system mein store hota hai, jise PV represent karta hai.

---

## 11. Application of PVC: Separation of Responsibilities

Production environment mein storage administration aur application development alag responsibilities ho sakti hain.

Imagine karo:

### Storage Administrator

Administrator manage karta hai:

- Persistent Volumes.
- Storage Classes.
- Underlying storage systems.
- Storage capacity and policies.

### Application Developer

Developer ko sirf apni requirement specify karni hoti hai.

Example:

```yaml
resources:
  requests:
    storage: 10Gi
```

Developer ye specify kar sakta hai:

- Kitni storage chahiye.
- Kaunsa access mode chahiye.
- Kaunsi StorageClass chahiye.

Developer ko necessarily underlying disk ya storage implementation ki knowledge ki requirement nahi hoti.

**PVC application requirement aur actual storage infrastructure ke beech abstraction provide karta hai.**

---

## 12. Understanding Static Provisioning

Is lesson mein humne **Static Provisioning** use ki hai.

Static provisioning ka matlab:

Persistent Volume administrator manually create karta hai.

Our workflow:

```text
Administrator
     |
     v
Creates Persistent Volume
     |
     v
Developer Creates PVC
     |
     v
Kubernetes Matches PV and PVC
     |
     v
PV and PVC Become Bound
     |
     v
Pod Uses PVC
```

### Static Provisioning vs Dynamic Provisioning

Kubernetes storage provisioning ke liye dono approaches support karta hai.

| Static Provisioning | Dynamic Provisioning |
|---|---|
| PV manually create kiya jata hai. | Suitable StorageClass ke through PV automatically provision ho sakta hai. |
| Administrator pehle storage resource prepare karta hai. | PVC request ke response mein storage provision ho sakta hai. |
| Manual storage management comparatively zyada hota hai. | Storage provisioning automate ho sakti hai. |

Dynamic provisioning mein StorageClass important role play karta hai.

**Note:** Dynamic provisioning aur StorageClass ka detailed practical next lesson ka topic hai.

---

## 13. PVC Protection Mechanism

Kubernetes PVC deletion ke time accidental data loss prevent karne ke liye protection mechanism provide karta hai.

Imagine karo:

- PVC `demo-pvc` hai.
- Pod `pv-demo-pod` us PVC ko use kar raha hai.
- Hum PVC delete karne ki command execute kar dete hain.

Kubernetes active Pod ke use mein PVC ko immediately remove nahi karta.

### 13.1 Delete PVC

```bash
kubectl delete pvc demo-pvc
```

### 13.2 Check PVC Status

```bash
kubectl get pvc
```

PVC `Terminating` state mein reh sakta hai jab tak use karne wala Pod exist karta hai.

Reason:

Agar active Pod ke use mein storage claim ko immediately remove kar diya jaye, toh data access aur consistency ke liye risk ho sakta hai.

Kubernetes PVC protection final deletion ko delay karta hai.

### 13.3 Check Pod

```bash
kubectl get pods
```

Agar Pod abhi bhi PVC use kar raha hai, toh pehle Pod delete karo.

### 13.4 Delete Pod

```bash
kubectl delete pod pv-demo-pod
```

### 13.5 Verify PVC

```bash
kubectl get pvc
```

Pod PVC use karna stop kar deta hai, toh PVC protection condition clear hone ke baad deletion complete ho sakta hai.

**Important:** PVC protection ka purpose active Pod ke use mein claim ko accidentally delete hone se protect karna hai.

PVC delete karne se underlying PV aur data ka fate alag reclaim policy aur storage provisioner behavior par depend karta hai.

---

## 14. Important Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl api-resources \| grep -i persistent` | Persistent storage API resources check karna. |
| `kubectl apply -f persistent-volume.yaml` | PV create/apply karna. |
| `kubectl apply -f demo-pvc.yaml` | PVC create/apply karna. |
| `kubectl apply -f demo-pod.yaml` | Pod create/apply karna. |
| `kubectl get pv` | Persistent Volumes list karna. |
| `kubectl get pvc` | Persistent Volume Claims list karna. |
| `kubectl describe pv demo-pv` | PV details inspect karna. |
| `kubectl describe pvc demo-pvc` | PVC details aur events inspect karna. |
| `kubectl get pods` | Pods list karna. |
| `kubectl describe pod pv-demo-pod` | Pod details aur events inspect karna. |
| `kubectl exec pv-demo-pod -- cat /data/message.txt` | Pod ke andar file read karna. |
| `kubectl delete pod pv-demo-pod` | Pod delete karna. |
| `kubectl delete pvc demo-pvc` | PVC delete karna. |

---

## 15. Troubleshooting

### Problem 1: PVC Status Pending

Command:

```bash
kubectl get pvc
```

Possible reasons:

- Suitable PV available nahi hai.
- PVC requested storage PV capacity se zyada hai.
- Access mode mismatch hai.
- StorageClass mismatch hai.
- Volume mode ya other matching requirements satisfy nahi ho rahi hain.

Debug:

```bash
kubectl describe pvc demo-pvc
kubectl get pv
kubectl get storageclass
```

### Problem 2: PVC YAML Strict Decoding Error

Example:

```text
unknown field "spec.accessMode"
```

Reason:

Incorrect property name.

Incorrect:

```yaml
accessMode:
  - ReadWriteOnce
```

Correct:

```yaml
accessModes:
  - ReadWriteOnce
```

Another common mistake:

Incorrect:

```yaml
resources:
  storage: 1Gi
```

Correct:

```yaml
resources:
  requests:
    storage: 1Gi
```

### Problem 3: Pod Not Starting

Commands:

```bash
kubectl get pods
kubectl describe pod pv-demo-pod
kubectl describe pvc demo-pvc
```

Check:

- PVC Bound hai ya nahi.
- Pod correct claim name reference kar raha hai ya nahi.
- PV available aur compatible hai ya nahi.
- Underlying storage path available hai ya nahi.

### Problem 4: Data Not Available After Pod Recreation

Check:

1. Kya naya Pod same PVC use kar raha hai?
2. Kya PVC abhi bhi Bound hai?
3. Kya underlying PV storage data retain kar raha hai?
4. Kya PV reclaim policy aur storage implementation expected behavior support karte hain?

### Problem 5: PVC Stuck in Terminating

Command:

```bash
kubectl get pods
kubectl describe pvc demo-pvc
```

Agar active Pod PVC use kar raha hai, toh pehle us Pod ko safely stop/delete karo.

PVC protection mechanism ko bypass karne ki koshish mat karo.

---

## 16. Interview Questions & Answers

### Q1. What is a Persistent Volume Claim?

A Persistent Volume Claim is a request for persistent storage made by a user or application in Kubernetes. It specifies storage requirements such as capacity, access modes, and storage class.

### Q2. What is the difference between PV and PVC?

A Persistent Volume represents the available storage resource in a Kubernetes cluster, whereas a Persistent Volume Claim represents a request for that storage.

PV is the provider, and PVC is the requester.

### Q3. Can a PVC request less storage than the PV provides?

Yes. For example, a PVC requesting 5Gi can be bound to a suitable PV with 10Gi capacity, provided the other matching requirements are satisfied.

### Q4. What happens if no suitable PV is available?

The PVC remains in Pending state until a suitable Persistent Volume becomes available or the requirements can be satisfied.

### Q5. What does Bound status mean?

Bound means Kubernetes has successfully associated a PVC with a suitable Persistent Volume.

### Q6. Can multiple PVCs bind to the same PV?

No. A Persistent Volume can be bound to only one PVC at a time. PV and PVC binding follows a one-to-one relationship.

### Q7. Does deleting a Pod delete its PVC?

No. A Pod and PVC have separate lifecycles. Deleting a Pod does not automatically delete the PVC.

### Q8. Does deleting a Pod delete the data stored in a PV?

Not automatically. If the same PVC and underlying storage are retained and reused, the data can remain available after Pod recreation.

### Q9. Is PVC the actual disk containing application data?

No. PVC is a storage request and binding reference. The actual data is stored in the underlying storage represented by the PV.

### Q10. What is Static Provisioning?

Static provisioning is a storage provisioning approach in which Persistent Volumes are manually created by an administrator before applications request them through PVCs.

### Q11. What is Dynamic Provisioning?

Dynamic provisioning allows Kubernetes to provision storage automatically when a PVC requests storage through an appropriate StorageClass and provisioner.

### Q12. Why does PVC remain in Terminating state?

Kubernetes PVC protection can delay deletion while a Pod is actively using that claim. This helps prevent accidental disruption and potential data loss.

### Q13. What is the role of StorageClass in PVC?

StorageClass identifies the type or class of storage being requested. It helps Kubernetes select or dynamically provision compatible storage.

---

## 17. Practical Checklist

### PV and PVC Setup

- [ ] Minikube cluster started.
- [ ] Existing PV configuration reviewed.
- [ ] PV successfully created.
- [ ] PV status verified as Available.
- [ ] PVC manifest created.
- [ ] PVC access mode configured.
- [ ] PVC storage request configured.
- [ ] StorageClass name matched.
- [ ] PVC successfully created.
- [ ] PVC status verified as Bound.
- [ ] PV status verified as Bound.

### Pod Integration

- [ ] Pod manifest created.
- [ ] Correct PVC claim name configured.
- [ ] Volume mount path configured.
- [ ] Pod successfully created.
- [ ] Pod status verified as Running.
- [ ] File successfully written to mounted storage.
- [ ] File successfully read from mounted storage.

### Persistence Validation

- [ ] Original Pod deleted.
- [ ] PV status checked.
- [ ] PVC status checked.
- [ ] Same Pod manifest reapplied.
- [ ] New Pod successfully started.
- [ ] Previous file successfully read.
- [ ] Data persistence verified.

### Protection Validation

- [ ] PVC deletion attempted while Pod is using it.
- [ ] PVC Terminating state observed, if protection condition applies.
- [ ] Pod deleted.
- [ ] PVC deletion completed.
- [ ] PV status and reclaim behavior inspected.

---

## 18. Cheat Sheet

| Concept | Remember |
|---|---|
| PV | Available persistent storage |
| PVC | Request for persistent storage |
| Pod | Consumer of PVC |
| `storage` | Requested or available capacity |
| `accessModes` | Storage access requirements |
| `storageClassName` | Storage class selection |
| `Bound` | PVC successfully associated with PV |
| `Pending` | No suitable PV currently available |
| Static Provisioning | PV manually created |
| Dynamic Provisioning | Storage automatically provisioned |
| PVC Protection | Prevents deletion while actively in use |

### Most Important YAML Structures

**PV:**

```yaml
capacity:
  storage: 1Gi
```

**PVC:**

```yaml
accessModes:
  - ReadWriteOnce

resources:
  requests:
    storage: 1Gi

storageClassName: manual
```

**Pod:**

```yaml
volumes:
  - name: persistent-storage
    persistentVolumeClaim:
      claimName: demo-pvc
```

**Container Mount:**

```yaml
volumeMounts:
  - name: persistent-storage
    mountPath: /data
```

---

## 19. Final Mental Model

Agar tumhe PVC ka complete concept sirf kuch lines mein yaad rakhna hai, toh ye yaad rakho:

1. **PV is the storage provider.** Ye Kubernetes cluster mein available persistent storage represent karta hai.
2. **PVC is the storage requester.** Ye user ya application ki storage requirement represent karta hai.
3. **Pod is the storage consumer.** Ye PVC ko reference karke storage use karta hai.

Complete flow:

```text
Administrator
     |
     v
Persistent Volume (PV)
     |
     | Available Storage
     |
     v
Persistent Volume Claim (PVC)
     |
     | Storage Request
     |
     v
Kubernetes Binding
     |
     | PV + PVC = Bound
     |
     v
Pod
     |
     | Mount PVC
     |
     v
Application Reads/Writes Data
     |
     v
Pod Deleted
     |
     v
New Pod Created
     |
     v
Same PVC Reused
     |
     v
Previous Data Available
```

**One-line Interview Answer:**

A Persistent Volume Claim is a request for persistent storage made by a user or application in Kubernetes, which Kubernetes binds to a suitable Persistent Volume based on the requested storage requirements.

**Core takeaway: PV provides storage, PVC requests storage, and Pod consumes storage through PVC.**

---

## 20. Next Topic

Next lesson mein hum **StorageClass and Dynamic Provisioning** explore karenge.

Abhi tak humne manually Persistent Volume create kiya aur PVC ke through usse claim kiya.

Next step mein samjhenge ki Kubernetes PVC request ke basis par storage automatically provision kaise kar sakta hai.
