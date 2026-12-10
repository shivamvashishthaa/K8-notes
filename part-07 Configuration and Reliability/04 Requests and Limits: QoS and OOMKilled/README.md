# Kubernetes – Resource Requests, Limits & QoS Classes

## 1. Introduction – Pod ko kitne CPU aur Memory ki zaroorat hai?

Jab Kubernetes mein hum Pod create karte hain, toh uske andar running containers CPU aur Memory consume karte hain.

Ab Kubernetes ko kaise pata chalega:

- Container ko minimum kitna CPU chahiye?
- Container ko minimum kitni Memory chahiye?
- Container maximum kitna CPU use kar sakta hai?
- Container maximum kitni Memory consume kar sakta hai?
- Agar Node ke paas sufficient resources nahi hain toh kya hoga?

In sabhi questions ka answer hai:

**Resource Requests and Limits**

Kubernetes mein hum container ke liye CPU aur Memory ki requirements define kar sakte hain.

Isse Kubernetes ko resource allocation aur scheduling mein help milti hai.

---

## 2. Requests vs Limits – Petrol Pump Analogy

Requests aur Limits ko samajhne ke liye ek simple example lete hain.

Suppose tumhari car ka petrol tank 25 litres ka hai.

- Tum petrol pump par 10 litres petrol bharne ke liye request karte ho.
- Lekin tank ki maximum capacity 25 litres hai.
- Tum tank mein 26 litres petrol nahi bhar sakte.

Kubernetes mein bhi similar concept hai.

| Term | Meaning |
|---|---|
| Request | Container ko required CPU/Memory ki guaranteed scheduling requirement |
| Limit | Container maximum kitna CPU/Memory consume kar sakta hai |

### Example

Suppose humari Java application ko normally:

- 500m CPU chahiye.
- 256Mi Memory chahiye.

Lekin high traffic ke time application ko extra resources ki zaroorat pad sakti hai.

Hum define kar sakte hain:

- CPU Request = 500m
- CPU Limit = 1
- Memory Request = 256Mi
- Memory Limit = 512Mi

Iska matlab:

- Kubernetes scheduling ke time 500m CPU aur 256Mi Memory ki requirement consider karega.
- Container CPU ko available resources ke according 1 core tak use kar sakta hai.
- Container Memory 512Mi se zyada consume nahi kar sakta without risking OOM termination.

**Important:** Request ka matlab yeh nahi hai ki container exactly utna hi resource consume karega. Request scheduling ke liye hai; actual consumption kam ya zyada ho sakta hai, subject to limits and node availability.

---

## 3. CPU Units – Cores and Millicores

Kubernetes mein CPU ko cores ya millicores mein represent karte hain.

### CPU Conversion

| Kubernetes Value | Meaning |
|---|---|
| `1` | 1 CPU Core |
| `500m` | 0.5 CPU Core |
| `250m` | 0.25 CPU Core |
| `100m` | 0.1 CPU Core |
| `2000m` | 2 CPU Cores |

Yahan `m` ka meaning hai **millicore**.

\[
1000m = 1 \text{ CPU Core}
\]

Examples:

```yaml
resources:
  requests:
    cpu: "500m"
  limits:
    cpu: "1"
```

Iska meaning:

- Application ko scheduling ke liye 500m CPU chahiye.
- Application maximum 1 CPU Core tak use kar sakti hai.

**Important:** CPU quantity ko decimal mein bhi define kar sakte hain:

```yaml
cpu: "0.5"
```

Ye `500m` ke equivalent hai.

---

## 4. Memory Units – Ki, Mi, Gi

Kubernetes memory quantities ko binary aur decimal suffixes ke through represent karta hai.

### Common Memory Units

| Unit | Meaning |
|---|---|
| `Ki` | Kibibyte |
| `Mi` | Mebibyte |
| `Gi` | Gibibyte |
| `Ti` | Tebibyte |
| `K` | Kilobyte (decimal) |
| `M` | Megabyte (decimal) |
| `G` | Gigabyte (decimal) |

### Binary vs Decimal Difference

