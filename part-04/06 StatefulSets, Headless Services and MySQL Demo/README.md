# Kubernetes StatefulSets

## 1. Introduction to StatefulSets

Ab tak hum Kubernetes ke multiple workload controllers samajh chuke hain:

- **Deployment:** Stateless applications manage karne ke liye.
- **ReplicaSet:** Desired number of Pod replicas maintain karne ke liye.
- **DaemonSet:** Har eligible node par ek Pod run karne ke liye.
- **Job:** Finite task ko complete karne ke liye.
- **CronJob:** Scheduled interval par Jobs create karne ke liye.

Ab question hai: **Agar humein database jaise stateful applications manage karne hon, toh kya Deployment use kar sakte hain?**

Technically, database container ko Deployment mein run karna possible hai. Lekin database instances ko aksar stable identity, predictable network identity aur controlled lifecycle ki zaroorat hoti hai.

Yahi requirement StatefulSet solve karta hai.

## 2. Stateless vs Stateful Applications

### 2.1 Stateless Application

Imagine karo humare paas ek web application ke 3 Pods hain:

```text
             User Request
                  |
             Load Balancer
              /    |    \
             /     |     \
          Pod A  Pod B  Pod C
```

User ki request kabhi Pod A, kabhi Pod B aur kabhi Pod C ko mil sakti hai.

Agar Pod B delete ho jaata hai, Kubernetes uski jagah ek naya Pod create kar dega.

Naye Pod ka naam kuch bhi ho sakta hai. Application ko isse koi problem nahi hoti, kyunki Pods interchangeable hain.

Examples:

- REST APIs
- Frontend applications
- Stateless microservices
- Web servers

**Important:** Stateless ka matlab ye nahi ki application data use nahi karti. Iska matlab hai ki individual Pod ki local identity ya local state par application depend nahi karti. Shared database ya external storage mein data ho sakta hai.

### 2.2 Stateful Application

Ab database ka example lete hain.

```text
MySQL-0
MySQL-1
MySQL-2
```

Yahan har database instance ki apni identity aur responsibility ho sakti hai.

Example:

- MySQL-0: Primary
- MySQL-1: Replica
- MySQL-2: Replica

Agar MySQL-1 disappear ho jaata hai, toh Kubernetes ko uski jagah same identity wala Pod recreate karna chahiye.

Random identity wala Pod recreate karna sufficient nahi hai.

Isliye StatefulSet stable identity provide karta hai.

### Hotel Room Analogy

Imagine ek hotel mein rooms hain:

```text
Room 101
Room 102
Room 103
```

Agar Room 102 cleaning ke liye temporarily unavailable hai, toh hotel us room ko replace karke Room 207 nahi bana deta.

Room 102 ki identity same rahegi.

StatefulSet bhi similar predictable identity provide karta hai.

## 3. What is a StatefulSet?

**StatefulSet is a Kubernetes workload controller designed for applications that require stable identity and predictable lifecycle behavior.**

Simple language mein:

- Deployment interchangeable Pods manage karta hai.
- StatefulSet stable identity wale Pods manage karta hai.

StatefulSet ke 5 important characteristics:

1. Stable Pod identity.
2. Predictable Pod naming.
3. Ordered creation and termination by default.
4. Stable network identity through a Headless Service.
5. Stable storage association when PersistentVolumeClaims are configured.

## 4. StatefulSet Pod Naming

StatefulSet Pods ko predictable ordinal names deta hai.

Agar StatefulSet ka naam `mysql` hai aur replicas 3 hain:

```text
mysql-0
mysql-1
mysql-2
```

Yeh numbering zero se start hoti hai.

Agar replicas 5 kar dein:

```text
mysql-0
mysql-1
mysql-2
mysql-3
mysql-4
```

Pod names random nahi hote.

### Deployment vs StatefulSet naming

Deployment:

```text
nginx-deployment-7d8f9c6b5-x7abc
nginx-deployment-7d8f9c6b5-p2xyz
nginx-deployment-7d8f9c6b5-k4mno
```

