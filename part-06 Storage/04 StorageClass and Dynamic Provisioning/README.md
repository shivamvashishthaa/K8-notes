# Kubernetes StorageClass and Dynamic Volume Provisioning

## 1. Introduction

Previous lessons mein humne **Persistent Volume (PV)** aur **Persistent Volume Claim (PVC)** ke baare mein padha tha.

Humein clear hai:

- **PV:** Kubernetes cluster mein available persistent storage ko represent karta hai.
- **PVC:** User ya application ki taraf se storage request represent karta hai.
- **Pod:** PVC ko reference karke storage consume karta hai.

Lekin abhi tak hum ek kaam manually kar rahe the.

Jab bhi application ko storage chahiye hoti thi, administrator ko pehle manually Persistent Volume create karna padta tha.

Imagine karo ek Kubernetes cluster mein multiple applications run kar rahi hain:

| Application | Storage Requirement |
| ----------- | ------------------- |
| Application A | 10 GB |
| Application B | 50 GB |
| Application C | 100 GB |

Ab har application ke liye administrator manually PV create kare, toh ye approach large production environments mein difficult aur time-consuming ho jayegi.

**Problem:** Kya Kubernetes PVC request ke basis par automatically storage create kar sakta hai?

Is problem ko solve karne ke liye Kubernetes provide karta hai:

1. **StorageClass**
2. **Dynamic Volume Provisioning**

### What is a StorageClass?

StorageClass Kubernetes mein storage provisioning ki configuration define karta hai.

Ye Kubernetes ko batata hai:

- Kis type ki storage provision karni hai.
- Kaunsa provisioner actual storage create karega.
- Dynamically created PV ki default reclaim policy kya hogi.
- Storage kab provision aur bind honi chahiye.

Simple words mein:

**StorageClass = Storage create karne ke liye template/configuration.**

### What is Dynamic Provisioning?

Dynamic Provisioning ka matlab hai ki jab application PVC ke through storage request karti hai, toh Kubernetes configured provisioner ki help se storage automatically provision kar sakta hai.

Is process mein administrator ko har PVC ke liye manually PV create karne ki zaroorat nahi hoti.

### Basic Relationship

```text
       StorageClass
    (Provisioning Rules)
             |
             |
             v
           PVC
     (Storage Request)
             |
             |
             v
        Provisioner
    (Creates Actual Storage)
             |
             |
             v
            PV
   (Represents Actual Storage)
             |
             |
             v
           PVC
          Bound
             |
             |
             v
            Pod
     (Consumes Storage)
```

Is lesson mein hum samjhenge:

- Manual PV management ki problem.
- StorageClass kya hai aur kyun chahiye.
- Provisioner kya hota hai.
- Dynamic Provisioning kaise work karti hai.
- Reclaim Policy: Delete vs Retain.
- Volume Binding Mode: Immediate vs WaitForFirstConsumer.
- PVC ke through automatically PV create karna.
- Pod ke andar storage mount karna.
- Pod delete aur recreate hone ke baad data persistence verify karna.
- PVC delete karne par PV aur underlying storage ka kya hota hai.

---

## 2. Problem with Manual Volume Management

Previous lesson mein humne manually Persistent Volume create kiya tha.

Example:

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
Kubernetes Binds PV and PVC
     |
     v
Pod Uses PVC
```

Ye approach technically correct hai, lekin ismein manual work zyada hai.

### 2.1 Real-World Scenario

Imagine karo tum Kubernetes cluster manage kar rahe ho.

Cluster mein 100 applications run kar rahi hain.

Har application ki storage requirement different ho sakti hai:

- Application A: 10 GB
- Application B: 50 GB
- Application C: 100 GB
- Application D: 200 GB

Agar har request ke liye administrator ko:

1. Storage identify karni pade.
2. Underlying storage prepare karna pade.
3. PV YAML create karna pade.
4. PV apply karna pade.
5. PVC ke saath binding verify karni pade.

Toh storage management unnecessarily complex ho jayega.

### 2.2 What Do We Actually Want?

Hum chahte hain ki application developer simply PVC create kare aur apni requirement specify kare.

Example:

```yaml
resources:
  requests:
    storage: 10Gi
```

Uske baad Kubernetes automatically:

- Appropriate storage provisioning configuration select kare.
- Provisioner ko invoke kare.
- Actual storage create karwaye.
- PV create kare.
- PVC ko PV ke saath bind kare.

**Yahi Dynamic Provisioning ka main purpose hai.**

---

## 3. Understanding StorageClass

Imagine karo Kubernetes cluster ke paas multiple storage options available hain.

```text
Kubernetes Cluster
        |
        |
        +----------------------+
        |          |           |
        v          v           v
     Standard   Fast SSD   High Performance
     Storage    Storage      Storage
