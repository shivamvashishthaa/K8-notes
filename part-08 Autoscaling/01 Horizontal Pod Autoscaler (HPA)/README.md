# Kubernetes Horizontal Pod Autoscaler (HPA) – Automatic Pod Scaling

## 1. Why Do We Need Automatic Pod Scaling?

Ab tak hum Kubernetes mein CPU aur Memory Requests & Limits samajh chuke hain.

Lekin imagine karo:

- Application initially ek Pod par run ho rahi hai.
- Starting mein traffic kam hai, isliye ek Pod sufficient hai.
- Suddenly traffic increase ho jata hai.
- Ek Pod saari incoming requests efficiently handle nahi kar pa raha.

Ab manually ek additional Pod create karna possible hai, lekin production environment mein traffic continuously change hota rehta hai.

Humein koi aisa mechanism chahiye jo:

1. Application ka resource utilization continuously monitor kare.
2. Traffic ya resource utilization increase hone par additional Pods create kare.
3. Traffic decrease hone par unnecessary Pods reduce kare.

Yahi kaam **Horizontal Pod Autoscaler (HPA)** karta hai.

### 1.1 What is HPA?

HPA Kubernetes ka ek resource hai jo workload ke desired replica count ko automatically adjust karta hai, based on observed metrics.

Example:

- Normal traffic: 1 Pod
- Increased traffic: 3 Pods
- Heavy traffic: 5 Pods
- Traffic decrease: Wapas 1 Pod

HPA Deployment ke replica count ko update karta hai. Deployment aur ReplicaSet actual Pods create ya remove karte hain.

### 1.2 Restaurant Example

Imagine ek restaurant mein initially sirf ek chef hai.

- Customers kam hain → Ek chef sufficient hai.
- Customers increase hue → Additional chefs ki requirement hai.
- Customers decrease hue → Additional chefs ki requirement nahi hai.

Kubernetes mein:

| Restaurant | Kubernetes |
|---|---|
| Customers | Incoming traffic |
| Chefs | Pods |
| Workload | Application load |
| Additional chefs | Scale up |
| Fewer chefs | Scale down |
| Restaurant manager monitoring workload | HPA |

### 1.3 Important: HPA Does Not Change CPU Requests or Limits

HPA CPU requests aur limits ko automatically modify nahi karta.

Ye values Deployment ke container configuration mein define hoti hain.

HPA un metrics ko monitor karke replica count adjust karta hai.

For example:

```yaml
resources:
  requests:
    cpu: 200m
  limits:
    cpu: 500m
```

Yahan:

- `requests.cpu: 200m` → Container ke liye requested CPU.
- `limits.cpu: 500m` → Container ki maximum CPU usage limit.

HPA in values ko change nahi karega. Ye sirf decide karega ki kitne Pods required hain.

---

## 2. What Is Metrics Server?

Ab question aata hai:

**Kubernetes ko kaise pata chalega ki kisi Pod ka CPU utilization increase ho gaya hai?**

Yahan Metrics Server ka role aata hai.

### 2.1 What Does Metrics Server Do?

Metrics Server cluster ke Nodes aur Pods ke resource usage metrics collect karta hai.

For example:

- Pod CPU usage
- Node CPU usage
- Pod memory usage
- Node memory usage

Ye metrics Kubernetes API ke through available karata hai.

HPA in metrics ko use karke scaling decisions leta hai.

### 2.2 HPA and Metrics Server Relationship

```text
             Application Pods
                    |
                    |
             Resource Usage
              CPU / Memory
                    |
                    v
              Metrics Server
                    |
                    |
             Metrics API
                    |
                    v
                   HPA
                    |
              Compare Target
                    |
             Scale Decision
                    |
                    v
              Deployment
                    |
                    v
                ReplicaSet
                    |
                    v
           Create / Remove Pods
```

**Important distinction:**

- Metrics Server metrics provide karta hai.
- HPA metrics evaluate karke scaling decision leta hai.
- Deployment desired replica count update karta hai.
- ReplicaSet actual Pods maintain karta hai.

Metrics Server khud Pods create nahi karta.

---

## 3. Creating a Separate Minikube Profile

Video mein demonstration ke liye ek separate Minikube profile create kiya gaya hai.

Iska purpose hai existing Kubernetes environment ko disturb kiye bina fresh environment mein HPA practice karna.

### 3.1 Create Minikube Profile

```bash
minikube start --profile hpa-demo --driver=docker
```

Explanation:

| Command | Meaning |
|---|---|
| `minikube start` | Minikube cluster start/create karta hai |
| `--profile hpa-demo` | Cluster ka profile name define karta hai |
| `--driver=docker` | Docker ko virtualization/container driver ke roop mein use karta hai |