| Unit | Bytes |
|---|---:|
| 1 KB | 1,000 bytes |
| 1 KiB | 1,024 bytes |
| 1 MB | 1,000,000 bytes |
| 1 MiB | 1,048,576 bytes |
| 1 GB | 1,000,000,000 bytes |
| 1 GiB | 1,073,741,824 bytes |

Kubernetes manifests mein commonly `Ki`, `Mi`, `Gi` use kiye jaate hain.

Example:

```yaml
resources:
  requests:
    memory: "256Mi"
  limits:
    memory: "512Mi"
```

**Remember:** `Mi` aur `M` same nahi hain.

- `256Mi` = 256 mebibytes.
- `256M` = 256 million bytes.

### Memory is a Non-compressible Resource

CPU aur Memory ke behavior mein important difference hai.

- CPU limit cross hone par container ko throttle kiya jaata hai.
- Memory limit exceed hone par container OOM termination ka shikaar ho sakta hai.

Linux kernel OOM killer container ke process ko terminate kar sakta hai. Kubernetes container termination ko detect karta hai aur Pod ki restart policy ke according container restart ho sakta hai.

---

## 5. Hands-On – Pod with Resource Requests and Limits

Ab ek Pod create karte hain jisme CPU aur Memory ke requests aur limits define honge.

### Step 1: Resource Demo Manifest

File create karo:

```bash
vim resource-demo.yaml
```

Manifest:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: resource-pod

spec:
  containers:
    - name: app-pod
      image: nginx:alpine

      resources:
        requests:
          cpu: "500m"
          memory: "256Mi"

        limits:
          cpu: "1"
          memory: "512Mi"
```

### Step 2: YAML Explanation

**`resources`**

Container ke resource requirements define karta hai.

**`requests`**

```yaml
requests:
  cpu: "500m"
  memory: "256Mi"
```

Scheduling ke time Kubernetes ko batata hai ki container ke liye 500m CPU aur 256Mi Memory ki requirement hai.

**`limits`**

```yaml
limits:
  cpu: "1"
  memory: "512Mi"
```

Container ke maximum CPU aur Memory usage ki boundaries define karta hai.

### Step 3: Validate and Apply

```bash
# Manifest validation
kubectl apply --dry-run=client -f resource-demo.yaml

# Pod create karo
kubectl apply -f resource-demo.yaml

# Pod status check karo
kubectl get pods
```

### Step 4: Resource Configuration Verify Karo

```bash
kubectl describe pod resource-pod
```

Output mein `Containers` section ke andar:

```text
Limits:
  cpu:     1
  memory:  512Mi

Requests:
  cpu:     500m
  memory:  256Mi
```

Is tarah hum existing Pod ka resource configuration verify kar sakte hain.

**Important:** `describe` configured requests aur limits show karta hai. Actual current CPU/Memory consumption dekhne ke liye Metrics Server aur `kubectl top` use hota hai.

---

## 6. Requests vs Limits – Actual Difference

Ye dono concepts similar lagte hain, lekin inka purpose different hai.

| Feature | Requests | Limits |
|---|---|---|
| Purpose | Scheduling requirement | Maximum resource boundary |
| CPU | Scheduling ke liye reserved amount | Maximum CPU usage enforce karta hai |
| Memory | Scheduling ke liye required amount | Maximum memory usage enforce karta hai |
| Scheduler | Haan, consider karta hai | Directly scheduling capacity calculation ka basis nahi |
| Runtime behavior | Actual usage fixed nahi karta | CPU throttle / Memory OOM termination |

### Example

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "256Mi"

  limits:
    cpu: "1"
    memory: "512Mi"
```

Suppose application ko high traffic ke time extra CPU chahiye.

- Request: 500m
- Limit: 1 Core

Application 500m se zyada CPU use kar sakti hai, maximum 1 Core tak.

Similarly Memory ke liye:

- Request: 256Mi
- Limit: 512Mi

Application 256Mi se zyada Memory use kar sakti hai, lekin configured limit ke andar.

**Important:** Requests koi hard minimum runtime consumption nahi hain. Ye scheduler ko placement decision lene mein help karte hain.