StatefulSet:

```text
mysql-0
mysql-1
mysql-2
```

Agar `mysql-1` delete ho jaata hai, StatefulSet usi naam se replacement Pod create karega.

## 5. Headless Service

StatefulSet commonly Headless Service ke saath use hota hai.

### 5.1 Normal Service kya karta hai?

Normal Kubernetes Service ek virtual ClusterIP provide karta hai.

Example:

```text
             Application
                  |
             MySQL Service
              ClusterIP
                  |
             MySQL Pods
```

Normal Service ka main purpose Pods ko stable service endpoint ke through expose karna aur traffic distribute karna hai.

Lekin StatefulSet mein humein individual Pods ko bhi predictable DNS identity se access karna ho sakta hai.

### 5.2 Headless Service kya hai?

Headless Service mein:

```yaml
clusterIP: None
```

set karte hain.

Isse normal virtual ClusterIP create nahi hota.

Kubernetes DNS ke through individual Pod endpoints discover karne mein help milti hai.

Example:

```text
mysql-0.mysql.default.svc.cluster.local

mysql-1.mysql.default.svc.cluster.local

mysql-2.mysql.default.svc.cluster.local
```

Yahan:

- `mysql-0`: Pod name
- `mysql`: Headless Service name
- `default`: Namespace
- `svc.cluster.local`: Kubernetes service DNS suffix

Actual DNS name namespace aur cluster DNS configuration ke according vary kar sakta hai.

### 5.3 Headless Service YAML

File: `mysql-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: mysql

spec:
  # Normal ClusterIP create nahi hoga
  clusterIP: None

  # MySQL Pods ko select karega
  selector:
    app: mysql

  ports:
    - name: mysql
      port: 3306
      targetPort: 3306
      protocol: TCP
```

### YAML Explanation

| Field | Meaning |
|---|---|
| apiVersion | Service ke liye v1 |
| kind | Resource type Service |
| metadata.name | Service ka naam |
| clusterIP: None | Headless Service |
| selector | Matching Pod labels |
| port | Service port |
| targetPort | Container port |

### Apply command

```bash
kubectl apply -f mysql-service.yaml
```

Verify:

```bash
kubectl get services
```

Detailed information:

```bash
kubectl describe service mysql
```

**Important:** Headless Service khud StatefulSet create nahi karta. Yeh stable network discovery provide karta hai.

## 6. Creating a StatefulSet

Ab hum MySQL StatefulSet create karenge.

File: `mysql-statefulset.yaml`

```yaml
apiVersion: apps/v1
kind: StatefulSet

metadata:
  name: mysql

spec:
  # Headless Service ka naam
  serviceName: mysql

  # Total Pods
  replicas: 3

  # StatefulSet kin Pods ko manage karega
  selector:
    matchLabels:
      app: mysql

  # Pod template
  template:
    metadata:
      labels:
        app: mysql

    spec:
      containers:
        - name: mysql
          image: mysql:8.0

          ports:
            - name: mysql
              containerPort: 3306

          env:
            - name: MYSQL_ROOT_PASSWORD
              value: "root-password"
```

**Important:** Yeh YAML sirf learning/demo ke liye hai. Ismein PersistentVolumeClaims, resource limits aur secure Secret management configure nahi kiye gaye hain. Production database ke liye is configuration ko directly use mat karna.

### 6.1 YAML breakdown

**1. apiVersion**

```yaml
apiVersion: apps/v1
```

StatefulSet `apps/v1` API group mein available hai.

**2. kind**

```yaml
kind: StatefulSet
```

Kubernetes ko batata hai ki StatefulSet resource create karna hai.

**3. metadata**

```yaml
metadata:
  name: mysql
```

StatefulSet ka naam `mysql` hoga. Yehi naam Pod names ka base banega.

**4. serviceName**

```yaml
serviceName: mysql
```

StatefulSet ko batata hai ki stable network identity ke liye kaunsi governing Service use karni hai.