**Note:** Separate profile banana mandatory nahi hai. Existing Minikube cluster bhi use kar sakte ho.

### 3.2 Enable Metrics Server Add-on

```bash
minikube --profile hpa-demo addons enable metrics-server
```

Explanation:

- `--profile hpa-demo` → Specify karta hai ki kis Minikube profile par command execute karni hai.
- `addons enable` → Minikube add-on enable karta hai.
- `metrics-server` → Metrics Server add-on ka naam hai.

### 3.3 Switch kubectl Context

```bash
kubectl config use-context hpa-demo
```

Is command se kubectl ka active context change ho jayega.

Ab kubectl commands `hpa-demo` cluster par execute hongi.

**Important:** Hamesha current context verify karna, warna galti se kisi doosre cluster par resources create ya modify ho sakte hain.

```bash
kubectl config current-context
```

Expected output:

```text
hpa-demo
```

### 3.4 Verify Cluster Nodes

```bash
kubectl get nodes
```

Minikube mein generally ek hi Node hota hai, jo control plane aur worker dono responsibilities handle karta hai.

---

## 4. Verify Metrics Server Using kubectl top

Metrics Server enable karne ke baad verify karna hai ki CPU aur memory metrics available hain ya nahi.

### 4.1 Check Node Metrics

```bash
kubectl top nodes
```

Example output:

```text
NAME       CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
hpa-demo   250m         12%      1200Mi          35%
```

### 4.2 Check Pod Metrics

```bash
kubectl top pods
```

Example:

```text
NAME                         CPU(cores)   MEMORY(bytes)
php-apache-xxxxxxxxxx        15m          20Mi
```

### 4.3 Initial Error: Metrics API Not Available

Fresh cluster mein command immediately execute karne par ye error aa sakta hai:

```text
error: Metrics API not available
```

Possible reason:

- Metrics Server abhi start ho raha hai.
- Metrics Server ne abhi tak resource metrics collect nahi kiye.
- Metrics API temporarily unavailable hai.

Thoda wait karke retry karo:

```bash
kubectl top nodes
kubectl top pods
```

Agar error continue hota hai, Metrics Server ki status aur logs check karo:

```bash
kubectl get pods -n kube-system
kubectl get deployment metrics-server -n kube-system
kubectl logs deployment/metrics-server -n kube-system
```

**Remember:** Metrics Server available hone ke baad hi HPA CPU-based metrics ke basis par properly scale kar payega.

---

## 5. Creating the PHP-Apache Application

Ab hum ek sample web application deploy karenge.

Is demonstration mein:

- Deployment application manage karega.
- Initially ek Pod run hoga.
- Service application ko expose karegi.
- Load generator application par traffic generate karega.
- HPA CPU utilization monitor karke Pods scale karega.

Application image:

```text
registry.k8s.io/hpa-example
```

### 5.1 Deployment and Service Manifest

File name:

```text
hpa-app.yaml
```

Complete manifest:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
spec:
  # Initially only one Pod
  replicas: 1

  # Deployment will manage Pods having this label
  selector:
    matchLabels:
      app: php-apache

  # Pod template
  template:
    metadata:
      labels:
        app: php-apache

    spec:
      containers:
        - name: php-app

          # Sample PHP-Apache application
          image: registry.k8s.io/hpa-example

          ports:
            - containerPort: 80

          # CPU request and limit
          resources:
            requests:
              cpu: 200m
            limits:
              cpu: 500m

---
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  # Service will select matching Pods
  selector:
    app: php-apache

  ports:
    - port: 80
      targetPort: 80

  type: ClusterIP
```

### 5.2 Understanding Deployment Configuration

**A. API Version**

```yaml
apiVersion: apps/v1
```

Deployment resource ke liye API version `apps/v1` hai.

**B. Kind**

```yaml
kind: Deployment
```

Kubernetes ko batata hai ki hum Deployment resource create kar rahe hain.

**C. Metadata**

```yaml
metadata:
  name: php-apache
```

Deployment ka naam define karta hai.

**D. Replicas**

```yaml
replicas: 1
```

Initially ek Pod run karna hai.

Hum intentionally ek replica se start kar rahe hain, taaki HPA ka scaling behavior clearly observe kar sakein.

**E. Selector**

```yaml
selector:
  matchLabels:
    app: php-apache
```

Deployment ko batata hai ki kaunse labels wale Pods uske management mein hain.

**F. Template**

```yaml
template:
  metadata:
    labels:
      app: php-apache
```

Is template se create hone wale Pods par same label apply hoga.

Selector aur Pod labels match hone chahiye.

**G. Container**

```yaml
containers:
  - name: php-app
    image: registry.k8s.io/hpa-example
```

Application container ka naam aur Docker image define karta hai.

**H. Container Port**

```yaml
ports:
  - containerPort: 80
