# Kubernetes – Vertical Pod Autoscaler (VPA)

## 1. Introduction – Why Do We Need VPA?

Previous topic mein humne **HPA (Horizontal Pod Autoscaler)** padha tha.

HPA workload ke according Pods ki number increase ya decrease karta hai.

Lekin ek situation aisi bhi hoti hai jahan additional Pod create karna actual solution nahi hota.

### Example

Maan lo tumhari application ek Pod ke andar run ho rahi hai.

Initially application ko:
- 100m CPU chahiye.
- 50Mi Memory chahiye.

Lekin time ke saath application ka workload increase ho gaya aur ab usse zyada CPU aur memory ki requirement hai.

Ab do possibilities hain:

**Option 1 – HPA**

Kubernetes additional Pods create kar sakta hai.

**Option 2 – VPA**

Kubernetes existing workload ke resource consumption ko observe karke CPU aur memory requests ki recommendation de sakta hai aur configuration ke according unhe update bhi kar sakta hai.

Yahin par VPA ka role aata hai.

## 2. HPA vs VPA – Scaling Out vs Resizing Pods

Dono autoscalers ka purpose application ko workload ke according resources provide karna hai, lekin approach different hai.

### HPA – Horizontal Pod Autoscaler

HPA Pods ki number change karta hai.

Example:

```text
Initially:
Pod 1

High Traffic:
Pod 1
Pod 2
Pod 3
Pod 4
```

Is process ko **Horizontal Scaling / Scaling Out** kehte hain.

### VPA – Vertical Pod Autoscaler

VPA Pod ke containers ke CPU aur memory resource requests ko adjust karne mein help karta hai.

Example:

```text
Initially:

Pod 1
CPU Request:    100m
Memory Request: 50Mi

After VPA Recommendation:

Pod 1
CPU Request:    300m
Memory Request: 250Mi
```

Is process ko **Vertical Scaling / Resizing** kehte hain.

### HPA vs VPA Comparison

| Feature | HPA | VPA |
|---|---|---|
| Full Form | Horizontal Pod Autoscaler | Vertical Pod Autoscaler |
| Main Purpose | Pods ki count change karna | Pod resource requests adjust karna |
| Scaling Type | Horizontal | Vertical |
| CPU | Metrics ke basis par replica count | CPU request recommendation |
| Memory | Metrics ke basis par replica count | Memory request recommendation |
| Main Output | More/Fewer Pods | Resource recommendations |
| Pod Recreation | Normally required nahi | Update mode par depend karta hai |

**Important:** VPA ka matlab CPU aur memory limits ko automatically change karna nahi hai. Is lesson mein hum VPA ko `RequestsOnly` mode mein configure karenge, jisme VPA resource requests manage karega, limits nahi.

## 3. How VPA Works – Three Important Components

VPA application ke CPU aur memory consumption ko time ke saath observe karta hai.

Us observed usage ke basis par VPA resource recommendations calculate karta hai.

VPA ke three important components hain:

### 3.1 VPA Recommender

Recommender application ke resource usage ko observe karta hai.

Iska main responsibility hai:

- CPU usage observe karna.
- Memory usage observe karna.
- Historical usage ko evaluate karna.
- CPU aur memory ke liye recommendations calculate karna.

Example:

```text
Current CPU Request: 100m

Observed CPU Usage:
Application ko consistently more CPU chahiye.

VPA Recommendation:
CPU Request: 300m
```

Recommender recommendation generate karta hai. Ye khud Pod ko recreate nahi karta.

### 3.2 VPA Updater

Updater decide karta hai ki existing Pods ko update karne ki zarurat hai ya nahi.

Agar configured update mode ke according resource changes apply karne hain, toh Updater required action perform karta hai.

For example, `Recreate` mode mein Updater Pod ko evict kar sakta hai.

### 3.3 VPA Admission Controller

Jab naya Pod create hota hai, Admission Controller us Pod ki resource configuration modify kar sakta hai.

Ye VPA recommendation ke according CPU aur memory requests apply karta hai.

Example:

```text
Deployment creates a replacement Pod
             |
             v
VPA Admission Controller
             |
             v
Applies recommended CPU/Memory requests
             |
             v
Pod starts with updated resource requests
```

### Complete VPA Flow

```text
Application
    |
    v
CPU / Memory Usage
    |
    v
VPA Recommender
    |
    v
Resource Recommendation
    |
    v
VPA Updater
    |
    v
Pod eviction (if required)
    |
    v
Deployment creates replacement Pod
    |
    v
VPA Admission Controller
    |
    v
Updated resource requests applied
```