```

Different applications ki storage requirements different ho sakti hain.

Example:

| Application | Storage Requirement |
| ----------- | ------------------- |
| Application A | Standard Storage |
| Application B | Fast SSD |
| Application C | High Performance Storage |

Application developer ko necessarily ye nahi pata hona chahiye ki underlying disk kaise create hogi ya kaunsa storage API call karna hai.

Administrator StorageClass define kar sakta hai, jisse storage provisioning rules centralize ho jaate hain.

### 3.1 Cab Booking Example

StorageClass ko samajhne ke liye cab booking ka example lete hain.

Imagine karo tum cab book kar rahe ho.

Tumhe khud car manufacture ya arrange nahi karni hoti.

Tum simply request karte ho:

- Economy ride.
- Premium ride.

Cab service ko already pata hota hai ki selected category ke according kaunsa vehicle arrange karna hai.

Kubernetes mein bhi similar concept hai:

| Cab Booking | Kubernetes |
| ----------- | ---------- |
| Ride request | PVC |
| Economy/Premium selection | StorageClass |
| Vehicle arrange karne wali service | Provisioner |
| Actual vehicle | Actual Storage |
| Ride use karne wala customer | Pod |

Developer PVC create karke storage request karta hai.

StorageClass provisioning configuration identify karta hai.

Provisioner actual storage create karta hai.

### 3.2 StorageClass Is Not Actual Storage

Ye bahut important concept hai.

**StorageClass khud storage nahi hai.**

StorageClass:

- Disk nahi hai.
- Directory nahi hai.
- Persistent Volume nahi hai.
- Application data store nahi karta.

StorageClass ek configuration/template hai jo storage provision karne ke instructions define karta hai.

Actual storage provisioner create karta hai.

### 3.3 What is a Provisioner?

Provisioner ek component ya plugin hota hai jo actual storage create karna jaanta hai.

Examples:

- AWS EBS CSI Driver.
- Azure Disk CSI Driver.
- Google Compute Engine Persistent Disk CSI Driver.
- Minikube hostPath provisioner.
- Local storage provisioners.

Example:

```text
          PVC
           |
           v
      StorageClass
           |
           | Selects Provisioner
           |
           v
       Provisioner
           |
           | Creates Storage
           |
           v
      Actual Storage
           |
           v
           PV
```

StorageClass khud storage create nahi karta.

Ye provisioner identify karta hai, aur provisioner actual storage provisioning handle karta hai.

**Important:** Provisioner ka naam cluster aur storage driver par depend karta hai. Har Kubernetes environment mein same provisioner available nahi hota.

---

## 4. Understanding Dynamic Provisioning

### 4.1 What is Dynamic Provisioning?

Dynamic Provisioning ek mechanism hai jisme PVC request ke response mein storage automatically create ki ja sakti hai.

Static Provisioning mein:

- Administrator manually PV create karta hai.
- Developer PVC create karta hai.
- Kubernetes PV aur PVC bind karta hai.

Dynamic Provisioning mein:

- Administrator StorageClass create karta hai.
- Developer PVC create karta hai.
- Provisioner automatically storage create karta hai.
- Kubernetes dynamically PV create karta hai.
- PVC automatically PV ke saath bind ho jata hai.

### 4.2 Dynamic Provisioning Architecture

```text
       Administrator
             |
             v
      Creates StorageClass
             |
             v
       Developer Creates
             PVC
             |
             v
      StorageClass Selects
         Provisioner
             |
             v
        Provisioner
             |
             v
     Creates Actual Storage
             |
             v
      Kubernetes Creates
             PV
             |
             v
       PVC Becomes Bound
             |
             v
          Pod Uses
             PVC
```

### 4.3 Step-by-Step Working

1. Administrator StorageClass create karta hai.
2. Developer PVC create karta hai.
3. PVC mein `storageClassName` specify hota hai.
4. StorageClass configured provisioner identify karta hai.
5. Provisioner actual storage create karta hai.
6. Kubernetes us storage ko represent karne wala PV create karta hai.
7. PVC automatically PV ke saath bind ho jata hai.
8. Pod PVC reference karke storage mount karta hai.

### Important Difference

Dynamic Provisioning mein developer ko manually PV create karne ki zaroorat nahi hoti.

Lekin iska matlab ye nahi ki PV exist hi nahi karta.

**PV dynamically create hota hai aur PVC ke saath bind hota hai.**

---

## 5. Creating Your First StorageClass

Ab hum practical start karenge.

Is demonstration mein Minikube use karenge.

Agar tum kubeadm ya kind use kar rahe ho, toh bhi same concept apply hota hai, lekin corresponding storage provisioner/CSI driver configure hona chahiye.

### 5.1 Verify Minikube

Command:

```bash
minikube status
```

Optional: Agar fresh Minikube profile use karna hai:

```bash
minikube start -p storage-lab
```

Is command se `storage-lab` naam ka separate Minikube profile start hoga.

**Note:** Agar fresh profile use karte ho, toh us profile ke context mein hi aage ke `kubectl` commands execute karna.

### 5.2 Check Storage API Resources

Command:

```bash
kubectl api-resources | grep -i storage
```

Persistent storage resources check karne ke liye:

```bash
kubectl api-resources | grep -i persistent
```

StorageClass ka API version:

```text
storage.k8s.io/v1
```

### 5.3 Create StorageClass Manifest

File: `storage-class.yaml`

```yaml
apiVersion: storage.k8s.io/v1

kind: StorageClass

metadata:
  name: demo-storage

provisioner: k8s.io/minikube-hostpath

reclaimPolicy: Delete

volumeBindingMode: Immediate
```

**Important compatibility note:** `k8s.io/minikube-hostpath` video ke Minikube hostPath provisioner ka example hai. Ye legacy/environment-specific provisioner name hai. Har current Minikube version ya arbitrary cluster mein blindly copy mat karna. Apne cluster mein available provisioner aur uski supported configuration verify karna. Modern clusters mein CSI-based provisioners common hain.

### 5.4 YAML Explanation

**1. apiVersion**

```yaml
apiVersion: storage.k8s.io/v1
```

Ye Kubernetes ko batata hai ki StorageClass resource Storage API group ke `v1` version ka part hai.

**2. kind**

```yaml
kind: StorageClass
```

Kubernetes ko batata hai ki hum StorageClass resource create kar rahe hain.

**3. metadata.name**

```yaml
metadata:
  name: demo-storage