```

Application container port 80 par listen kar rahi hai.

**I. CPU Requests and Limits**

```yaml
resources:
  requests:
    cpu: 200m
  limits:
    cpu: 500m
```

- CPU request = 200 millicores.
- CPU limit = 500 millicores.

Yahan CPU request HPA ke CPU utilization percentage calculation ke liye important hai.

---

## 6. Understanding CPU Units

Kubernetes CPU ko cores ya millicores mein represent karta hai.

| CPU Value | Meaning |
|---|---:|
| `1` | 1 CPU core |
| `500m` | 0.5 CPU core |
| `200m` | 0.2 CPU core |
| `100m` | 0.1 CPU core |
| `50m` | 0.05 CPU core |

Our application:

```yaml
requests:
  cpu: 200m
```

Matlab container ne 200 millicores CPU request kiya hai.

HPA target:

```yaml
averageUtilization: 50
```

Calculation:

```text
CPU Request = 200m

Target Utilization = 50%

Target CPU Usage = 200m × 50 / 100

                  = 100m
```

Matlab average CPU usage approximately 100m per Pod hone par HPA target utilization reach ho jayegi.

**Important:** 100m koi CPU limit nahi hai. Ye target average utilization hai. Actual CPU usage target se upar ya neeche fluctuate kar sakti hai.

---

## 7. Creating the Service

Deployment ke baad application ko expose karne ke liye Service create karenge.

Manifest ka Service section:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: php-apache
spec:
  selector:
    app: php-apache

  ports:
    - port: 80
      targetPort: 80

  type: ClusterIP
```

### 7.1 Service Selector

```yaml
selector:
  app: php-apache
```

Service un Pods ko select karegi jinke paas:

```text
app=php-apache
```

label hai.

### 7.2 Port vs TargetPort

```yaml
ports:
  - port: 80
    targetPort: 80
```

| Property | Meaning |
|---|---|
| `port` | Service ka port |
| `targetPort` | Container/application ka destination port |

Traffic flow:

```text
Client
  |
  v
Service :80
  |
  v
Pod :80
  |
  v
PHP-Apache Application
```

### 7.3 What Is ClusterIP?

```yaml
type: ClusterIP
```

ClusterIP Service ko Kubernetes cluster ke andar accessible banata hai.

Is demonstration mein load generator bhi cluster ke andar run karega, isliye ClusterIP sufficient hai.

---

## 8. Apply and Verify Application

Manifest apply karo:

```bash
kubectl apply -f hpa-app.yaml
```

`-f` ka meaning hai specified manifest file se Kubernetes resources create/update karna.

Verify Deployment:

```bash
kubectl get deployments
```

Verify Pods:

```bash
kubectl get pods
```

Verify Service:

```bash
kubectl get svc
```

Expected initial state:

```text
Deployment: php-apache
Desired Replicas: 1
Ready Replicas: 1
```

Pod initially ek hi hona chahiye.

---

## 9. Common YAML Mistake: container vs containers

Video mein Deployment create karte waqt ek YAML indentation/field mistake aayi thi.

Incorrect:

```yaml
spec:
  template:
    spec:
      container:
        - name: php-app
```

Correct:

```yaml
spec:
  template:
    spec:
      containers:
        - name: php-app
```

Kubernetes mein field ka correct naam `containers` hai, singular `container` nahi.

Incorrect field ki wajah se API server validation error de sakta hai:

```text
unknown field "container"
```

### YAML Troubleshooting Commands

API resources aur API versions verify karne ke liye:

```bash
kubectl api-resources | grep deployment
kubectl api-resources | grep service
kubectl api-resources | grep hpa
```

Manifest validate karne ke liye:

```bash
kubectl apply --dry-run=client -f hpa-app.yaml
```

**Learning:** YAML mein indentation aur field names bahut important hain. Ek incorrect field ki wajah se poora resource reject ho sakta hai.

---

## 10. What Is Horizontal Pod Autoscaler Configuration?

Ab tak humne:

- Application Deployment create kar liya.
- Initially ek replica run kar liya.
- Service create kar li.
- Metrics Server enable kar diya.

Ab HPA configure karenge.

HPA ko mainly teen important cheezein batani hoti hain:

1. Kis workload ko scale karna hai?
2. Minimum aur maximum kitne replicas allowed hain?
3. Kis metric aur target ke basis par scaling karni hai?

### 10.1 HPA Manifest

File name:

```text
hpa.yaml
```

Complete YAML:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: php-apache-hpa

spec:
  # Which workload should be scaled?
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache

  # Minimum and maximum Pod count
  minReplicas: 1
  maxReplicas: 5

  # Scaling metric
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

---

## 11. Understanding HPA YAML

### 11.1 API Version