Yaad rakho:

- Recommender = Recommendation calculate karta hai.
- Updater = Existing Pods ko update karne ka decision/action leta hai.
- Admission Controller = Newly created Pods par recommendation apply karta hai.

## 4. Creating a Separate Minikube Profile

Ab hum practical implementation start karenge.

Jaise HPA ke practical mein separate Minikube profile create kiya tha, waise hi VPA ke liye bhi separate profile create karenge.

Iska benefit hai ki existing Kubernetes experiments disturb nahi honge.

### Step 1: Create Minikube Profile

```bash
minikube start \
  --profile vpa-demo \
  --driver=docker \
  --cpus=4 \
  --memory=6g
```

Command explanation:

| Command / Flag | Purpose |
|---|---|
| `minikube start` | Minikube cluster start/create karta hai |
| `--profile vpa-demo` | Cluster ka separate profile name |
| `--driver=docker` | Docker ko virtualization/container driver use karta hai |
| `--cpus=4` | Minikube node ko 4 CPUs allocate karta hai |
| `--memory=6g` | Minikube node ko 6 GB memory allocate karta hai |

Note: CPU aur memory values tumhare machine resources ke according adjust kar sakte ho. Ye values minimum universal requirements nahi hain.

### Step 2: Enable Metrics Server

```bash
minikube addons enable metrics-server --profile vpa-demo
```

Metrics Server CPU aur memory usage metrics collect karta hai.

VPA ko resource usage information chahiye hoti hai, isliye Metrics Server enable karna important hai.

### Step 3: Switch Kubernetes Context

```bash
kubectl config use-context vpa-demo
```

Ab kubectl commands `vpa-demo` cluster par execute hongi.

### Step 4: Verify Cluster

```bash
kubectl get nodes
```

Expected status:

```text
NAME       STATUS   ROLES           AGE   VERSION
vpa-demo   Ready    control-plane   ...   ...
```

Actual node name aur version environment ke according different ho sakte hain.

## 5. Verifying Metrics Server with kubectl top

VPA ko CPU aur memory usage metrics ki zarurat hoti hai.

Metrics Server enable karne ke baad verify karte hain ki metrics available hain ya nahi.

### Check Node Metrics

```bash
kubectl top nodes
```

Ye node-level CPU aur memory consumption show karega.

### Check Pod Metrics

```bash
kubectl top pods -A
```

Ye sabhi namespaces ke Pods ka CPU aur memory usage show karega.

Example:

```text
NAME       CPU(cores)   MEMORY(bytes)
pod-1      120m         80Mi
pod-2      150m         95Mi
```

Values illustrative hain.

### Important

Agar immediately ye error mile:

```text
error: Metrics API not available
```

Toh iska matlab zaroori nahi ki installation fail ho gayi hai.

Metrics Server ko startup aur metrics populate karne ke liye thoda time lag sakta hai.

Wait karke dobara check karo:

```bash
kubectl top nodes
kubectl top pods -A
```

Agar issue persist kare:

```bash
minikube addons list --profile vpa-demo

kubectl get apiservices v1beta1.metrics.k8s.io

kubectl get pods -n kube-system | grep metrics-server
```

Metrics Server ka status aur logs inspect karo.

**Important distinction:** Metrics Server basic CPU/memory resource metrics provide karta hai. Ye complete monitoring/observability solution nahi hai.

## 6. Installing VPA in Kubernetes

HPA ke comparison mein VPA ka ek important difference hai.

VPA standard Kubernetes cluster mein default enabled component nahi hota. Humein VPA components separately install karne padte hain.

Is practical mein hum Kubernetes Autoscaler repository use karenge.

### Step 1: Create Working Directory

```bash
mkdir -p ~/k8s-vpa-demo
```

Explanation:

- `mkdir` directory create karta hai.
- `-p` parent directories bhi create karta hai agar required hon.
- `~` current user's home directory represent karta hai.

### Step 2: Navigate into Directory

```bash
cd ~/k8s-vpa-demo
```

### Step 3: Clone Autoscaler Repository

```bash
git clone https://github.com/kubernetes/autoscaler.git
```

Is repository mein Kubernetes autoscaling related implementations hain, including VPA.

Agar repository already exist karti hai, dobara clone karne ki zarurat nahi.

### Step 4: Navigate to VPA Directory

```bash
cd autoscaler/vertical-pod-autoscaler
```

### Step 5: Execute Installation Script