```

StorageClass ka name define karta hai.

PVC isi name ko `storageClassName` mein reference karega.

**4. provisioner**

```yaml
provisioner: k8s.io/minikube-hostpath
```

Ye StorageClass ka most important field hai.

Ye identify karta hai ki actual storage create karne ki responsibility kis provisioner ki hogi.

Different environments mein value different ho sakti hai.

Examples:

- AWS storage ke liye AWS CSI driver.
- Azure storage ke liye Azure Disk CSI driver.
- GCP storage ke liye GCE PD CSI driver.
- Minikube ke liye configured Minikube provisioner.

**5. reclaimPolicy**

```yaml
reclaimPolicy: Delete
```

Ye dynamically provisioned PV ke liye default reclaim policy define karta hai.

Common values:

- `Delete`
- `Retain`

In dono ko hum next section mein detail mein samjhenge.

**6. volumeBindingMode**

```yaml
volumeBindingMode: Immediate
```

Ye control karta hai ki storage provisioning aur binding kab start honi chahiye.

Common values:

- `Immediate`
- `WaitForFirstConsumer`

In dono ko bhi detail mein samjhenge.

### Important YAML Structure

StorageClass ke is manifest mein fields top-level par define hote hain.

Incorrect structure:

```yaml
spec:
  provisioner: example
```

Correct structure:

```yaml
provisioner: example
reclaimPolicy: Delete
volumeBindingMode: Immediate
```

StorageClass cluster-scoped resource hai. Isliye is manifest mein namespace define karne ki requirement nahi hoti.

### 5.5 Apply StorageClass

Command:

```bash
kubectl apply -f storage-class.yaml
```

Expected output:

```text
storageclass.storage.k8s.io/demo-storage created
```

### 5.6 Verify StorageClass

```bash
kubectl get storageclasses
```

Shortcut:

```bash
kubectl get sc
```

Cluster mein default StorageClass bhi ho sakti hai.

Example:

```text
NAME           PROVISIONER                  RECLAIMPOLICY   VOLUMEBINDINGMODE
demo-storage   k8s.io/minikube-hostpath     Delete          Immediate
standard       ...                          Delete          Immediate
```

Exact output tumhare cluster aur provisioner ke according different ho sakta hai.

### 5.7 Describe StorageClass

```bash
kubectl describe storageclass demo-storage
```

Important fields inspect karo:

| Field | Purpose |
| ----- | ------- |
| Provisioner | Actual storage kaun create karega |
| ReclaimPolicy | PV release hone ke baad kya hoga |
| VolumeBindingMode | Storage provisioning/binding kab hogi |
| Parameters | Provisioner-specific configuration |

Parameters `None` hone ka matlab hai ki is example mein extra provider-specific configuration define nahi ki gayi.

Other provisioners parameters support kar sakte hain, jaise:

- Disk type.
- Performance tier.
- Replication configuration.
- Storage account details.

---

## 6. Understanding Reclaim Policy

Reclaim Policy define karti hai ki PVC release/delete hone ke baad dynamically provisioned PV aur underlying storage ke saath kya behavior hona chahiye.

StorageClass ke through dynamically provisioned PVs ko default reclaim policy di ja sakti hai.

Common policies:

1. Delete
2. Retain

### 6.1 Delete Policy

```yaml
reclaimPolicy: Delete
```

Is policy mein PVC delete/release hone ke baad dynamically provisioned PV aur underlying storage ko provisioner delete kar sakta hai.

Example:

```text
PVC Created
    |
    v
PV Dynamically Created
    |
    v
PVC Bound
    |
    v
PVC Deleted
    |
    v
PV Reclaimed
    |
    v
PV and Backing Storage
Deleted (Driver Support Ke According)
```

Important:

- PV delete ho sakta hai.
- Underlying storage bhi delete ho sakti hai.
- Cleanup asynchronous ho sakta hai.
- Actual behavior provisioner/driver support par depend karta hai.

**Warning:** Production environment mein Delete policy carefully use karni chahiye, kyunki PVC deletion ke baad actual data permanently delete ho sakta hai.

### 6.2 Retain Policy

```yaml
reclaimPolicy: Retain
```

Is policy mein PVC delete hone ke baad PV aur underlying storage retain ki jaati hai.

Example:

```text
PVC Created
    |
    v
PV Dynamically Created
    |
    v
PVC Bound
    |
    v
PVC Deleted
    |
    v
PV Released
    |
    v
Underlying Storage Retained
```

Administrator ko manually storage recovery ya cleanup handle karna pad sakta hai.

Retain ka matlab ye nahi ki purana PV automatically kisi new PVC ke saath bind ho jayega. Administrator ko required recovery/reconfiguration karni pad sakti hai.

### 6.3 Delete vs Retain

| Delete | Retain |
| ------ | ------ |
| PV cleanup automatically trigger ho sakta hai. | PV aur backing storage retain hoti hai. |
| Underlying storage delete ho sakti hai. | Underlying data preserve kiya jata hai. |
| Automated cleanup ke liye useful. | Data recovery/control ke liye useful. |
| Accidental deletion se data loss ka risk. | Manual cleanup/recovery required ho sakti hai. |

### Important Rule

Reclaim Policy PV lifecycle se related hai.

StorageClass dynamically provisioned PV ke liye default reclaim policy set karti hai.

PVC delete karne se pehle ye samajhna zaroori hai ki selected policy actual data par kya impact dalegi.

---

## 7. Understanding Volume Binding Mode

Volume Binding Mode control karta hai ki Kubernetes storage provisioning aur PV/PVC binding kab perform karega.

Iske do common options hain:

1. Immediate
2. WaitForFirstConsumer

### 7.1 Immediate

```yaml
volumeBindingMode: Immediate
```

Is mode mein PVC create hote hi storage provisioning aur binding start ho sakti hai.

Pod ka exist karna necessary nahi hai.

Flow:

```text
PVC Created
    |
    v