```yaml
apiVersion: autoscaling/v2
```

HPA resource ke liye API version `autoscaling/v2` use kiya gaya hai.

Verify:

```bash
kubectl api-resources | grep horizontalpodautoscalers
```

### 11.2 Kind

```yaml
kind: HorizontalPodAutoscaler
```

Kubernetes ko batata hai ki hum HPA resource create kar rahe hain.

### 11.3 Metadata

```yaml
metadata:
  name: php-apache-hpa
```

HPA resource ka naam define karta hai.

### 11.4 Scale Target Reference

```yaml
scaleTargetRef:
  apiVersion: apps/v1
  kind: Deployment
  name: php-apache
```

Ye HPA ka sabse important section hai.

Iska meaning:

- API version: `apps/v1`
- Workload type: `Deployment`
- Workload name: `php-apache`

Matlab HPA `php-apache` Deployment ka replica count manage karega.

HPA directly Pods create nahi karta.

Ye Deployment ka desired replica count update karta hai. Deployment aur ReplicaSet actual Pods manage karte hain.

### 11.5 Minimum Replicas

```yaml
minReplicas: 1
```

Application mein minimum ek Pod running rehna chahiye.

Traffic kam hone par bhi HPA replica count ko 1 se neeche nahi karega.

### 11.6 Maximum Replicas

```yaml
maxReplicas: 5
```

HPA maximum 5 replicas tak scale kar sakta hai.

Matlab:

```text
Minimum Pods = 1
Maximum Pods = 5
```

### 11.7 Metrics Configuration

```yaml
metrics:
  - type: Resource
    resource:
      name: cpu
```

Yahan hum HPA ko bata rahe hain ki CPU resource utilization monitor karna hai.

### 11.8 Target Utilization

```yaml
target:
  type: Utilization
  averageUtilization: 50
```

Matlab target average CPU utilization 50% hai.

CPU request = 200m

Target = 50%

```text
200m × 50 / 100 = 100m
```

Approximately 100m CPU usage per Pod target utilization ke equal hai.

**Important:** `averageUtilization` Pod ke CPU request ke percentage ke basis par calculate hota hai, CPU limit ke percentage ke basis par nahi.

---

## 12. HPA Scaling Calculation

HPA desired replicas calculate karne ke liye observed metric aur target metric compare karta hai.

Simplified formula:

```text
Desired Replicas =
Current Replicas × (Current Metric / Target Metric)
```

Example:

```text
Current Replicas = 1

Current CPU Utilization = 100%

Target CPU Utilization = 50%

Desired Replicas = 1 × (100 / 50)

                  = 2
```

Matlab HPA approximately 2 replicas ka target calculate karega.

Another example:

```text
Current Replicas = 2

Current CPU Utilization = 100%

Target CPU Utilization = 50%

Desired Replicas = 2 × (100 / 50)

                  = 4
```

HPA 4 replicas ki taraf scale karne ka decision le sakta hai.

Lekin maximum replicas 5 configured hain, isliye 5 se zyada scale nahi karega.

**Important:** Ye simplified calculation hai. Actual HPA scaling mein multiple metrics, missing metrics, tolerance, stabilization aur replica limits jaise factors bhi impact karte hain.

HPA har small fluctuation par immediately replica count change nahi karta.

---

## 13. Apply HPA Configuration

Command:

```bash
kubectl apply -f hpa.yaml
```

Verify:

```bash
kubectl get hpa
```

Example output:

```text
NAME             REFERENCE              TARGETS   MINPODS   MAXPODS   REPLICAS
php-apache-hpa   Deployment/php-apache  0%/50%    1         5         1
```

Output ka meaning:

| Column | Meaning |
|---|---|
| NAME | HPA resource name |
| REFERENCE | Target Deployment |
| TARGETS | Current metric / Target metric |
| MINPODS | Minimum allowed replicas |
| MAXPODS | Maximum allowed replicas |
| REPLICAS | Current replica count |

Initially CPU utilization low hai, isliye one replica sufficient hai.

### 13.1 Detailed HPA Information

```bash
kubectl describe hpa php-apache-hpa
```

Is command se detailed information milegi:

- Current CPU utilization
- Target CPU utilization
- Minimum replicas
- Maximum replicas
- Current replicas
- Desired replicas
- Scaling conditions
- Events

Useful conditions:

| Condition | Meaning |
|---|---|
| AbleToScale | HPA scaling operation perform kar sakta hai ya nahi |
| ScalingActive | HPA ke paas usable metrics hain aur scaling calculation active hai ya nahi |
| ScalingLimited | Scaling min/max ya kisi policy ke karan restricted hai ya nahi |

---

## 14. Generate Traffic Using BusyBox Load Generator

Abhi application par traffic kam hai.