```bash
./hack/vpa-up.sh
```

Ye script VPA ke required Kubernetes resources install karne mein help karti hai.

Installation mein generally ye components/resources include hote hain:

- VPA Recommender
- VPA Updater
- VPA Admission Controller
- Custom Resource Definition (CRD)
- Required permissions aur supporting resources

**Production note:** Installation script ko blindly execute mat karna. Production environment mein repository release/commit pin karo, script inspect karo aur deployment changes review karo.

## 7. Verifying VPA Components and CRD

Installation complete hone ke baad verify karna zaroori hai.

### Step 1: Check VPA Pods

```bash
kubectl get pods -n kube-system
```

VPA ke three important components check karo:

```text
vpa-recommender
vpa-updater
vpa-admission-controller
```

Actual Pod names installation version ke according suffixes ke saath aa sakte hain.

Ensure karo ki required components `Running` ya healthy state mein hain.

### Step 2: Check VPA CRD

```bash
kubectl get crds | grep verticalpodautoscalers
```

Expected CRD:

```text
verticalpodautoscalers.autoscaling.k8s.io
```

### CRD Kya Hota Hai?

CRD ka full form hai **Custom Resource Definition**.

Kubernetes mein built-in resources hote hain, jaise:

- Pod
- Deployment
- Service
- ConfigMap

Lekin jab humein apna custom resource type introduce karna hota hai, tab CRD use kar sakte hain.

VPA installation apna custom resource type register karti hai.

Uske baad hum Kubernetes mein `VerticalPodAutoscaler` resource create kar sakte hain.

### Important

VPA resource ka API group hai:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
```

`autoscaling.k8s.io/v1` ko yaad rakho. Ye HPA ke `autoscaling/v2` se different API group hai.

## 8. Creating a CPU-Load Deployment

Ab humein ek aisi application chahiye jiska CPU usage VPA observe kar sake.

Hum ek Deployment create karenge:

- Deployment name: `vpa-demo`
- Replicas: 2
- Container name: `app`
- Initial CPU request: `100m`
- Initial memory request: `50Mi`

Application continuously CPU-intensive work perform karegi.

Isse VPA ko resource consumption observe karne ka opportunity milega.

### Step 1: Create Deployment Manifest

File create karo:

```bash
vim vpa-app.yaml
```

### Step 2: Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: vpa-demo

spec:
  replicas: 2

  selector:
    matchLabels:
      app: vpa-demo

  template:
    metadata:
      labels:
        app: vpa-demo

    spec:
      containers:
        - name: app
          image: registry.k8s.io/ubuntu-slim:0.14

          resources:
            requests:
              cpu: 100m
              memory: 50Mi

          command:
            - /bin/sh

          args:
            - -c
            - |
              while true; do
                :
              done

          securityContext:
            runAsNonRoot: true
            runAsUser: 65534
```

### Step 3: Understand the YAML

**A. API Version**

```yaml
apiVersion: apps/v1
```

Deployment resource `apps/v1` API group mein aata hai.

Verify:

```bash
kubectl api-resources | grep -i deployment
```

**B. Kind**

```yaml
kind: Deployment
```

Hum Deployment resource create kar rahe hain.

**C. Metadata**

```yaml
metadata:
  name: vpa-demo
```

Deployment ka naam `vpa-demo` hai.

**D. Replicas**

```yaml
replicas: 2
```

Deployment two Pods maintain karega.

**E. Selector**

```yaml
selector:
  matchLabels:
    app: vpa-demo
```

Deployment un Pods ko manage karega jinke labels `app: vpa-demo` hain.

**F. Template Labels**

```yaml
template:
  metadata:
    labels:
      app: vpa-demo
```

Deployment ke through create hone wale Pods par ye labels apply honge.

Selector aur Pod template labels match hone chahiye.

**G. Container Image**

```yaml
image: registry.k8s.io/ubuntu-slim:0.14
```

CPU load generate karne ke liye Ubuntu Slim image use ki gayi hai.

**H. Resource Requests**

```yaml
resources:
  requests:
    cpu: 100m
    memory: 50Mi
```

Initially Kubernetes ko bataya ja raha hai ki container ko:

- CPU: 100 milliCPU
- Memory: 50 MiB

request chahiye.

CPU conversion:

```text
100m = 0.1 CPU core
```

Memory:

```text
50Mi = 50 Mebibytes
```

**I. Command and Args**

```yaml
command:
  - /bin/sh

args:
  - -c
  - |
    while true; do
      :
    done
```