Storage Provisioned
    |
    v
PV Created
    |
    v
PVC Bound
    |
    v
Pod Created Later
    |
    v
Pod Uses PVC
```

Is lesson ke practical mein hum `Immediate` use karenge.

### 7.2 WaitForFirstConsumer

```yaml
volumeBindingMode: WaitForFirstConsumer
```

Is mode mein Kubernetes storage provisioning aur binding ko tab tak delay karta hai jab tak PVC ko use karne wala Pod create aur schedule hone ki process mein na aaye.

Ye topology-aware storage ke liye useful hai.

Example:

Imagine karo cluster mein multiple availability zones hain:

```text
           Kubernetes Cluster
                   |
          +--------+--------+
          |                 |
          v                 v
        Zone A            Zone B
          |                 |
          v                 v
       Storage A          Storage B
```

Agar Pod Zone A mein schedule hota hai, toh storage ko bhi compatible topology mein provision karna important ho sakta hai.

`WaitForFirstConsumer` scheduler ko Pod scheduling aur storage topology ke beech coordination karne deta hai.

### 7.3 Immediate vs WaitForFirstConsumer

| Immediate | WaitForFirstConsumer |
| --------- | -------------------- |
| PVC create hote hi provisioning/binding start hoti hai. | First consumer Pod ki scheduling process tak delay hota hai. |
| Pod ka exist karna necessary nahi. | Pod scheduling context important hota hai. |
| Simple provisioning scenarios ke liye useful. | Topology-aware storage ke liye useful. |
| Storage pehle provision ho sakti hai. | Scheduling constraints consider karke storage provision hoti hai. |

**Important:** `WaitForFirstConsumer` ka matlab sirf Pod ke running hone ka wait karna nahi hai. Scheduler storage topology aur Pod scheduling requirements coordinate karta hai.

---

## 8. Creating Your First Dynamic Persistent Volume Claim

Ab hum actual Dynamic Provisioning test karenge.

Sabse pehle current PV list check karte hain.

```bash
kubectl get pv
```

Agar cluster mein koi PV nahi hai, toh output mein no resources found aa sakta hai.

Ab hum PVC create karenge.

### 8.1 PVC Manifest

File: `pvc.yaml`

```yaml
apiVersion: v1

kind: PersistentVolumeClaim

metadata:
  name: dynamic-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: demo-storage

  resources:
    requests:
      storage: 1Gi
```

### 8.2 YAML Explanation

**1. apiVersion**

```yaml
apiVersion: v1
```

PVC Kubernetes Core API ka resource hai.

**2. kind**

```yaml
kind: PersistentVolumeClaim
```

Kubernetes ko batata hai ki hum PVC create kar rahe hain.

**3. metadata.name**

```yaml
metadata:
  name: dynamic-pvc
```

PVC ka name define karta hai.

**4. accessModes**

```yaml
accessModes:
  - ReadWriteOnce
```

PVC required access mode specify karta hai.

`ReadWriteOnce` ka meaning hai ki volume ek node se read-write mount ho sakta hai.

Iska matlab strictly ek Pod nahi hai. Same node par multiple Pods ke mount scenarios possible ho sakte hain, driver support aur restrictions ke according.

**5. storageClassName**

```yaml
storageClassName: demo-storage
```

Ye field PVC ko batati hai ki kaunsi StorageClass use karni hai.

Humne previous section mein `demo-storage` StorageClass create ki thi.

Isliye PVC usi StorageClass ko reference karegi.

**6. resources.requests.storage**

```yaml
resources:
  requests:
    storage: 1Gi
```

Application kitni storage request kar rahi hai, woh define karta hai.

Yahan hum `1Gi` request kar rahe hain.

`Gi` binary gibibyte unit hai. Ye decimal `GB` se slightly different hoti hai.

### 8.3 Important YAML Structure

Correct:

```yaml
resources:
  requests:
    storage: 1Gi
```

Incorrect:

```yaml
resources:
  storage: 1Gi
```

Correct:

```yaml
accessModes:
  - ReadWriteOnce
```

Incorrect:

```yaml
accessMode:
  - ReadWriteOnce
```

Kubernetes YAML field names aur indentation strict hote hain.

### 8.4 Apply PVC

```bash
kubectl apply -f pvc.yaml
```

### 8.5 Verify PVC

```bash
kubectl get pvc
```

Detailed information:

```bash
kubectl describe pvc dynamic-pvc
```

### 8.6 Verify Automatically Created PV

```bash
kubectl get pv
```

Yahan important observation ye hai:

- Humne manually PV create nahi kiya.
- Humne sirf StorageClass aur PVC create ki.
- PVC create hone ke baad provisioner ne storage provision ki.
- Kubernetes ne dynamically PV create kiya.
- PVC automatically Bound ho gaya.

Example:

```text
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
pvc-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx  1Gi        RWO            Delete           Bound
```

PVC output:

```text
NAME          STATUS   VOLUME
dynamic-pvc   Bound    pvc-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Actual PV name automatically generated ho sakta hai.

### Important Observation

**Pod create hone se pehle bhi PVC Bound ho sakta hai**, kyunki humne StorageClass mein `Immediate` binding mode use kiya hai.

### 8.7 Why Was PV Created Automatically?

Because:

1. PVC ne `storageClassName: demo-storage` specify kiya.
2. StorageClass ne provisioner identify kiya.
3. Provisioner ne actual storage create ki.
4. Kubernetes ne us storage ko represent karne wala PV create kiya.
5. PVC PV ke saath bind ho gaya.

Ye hi Dynamic Provisioning hai.

---

## 9. Mounting Dynamic Storage to a Pod

Ab hum dynamically provisioned storage ko Pod ke andar mount karenge.