HPA ka scaling behavior observe karne ke liye application par continuous load generate karna padega.

Video mein BusyBox image se temporary client Pod create kiya gaya hai.

Command:

```bash
kubectl run -i --tty load-generator \
  --rm \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c \
  "while sleep 0.01; do wget -q -O- http://php-apache; done"
```

### Command Explanation

| Option | Meaning |
|---|---|
| `kubectl run` | Temporary Pod create karta hai |
| `-i` | Standard input open rakhta hai |
| `--tty` | Interactive terminal allocate karta hai |
| `load-generator` | Pod ka naam |
| `--rm` | Command complete hone par Pod delete karta hai |
| `--image=busybox` | BusyBox image use karta hai |
| `--restart=Never` | Pod ko standalone Pod ke roop mein create karta hai |
| `--` | kubectl options aur container command ko separate karta hai |
| `/bin/sh -c` | Shell command execute karta hai |
| `while sleep 0.01` | Continuous loop |
| `wget -q -O-` | HTTP request send karta hai aur response stdout par print karta hai |
| `http://php-apache` | Kubernetes Service DNS name |

**Important:** Ye command intentionally continuous traffic generate karti hai. Isse stop karne ke liye terminal mein `Ctrl + C` press karna hai.

### Traffic Flow

```text
Load Generator Pod
        |
        | HTTP Requests
        v
PHP-Apache Service
        |
        v
Application Pod(s)
        |
        v
CPU Utilization Increases
```

Service traffic ko ready application Pods mein distribute karti hai.

---

## 15. Watch HPA Scale Up

Load generator start hone ke baad ek separate terminal open karo.

Command:

```bash
kubectl get hpa php-apache-hpa --watch
```

Short form:

```bash
kubectl get hpa php-apache-hpa -w
```

`-w` ka meaning hai watch mode. Ye resource ka updated status continuously display karta hai.

Observe these two columns:

1. `TARGETS` → Current CPU utilization vs target.
2. `REPLICAS` → Current replica count.

Example:

```text
NAME             TARGETS   MINPODS   MAXPODS   REPLICAS
php-apache-hpa   80%/50%   1         5         1
php-apache-hpa   90%/50%   1         5         2
php-apache-hpa   110%/50%  1         5         3
php-apache-hpa   95%/50%   1         5         4
php-apache-hpa   85%/50%   1         5         5
```

*Example values hain; actual output machine, traffic aur timing ke according different ho sakta hai.*

### 15.1 What Exactly Happened?

Step-by-step flow:

1. Load generator ne Service ko continuous requests bheji.
2. Application Pods par CPU utilization increase hui.
3. Metrics Server ne CPU usage metrics collect kiye.
4. HPA ne current utilization ko 50% target se compare kiya.
5. HPA ne desired replica count calculate kiya.
6. HPA ne Deployment ka desired replica count update kiya.
7. Deployment/ReplicaSet ne additional Pods create kiye.
8. New Pods Ready hone ke baad Service unhe traffic distribute kar sakti hai.

### 15.2 Important Clarification

HPA target 50% hone ka matlab ye nahi ki CPU utilization exactly 50% par maintain hogi.

HPA periodic metrics aur scaling calculations ke basis par replica count adjust karta hai.

Actual CPU utilization:

- 50% se above ho sakti hai.
- 50% se below ho sakti hai.
- Scaling ke dauran fluctuate kar sakti hai.

HPA ka goal target ke aas-paas workload ko manage karna hai, exact CPU percentage guarantee karna nahi.

---

## 16. Understanding Scale Up Internals

Is flow ko clearly samjho:

```text
Load Generator
      |
      v
Kubernetes Service
      |
      v
Application Pods
      |
      v
CPU Usage Increases
      |
      v
Metrics Server
      |
      v
HPA
      |
      v
Desired Replicas Updated
      |
      v
Deployment
      |
      v
ReplicaSet
      |
      v
New Pods Created
```

Yahan responsibilities clearly separate hain:

| Component | Responsibility |
|---|---|
| Load Generator | Traffic generate karta hai |
| Service | Ready Pods ko traffic forward karti hai |
| Application Pod | Actual request process karta hai |
| Metrics Server | CPU/Memory metrics provide karta hai |
| HPA | Scaling decision leta hai |
| Deployment | Desired replica count maintain karta hai |
| ReplicaSet | Actual Pods ki count maintain karta hai |

---

## 17. Stop Traffic and Observe Scale Down

Ab maan lo traffic suddenly decrease ho gaya.

Production application mein traffic hamesha same nahi rehta:

- Peak hours mein high traffic.
- Night hours mein low traffic.
- Marketing campaign ke time traffic spike.
- Campaign finish hone ke baad traffic decrease.

HPA scale down bhi handle karta hai.