Yahan humne pehle `mysql` naam ka Headless Service create kiya hai.

**5. replicas**

```yaml
replicas: 3
```

Kubernetes 3 Pods maintain karega:

```text
mysql-0
mysql-1
mysql-2
```

**6. selector**

```yaml
selector:
  matchLabels:
    app: mysql
```

StatefulSet un Pods ko manage karega jin par `app: mysql` label hai.

**7. template**

```yaml
template:
  metadata:
    labels:
      app: mysql
```

Ye Pod ka blueprint hai.

Selector ke labels aur Pod template ke labels match hone chahiye.

**8. containers**

```yaml
containers:
  - name: mysql
    image: mysql:8.0
```

MySQL container define karta hai.

**9. containerPort**

```yaml
containerPort: 3306
```

MySQL ka container port define karta hai.

**10. env**

```yaml
env:
  - name: MYSQL_ROOT_PASSWORD
    value: "root-password"
```

Official MySQL image ko required initial root password provide karta hai.

Production mein password ko Kubernetes Secret se inject karna chahiye.

## 7. API Resources Verify Karna

Agar humein kisi Kubernetes resource ka API version check karna ho:

```bash
kubectl api-resources | grep -i statefulset
```

Service ke liye:

```bash
kubectl api-resources | grep -i service
```

StatefulSet ka API version:

```text
apps/v1
```

Service ka API version:

```text
v1
```

## 8. Deploy StatefulSet

Pehle Headless Service apply karo:

```bash
kubectl apply -f mysql-service.yaml
```

Phir StatefulSet:

```bash
kubectl apply -f mysql-statefulset.yaml
```

StatefulSet verify karo:

```bash
kubectl get statefulsets
```

Short form:

```bash
kubectl get sts
```

Pods check karo:

```bash
kubectl get pods
```

Expected Pod names:

```text
mysql-0
mysql-1
mysql-2
```

Detailed information:

```bash
kubectl describe statefulset mysql
```

## 9. Pod Deletion and Recreation

Ab StatefulSet ka sabse important behavior test karte hain.

Current Pods:

```text
mysql-0
mysql-1
mysql-2
```

Ab beech wala Pod delete karenge:

```bash
kubectl delete pod mysql-1
```

Watch command:

```bash
kubectl get pods -w
```

Expected behavior:

1. `mysql-1` delete hoga.
2. StatefulSet controller notice karega ki desired identity missing hai.
3. Controller replacement Pod create karega.
4. Replacement Pod ka naam dobara `mysql-1` hoga.

**Important:** Same Pod name recreate hona ka matlab same Pod object nahi hai. Naya Pod object create hota hai, lekin uski StatefulSet identity same hoti hai.

Agar PVC configured hai, toh us identity se associated storage dobara attach ho sakta hai.

## 10. Scaling StatefulSet

### 10.1 Scale Up

Current replicas:

```text
mysql-0
mysql-1
mysql-2
```

Ab replicas 5 karte hain:

```bash
kubectl scale statefulset mysql --replicas=5
```

Watch:

```bash
kubectl get pods -w
```

Expected:

```text
mysql-0
mysql-1
mysql-2
mysql-3
mysql-4
```

Default OrderedReady policy mein StatefulSet Pods ko ordinal order mein create karta hai aur next Pod ko create karne se pehle previous Pod Ready hone ka wait karta hai.

### 10.2 Scale Down

Ab replicas 5 se 2 karte hain:

```bash
kubectl scale statefulset mysql --replicas=2
```

Expected final Pods:

```text
mysql-0
mysql-1
```

Deletion order:

```text
mysql-4  → Deleted first
mysql-3  → Deleted second
mysql-2  → Deleted third
```

StatefulSet scale down mein highest ordinal Pod ko pehle terminate karta hai.

**Important:** StatefulSet scale down automatically associated PVCs delete nahi karta. Storage retention policies aur PVC cleanup ko separately manage karna hota hai.