---

## 7. CPU Throttling vs Memory OOMKilled

CPU aur Memory limits enforce hone ka behavior different hai.

### 7.1 CPU Limit – Throttling

Suppose:

```yaml
limits:
  cpu: "1"
```

Container maximum 1 CPU Core use kar sakta hai.

Agar application ko isse zyada CPU processing ki zaroorat hoti hai, toh Linux CPU quota ke through container ko throttle kiya jaata hai.

Throttling ka meaning:

- Container automatically kill nahi hota.
- CPU execution restrict ho jaata hai.
- Application slow ho sakti hai.
- Request latency increase ho sakti hai.

Example:

Java application high traffic handle kar rahi hai aur CPU limit hit ho rahi hai.

Result:

- Application alive rahegi.
- Lekin requests process karne mein zyada time lag sakta hai.

### 7.2 Memory Limit – OOMKilled

Suppose:

```yaml
limits:
  memory: "128Mi"
```

Application ko 128Mi se zyada memory ki zaroorat padti hai.

Linux kernel container ke process ko OOM kill kar sakta hai.

Kubernetes mein termination reason kuch is tarah dikhega:

```text
Reason: OOMKilled
Exit Code: 137
```

Exit code `137` commonly SIGKILL termination indicate karta hai. OOMKilled reason specifically memory limit ya memory pressure ke context mein confirm karna chahiye.

### Quick Comparison

| CPU Limit Exceed | Memory Limit Exceed |
|---|---|
| CPU throttling | OOM termination possible |
| Container generally alive rehta hai | Container terminate ho sakta hai |
| Application slow ho sakti hai | Application crash/restart ho sakti hai |
| CPU quota enforce hota hai | Memory limit enforce hoti hai |

---

## 8. Scheduler Requests Ko Kaise Use Karta Hai?

Ab samajhte hain ki Kubernetes Scheduler requests ko kaise use karta hai.

Suppose humare paas ek Node hai:

```text
Node Capacity:
CPU: 1 Core
Memory: 1Gi
```

Ab hum ek Pod create karte hain:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "500Mi"
```

Scheduler check karega ki Node par sufficient allocatable resources available hain ya nahi.

Agar available hain, toh Pod us Node par schedule ho sakta hai.

Ab second Pod create karte hain:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "800Mi"
```

Agar pehle Pod ki request ke baad Node par sufficient memory available nahi hai, toh second Pod schedule nahi hoga.

Pod ki status:

```text
Pending
```

### Important Scheduler Concept

Scheduler actual current memory consumption ko dekhkar normally placement decide nahi karta.

Woh primarily resource requests ko Node ke available allocatable resources ke against evaluate karta hai.

Example:

```text
Node Allocatable Memory = 1Gi

Pod A Request = 500Mi
Pod B Request = 800Mi

Total Requested = 1300Mi
```

Dono Pods ek hi Node par schedule nahi ho sakte.

**Remember:** Requests scheduling capacity consume karte hain, chahe container us waqt actual usage mein poori requested memory consume na kar raha ho.

---

## 9. What Happens Without Requests and Limits?

Agar hum Pod manifest mein requests aur limits define nahi karte, toh Kubernetes ke paas container ke liye explicitly configured resource requirements nahi hoti.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: no-resource-pod

spec:
  containers:
    - name: app
      image: nginx:alpine