### 17.1 Stop Load Generator

Load generator wale terminal mein:

```text
Ctrl + C
```

Ab application par continuous traffic stop ho jayega.

### 17.2 Watch HPA Again

```bash
kubectl get hpa php-apache-hpa -w
```

Initially CPU utilization high reh sakti hai.

Lekin gradually:

1. CPU utilization decrease hogi.
2. HPA updated metrics observe karega.
3. Current utilization target se sufficiently low hogi.
4. HPA desired replica count reduce karega.
5. Deployment/ReplicaSet extra Pods terminate karenge.
6. Eventually replicas minimum 1 tak aa sakte hain.

### 17.3 Why Does Scale Down Take Time?

HPA har moment par replica count change nahi karta.

Kubernetes scaling decisions ko stabilize karta hai, taaki temporary traffic fluctuations ki wajah se Pods baar-baar create aur delete na hon.

HPA mein scale-down stabilization window bhi hoti hai.

Default scale-down stabilization window generally 300 seconds (5 minutes) hoti hai.

Actual behavior current HPA configuration aur scaling policies par depend karta hai.

**Important:** Scale down immediately nahi hota. Traffic stop hone ke baad kuch time wait karna normal hai.

---

## 18. Horizontal Scaling vs Vertical Scaling

HPA samajhne ke liye horizontal aur vertical scaling ka difference bhi important hai.

### Horizontal Scaling

Existing application instances/Pods ki count increase ya decrease karna.

```text
Before:

    [Pod 1]


After:

    [Pod 1] [Pod 2] [Pod 3]
```

Kubernetes HPA isi approach ko use karta hai.

### Vertical Scaling

Existing Pod/container ko more CPU ya Memory resources provide karna.

```text
Before:

Pod:
CPU Request = 200m
Memory      = 256Mi


After:

Pod:
CPU Request = 500m
Memory      = 512Mi
```

| Horizontal Scaling | Vertical Scaling |
|---|---|
| Pod count change hoti hai | Pod resources change hote hain |
| More application instances | More resources per instance |
| HPA | VPA (Vertical Pod Autoscaler) |
| Scale out / Scale in | Scale up / Scale down |

**Remember:**

- HPA → How many Pods?
- VPA → How much CPU/Memory per Pod?

---

## 19. Important Production Considerations

### 19.1 CPU Requests Are Important

CPU utilization based HPA ke liye CPU requests properly configure hone chahiye.

Example:

```yaml
resources:
  requests:
    cpu: 200m
```

Agar CPU request missing hai, to CPU utilization percentage calculate karna possible nahi ho sakta, aur HPA scaling metric unavailable ho sakta hai.

### 19.2 HPA Does Not Guarantee Application Performance

HPA additional Pods create kar sakta hai, lekin har bottleneck solve nahi kar sakta.

Example:

```text
Application Pods = 5
Database Capacity = Exhausted
```

Aise case mein more application Pods create karne se database par aur pressure aa sakta hai.

Isliye production systems mein database capacity, connection pools, downstream services aur application limits bhi monitor karne chahiye.

### 19.3 Application Must Support Multiple Replicas

Horizontal scaling tabhi useful hai jab application multiple instances par correctly run kar sake.

Consider:

- Shared session storage.
- Externalized application state.
- Database connection capacity.
- Idempotent request handling.
- Shared file storage where required.

Agar application ka state sirf local Pod memory mein hai, to additional Pods par requests route hone se issues aa sakte hain.

### 19.4 Metrics Server Is Not a Full Monitoring System

Metrics Server mainly resource metrics provide karta hai.

Ye Prometheus/Grafana jaisa complete monitoring and historical metrics platform nahi hai.

### 19.5 HPA Is Not Instant

HPA metrics collection, evaluation aur Pod startup mein time leta hai.

Sudden traffic spike aane par additional Pods immediately ready nahi ho jaate.

Isliye production mein appropriate minimum replicas, scaling behavior, startup time aur capacity planning important hain.

---

## 20. Troubleshooting

### Problem 1: Metrics API Not Available

Error:

```text
error: Metrics API not available
```

Check:

```bash
kubectl get pods -n kube-system
kubectl get deployment metrics-server -n kube-system
kubectl top nodes
```

Possible reason: Metrics Server start nahi hua ya metrics collect nahi hue.

### Problem 2: HPA Shows Unknown

Example:

```text
TARGETS
<unknown>/50%
```

Check:

```bash
kubectl describe hpa php-apache-hpa
kubectl top pods
```

Possible reasons:

- Metrics Server unavailable.
- Pod metrics missing.
- CPU request missing.
- Metrics abhi collect nahi hue.

### Problem 3: HPA Does Not Scale Up

Check:

```bash
kubectl describe hpa php-apache-hpa
kubectl top pods
kubectl get deployment php-apache
```