## 11. StatefulSet vs Deployment

| Feature | Deployment | StatefulSet |
|---|---|---|
| Primary use | Stateless workloads | Stateful workloads |
| Pod names | Generated names | Predictable ordinal names |
| Pod identity | Interchangeable | Stable identity |
| Creation order | No ordinal ordering guarantee | OrderedReady by default |
| Termination order | No ordinal ordering guarantee | Reverse ordinal order by default |
| Network identity | Usually Service endpoint | Headless Service se per-Pod DNS |
| Persistent storage | Possible | Per-Pod PVC pattern supported |
| Scaling | Interchangeable replicas | Ordered identities |

**Important:** Deployment mein bhi PersistentVolume use kar sakte hain. StatefulSet ka difference sirf storage support nahi hai. Iski main value stable identity aur predictable lifecycle behavior hai.

## 12. StatefulSet Does Not Automatically Provide Database High Availability

Ye bahut important concept hai.

Agar hum 3 MySQL Pods StatefulSet se create karte hain, iska matlab ye nahi ki humara MySQL cluster automatically production-ready ho gaya.

StatefulSet provide karta hai:

- Stable Pod identity.
- Predictable Pod names.
- Ordered lifecycle.
- Network identity integration.
- Persistent storage association support.

Lekin StatefulSet automatically provide nahi karta:

- Database replication.
- Primary/replica configuration.
- Leader election.
- Automatic database failover.
- Database backups.
- Disaster recovery.
- Data consistency management.

Ye responsibilities database software ya database operator ki hoti hain.

Example:

Agar `mysql-0` primary database hai aur `mysql-1` replica hai, toh StatefulSet automatically ye role assignment configure nahi karta.

MySQL replication configuration separately implement karni padegi.

## 13. StatefulSet and Persistent Storage

StatefulSet aur Persistent Storage related hain, lekin dono same concept nahi hain.

StatefulSet stable Pod identity provide karta hai.

PersistentVolumeClaim (PVC) Pod ke liye persistent storage request karta hai.

StatefulSet mein `volumeClaimTemplates` use karke har Pod ke liye separate PVC create kar sakte hain.

Conceptual example:

```text
StatefulSet: mysql

    |
    |-- mysql-0
    |      |
    |      └── mysql-data-mysql-0
    |
    |-- mysql-1
    |      |
    |      └── mysql-data-mysql-1
    |
    |-- mysql-2
           |
           └── mysql-data-mysql-2
```

Isse har database instance ka apna storage hota hai.

Agar `mysql-1` Pod recreate hota hai, toh associated PVC ke through uska data preserve kiya ja sakta hai.

Actual data durability underlying storage system, PVC lifecycle aur retention configuration par depend karti hai.

**Remember:** Pod delete hone ka matlab automatically PVC delete hona nahi hai.

## 14. Pod Management Policy

StatefulSet mein `podManagementPolicy` naam ka field hota hai.

Iske do important values hain:

### 14.1 OrderedReady (Default)

```yaml
spec:
  podManagementPolicy: OrderedReady
```

Default behavior.

Kubernetes:

- Pods ko ascending ordinal order mein create karta hai.
- Next Pod create karne se pehle previous Pod Ready hone ka wait karta hai.
- Scale down mein reverse ordinal order follow karta hai.
- Termination ke case mein bhi previous Pod ke terminate hone ka wait karta hai.

Example:

```text
mysql-0 → Ready
mysql-1 → Ready
mysql-2 → Ready
```

### 14.2 Parallel

```yaml
spec:
  podManagementPolicy: Parallel
```

Is policy mein Kubernetes Pods ko create ya terminate karte waqt previous Pod ke Ready ya terminated hone ka wait nahi karta.

Useful jab application ko strict startup order ki requirement nahi hoti.

**Important distinction:** `Parallel` Pod management ordering ko affect karta hai. Ye application-level database replication ya readiness dependencies automatically solve nahi karta.