```

Is case mein:

- Explicit CPU request nahi hai.
- Explicit Memory request nahi hai.
- Explicit CPU limit nahi hai.
- Explicit Memory limit nahi hai.

Container par CPU/Memory consumption ki configured boundaries nahi hongi, jab tak admission defaults ya LimitRange unhe inject na kare.

Iska matlab ye nahi ki container unlimited physical resources consume kar sakta hai. Node ki actual capacity aur system-level resource controls phir bhi apply hote hain.

### Production Risk

Suppose ek application suddenly bahut zyada memory consume karne lagti hai.

Agar resource planning nahi ki gayi, toh Node par memory pressure create ho sakta hai.

Is situation mein Kubernetes Pods ko evict bhi kar sakta hai.

Isi liye production environments mein resource requests aur limits carefully define karna important hai.

---

## 10. QoS Classes – Quality of Service

Kubernetes har Pod ko ek QoS (Quality of Service) class assign karta hai.

QoS ka purpose hai memory pressure ke time Pods ko classify karna aur eviction decisions mein priority determine karna.

Kubernetes mein three QoS classes hain:

1. Guaranteed
2. Burstable
3. BestEffort

### 10.1 Guaranteed

Pod ko `Guaranteed` QoS class tab milti hai jab:

- Pod ke har container mein CPU aur Memory requests defined hon.
- Har container mein CPU aur Memory limits defined hon.
- Har container ke CPU request aur limit equal hon.
- Har container ke Memory request aur limit equal hon.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: guaranteed-pod

spec:
  containers:
    - name: app
      image: nginx:alpine

      resources:
        requests:
          cpu: "500m"
          memory: "256Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"
```

Yahan:

```text
CPU Request    = 500m
CPU Limit      = 500m

Memory Request = 256Mi
Memory Limit   = 256Mi
```

Dono resources ke request aur limits equal hain.

Isliye Pod ko `Guaranteed` QoS class milegi.

### 10.2 Burstable

Pod ko `Burstable` class milti hai jab woh Guaranteed conditions satisfy nahi karta, lekin kam se kam ek container mein CPU ya Memory request/limit configured hoti hai.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: burstable-pod

spec:
  containers:
    - name: app
      image: nginx:alpine

      resources:
        requests:
          cpu: "500m"
          memory: "256Mi"

        limits:
          cpu: "1"
          memory: "512Mi"
```

Yahan:

```text
CPU Request    = 500m
CPU Limit      = 1

Memory Request = 256Mi
Memory Limit   = 512Mi
```

Requests aur limits different hain.

Isliye Pod `Burstable` class mein aayega.

### 10.3 BestEffort

Pod ko `BestEffort` class milti hai jab uske kisi bhi container mein CPU ya Memory requests aur limits configured nahi hoti.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: besteffort-pod

spec:
  containers:
    - name: app
      image: nginx:alpine
```

Is Pod mein koi CPU ya Memory request/limit define nahi hai.

Isliye QoS class:

```text
BestEffort
```

### QoS Comparison

| QoS Class | Resource Configuration |
|---|---|
| Guaranteed | Har container ke CPU aur Memory request = limits |
| Burstable | Guaranteed conditions satisfy nahi hoti, lekin resource request/limit configured hai |
| BestEffort | Kisi bhi container mein CPU/Memory request ya limit configured nahi |

### Important: QoS and Eviction Priority

Memory pressure ke time general eviction preference:

1. BestEffort Pods generally pehle evict hote hain.
2. Burstable Pods ke eviction ka decision usage vs requests aur Pod priority jaise factors par depend karta hai.
3. Guaranteed Pods generally sabse last mein evict hote hain.

Ye absolute guarantee nahi hai. Pod priority, node conditions aur other eviction rules bhi matter karte hain.

**Remember:** QoS class sirf CPU/Memory requests aur limits ke basis par determine hoti hai, aur iska main role resource pressure handling mein hota hai.

---

## 11. How to Verify QoS Class?

QoS class check karne ke liye:

```bash
kubectl get pod resource-pod \
  -o jsonpath='{.status.qosClass}{"\n"}'
```

Possible output:

```text
Burstable
```

Another way:

```bash
kubectl describe pod resource-pod
```

Output mein:

```text
QoS Class: Burstable
```

### JSONPath Explanation

```bash
-o jsonpath='{.status.qosClass}'
```

- `-o`: Output format specify karta hai.
- `jsonpath`: JSON response se specific field extract karta hai.
- `.status.qosClass`: Pod ki QoS class return karta hai.

---

## 12. Hands-On – OOMKilled Error Generate Karna

Ab intentionally memory limit exceed karenge, taaki OOMKilled behavior samajh sakein.

### Scenario

Hum ek Python application run karenge.

Resource configuration:

```text
Memory Request = 64Mi
Memory Limit   = 128Mi
```