Possible reasons:

- CPU target reach nahi hua.
- Load generator traffic generate nahi kar raha.
- Metrics unavailable hain.
- Maximum replicas already reached hain.

### Problem 4: Deployment Has No Ready Pods

Check:

```bash
kubectl get pods
kubectl describe deployment php-apache
kubectl describe pods
kubectl logs <pod-name>
```

Possible reasons:

- Image pull issue.
- Container startup failure.
- Application health/readiness issue.
- Insufficient cluster resources.

### Problem 5: Service Is Not Routing Traffic

Check:

```bash
kubectl get svc php-apache
kubectl get endpoints php-apache
kubectl get pods --show-labels
```

Possible reason:

Service selector aur Pod labels match nahi kar rahe.

Expected label:

```text
app=php-apache
```

### Problem 6: HPA Does Not Scale Down Immediately

Check:

```bash
kubectl describe hpa php-apache-hpa
```

Possible reason:

- Scale-down stabilization window.
- Metrics abhi update nahi hue.
- CPU utilization abhi bhi target ke around/high hai.

Thoda wait karo aur HPA watch karo.

---

## 21. Complete Practical Command Cheat Sheet

### Minikube Setup

```bash
# Create a fresh Minikube profile
minikube start --profile hpa-demo --driver=docker

# Enable Metrics Server
minikube --profile hpa-demo addons enable metrics-server

# Switch Kubernetes context
kubectl config use-context hpa-demo

# Verify active context
kubectl config current-context
```

### Cluster and Metrics

```bash
# Check Nodes
kubectl get nodes

# Check Node metrics
kubectl top nodes

# Check Pod metrics
kubectl top pods

# Check system Pods
kubectl get pods -n kube-system
```

### Application Deployment

```bash
# Validate manifest
kubectl apply --dry-run=client -f hpa-app.yaml

# Apply Deployment and Service
kubectl apply -f hpa-app.yaml

# Verify Deployment
kubectl get deployments

# Verify Pods
kubectl get pods

# Verify Service
kubectl get svc
```

### HPA

```bash
# Apply HPA manifest
kubectl apply -f hpa.yaml

# List HPAs
kubectl get hpa

# Watch HPA
kubectl get hpa -w

# Detailed HPA information
kubectl describe hpa php-apache-hpa

# Watch Pods
kubectl get pods -w
```

### Traffic Generation

```bash
kubectl run -i --tty load-generator \
  --rm \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c \
  "while sleep 0.01; do wget -q -O- http://php-apache; done"
```

Stop using:

```text
Ctrl + C
```

### Cleanup

```bash
# Delete HPA
kubectl delete -f hpa.yaml

# Delete application Deployment and Service
kubectl delete -f hpa-app.yaml
```

Agar complete demo environment delete karna hai:

```bash
minikube delete --profile hpa-demo
```

**Warning:** Ye command poora `hpa-demo` Minikube cluster delete kar degi, sirf application resources nahi.

---

## 22. Interview Questions and Answers

### Q1. What is Horizontal Pod Autoscaler?

HPA is a Kubernetes resource that automatically adjusts the number of Pod replicas in a workload based on observed metrics such as CPU and memory utilization.

### Q2. What is the role of Metrics Server?

Metrics Server collects CPU and memory usage metrics from Nodes and Pods and exposes them through the Kubernetes Metrics API.

HPA uses these metrics for scaling decisions.

### Q3. Does HPA create Pods directly?

No. HPA updates the desired replica count of the target workload, such as a Deployment. Deployment and ReplicaSet ensure that the required Pods are created or removed.

### Q4. What is the difference between HPA and VPA?

HPA changes the number of Pods, whereas VPA adjusts the CPU and memory resource requests of containers.

### Q5. Why are CPU requests important for HPA?

CPU utilization is calculated relative to the CPU request.

For example:

```text
CPU Request = 200m
Target      = 50%

Target Usage = 100m
```

Without a valid CPU request, CPU utilization percentage may not be calculated.

### Q6. What is minReplicas?

It defines the minimum number of replicas that HPA should maintain.

### Q7. What is maxReplicas?

It defines the maximum number of replicas that HPA is allowed to scale to.

### Q8. What happens when CPU utilization increases above the target?

HPA calculates the desired replica count and can increase the Deployment's replica count, subject to configured limits and scaling behavior.

### Q9. What happens when traffic decreases?

CPU utilization may decrease, and HPA can reduce the desired replica count after its scaling evaluation and stabilization rules.

### Q10. Does HPA guarantee exactly 50% CPU utilization?

No. The target is a scaling target, not a guaranteed CPU utilization value. Actual utilization can fluctuate.

### Q11. Can HPA work without Metrics Server?