Container start hone par shell command execute hoti hai.

- `/bin/sh` shell start karta hai.
- `-c` shell ko provided command execute karne ke liye kehta hai.
- `while true` infinite loop run karta hai.
- `:` shell ka no-operation command hai, lekin loop continuously execute hone ki wajah se CPU consume hota hai.

Ye intentionally CPU-intensive demo hai. Production application mein aisa busy loop use nahi karna.

**J. Security Context**

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 65534
```

Is configuration ka purpose container ko root user ke bajaye non-root user ke through run karna hai.

- `runAsNonRoot: true` Kubernetes ko ensure karne ke liye kehta hai ki container root ke roop mein run na ho.
- `runAsUser: 65534` container process ka Linux UID set karta hai.

Ye security best practice ka ek example hai.

## 9. Understanding the VPA Manifest

Ab Deployment ready hai.

Lekin VPA ko ye bhi batana hoga ki:

1. Kis Deployment ko manage karna hai?
2. Recommendations kaise apply karni hain?
3. Minimum aur maximum resource recommendations kya ho sakti hain?
4. CPU aur memory mein se kaunse resources control karne hain?

Iske liye separate VPA manifest create karenge.

### Step 1: Create VPA Manifest

```bash
vim vpa-policy.yaml
```

### Step 2: VPA YAML

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler

metadata:
  name: vpa-demo

spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: vpa-demo

  updatePolicy:
    updateMode: Recreate

  resourcePolicy:
    containerPolicies:
      - containerName: app

        minAllowed:
          cpu: 100m
          memory: 50Mi

        maxAllowed:
          cpu: "1"
          memory: 500Mi

        controlledResources:
          - cpu
          - memory

        controlledValues: RequestsOnly
```

### Step 3: Explain Each Section

**A. API Version**

```yaml
apiVersion: autoscaling.k8s.io/v1
```

Ye VPA resource ka API version hai.

Verify karne ke liye:

```bash
kubectl api-resources | grep -i verticalpodautoscaler
```

**B. Kind**

```yaml
kind: VerticalPodAutoscaler
```

Hum Vertical Pod Autoscaler resource create kar rahe hain.

**C. Metadata**

```yaml
metadata:
  name: vpa-demo
```

VPA resource ka naam `vpa-demo` hai.

**D. targetRef**

```yaml
targetRef:
  apiVersion: apps/v1
  kind: Deployment
  name: vpa-demo
```

Ye VPA ko batata hai ki kis Kubernetes workload ko manage karna hai.

Yahan:

- API Version = `apps/v1`
- Kind = `Deployment`
- Name = `vpa-demo`

Matlab VPA `vpa-demo` Deployment ke Pods ko observe karega.

**E. updatePolicy**

```yaml
updatePolicy:
  updateMode: Recreate
```

Ye define karta hai ki VPA recommendations ko Pods par kaise apply karega.

Is example mein `Recreate` mode use ho raha hai.

Jab VPA ko resource update required lagega, toh Updater Pod ko evict kar sakta hai.

Deployment replacement Pod create karega aur Admission Controller updated resource requests apply karega.

Is process mein temporary workload interruption ho sakta hai.

**F. resourcePolicy**

```yaml
resourcePolicy:
  containerPolicies:
```

Is section mein hum individual containers ke resource recommendation boundaries define karte hain.

**G. containerName**

```yaml
containerName: app
```

Deployment YAML mein container ka naam `app` tha.

Isliye yahan bhi same container name use karna zaroori hai.

**H. minAllowed**

```yaml
minAllowed:
  cpu: 100m
  memory: 50Mi
```

VPA ko recommendation dete waqt in minimum boundaries se neeche nahi jaana chahiye.

Example:

```text
Minimum CPU:    100m
Minimum Memory: 50Mi
```

**I. maxAllowed**

```yaml
maxAllowed:
  cpu: "1"
  memory: 500Mi
```

Ye maximum allowed recommendation boundaries define karta hai.

```text
Maximum CPU:    1 CPU core
Maximum Memory: 500Mi
```

Important: Ye limits nahi hain. Ye VPA recommendations ke liye configured boundaries hain.

**J. controlledResources**

```yaml
controlledResources:
  - cpu
  - memory
```

VPA ko bataya ja raha hai ki CPU aur memory resources control karne hain.

**K. controlledValues**

```yaml
controlledValues: RequestsOnly
```

Ye important configuration hai.

Iska matlab VPA sirf resource requests manage karega.