Lekin Python program approximately 200MiB memory allocate karne ki koshish karega.

Expected behavior:

```text
Python Application
       |
       v
Allocates ~200MiB
       |
       v
Container Memory Limit = 128Mi
       |
       v
OOM Termination
       |
       v
Container Restart
```

### Step 1: Manifest Create Karo

```bash
vim oom-killed-pod.yaml
```

Manifest:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: oom-pod

spec:
  containers:
    - name: app
      image: python:3.12-alpine

      resources:
        requests:
          memory: "64Mi"

        limits:
          memory: "128Mi"

      command:
        - python
        - -c
        - |
          import time

          print("Allocating memory...")

          data = bytearray(200 * 1024 * 1024)

          print("Memory allocation completed")

          time.sleep(3600)
```

### Step 2: Apply Manifest

```bash
kubectl apply -f oom-killed-pod.yaml
```

### Step 3: Watch Pod Status

```bash
kubectl get pods -w
```

`-w` ka meaning hai watch mode.

Ye Pod ki status continuously display karta rahega.

Expected behavior environment ke according kuch is tarah ho sakta hai:

```text
NAME      READY   STATUS             RESTARTS
oom-pod   0/1     OOMKilled          0
oom-pod   0/1     CrashLoopBackOff   1
oom-pod   0/1     CrashLoopBackOff   2
```

Actual output aur timing different ho sakti hai.

### Step 4: Verify OOMKilled

```bash
kubectl describe pod oom-pod
```

Container status mein check karo:

```text
Last State:
  Terminated:
    Reason: OOMKilled
    Exit Code: 137
```

### Step 5: Previous Container Logs

```bash
kubectl logs oom-pod --previous
```

`--previous` previous terminated container instance ke logs show karta hai, agar available hon.

### Step 6: Restart Count Check Karo

```bash
kubectl get pod oom-pod
```

Ya:

```bash
kubectl get pod oom-pod \
  -o jsonpath='{.status.containerStatuses[0].restartCount}{"\n"}'
```

### Why CrashLoopBackOff?

Pod ki default restart policy `Always` hoti hai.

Jab container OOMKilled hota hai:

1. Container terminate hota hai.
2. Kubelet container restart karne ki koshish karta hai.
3. Application dobara 200MiB allocate karne ki koshish karti hai.
4. Memory limit dobara exceed hoti hai.
5. Container phir terminate ho jaata hai.
6. Repeated failures ke baad restart backoff increase hota hai.

Isi behavior ko hum `CrashLoopBackOff` ke roop mein dekh sakte hain.

**Important:** `CrashLoopBackOff` termination reason nahi hai. Ye restart attempts ke beech Kubernetes ka backoff state hai. Actual termination reason `OOMKilled` ho sakta hai.

### Cleanup

```bash
kubectl delete -f oom-killed-pod.yaml
```

**Practical Note:** Is experiment ko local Minikube ya test cluster mein run karo. Python process ki actual memory overhead aur node configuration ki wajah se exact timing vary kar sakti hai.

---

## 13. Troubleshooting Guide

| Problem | Possible Reason | What to Check |
|---|---|---|
| Pod Pending | Node par requested resources available nahi | `kubectl describe pod` |
| OOMKilled | Container ne memory limit exceed ki | `kubectl describe pod` |
| CrashLoopBackOff | Container repeatedly terminate ho raha hai | `kubectl logs --previous` |
| CPU throttling | CPU limit restrictive hai | CPU throttling metrics |
| Unexpected QoS | Request/limit configuration expected nahi | `.status.qosClass` |
| Pod evicted | Node memory/disk pressure | Pod events and Node conditions |
| YAML validation error | Wrong indentation or field placement | `kubectl apply --dry-run=client` |

### Useful Commands

```bash
# Pod details and resource configuration
kubectl describe pod resource-pod

# Current Pod status
kubectl get pods

# QoS class
kubectl get pod resource-pod \
  -o jsonpath='{.status.qosClass}{"\n"}'

# Current resource consumption (Metrics Server required)
kubectl top pod resource-pod