### 9.1 Pod Manifest

File: `dynamic-pod.yaml`

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: dynamic-storage-pod

spec:
  containers:
    - name: app-storage
      image: busybox

      command:
        - sh
        - -c
        - sleep 3600

      volumeMounts:
        - name: app-storage
          mountPath: /data

  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: dynamic-pvc
```

### 9.2 YAML Explanation

**1. apiVersion**

```yaml
apiVersion: v1
```

Pod Core API ka resource hai.

**2. kind**

```yaml
kind: Pod
```

Kubernetes ko batata hai ki Pod create karna hai.

**3. metadata.name**

```yaml
metadata:
  name: dynamic-storage-pod
```

Pod ka name define karta hai.

**4. containers**

```yaml
containers:
  - name: app-storage
    image: busybox
```

Container name aur image define karta hai.

Hum lightweight BusyBox image use kar rahe hain.

**5. command**

```yaml
command:
  - sh
  - -c
  - sleep 3600
```

Container ke andar shell command execute hoti hai.

`sleep 3600` container ko approximately ek hour tak running rakhta hai, taaki hum storage ke saath practical perform kar sakein.

**6. volumes**

```yaml
volumes:
  - name: app-storage
    persistentVolumeClaim:
      claimName: dynamic-pvc
```

Ye Pod-level volume define karta hai.

`persistentVolumeClaim.claimName` batata hai ki Pod `dynamic-pvc` naam ke PVC ko use karega.

**7. volumeMounts**

```yaml
volumeMounts:
  - name: app-storage
    mountPath: /data
```

Ye container ke andar storage mount location define karta hai.

Yahan storage `/data` directory par accessible hogi.

**Important:** `volumes[].name` aur `volumeMounts[].name` same hone chahiye.

### 9.3 Apply Pod

```bash
kubectl apply -f dynamic-pod.yaml
```

### 9.4 Verify Pod

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl describe pod dynamic-storage-pod
```

Pod status `Running` hone ka wait karo.

---

## 10. Writing and Reading Data Inside Pod

Ab hum Pod ke andar persistent storage par file create karenge.

### 10.1 Create a File

```bash
kubectl exec dynamic-storage-pod -- sh -c 'echo "This is dynamic storage example" > /data/message.txt'
```

Explanation:

| Part | Meaning |
| ---- | ------- |
| `kubectl exec` | Running Pod ke andar command execute karta hai. |
| `dynamic-storage-pod` | Target Pod ka name. |
| `--` | kubectl arguments ke baad actual container command start karta hai. |
| `sh -c` | Shell ke through command execute karta hai. |
| `echo` | Text generate karta hai. |
| `/data/message.txt` | Mounted persistent storage par file location. |

### 10.2 Read the File

```bash
kubectl exec dynamic-storage-pod -- cat /data/message.txt
```

Expected output:

```text
This is dynamic storage example
```

Iska matlab Pod successfully dynamically provisioned storage mein data write aur read kar raha hai.

---

## 11. Proving Data Persistence After Pod Deletion

Ab hum important persistence test perform karenge.

Question:

**Agar hum Pod delete kar dein aur same PVC use karke new Pod create karein, toh kya previous data available rahega?**

### 11.1 Check Current Resources

```bash
kubectl get pods
kubectl get pv
kubectl get pvc
```

Expected state:

```text
Pod: Running
PV:  Bound
PVC: Bound
```

### 11.2 Delete Pod

```bash
kubectl delete -f dynamic-pod.yaml
```

Ya:

```bash
kubectl delete pod dynamic-storage-pod
```

### 11.3 Verify PV and PVC

```bash
kubectl get pv,pvc
```

Expected:

```text
PV:
STATUS: Bound

PVC:
STATUS: Bound
```

Pod delete hone ke baad bhi PV aur PVC ka binding intact rehna chahiye.

**Reason:** Pod ka lifecycle aur PVC/PV ka lifecycle independent hota hai.

### 11.4 Recreate Pod

```bash
kubectl apply -f dynamic-pod.yaml
```

Verify:

```bash
kubectl get pods
```

Pod Running hone ka wait karo.

### 11.5 Read Previous File

```bash
kubectl exec dynamic-storage-pod -- cat /data/message.txt
```

Expected output:

```text
This is dynamic storage example
```

<details>
<summary>What did we prove?</summary>

1. PVC create ki.
2. StorageClass ke through PV automatically provision hua.
3. Pod ne PVC use karke storage mount ki.
4. Pod ke andar file create ki.
5. Original Pod delete kiya.
6. PV aur PVC abhi bhi Bound rahe.
7. Same PVC use karke new Pod create kiya.
8. New Pod se previous file successfully read ki.

**Result:** Pod deletion ke baad bhi data available raha.

Data Pod ke temporary writable filesystem mein nahi, balki underlying persistent storage mein store tha.

</details>

### Important Concept

**Pod delete hone ka matlab persistent storage delete hona nahi hai.**

Jab tak PVC aur underlying storage retain hain aur same storage reuse hoti hai, tab tak previous data available reh sakta hai.

---

## 12. Testing Reclaim Policy: Delete

Ab hum StorageClass mein configured reclaim policy test karenge.

Humne define kiya tha:

```yaml
reclaimPolicy: Delete
```

Iska expected behavior hai ki PVC release/delete hone ke baad dynamically provisioned PV aur backing storage ko provisioner delete kar sakta hai.

### 12.1 Delete Pod First

```bash
kubectl delete -f dynamic-pod.yaml
```

**Important:** PVC ko delete karne se pehle Pod delete karna hai.

Agar Pod abhi PVC use kar raha hai, toh PVC protection mechanism deletion delay kar sakta hai.