```text
CPU Request       -> VPA manage karega
Memory Request    -> VPA manage karega

CPU Limit         -> VPA manage nahi karega
Memory Limit      -> VPA manage nahi karega
```

`RequestsOnly` API value ka correct capitalization use karna zaroori hai.

## 10. Applying the Manifests

Ab dono YAML files ready hain.

### Step 1: Validate Deployment Manifest

```bash
kubectl apply --dry-run=client -f vpa-app.yaml
```

`--dry-run=client` client-side validation attempt karta hai. Ye actual resource create nahi karta aur server-side validation ka complete replacement nahi hai.

### Step 2: Apply Deployment

```bash
kubectl apply -f vpa-app.yaml
```

### Step 3: Apply VPA Manifest

```bash
kubectl apply -f vpa-policy.yaml
```

Agar CRD aur VPA components properly installed hain, toh VPA resource create ho jayega.

### Step 4: Verify Deployment

```bash
kubectl get deployments
```

### Step 5: Verify VPA

```bash
kubectl get vpa
```

Expected resource:

```text
NAME       MODE       CPU    MEMORY
vpa-demo   Recreate   ...    ...
```

Recommendation fields initially empty ho sakte hain, kyunki VPA ko workload observe karne ke liye time chahiye.

### Step 6: Verify Pods

```bash
kubectl get pods -l app=vpa-demo
```

Expected:

```text
NAME                       READY   STATUS
vpa-demo-xxxxxxxxxx-abcde  1/1     Running
vpa-demo-xxxxxxxxxx-fghij  1/1     Running
```

Actual Pod names different honge.

## 11. Reading VPA Recommendations

Ab sabse important part aata hai.

VPA workload ka CPU aur memory usage observe karega aur recommendation calculate karega.

Is process mein kuch time lag sakta hai.

### Step 1: Check Current Resource Usage

```bash
kubectl top pods
```

Isse current CPU aur memory usage dekh sakte ho.

### Step 2: Describe VPA

```bash
kubectl describe vpa vpa-demo
```

Output mein `Recommendation` section inspect karo.

VPA generally ye three important recommendation values provide karta hai:

### 11.1 Lower Bound

Lower Bound batata hai ki observed workload ke liye resource request kitni kam ho sakti hai.

### 11.2 Target

Target VPA ki primary recommended resource request value hai.

Example:

```text
Target:
  CPU:    300m
  Memory: 250Mi
```

Iska matlab VPA observed workload ke basis par approximately 300m CPU aur 250Mi memory request recommend kar raha hai.

### 11.3 Upper Bound

Upper Bound recommendation range ki upper boundary represent karta hai.

Example:

```text
Upper Bound:
  CPU:    1
  Memory: 500Mi
```

### Example Comparison

Initially Deployment mein:

```yaml
requests:
  cpu: 100m
  memory: 50Mi
```

VPA recommendation example:

```text
Lower Bound:
  CPU:    198m
  Memory: 250Mi

Target:
  CPU:    300m
  Memory: 300Mi

Upper Bound:
  CPU:    1
  Memory: 500Mi
```

Ye illustrative values hain. Actual recommendation tumhare CPU load, observation duration, cluster environment aur VPA configuration ke according different hogi.

**Important:** Lower Bound, Target aur Upper Bound ko actual CPU usage ke saath confuse mat karna. Ye recommended resource request values hain.

## 12. Recreate Mode – How VPA Applies Changes

Humne VPA policy mein configure kiya tha:

```yaml
updatePolicy:
  updateMode: Recreate
```

Ab samajhte hain ki ye practically kaise work karta hai.

### Initial State

```text
Deployment: vpa-demo

Pod 1:
CPU Request:    100m
Memory Request: 50Mi

Pod 2:
CPU Request:    100m
Memory Request: 50Mi
```

### VPA Observes Usage

Recommender workload observe karta hai aur recommendation calculate karta hai.

Example:

```text
Recommended CPU:    300m
Recommended Memory: 300Mi
```

### Updater Takes Action

Agar VPA configured policy ke according update required samajhta hai, toh Updater existing Pod ko evict kar sakta hai.

### Deployment Creates Replacement Pod

Deployment ka controller ensure karta hai ki required replicas maintain rahen.

```text
Old Pod
   |
   v
Evicted
   |
   v
Replacement Pod Created
```

### Admission Controller Applies New Requests

Naya Pod create hote waqt VPA Admission Controller recommended resource requests apply kar sakta hai.

```text
New Pod:

CPU Request:    300m
Memory Request: 300Mi
```