# Container-wise resource consumption
kubectl top pod resource-pod --containers

# Node resource consumption
kubectl top nodes

# Previous container logs
kubectl logs oom-pod --previous

# Pod events
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 14. Production-Level Understanding

Ab is concept ko Java Spring Boot application ke perspective se samajhte hain.

Suppose humari Spring Boot application Kubernetes mein deploy hai.

Initial resource configuration:

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"

  limits:
    cpu: "1"
    memory: "1Gi"
```

Iska meaning:

- Scheduler 500m CPU aur 512Mi Memory request consider karega.
- Container maximum 1 CPU Core use kar sakta hai.
- Container maximum 1Gi Memory use kar sakta hai.

### Scenario 1: CPU Throttling

Application high traffic handle kar rahi hai.

CPU demand configured limit se zyada hai.

Result:

- CPU throttling.
- Request processing slow.
- API latency increase.
- Throughput decrease ho sakta hai.

### Scenario 2: Memory Limit Exceed

Application mein memory leak hai ya unusually large objects allocate ho rahe hain.

Container memory limit hit karta hai.

Result:

- OOMKilled.
- Container restart.
- Temporary application unavailability.
- Repeated failure par CrashLoopBackOff.

### Important Production Advice

1. Resource requests ko actual workload observations ke basis par set karo.
2. CPU throttling aur application latency monitor karo.
3. Memory usage aur OOMKilled events monitor karo.
4. Java applications ke liye JVM heap ko container memory limit ke andar plan karo.
5. Heap ke alawa metaspace, thread stacks, direct buffers aur other native memory ke liye bhi headroom rakho.
6. Har workload ke liye blindly same CPU/Memory values copy mat karo.

**Java-specific example:**

Agar container memory limit `1Gi` hai, toh JVM heap ko automatically `1Gi` set karna safe assumption nahi hai.

Heap ke alawa JVM aur application ko bhi memory chahiye.

---

## 15. Interview Questions & Answers

### Q1. What is the difference between Requests and Limits in Kubernetes?

**Answer:**

Requests define the minimum resource requirement used by the Kubernetes Scheduler to place a Pod on a suitable Node. Limits define the maximum CPU and Memory resources a container can consume.

### Q2. What happens when a container exceeds its CPU limit?

**Answer:**

The container is throttled by the Linux CPU quota mechanism. It is not automatically terminated just because it exceeds its CPU limit.

### Q3. What happens when a container exceeds its Memory limit?

**Answer:**

The Linux kernel may terminate the container process through an OOM kill. Kubernetes can restart the container depending on the Pod's restart policy.

### Q4. What is OOMKilled?

**Answer:**

OOMKilled indicates that a container process was terminated by an out-of-memory mechanism, commonly because it exceeded its configured memory limit.

### Q5. What is CrashLoopBackOff?

**Answer:**

CrashLoopBackOff is a Kubernetes state indicating that a container is repeatedly failing and Kubernetes is increasing the delay between restart attempts.

### Q6. How does the Kubernetes Scheduler use resource requests?

**Answer:**

The Scheduler checks the requested CPU and Memory against the available allocatable resources of Nodes before assigning a Pod to a Node.

### Q7. Does Kubernetes schedule Pods based on their actual memory consumption?

**Answer:**

Normally, the Scheduler uses declared resource requests rather than continuously measuring actual memory consumption for placement decisions.

### Q8. What are QoS classes in Kubernetes?

**Answer:**

Kubernetes defines three QoS classes:

- Guaranteed
- Burstable
- BestEffort

These classes help Kubernetes manage Pods under resource pressure, especially memory pressure.

### Q9. What is the difference between Guaranteed and Burstable?

**Answer:**

Guaranteed requires CPU and Memory requests and limits to be equal for every container in the Pod. Burstable applies when resource requests or limits are configured but the Guaranteed conditions are not satisfied.

### Q10. When does a Pod get BestEffort QoS?

**Answer:**

When none of its containers has CPU or Memory requests or limits configured.

### Q11. Can a container use more CPU than its request?

**Answer:**

Yes. A container can use more CPU than its request if the Node has available CPU capacity and the container's CPU limit permits it.

### Q12. Can a container use more Memory than its request?

**Answer:**

Yes. It can consume more than its memory request, subject to its memory limit and available node resources.

### Q13. Why should we define resource requests and limits for Spring Boot applications?

**Answer:**

They help Kubernetes schedule applications appropriately, control resource consumption, prevent uncontrolled resource usage and improve workload stability.

### Q14. Is a Guaranteed Pod completely protected from OOMKilled?

**Answer:**

No. Guaranteed QoS does not mean immunity from OOM termination. A container can still exceed its memory limit and be terminated.

---

## 16. Practical Checklist

### Resource Requests & Limits

- [ ] CPU units understood (`1`, `500m`, `250m`)
- [ ] Memory units understood (`Ki`, `Mi`, `Gi`)
- [ ] Requests configured
- [ ] Limits configured
- [ ] `kubectl describe pod` se resource configuration verify ki

### CPU & Memory Behavior

- [ ] CPU throttling understood
- [ ] Memory OOMKilled behavior understood
- [ ] CPU request vs CPU limit difference understood
- [ ] Memory request vs Memory limit difference understood

### Scheduler

- [ ] Scheduler ka role understood
- [ ] Requests ke basis par Pod scheduling understood
- [ ] Insufficient resources par Pending state understood

### QoS Classes

- [ ] Guaranteed class understood
- [ ] Burstable class understood
- [ ] BestEffort class understood
- [ ] QoS class JSONPath se verify ki

### OOMKilled Practical

- [ ] Python memory allocation Pod created
- [ ] Memory limit exceed scenario observed
- [ ] OOMKilled reason verified
- [ ] CrashLoopBackOff understood
- [ ] Previous container logs checked

---

## 17. Quick Revision Cheat Sheet

| Concept | Quick Meaning |
|---|---|
| Request | Scheduling resource requirement |
| Limit | Maximum container resource boundary |
| `1000m` CPU | 1 CPU Core |
| `500m` CPU | 0.5 CPU Core |
| `256Mi` | 256 Mebibytes |
| CPU limit exceeded | CPU throttling |
| Memory limit exceeded | OOM termination possible |
| OOMKilled | Out-of-memory termination |
| CrashLoopBackOff | Repeated container failures with restart backoff |
| Guaranteed | CPU and Memory requests = limits for every container |
| Burstable | Resource configuration present, but not Guaranteed |
| BestEffort | No CPU/Memory requests or limits |
| Pending | Pod abhi schedule nahi hua |
| Scheduler | Requests ko consider karke Node select karta hai |

---

## 18. Final Mental Model

Kubernetes resource management ko teen simple questions mein samjho:

**1. Request – Kitna resource chahiye?**

Scheduler ko batata hai ki Pod ko schedule karne ke liye kitne CPU aur Memory resources required hain.

**2. Limit – Maximum kitna use kar sakta hai?**

Container ke resource consumption ki maximum boundary define karta hai.

**3. QoS – Resource pressure ke time Pod kis category mein aata hai?**

Kubernetes Pod ko Guaranteed, Burstable ya BestEffort class assign karta hai.

Final flow:

```text
Pod Manifest
     |
     v
Requests & Limits
     |
     v
Kubernetes Scheduler
     |
     v
Node Selection
     |
     v
Container Execution
     |
     +----------------------+
     |                      |
     v                      v
   CPU                    Memory
     |                      |
     v                      v
 Throttling             OOM Kill
                            |
                            v
                      Container Restart
```

**One-line revision:**

Requests scheduling mein help karte hain, limits resource consumption control karte hain, aur QoS classes resource pressure ke time Pod ki classification define karti hain.

---

## 19. Next Topic

**Next Kubernetes Topic: ConfigMaps**

Ismein hum samjhenge:

- Container configuration ko image se separate kyun rakhna chahiye?
- ConfigMap kya hota hai?
- Environment variables ke through ConfigMap consume kaise karte hain?
- Volume mount ke through configuration files kaise provide karte hain?
- ConfigMap update hone par running application par kya effect padta hai?