## 15. Useful Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get sts` | StatefulSets list karna |
| `kubectl get pods` | Pods list karna |
| `kubectl get svc` | Services list karna |
| `kubectl describe sts mysql` | StatefulSet details aur events |
| `kubectl describe pod mysql-0` | Pod details |
| `kubectl get sts -o yaml` | StatefulSet ka complete YAML |
| `kubectl get pods -w` | Pod changes watch karna |
| `kubectl scale sts mysql --replicas=5` | Scale up |
| `kubectl scale sts mysql --replicas=2` | Scale down |
| `kubectl delete pod mysql-1` | Specific Pod delete karna |
| `kubectl logs mysql-0` | Container logs |
| `kubectl get pvc` | PersistentVolumeClaims check karna |

### Troubleshooting

Agar StatefulSet create nahi ho raha:

```bash
kubectl apply -f mysql-statefulset.yaml
```

Error ko carefully read karo.

Common checks:

1. API version correct hai?
2. Kind spelling correct hai? `StatefulSet`
3. YAML indentation correct hai?
4. `serviceName` correct hai?
5. Headless Service exist karta hai?
6. Selector aur Pod template labels match karte hain?
7. Container image pull ho rahi hai?

Useful commands:

```bash
kubectl describe sts mysql
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get pods
kubectl describe pod mysql-0
kubectl logs mysql-0
```

Agar Pod `Pending` hai, toh scheduling aur PVC events inspect karo.

Agar Pod `CrashLoopBackOff` hai, toh container logs aur startup configuration inspect karo.

## 16. Common StatefulSet Mistakes

### Mistake 1: StatefulSet ko Deployment ka advanced version samajhna

StatefulSet sirf ordered Pod names nahi deta. Ye stable identity aur predictable lifecycle behavior provide karta hai.

### Mistake 2: Har database ke liye StatefulSet use karna

StatefulSet useful primitive hai, lekin database operators ya managed database solutions bhi better option ho sakte hain.

### Mistake 3: Sochna ki StatefulSet replication configure kar deta hai

Nahi. Database replication database software ki responsibility hai.

### Mistake 4: Headless Service bhool jaana

Agar individual Pod DNS identity chahiye, toh governing Headless Service important hai.

### Mistake 5: Sochna ki StatefulSet automatically backup leta hai

Nahi. Backup aur disaster recovery separately implement karne hote hain.

### Mistake 6: Persistent Storage ko ignore karna

Production database mein persistent storage aur data durability bahut important hai.

### Mistake 7: Parallel policy ko default samajhna

Default `OrderedReady` hai. `Parallel` explicitly configure karna padta hai.

## 17. Real-World Use Cases

StatefulSet useful ho sakta hai:

| Application | Reason |
|---|---|
| MySQL | Stable database instance identity |
| PostgreSQL | Stable identity and storage association |
| MongoDB | Stateful distributed database members |
| Kafka | Broker identity and storage |
| ZooKeeper | Stable member identities |
| Elasticsearch | Stateful cluster members |

Production mein in systems ke liye Kubernetes Operators bhi use kiye ja sakte hain.

Operator application-specific operational knowledge provide kar sakta hai, jaise:

- Replication configuration.
- Cluster membership.
- Backup and restore.
- Failover.
- Upgrade orchestration.

StatefulSet Kubernetes ka workload primitive hai; Operator application-specific automation provide karta hai.

## 18. StatefulSet vs Other Workload Controllers

| Controller | Main Responsibility |
|---|---|
| Deployment | Interchangeable Pods continuously maintain karna |
| ReplicaSet | Desired Pod replica count maintain karna |
| DaemonSet | Har eligible node par Pod maintain karna |
| Job | Finite task complete karna |
| CronJob | Schedule par Job create karna |
| StatefulSet | Stable identity wale Pods manage karna |

### Decision-Making Mental Model

- Application ko continuously run karna hai aur Pods interchangeable hain? → Deployment
- Har eligible node par ek Pod chahiye? → DaemonSet
- Task complete karke exit karna hai? → Job
- Task schedule ke according repeat karna hai? → CronJob
- Pod identity, ordering aur stable storage/network identity matter karti hai? → StatefulSet