### Important Concept

VPA replacement Pod ke resource requests modify kar sakta hai, lekin iska matlab ye nahi ki original Deployment YAML template automatically update ho jayega.

Example:

```yaml
# Original Deployment template can still show:
requests:
  cpu: 100m
  memory: 50Mi
```

Lekin VPA Admission Controller ke through newly created Pod par updated requests apply ho sakte hain.

Isliye actual Pod configuration inspect karna important hai.

### Verify Actual Pod Resources

```bash
kubectl get pods -l app=vpa-demo
```

Pod name copy karke:

```bash
kubectl get pod <pod-name> -o yaml
```

Output mein ye section inspect karo:

```yaml
resources:
  requests:
    cpu: ...
    memory: ...
```

Yahan actual Pod ke assigned requests verify kar sakte ho.

## 13. VPA Update Modes – Off vs Recreate

Is lesson mein do important modes cover hue.

### 13.1 Off Mode

```yaml
updatePolicy:
  updateMode: Off
```

Is mode mein VPA resource recommendations calculate karta hai, lekin automatically existing Pods ke resource requests update nahi karta.

Example:

```text
Current CPU Request: 100m

VPA Recommendation:
CPU: 300m

Pod:
CPU Request remains 100m
```

Is mode ka benefit:

- Recommendation inspect kar sakte ho.
- Production workload par automatic Pod replacement nahi hota.
- Resource tuning manually plan kar sakte ho.

Ye VPA ko initially evaluate karne ka safer approach hai.

### 13.2 Recreate Mode

```yaml
updatePolicy:
  updateMode: Recreate
```

Is mode mein VPA required changes apply karne ke liye Pod eviction aur recreation kar sakta hai.

Flow:

```text
VPA Recommendation
       |
       v
Updater
       |
       v
Old Pod Evicted
       |
       v
New Pod Created
       |
       v
Admission Controller
       |
       v
Updated Requests Applied
```

**Production consideration:** Recreate mode workload interruption cause kar sakta hai. High-availability applications mein PodDisruptionBudget, multiple replicas, readiness probes aur rollout behavior ko carefully evaluate karna chahiye.

Note: VPA ke available update modes VPA version ke according vary kar sakte hain. Is lesson mein focus `Off` aur `Recreate` par hai.

## 14. Common Errors and Troubleshooting

### Problem 1: Metrics API Not Available

Error:

```text
error: Metrics API not available
```

Possible reasons:

- Metrics Server abhi ready nahi hai.
- Metrics collection start nahi hui.
- Metrics Server Pod unhealthy hai.

Check:

```bash
kubectl top nodes

kubectl get pods -n kube-system | grep metrics-server

kubectl get apiservices v1beta1.metrics.k8s.io
```

### Problem 2: VPA CRD Not Found

Agar error aaye ki `VerticalPodAutoscaler` resource unknown hai, toh check karo:

```bash
kubectl get crds | grep verticalpodautoscalers
```

Agar CRD missing hai, VPA installation properly complete nahi hui ho sakti.

VPA installation script aur component status inspect karo.

### Problem 3: VPA Pods Not Running

```bash
kubectl get pods -n kube-system
```

VPA components check karo.

Detailed information:

```bash
kubectl describe pod <pod-name> -n kube-system
```

Logs:

```bash
kubectl logs <pod-name> -n kube-system
```

### Problem 4: Deployment YAML Invalid

Example:

```text
unknown field spec.template...
```

Possible reasons:

- YAML indentation incorrect.
- Field name misspelled.
- `labels` incorrectly written.
- `containers` field missing or incorrectly nested.

Deployment mein structure correctly maintain karo:

```yaml
spec:
  template:
    metadata:
      labels:
        app: vpa-demo
    spec:
      containers:
        - name: app
```

### Problem 5: VPA Manifest Invalid

Common mistakes:

Incorrect API group:

```yaml
apiVersion: autoscaling/v1
```

Correct:

```yaml
apiVersion: autoscaling.k8s.io/v1
```

Incorrect resource field:

```yaml
resourcePolicy:
  containerPolicy:
```

Correct:

```yaml
resourcePolicy:
  containerPolicies:
```

Incorrect controlled values:

```yaml
controlledValues: request only
```

Correct:

```yaml
controlledValues: RequestsOnly
```

VPA API values case-sensitive hote hain.

### Problem 6: VPA Recommendation Empty

Possible reasons:

- Workload recently create hua hai.
- VPA ko sufficient observation time nahi mila.
- Metrics Server unavailable hai.
- Pods resource metrics expose nahi kar paa rahe.
- VPA Recommender unhealthy hai.

Check:

```bash
kubectl top pods

kubectl describe vpa vpa-demo

kubectl get pods -n kube-system
```

Thoda time wait karke recommendation dobara inspect karo.

### Problem 7: Pod Recreate Nahi Ho Raha

Possible reasons:

- Update mode `Off` hai.
- VPA ko abhi update required nahi lag raha.
- Recommendation current resource requests se sufficiently different nahi hai.
- Updater ya Admission Controller unhealthy hai.
- Pod disruption restrictions update ko affect kar rahi hain.

`Recreate` mode ka matlab ye nahi ki VPA har recommendation ke baad immediately Pod recreate karega.

## 15. HPA vs VPA vs Cluster Autoscaler

Ab tak humne HPA aur VPA dono cover kar liye hain. Ek third concept bhi yaad rakhna important hai: Cluster Autoscaler.

| Autoscaler | Kya Change Karta Hai? | Purpose |
|---|---|---|
| HPA | Pod count | More/Fewer application Pods |
| VPA | Pod CPU/Memory requests | Existing workload ko suitable resources |
| Cluster Autoscaler | Cluster worker nodes | Scheduling capacity increase/decrease |

### Example Scenario

Maan lo application par traffic increase ho raha hai.

- HPA additional Pods create kar sakta hai.
- VPA Pods ke resource requests adjust kar sakta hai.
- Agar cluster mein additional Pods schedule karne ke liye sufficient node capacity nahi hai, Cluster Autoscaler additional nodes add kar sakta hai, provided cluster infrastructure aur configuration support kare.

Important:

HPA aur VPA application workload scaling se related hain.

Cluster Autoscaler infrastructure capacity se related hai.

**Production caution:** HPA aur VPA ko same workload ke CPU/memory resource requests par simultaneously configure karna carefully plan karna chahiye. VPA requests change karega toh HPA ki CPU utilization percentage bhi affect ho sakti hai, kyunki HPA CPU utilization ko CPU request ke relative calculate karta hai. Dono controllers conflicting scaling behavior create kar sakte hain.

## 16. Practical Checklist

- [ ] Separate Minikube profile `vpa-demo` create kiya.
- [ ] Metrics Server enable kiya.
- [ ] Kubernetes context `vpa-demo` par switch kiya.
- [ ] `kubectl get nodes` se cluster verify kiya.
- [ ] `kubectl top nodes` se metrics verify kiye.
- [ ] Autoscaler repository clone ki.
- [ ] VPA installation script execute ki.
- [ ] Recommender, Updater aur Admission Controller verify kiye.
- [ ] VPA CRD verify ki.
- [ ] `vpa-app.yaml` Deployment manifest create ki.
- [ ] Deployment mein two replicas configure kiye.
- [ ] Initial CPU request `100m` set ki.
- [ ] Initial memory request `50Mi` set ki.
- [ ] CPU-intensive workload deploy kiya.
- [ ] `vpa-policy.yaml` create ki.
- [ ] `targetRef` se Deployment target configure kiya.
- [ ] `minAllowed` aur `maxAllowed` define kiye.
- [ ] `controlledResources` mein CPU aur memory configure kiye.
- [ ] `controlledValues: RequestsOnly` configure kiya.
- [ ] `Recreate` mode apply kiya.
- [ ] VPA recommendation inspect ki.
- [ ] Lower Bound, Target aur Upper Bound samjhe.
- [ ] Actual Pod resource requests verify kiye.
- [ ] `Off` aur `Recreate` modes ka difference samjha.

## 17. Interview Questions and Answers

### Q1. What is Vertical Pod Autoscaler?

Vertical Pod Autoscaler is a Kubernetes component that observes the resource utilization of containers and recommends appropriate CPU and memory requests. Depending on its update policy, it can also apply those recommendations to Pods.

### Q2. What is the difference between HPA and VPA?

HPA adjusts the number of Pod replicas based on metrics such as CPU utilization.

VPA adjusts the CPU and memory resource requests assigned to containers based on observed resource consumption.

### Q3. What are the three main components of VPA?

1. Recommender – Calculates resource recommendations.
2. Updater – Decides when existing Pods need updates.
3. Admission Controller – Applies recommended resource values when Pods are created.

### Q4. What is the role of Metrics Server in VPA?

Metrics Server collects resource usage metrics such as CPU and memory and exposes them through the Kubernetes Metrics API. VPA uses resource metrics as part of its recommendation process.