### 12.2 Verify Current PV and PVC

```bash
kubectl get pv,pvc
```

Expected:

```text
PV:
STATUS: Bound

PVC:
STATUS: Bound
```

### 12.3 Delete PVC

```bash
kubectl delete -f pvc.yaml
```

### 12.4 Verify PV and PVC

```bash
kubectl get pv,pvc
```

Video demonstration mein dono resources cleanup ho gaye the.

Expected eventual result:

```text
No resources found
```

Actual deletion asynchronous ho sakti hai. Provisioner aur storage driver cleanup complete karne mein time le sakte hain.

### 12.5 Watch PV Deletion

```bash
kubectl get pv -w
```

`-w` ka matlab watch hai. Ye resource changes ko continuously display karta hai.

Agar PV cleanup complete nahi hota, toh inspect karo:

```bash
kubectl describe pv <pv-name>
```

Events check karo:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Important Clarification

Delete reclaim policy ka matlab ye nahi hai ki PVC delete command execute hote hi har cluster mein PV aur backing disk instantly disappear ho jayegi.

Actual behavior provisioner/CSI driver aur cleanup process par depend karta hai.

Production mein PVC delete karne se pehle confirm karo ki data ki zaroorat nahi hai.

---

## 13. Static Provisioning vs Dynamic Provisioning

Ab dono approaches compare karte hain.

| Static Provisioning | Dynamic Provisioning |
| ------------------- | -------------------- |
| Administrator manually PV create karta hai. | Provisioner automatically storage provision kar sakta hai. |
| PV pehle create hota hai. | PVC request provisioning trigger karti hai. |
| Manual storage preparation required hoti hai. | Storage creation automate ho sakti hai. |
| Har storage request ke liye manual PV management ho sakta hai. | Suitable StorageClass se multiple requests handle ho sakti hain. |
| Small/pre-provisioned environments mein useful. | Scalable storage management ke liye useful. |

### Static Provisioning Flow

```text
Administrator
     |
     v
Manually Creates PV
     |
     v
Developer Creates PVC
     |
     v
Kubernetes Binds PV and PVC
     |
     v
Pod Uses PVC
```

### Dynamic Provisioning Flow

```text
Administrator
     |
     v
Creates StorageClass
     |
     v
Developer Creates PVC
     |
     v
Provisioner Creates Storage
     |
     v
Kubernetes Creates PV
     |
     v
PVC Becomes Bound
     |
     v
Pod Uses PVC
```

### Most Important Difference

Static Provisioning mein administrator actual PV pehle manually create karta hai.

Dynamic Provisioning mein administrator provisioning rules define karta hai aur actual storage PVC request ke response mein automatically create ho sakti hai.

---

## 14. Important Kubernetes Commands

| Command | Purpose |
| ------- | ------- |
| `minikube status` | Minikube cluster status check karna. |
| `kubectl api-resources \| grep -i storage` | Storage API resources check karna. |
| `kubectl apply -f storage-class.yaml` | StorageClass create/apply karna. |
| `kubectl get storageclasses` | StorageClasses list karna. |
| `kubectl get sc` | StorageClasses ka shortcut. |
| `kubectl describe storageclass demo-storage` | StorageClass details inspect karna. |
| `kubectl get pv` | Persistent Volumes list karna. |
| `kubectl apply -f pvc.yaml` | PVC create/apply karna. |
| `kubectl get pvc` | Persistent Volume Claims list karna. |
| `kubectl describe pvc dynamic-pvc` | PVC details aur events inspect karna. |
| `kubectl get pv,pvc` | PV aur PVC ek saath list karna. |
| `kubectl apply -f dynamic-pod.yaml` | Pod create/apply karna. |
| `kubectl get pods` | Pods list karna. |
| `kubectl describe pod dynamic-storage-pod` | Pod details inspect karna. |
| `kubectl exec dynamic-storage-pod -- cat /data/message.txt` | Pod ke andar file read karna. |
| `kubectl delete -f dynamic-pod.yaml` | Pod delete karna. |
| `kubectl delete -f pvc.yaml` | PVC delete karna. |
| `kubectl get pv -w` | PV changes continuously watch karna. |

### Useful Command Flags

| Flag | Meaning |
| ---- | ------- |
| `-f` | Manifest filename specify karta hai. |
| `-w` | Resource changes watch karta hai. |
| `-o yaml` | Resource configuration YAML format mein show karta hai. |
| `-p` | Minikube profile specify karne ke liye `minikube` command mein use hota hai. |

---

## 15. Troubleshooting

### Problem 1: PVC Status Pending

Command:

```bash
kubectl get pvc
```

Possible reasons:

- StorageClass exist nahi karti.
- Provisioner configured nahi hai.
- Provisioner/CSI driver available nahi hai.
- Provisioner storage create nahi kar paa raha.
- Storage quota ya capacity issue hai.
- PVC mein invalid access mode ya storage request hai.
- `WaitForFirstConsumer` configured hai aur consumer Pod abhi schedule nahi hua.

Debug:

```bash
kubectl describe pvc dynamic-pvc
kubectl get storageclass
kubectl get pv
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Problem 2: StorageClass Not Found

Possible error:

```text
storageclass.storage.k8s.io "demo-storage" not found
```

Reason:

PVC mein specify ki gayi StorageClass cluster mein available nahi hai.

Check:

```bash
kubectl get sc
```

Ensure:

```yaml
storageClassName: demo-storage
```

Aur actual StorageClass ka name bhi `demo-storage` ho.

### Problem 3: Provisioner Not Working

Possible reasons:

- Provisioner name incorrect hai.
- Provisioner cluster mein installed nahi hai.
- CSI controller unavailable hai.
- Provisioner required permissions ke saath configured nahi hai.
- Underlying cloud/local storage issue hai.

Debug:

```bash
kubectl describe storageclass demo-storage
kubectl describe pvc dynamic-pvc
kubectl get events --sort-by=.metadata.creationTimestamp
```

CSI environment mein relevant driver/controller Pods aur unke logs bhi inspect karo.

### Problem 4: StorageClass Provisioner Unsupported

Agar Minikube ka example kisi doosre Kubernetes cluster mein use kar rahe ho, toh provisioning fail ho sakti hai.

Reason:

```yaml
provisioner: k8s.io/minikube-hostpath
```

Ye universal provisioner nahi hai.

Solution:

Apne environment ke compatible provisioner/CSI driver ka exact name aur configuration verify karo.

### Problem 5: PVC Bound But Pod Not Starting

Commands:

```bash
kubectl get pods
kubectl describe pod dynamic-storage-pod
kubectl describe pvc dynamic-pvc
```

Check:

- PVC correct hai ya nahi.
- Pod correct `claimName` use kar raha hai ya nahi.
- Volume name aur volumeMount name match kar rahe hain ya nahi.
- Storage driver mount operation successfully perform kar raha hai ya nahi.
- Node aur storage topology compatible hain ya nahi.

### Problem 6: Pod YAML Strict Decoding Error

Example:

```text
unknown field "specs"
```

Incorrect:

```yaml
specs:
```

Correct:

```yaml
spec:
```

Another common mistake:

Incorrect:

```yaml
volumes:
  - name: app-storage
```

Agar `volumes` Pod spec ke bahar ya incorrect indentation par define kiya gaya hai, toh Kubernetes manifest reject kar sakta hai.

Correct:

```yaml
spec:
  containers:
    - name: app-storage
      image: busybox

  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: dynamic-pvc
```

### Problem 7: PVC Stuck in Terminating

Commands:

```bash
kubectl get pods
kubectl describe pvc dynamic-pvc
```

Possible reason:

Pod abhi bhi PVC use kar raha hai.

Solution:

1. Identify karo kaunsa Pod PVC consume kar raha hai.
2. Application ko safely stop karo.
3. Pod delete karo.
4. PVC deletion complete hone ka wait karo.

PVC protection finalizer ko blindly remove mat karo.

### Problem 8: PV Not Deleted After PVC Deletion

Possible reasons:

- Reclaim policy `Retain` hai.
- Provisioner cleanup pending hai.
- CSI driver deletion operation fail hui hai.
- Underlying storage deletion mein error hai.

Check:

```bash
kubectl get pv
kubectl describe pv <pv-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

PV ke reclaim policy aur provisioner behavior ko verify karo.

---

## 16. Interview Questions & Answers

### Q1. What is a StorageClass?

A StorageClass is a Kubernetes resource that defines the provisioning configuration for dynamically created storage. It identifies the provisioner and can specify policies such as reclaim policy and volume binding mode.

### Q2. What is Dynamic Volume Provisioning?

Dynamic Volume Provisioning is a Kubernetes mechanism that automatically provisions storage in response to a Persistent Volume Claim, using a configured StorageClass and provisioner.

### Q3. Why do we need StorageClass?

StorageClass eliminates the need to manually pre-create a Persistent Volume for every storage request. It provides a standardized way to define storage provisioning policies and provisioners.

### Q4. Does StorageClass contain application data?

No. StorageClass is only a configuration resource. It does not represent actual storage or contain application data.

### Q5. What is a Provisioner?

A provisioner is a component or plugin responsible for creating actual storage resources. StorageClass identifies which provisioner should handle the storage request.

### Q6. What happens when a PVC references a StorageClass?

Kubernetes uses the StorageClass configuration to identify the provisioner. The provisioner creates the storage, Kubernetes creates a corresponding PV, and the PVC can then bind to it.

### Q7. What is the difference between Static and Dynamic Provisioning?

In Static Provisioning, an administrator manually creates Persistent Volumes before applications request them.

In Dynamic Provisioning, storage is automatically provisioned in response to PVC requests through a suitable StorageClass.

### Q8. What is the difference between Delete and Retain reclaim policies?

`Delete` allows the provisioner to delete the dynamically provisioned PV and backing storage after the claim is released.

`Retain` preserves the PV and backing storage for manual recovery or cleanup.

### Q9. What is Immediate volume binding mode?

Immediate provisions and binds storage as soon as the PVC is created, without waiting for a consumer Pod.

### Q10. What is WaitForFirstConsumer?

WaitForFirstConsumer delays provisioning and binding until a Pod using the PVC enters the scheduling process. It helps coordinate storage provisioning with Pod scheduling and topology constraints.

### Q11. Can a PV be created before a Pod in Dynamic Provisioning?

Yes. With `Immediate` binding mode, storage can be provisioned and the PV can be created as soon as the PVC is created. A Pod is not required.

### Q12. Does deleting a Pod delete dynamically provisioned storage?

No. Deleting a Pod does not automatically delete its PVC or PV. The storage can be reused by another Pod referencing the same PVC.

### Q13. What happens when a PVC using a Delete reclaim policy is deleted?

The provisioner can delete the associated dynamically provisioned PV and underlying storage. The cleanup may be asynchronous and depends on the storage driver.

### Q14. Is StorageClass a namespaced resource?

No. StorageClass is a cluster-scoped Kubernetes resource.

### Q15. What happens if the provisioner is unavailable?

Dynamic provisioning can fail, and the PVC may remain Pending. The provisioner configuration, driver availability, events, and controller logs should be inspected.

---

## 17. Practical Checklist

### StorageClass Setup