For CPU/memory resource metrics, HPA needs those metrics to be available through the Kubernetes Metrics API. Metrics Server is the commonly used provider for these resource metrics.

Other metric types can use different metrics adapters/APIs.

### Q12. What is the difference between horizontal and vertical scaling?

Horizontal scaling increases/decreases the number of application instances. Vertical scaling increases/decreases resources allocated to an instance.

---

## 23. Practical Checklist

- [ ] Create a fresh Minikube profile.
- [ ] Enable Metrics Server.
- [ ] Switch to the correct kubectl context.
- [ ] Verify Nodes using `kubectl get nodes`.
- [ ] Verify metrics using `kubectl top nodes`.
- [ ] Verify Pod metrics using `kubectl top pods`.
- [ ] Create PHP-Apache Deployment.
- [ ] Configure initial replica count as 1.
- [ ] Configure CPU request as 200m.
- [ ] Configure CPU limit as 500m.
- [ ] Create ClusterIP Service.
- [ ] Verify Deployment, Pods and Service.
- [ ] Create HPA with `autoscaling/v2`.
- [ ] Configure minimum replicas as 1.
- [ ] Configure maximum replicas as 5.
- [ ] Configure CPU target utilization as 50%.
- [ ] Verify HPA using `kubectl get hpa`.
- [ ] Generate traffic using BusyBox.
- [ ] Watch CPU utilization and replica count.
- [ ] Verify scale-up behavior.
- [ ] Stop traffic using Ctrl+C.
- [ ] Observe scale-down behavior.
- [ ] Understand why scale-down takes time.
- [ ] Clean up the resources.

---

## 24. Quick Revision Cheat Sheet

| Concept | Meaning |
|---|---|
| HPA | Automatically adjusts Pod replica count |
| Metrics Server | Provides CPU and memory resource metrics |
| `kubectl top nodes` | Shows Node resource usage |
| `kubectl top pods` | Shows Pod resource usage |
| `scaleTargetRef` | Defines which workload HPA manages |
| `minReplicas` | Minimum allowed Pods |
| `maxReplicas` | Maximum allowed Pods |
| `metrics` | Defines the scaling metric |
| `averageUtilization` | Target average utilization percentage |
| Scale Up | Increase Pod count |
| Scale Down | Decrease Pod count |
| HPA API | `autoscaling/v2` |
| Horizontal Scaling | Increase/decrease instances |
| Vertical Scaling | Increase/decrease resources per instance |

### Most Important CPU Calculation

```text
CPU Request = 200m

HPA Target = 50%

Target CPU Usage = 200m × 50%

                  = 100m
```

### Most Important HPA Flow

```text
Traffic Increase
      |
      v
CPU Utilization Increase
      |
      v
Metrics Server
      |
      v
HPA
      |
      v
Desired Replica Count Increase
      |
      v
Deployment / ReplicaSet
      |
      v
More Pods
```

---

## 25. Final Mental Model

Is poore concept ko teen questions se yaad rakho:

**1. Metrics Server:** Kitna CPU aur Memory consume ho raha hai?

**2. HPA:** Current utilization ke according kitne Pods hone chahiye?

**3. Deployment/ReplicaSet:** Required number of Pods actually create ya remove kaun karega?

Final flow:

```text
Low Traffic
    |
    v
1 Pod
    |
    |
Traffic Increases
    |
    v
CPU Usage Increases
    |
    v
Metrics Server Reports Usage
    |
    v
HPA Calculates Desired Replicas
    |
    v
Deployment / ReplicaSet Creates Pods
    |
    v
Multiple Pods Handle Traffic
    |
    |
Traffic Decreases
    |
    v
HPA Reduces Desired Replicas
    |
    v
Extra Pods Are Removed
    |
    v
Minimum Pod Count Maintained
```

**One-line interview answer:**

"Horizontal Pod Autoscaler automatically adjusts the replica count of Kubernetes workloads based on observed metrics such as CPU and memory utilization, helping applications handle changing workloads efficiently."

---

## 26. Next Topic

**Next: Kubernetes Cluster Autoscaler**

HPA ne abhi tak kya kiya?

- Application ke Pods ki count increase/decrease ki.
- Lekin imagine karo cluster ke paas additional Pods schedule karne ke liye sufficient Node resources hi nahi hain.

Ab question hai:

**Agar cluster mein Pods create ho rahe hain, lekin available Nodes par unke liye sufficient CPU/Memory resources nahi hain, toh Kubernetes kya karega?**

Yahin se Cluster Autoscaler ka concept aata hai.

Remember:

- HPA → Kitne Pods chahiye?
- Cluster Autoscaler → Kitne Nodes chahiye?

Ye dono milkar Kubernetes infrastructure ko workload ke according scale karne mein help karte hain.