### Q5. What is the difference between Lower Bound, Target and Upper Bound?

- Lower Bound: Lower recommended resource boundary.
- Target: Primary recommended resource request.
- Upper Bound: Upper recommended resource boundary.

### Q6. Does VPA always restart Pods?

No. It depends on the configured update mode.

In `Off` mode, VPA only provides recommendations.

In `Recreate` mode, VPA can evict and recreate Pods when an update is required.

### Q7. Does VPA update Deployment YAML automatically?

Not necessarily. VPA can apply recommendations to newly created Pods through its Admission Controller without changing the original Deployment template.

### Q8. What is `controlledValues: RequestsOnly`?

It tells VPA to manage CPU and memory requests only, without managing resource limits.

### Q9. What is the purpose of minAllowed and maxAllowed?

They define the minimum and maximum resource values VPA is allowed to recommend for a container.

### Q10. What is the difference between VPA and Cluster Autoscaler?

VPA adjusts container resource requests, whereas Cluster Autoscaler adjusts the number of worker nodes in the cluster according to scheduling capacity requirements.

### Q11. Can HPA and VPA work together?

They can, but CPU/memory-based scaling requires careful configuration. If VPA changes CPU requests, HPA's CPU utilization percentage changes too. This can create unexpected scaling behavior.

### Q12. Does VPA guarantee zero downtime?

No. In `Recreate` mode, Pods can be evicted and recreated. Availability depends on replicas, readiness probes, PodDisruptionBudgets, application behavior and cluster capacity.

## 18. Important Commands – Cheat Sheet

```bash
# Start separate Minikube profile
minikube start --profile vpa-demo --driver=docker --cpus=4 --memory=6g

# Enable Metrics Server
minikube addons enable metrics-server --profile vpa-demo

# Switch Kubernetes context
kubectl config use-context vpa-demo

# Verify nodes
kubectl get nodes

# Verify metrics
kubectl top nodes
kubectl top pods -A

# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh

# Verify VPA components
kubectl get pods -n kube-system

# Verify VPA CRD
kubectl get crds | grep verticalpodautoscalers

# Apply Deployment
kubectl apply -f vpa-app.yaml

# Apply VPA
kubectl apply -f vpa-policy.yaml

# Verify Deployment
kubectl get deployments

# Verify Pods
kubectl get pods -l app=vpa-demo

# Verify VPA
kubectl get vpa

# Inspect VPA recommendations
kubectl describe vpa vpa-demo

# Inspect actual Pod configuration
kubectl get pod <pod-name> -o yaml

# Watch Pods
kubectl get pods --watch
```

## 19. Cleanup

Practical complete hone ke baad resources delete kar sakte ho.

```bash
kubectl delete -f vpa-policy.yaml
kubectl delete -f vpa-app.yaml
```

Agar separate Minikube profile bhi stop karna hai:

```bash
minikube stop --profile vpa-demo
```

Agar complete profile aur uska cluster data permanently delete karna hai:

```bash
minikube delete --profile vpa-demo
```

**Warning:** `minikube delete` us profile ka cluster remove kar deta hai. Isliye sirf tab execute karna jab us profile ki zarurat na ho.

## 20. Final Mental Model

VPA ko yaad rakhne ka simple approach:

```text
Application
    |
    v
CPU / Memory Usage
    |
    v
Metrics Server
    |
    v
VPA Recommender
    |
    v
Resource Recommendation
    |
    v
VPA Updater
    |
    v
Pod Update Decision
    |
    v
Admission Controller
    |
    v
Updated Pod Resource Requests
```

| Component | Simple Meaning |
|---|---|
| Metrics Server | Resource usage metrics provide karta hai |
| Recommender | Kitne resources chahiye, recommend karta hai |
| Updater | Existing Pods ko update karne ka action leta hai |
| Admission Controller | New Pods par recommended requests apply karta hai |
| Deployment | Desired replicas maintain karta hai |
| VPA | CPU/Memory resource requests optimize karta hai |

### One-Line Revision

**HPA = Number of Pods change karta hai.**

**VPA = Pod ke resource requests adjust karta hai.**

**Cluster Autoscaler = Worker nodes ki number adjust karta hai.**

## 21. Next Topic

**Kubernetes Autoscaling – HPA vs VPA vs Cluster Autoscaler: Practical Scaling Behavior**

Iske baad hum samjhenge ki application Pods aur cluster infrastructure ek doosre ke saath scaling ke time kaise interact karte hain.