- [ ] Minikube cluster started.
- [ ] Correct Kubernetes context selected.
- [ ] Storage API resources checked.
- [ ] Compatible provisioner identified.
- [ ] `storage-class.yaml` created.
- [ ] StorageClass name configured.
- [ ] Provisioner configured.
- [ ] Reclaim policy configured.
- [ ] Volume binding mode configured.
- [ ] StorageClass successfully applied.
- [ ] StorageClass status/details verified.
- [ ] Provisioner compatibility verified.

### Dynamic PVC Provisioning

- [ ] Existing PV list checked.
- [ ] `pvc.yaml` created.
- [ ] PVC name configured.
- [ ] Access mode configured.
- [ ] StorageClass name configured.
- [ ] Storage request configured.
- [ ] PVC successfully applied.
- [ ] PVC status verified as Bound.
- [ ] Automatically created PV verified.
- [ ] PV and PVC binding verified.

### Pod Integration

- [ ] `dynamic-pod.yaml` created.
- [ ] Correct PVC claim name configured.
- [ ] Pod volume configured.
- [ ] Container volume mount configured.
- [ ] Mount path configured.
- [ ] Pod successfully created.
- [ ] Pod status verified as Running.
- [ ] File successfully written to `/data`.
- [ ] File successfully read from `/data`.

### Persistence Validation

- [ ] Original Pod deleted.
- [ ] PV and PVC status checked.
- [ ] PV and PVC remained Bound.
- [ ] Same Pod manifest reapplied.
- [ ] New Pod successfully started.
- [ ] Previous file successfully read.
- [ ] Data persistence verified.

### Reclaim Policy Validation

- [ ] Pod deleted before PVC.
- [ ] Current PV/PVC state checked.
- [ ] PVC deleted.
- [ ] PV cleanup observed.
- [ ] Backing storage cleanup behavior understood.
- [ ] Reclaim policy verified.

---

## 18. Cheat Sheet

| Concept | Remember |
| ------- | -------- |
| StorageClass | Storage provisioning configuration |
| Provisioner | Actual storage create karta hai |
| Dynamic Provisioning | PVC request par storage automatically provision ho sakti hai |
| PV | Actual storage ko represent karta hai |
| PVC | Storage request karta hai |
| Pod | PVC consume karta hai |
| `provisioner` | Provisioning component identify karta hai |
| `reclaimPolicy` | PV release hone ke baad cleanup behavior |
| `Delete` | Backing storage deletion trigger ho sakti hai |
| `Retain` | Backing storage preserve hoti hai |
| `Immediate` | PVC create hote hi provisioning/binding |
| `WaitForFirstConsumer` | Pod scheduling process tak provisioning delay |
| `Bound` | PVC successfully PV ke saath associated hai |
| `Pending` | Provisioning/binding abhi complete nahi hui |

### Most Important StorageClass YAML

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: demo-storage

provisioner: k8s.io/minikube-hostpath

reclaimPolicy: Delete

volumeBindingMode: Immediate
```

### Most Important PVC YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: dynamic-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: demo-storage

  resources:
    requests:
      storage: 1Gi
```

### Most Important Pod Storage Configuration

```yaml
spec:
  containers:
    - name: app-storage
      image: busybox

      volumeMounts:
        - name: app-storage
          mountPath: /data

  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: dynamic-pvc
```

---

## 19. Final Mental Model

Agar tumhe StorageClass aur Dynamic Provisioning ka complete concept kuch lines mein yaad rakhna hai, toh ye yaad rakho:

1. **StorageClass defines provisioning rules.** Ye batati hai ki kis type ki storage provision karni hai aur kaunsa provisioner use hoga.
2. **Provisioner creates actual storage.** Ye underlying storage infrastructure ke saath interact karta hai.
3. **PVC requests storage.** Application apni storage requirement specify karti hai.
4. **PV represents provisioned storage.** Kubernetes actual provisioned storage ko PV ke through represent karta hai.
5. **Pod consumes storage.** Pod PVC reference karke storage mount karta hai.

### Complete Dynamic Provisioning Flow

```text
       Administrator
             |
             v
      Creates StorageClass
             |
             v
        Developer
             |
             v
       Creates PVC
             |
             v
      StorageClass Selects
         Provisioner
             |
             v
        Provisioner
             |
             v
     Creates Actual Storage
             |
             v
       Kubernetes Creates
              PV
             |
             v
        PVC Becomes
            Bound
             |
             v
         Pod Created
             |
             v
        PVC Mounted
             |
             v
     Application Reads/Writes
             |
             v
          Pod Deleted
             |
             v
        PVC and PV Remain
          (If Retained)
             |
             v
        New Pod Created
             |
             v
        Same PVC Reused
             |
             v
       Previous Data Available
             |
             v
          PVC Deleted
             |
             v
       Reclaim Policy Applied
             |
        +----+----+
        |         |
        v         v
      Delete    Retain
        |         |
        v         v
   Storage     Storage
   Cleanup    Preserved
```

### One-line Interview Answer

StorageClass defines storage provisioning policies and identifies a provisioner, enabling Kubernetes to dynamically create Persistent Volumes in response to Persistent Volume Claims without requiring administrators to manually create each PV.

**Core Takeaway: StorageClass defines how storage should be provisioned, Provisioner creates actual storage, PV represents that storage, PVC requests it, and Pod consumes it.**

---

## 20. Next Topic

Ab tak humne Kubernetes storage ke important concepts cover kar liye hain:

1. Persistent Volume (PV).
2. Persistent Volume Claim (PVC).
3. StorageClass.
4. Static Provisioning.
5. Dynamic Provisioning.
6. Reclaim Policy.
7. Volume Binding Mode.
8. Pod storage mounting and persistence.

Next lesson mein hum Kubernetes storage ke next concept ko explore karenge.