## 19. Interview Questions

**Q1. What is a StatefulSet in Kubernetes?**

StatefulSet is a Kubernetes workload controller designed for applications that require stable network identity, persistent storage association and predictable lifecycle behavior.

**Q2. What is the difference between Deployment and StatefulSet?**

Deployment manages interchangeable Pods, whereas StatefulSet manages Pods with stable identities and ordered lifecycle behavior by default.

**Q3. Why do StatefulSet Pods have names like mysql-0, mysql-1?**

StatefulSet assigns stable ordinal identities to its Pods, starting from zero.

**Q4. What happens when mysql-1 is deleted?**

StatefulSet detects the missing Pod and creates a replacement with the same ordinal identity, `mysql-1`.

**Q5. What happens when we scale a StatefulSet from 3 to 5?**

Two Pods are added with ordinal identities `mysql-3` and `mysql-4`.

**Q6. What happens when we scale down from 5 to 2?**

Higher ordinal Pods are terminated first: `mysql-4`, `mysql-3`, and then `mysql-2`.

**Q7. What is a Headless Service?**

A Service configured with `clusterIP: None`. It does not allocate a normal virtual ClusterIP and supports DNS discovery of individual Pod endpoints.

**Q8. Why does StatefulSet use a Headless Service?**

It provides stable network identity and DNS discovery for individual StatefulSet Pods.

**Q9. Does StatefulSet automatically provide database replication?**

No. Database replication must be configured by the database software or an appropriate operator.

**Q10. Does StatefulSet automatically provide backups?**

No. Backup and disaster recovery require separate solutions.

**Q11. What is the default podManagementPolicy?**

`OrderedReady`.

**Q12. What is the difference between OrderedReady and Parallel?**

OrderedReady follows ordered Pod creation and termination behavior. Parallel allows Pods to be created or terminated without waiting for other Pods to become Ready or terminate.

**Q13. Can Deployment use persistent storage?**

Yes. Deployment can use PVCs too. StatefulSet is useful when stable Pod identity and per-instance storage association are required.

**Q14. What is volumeClaimTemplates?**

It is a StatefulSet field used to create a separate PersistentVolumeClaim for each Pod identity.

**Q15. Is StatefulSet equal to a production-ready database cluster?**

No. It provides Kubernetes workload lifecycle primitives, not database-level replication, failover, backup or recovery.

## 20. Five Things to Remember

1. StatefulSet provides stable Pod identity.
2. Pod names follow ordinal numbering: `mysql-0`, `mysql-1`, `mysql-2`.
3. Pods follow ordered lifecycle behavior by default.
4. Headless Service provides stable per-Pod network discovery.
5. StatefulSet does not automatically provide database replication, backup or disaster recovery.

## 21. Final Cheat Sheet

```text
StatefulSet API:
apps/v1

Resource:
StatefulSet

Default Pod Management Policy:
OrderedReady

Alternative:
Parallel

Pod Naming:
mysql-0
mysql-1
mysql-2

Headless Service:
clusterIP: None

Scale Up:
kubectl scale sts mysql --replicas=5

Scale Down:
kubectl scale sts mysql --replicas=2

Watch:
kubectl get pods -w

Describe:
kubectl describe sts mysql

PVC:
kubectl get pvc
```

## 22. Final Mental Model

```text
Deployment
    |
    └── Interchangeable Pods

StatefulSet
    |
    ├── Stable Identity
    ├── Predictable Naming
    ├── Ordered Lifecycle
    ├── Stable Network Identity
    └── Persistent Storage Association

Headless Service
    |
    └── Individual Pod DNS Discovery
```

**The most important takeaway:**

StatefulSet ka matlab sirf database run karna nahi hai.

StatefulSet un workloads ke liye hai jahan individual Pod ki identity, network address, storage association aur lifecycle behavior matter karta hai.
