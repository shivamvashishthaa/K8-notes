# Why Kubernetes Uses YAML

## 1. Introduction

Docker ke baad jab hum Kubernetes seekhna start karte hain, toh YAML samajhna bahut important ho jata hai.

Kubernetes mein hum different resources create aur manage karte hain, jaise:

- Pods
- Deployments
- Services
- Namespaces
- ConfigMaps
- Secrets
- Volumes

In resources ko create karne ke liye humein unki configuration define karni hoti hai.

Example: Agar humein ek Pod create karna hai, toh Kubernetes ko kuch information chahiye:

- Pod ka naam kya hoga?
- Kaunsi Docker image use hogi?
- Container ka naam kya hoga?
- Kaunse ports use honge?
- Kaunse labels assign honge?
- Kya volume attach karna hai?

Ye saari information configuration kehlati hai.

**YAML Kubernetes mein configuration define karne ka human-readable format hai.**

Hum YAML file mein desired configuration likhte hain aur Kubernetes API Server ko submit karte hain. Kubernetes us configuration ke according resources create ya update karta hai.

---

## 2. Why Kubernetes Uses YAML?

Kubernetes YAML ko prefer karta hai kyunki YAML configuration ko readable aur manageable banata hai.

### Important Advantages

| Advantage | Explanation |
|---|---|
| Version Control | YAML files ko Git mein maintain kar sakte hain. |
| Reusable | Ek hi configuration ko multiple environments mein reuse kar sakte hain. |
| Easy Modification | Configuration ko edit karke dobara apply kar sakte hain. |
| Easy Sharing | Team members ke saath YAML files share kar sakte hain. |
| CI/CD Integration | Deployment pipeline mein YAML files use kar sakte hain. |
| Declarative Management | Hum desired state define karte hain; Kubernetes usse achieve karne ki koshish karta hai. |

### Real-world Example

Maan lo company mein teen environments hain:

- Development
- Testing
- Production

Hum in environments ke liye separate YAML configuration files maintain kar sakte hain.

```text
kubernetes/
├── development/
│   ├── deployment.yaml
│   └── service.yaml
├── testing/
│   ├── deployment.yaml
│   └── service.yaml
└── production/
    ├── deployment.yaml
    └── service.yaml
```

Isse configuration Git mein track hoti hai aur deployment repeatable ban jata hai.

---

## 3. Three Ways to Create Kubernetes Resources

Video mein resources create ya modify karne ke teen methods explain kiye gaye hain.

1. Command Method
2. YAML Method
3. Edit Method

### 3.1 Command Method (Imperative)

Is method mein hum directly `kubectl` commands execute karke resources create karte hain.

Example: Namespace create karna.

```bash
kubectl create namespace dev
```

Explanation:

- `kubectl`: Kubernetes command-line tool.
- `create`: Resource create karne ka operation.
- `namespace`: Resource type.
- `dev`: Namespace ka naam.

Verify:

```bash
kubectl get namespaces
```

Short command:

```bash
kubectl get ns
```

Example: Nginx Pod create karna.

```bash
kubectl run nginx --image=nginx
```

Yahan:

- `run`: Pod create karne ke liye.
- `nginx`: Pod ka naam.
- `--image=nginx`: Container ke liye Docker image.

Verify:

```bash
kubectl get pods
```

**Important:** Ye imperative approach hai. Hum Kubernetes ko directly bata rahe hain ki kaunsa operation perform karna hai.

### 3.2 YAML Method (Declarative)

Is method mein hum ek YAML manifest file create karte hain.

Uske andar resource ki desired configuration define karte hain.

Example:

```bash
kubectl apply -f pod.yaml
```

Yahan:

- `apply`: Manifest ke according resource create ya update karta hai.
- `-f`: File path specify karta hai.
- `pod.yaml`: YAML manifest file.

Kubernetes desired configuration ko existing state ke saath reconcile karta hai.

**Real projects mein declarative YAML approach generally preferred hoti hai**, kyunki configuration Git mein maintain aur review ki ja sakti hai.

### 3.3 Edit Method

Agar Kubernetes mein koi resource already exist karta hai, toh hum uski configuration directly edit kar sakte hain.

Example:

```bash
kubectl edit pod nginx
```

Ye command existing Pod ka configuration editor mein open karegi.

Video mein Nginx image version change karne ka example diya gaya tha.

```yaml
image: nginx:1.31
```

Save karne ke baad Kubernetes change apply karne ki koshish karega.

**Production Warning:**

`kubectl edit` production mein carefully use karna chahiye.

Reasons:

- Changes directly live cluster mein apply hote hain.
- Git mein automatically configuration update nahi hoti.
- Manual changes aur Git configuration ke beech drift aa sakta hai.
- Pod jaise resources mein kuch fields immutable hoti hain; unhe directly update nahi kar sakte.

Recommended approach:

1. YAML file modify karo.
2. Git mein changes review karo.
3. `kubectl apply -f` execute karo.
4. Resource verify karo.

---

## 4. What Is YAML?

YAML ka commonly used full form hai:

**YAML Ain't Markup Language**

Video mein ise configuration language ke context mein samjhaya gaya hai.

YAML ek human-readable data serialization format hai.

Kubernetes mein YAML ka use resource configuration define karne ke liye hota hai.

YAML file extensions:

```text
.yaml
.yml
```

Dono extensions valid hain.

Example:

```yaml
name: Shivam
age: 25
city: Agra
```

Yahan:

- `name`, `age`, `city` = Keys
- `Shivam`, `25`, `Agra` = Values

---

## 5. Key-Value Pairs in YAML

YAML ka sabse basic concept Key-Value Pair hai.

Syntax:

```yaml
key: value
```

Example:

```yaml
name: Shivam
age: 25
city: Agra
```

### Linux Variable vs YAML

Linux shell mein:

```bash
name="Shivam"
age=25
```

YAML mein:

```yaml
name: Shivam
age: 25
```

Main difference:

| Linux Shell | YAML |
|---|---|
| `=` use hota hai | `:` use hota hai |
| `name="Shivam"` | `name: Shivam` |
| Shell syntax | YAML syntax |

**Important Rule:**

YAML mein colon ke baad space dena chahiye.

Correct:

```yaml
name: Shivam
```

Incorrect:

```yaml
name:Shivam
```

Values mein special characters ya ambiguous strings hon toh quotes use karo.

Example:

```yaml
version: "1.0"
environment: "development"
```

---

## 6. YAML Document Markers

YAML mein document start aur end markers available hain.

### Starting Marker

```yaml
---
```

Ye YAML document ka beginning indicate karta hai.

### Ending Marker

```yaml
...
```

Ye YAML document ka ending indicate karta hai.

Example:

```yaml
---
name: Shivam
age: 25
...
```

Important:

- `---` document start marker hai.
- `...` document end marker hai.
- Ye markers generally mandatory nahi hain.
- Ek YAML file mein multiple documents bhi define kiye ja sakte hain.

Example:

```yaml
---
name: Shivam
---
name: Raju
```

---

## 7. Indentation in YAML

YAML mein indentation bahut important hai.

Python ki tarah YAML bhi indentation ke through hierarchy represent karta hai.

Example:

```yaml
user:
  name: Raju
  age: 25
```

Yahan:

- `user` parent key hai.
- `name` aur `age` child keys hain.
- Dono `user` ke andar belong karte hain.

Visual representation:

```text
user
 ├── name: Raju
 └── age: 25
```

### Incorrect Indentation

```yaml
user:
name: Raju
age: 25
```

Iska structure previous example jaisa nahi hai.

Yahan `name` aur `age`, `user` ke nested children nahi hain.

### YAML Indentation Rules

1. Parent key pehle define hoti hai.
2. Child keys ko indent karna hota hai.
3. Consistent spaces use karo.
4. Tabs avoid karo; spaces use karo.
5. Indentation se YAML ka data structure determine hota hai.

**Note:** YAML mein indentation ke liye exactly one space mandatory nahi hai. Consistent indentation important hai. Commonly 2 spaces use kiye jaate hain.

---

## 8. Lists in YAML

Jab ek key ke andar multiple values hoti hain, toh YAML list use karta hai.

List items `-` se start hote hain.

Example:

```yaml
colors:
  - red
  - green
  - blue
```

Structure:

```text
colors
 ├── red
 ├── green
 └── blue
```

Another example:

```yaml
users:
  - Raju
  - Aman
  - Shubham
```

### Kubernetes Example

Pod ke andar multiple containers define karne ke liye bhi list use hoti hai.

```yaml
containers:
  - name: app
    image: nginx
  - name: sidecar
    image: busybox
```

Yahan `containers` ek list hai aur usmein do container definitions hain.

---

## 9. Nested Objects in YAML

YAML mein ek object ke andar doosra object define kar sakte hain.

Example:

```yaml
user:
  name: Raju
  age: 25
  address:
    city: Nagpur
    country: India
```

Structure:

```text
user
 ├── name: Raju
 ├── age: 25
 └── address
      ├── city: Nagpur
      └── country: India
```

Is concept ko nested object kehte hain.

### Another Example

```yaml
user:
  name: Raju
  age: 25
  address:
    current:
      city: Delhi
      pincode: 110001
    residence:
      city: Nagpur
      pincode: 440001
```

Yahan:

- `user` ek parent object hai.
- `address` user ke andar nested object hai.
- `current` aur `residence`, address ke andar nested objects hain.

Folder structure se compare kar sakte hain:

```text
user/
 ├── name
 ├── age
 └── address/
      ├── current/
      │    ├── city
      │    └── pincode
      └── residence/
           ├── city
           └── pincode
```

---

## 10. Dynamic References and Variables

Video mein curly braces ke through dynamic value reference karne ka concept explain kiya gaya hai.

Example:

```yaml
user:
  name: Raju
  address:
    residence: Nagpur

message: "{{ user.address.residence }}"
```

Iska intention hai `user.address.residence` se value reference karna.

Expected value:

```text
Nagpur
```

Another example:

```yaml
user:
  name: Raju
  group: developers

message: "{{ user.group }}"
```

Important Technical Clarification:

`{{ ... }}` normal YAML syntax nahi hai.

Ye templating syntax hai jo tools jaise:

- Ansible
- Helm
- Jinja2-based templates

mein use hota hai.

Kubernetes plain YAML automatically `{{ user.name }}` ko resolve nahi karta.

Example: Helm template mein:

```yaml
metadata:
  name: {{ .Values.appName }}
```

Yahan Helm template engine value substitute karta hai. Kubernetes ko final rendered YAML milta hai.

---

## 11. Four Main Building Blocks of Kubernetes YAML

Kubernetes manifest mein commonly four important fields hote hain:

1. apiVersion
2. kind
3. metadata
4. spec

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: my-pod

spec:
  containers:
    - name: app
      image: nginx
```

Ab inhe individually samajhte hain.

### 11.1 apiVersion

`apiVersion` Kubernetes API group aur version specify karta hai jiske through resource define kiya gaya hai.

Example:

```yaml
apiVersion: v1
```

Another example:

```yaml
apiVersion: apps/v1
```

Different resources different API groups aur versions use kar sakte hain.

Examples:

| Resource | apiVersion |
|---|---|
| Pod | v1 |
| Namespace | v1 |
| Service | v1 |
| Deployment | apps/v1 |
| ReplicaSet | apps/v1 |

API version guess nahi karna chahiye.

Check command:

```bash
kubectl api-resources
```

Kisi particular resource ke liye:

```bash
kubectl api-resources | grep -i pod
```

API version support check karne ke liye:

```bash
kubectl api-versions
```

### 11.2 kind

`kind` batata hai ki hum kaunsa Kubernetes resource create karna chahte hain.

Example:

```yaml
kind: Pod
```

Other examples:

```yaml
kind: Deployment
```

```yaml
kind: Service
```

```yaml
kind: Namespace
```

### 11.3 metadata

`metadata` resource ki identity aur additional information define karta hai.

Example:

```yaml
metadata:
  name: my-pod
  namespace: development
  labels:
    app: nginx
    environment: dev
```

Ismein:

- `name`: Resource ka naam.
- `namespace`: Resource kis namespace mein belong karta hai.
- `labels`: Resource ko identify aur group karne ke liye key-value tags.

### 11.4 spec

`spec` resource ki desired configuration define karta hai.

Pod example:

```yaml
spec:
  containers:
    - name: app
      image: nginx
      ports:
        - containerPort: 80
```

Deployment example:

```yaml
spec:
  replicas: 3
```

Important:

Har resource ke liye `spec` zaroori nahi hota.

Example: Namespace manifest mein `spec` normally nahi hota.

---

## 12. Kubernetes Namespaces

Namespace Kubernetes cluster ke andar resources ko logically organize aur isolate karne ka mechanism hai.

Imagine company mein three teams hain:

- Development
- Testing
- Production

Agar sabhi resources ek hi namespace mein rakhe jaayen, toh management difficult ho sakta hai.

Namespaces resources ko logically separate rakhne mein help karte hain.

Example:

```text
Kubernetes Cluster
│
├── development
│    ├── Pods
│    ├── Services
│    └── Deployments
│
├── testing
│    ├── Pods
│    ├── Services
│    └── Deployments
│
└── production
     ├── Pods
     ├── Services
     └── Deployments
```

**Important:** Namespace logical isolation aur organization provide karta hai. Ye automatically complete security boundary nahi hota. Security ke liye RBAC, Network Policies aur resource controls bhi configure karne padte hain.

### 12.1 Check Existing Namespaces

```bash
kubectl get namespaces
```

Short form:

```bash
kubectl get ns
```

### 12.2 Default Kubernetes Namespaces

| Namespace | Purpose |
|---|---|
| default | Jab namespace specify nahi hota, namespaced resources yahan create hote hain. |
| kube-system | Kubernetes system components ke resources. |
| kube-public | Publicly readable cluster information ke liye reserved namespace. |
| kube-node-lease | Node heartbeat aur lease information. |

Check system Pods:

```bash
kubectl get pods -n kube-system
```

Yahan Minikube environment mein API Server, Scheduler, Controller Manager aur etcd jaise control-plane components dikh sakte hain.

**Note:** Actual system components aur unki deployment environment ke according differ kar sakti hai.

### 12.3 Create Namespace Using Command

```bash
kubectl create namespace developer
```

Verify:

```bash
kubectl get ns
```

### 12.4 Delete Namespace Using Command

```bash
kubectl delete namespace developer
```

Warning: Namespace delete karne par uske andar ke namespaced resources bhi delete ho jaate hain.

---

## 13. Creating Namespace Using YAML

Ab hum Namespace ko YAML manifest se create karenge.

File:

```text
namespace.yaml
```

Configuration:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: developer
```

### Line-by-Line Explanation

**apiVersion**

```yaml
apiVersion: v1
```

Namespace core Kubernetes API group mein aata hai aur uska API version `v1` hai.

**kind**

```yaml
kind: Namespace
```

Kubernetes ko batata hai ki Namespace resource create karna hai.

**metadata**

```yaml
metadata:
  name: developer
```

Namespace ka naam `developer` define karta hai.

Namespace resource ke liye is example mein `spec` ki requirement nahi hai.

### Apply YAML File

```bash
kubectl apply -f namespace.yaml
```

Command breakdown:

- `kubectl`: Kubernetes CLI.
- `apply`: Desired configuration apply karta hai.
- `-f`: File path argument.
- `namespace.yaml`: Manifest file.

Expected result:

```text
namespace/developer created
```

Verify:

```bash
kubectl get namespaces
```

---

## 14. Labels in Kubernetes

Labels key-value pairs hote hain jo Kubernetes resources ko identify aur organize karne ke kaam aate hain.

Example:

```yaml
metadata:
  name: developer
  labels:
    name: coding
    environment: development
```

Yahan:

```text
name = coding
environment = development
```

Labels ka use:

- Resources identify karna.
- Related resources group karna.
- Selectors ke through resources filter karna.
- Services ko Pods se associate karna.
- Deployment ko Pods identify karne mein help karna.

### Check Labels

```bash
kubectl get namespaces --show-labels
```

Particular namespace:

```bash
kubectl describe namespace developer
```

### Apply Label Changes

Agar YAML file mein labels add karte hain, toh existing resource automatically update nahi hota.

Dobara apply karna hota hai:

```bash
kubectl apply -f namespace.yaml
```

Expected result:

```text
namespace/developer configured
```

Verify:

```bash
kubectl get ns --show-labels
```

### Label Selector Example

```bash
kubectl get pods -l app=nginx
```

Ye command sirf un Pods ko show karegi jinke paas `app=nginx` label hai.

---

## 15. Finding API Version Using kubectl api-resources

Jab bhi Kubernetes manifest create karte hain, toh correct API version pata hona chahiye.

Command:

```bash
kubectl api-resources
```

Ye available API resources ki information show karta hai.

Important columns:

| Column | Meaning |
|---|---|
| NAME | Resource ka naam |
| SHORTNAMES | Resource ka short alias |
| APIVERSION | Resource ka API group/version |
| NAMESPACED | Resource namespace-scoped hai ya nahi |
| KIND | Resource ka kind |

Example filter:

```bash
kubectl api-resources | grep -i pod
```

Namespace ke liye:

```bash
kubectl api-resources | grep -i namespace
```

API version list:

```bash
kubectl api-versions
```

**Mentor Note:** `kubectl api-resources` resource discovery ke liye useful hai. Lekin resource-specific schema aur allowed fields samajhne ke liye official Kubernetes documentation bhi check karni chahiye.

---

## 16. Creating Pod Using YAML

Ab hum ek Pod create karenge jiske andar Nginx container run karega.

File:

```text
pod.yaml
```

Manifest:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: my-pod
  namespace: testing
  labels:
    app: nginx

spec:
  containers:
    - name: app
      image: nginx:1.27
      ports:
        - containerPort: 80
          protocol: TCP
```

### Line-by-Line Explanation

**1. apiVersion**

```yaml
apiVersion: v1
```

Pod core API group ka resource hai.

**2. kind**

```yaml
kind: Pod
```

Kubernetes ko batata hai ki Pod create karna hai.

**3. metadata**

```yaml
metadata:
  name: my-pod
```

Pod ka naam `my-pod` hai.

**4. namespace**

```yaml
namespace: testing
```

Pod ko `testing` namespace mein create karna hai.

**5. labels**

```yaml
labels:
  app: nginx
```

Pod ko `app=nginx` label diya gaya hai.

**6. spec**

```yaml
spec:
  containers:
```

Pod ke andar run hone wale containers define karta hai.

**7. Container name**

```yaml
- name: app
```

Container ka naam `app` hai.

**8. Image**

```yaml
image: nginx:1.27
```

Container ke liye Nginx image use hogi.

**9. Container Port**

```yaml
ports:
  - containerPort: 80
```

Container ke port 80 ko declare karta hai.

Important: `containerPort` declare karna automatically external access expose nahi karta. External ya cluster-level access ke liye appropriate networking configuration, jaise Service, chahiye.

---

## 17. Applying Pod YAML

Pehle namespace create karo:

```bash
kubectl create namespace testing
```

Verify:

```bash
kubectl get ns
```

Ab Pod create karo:

```bash
kubectl apply -f pod.yaml
```

Expected:

```text
pod/my-pod created
```

### Verify Pod

Agar hum ye command execute karenge:

```bash
kubectl get pods
```

Toh `my-pod` nahi dikhega, kyunki ye `testing` namespace mein create hua hai.

Correct command:

```bash
kubectl get pods -n testing
```

Alternative:

```bash
kubectl get pods --namespace=testing
```

### Get More Information

```bash
kubectl get pods -n testing -o wide
```

`-o wide` additional information show karta hai, jaise:

- Pod IP
- Node name
- Additional scheduling details

### Describe Pod

```bash
kubectl describe pod my-pod -n testing
```

Ye Pod ki detailed information aur events show karta hai.

---

## 18. Namespace Selection Is Important

Kubernetes mein namespace-scoped resources ke liye namespace specify nahi karte, toh `kubectl` generally current namespace use karta hai.

Default current namespace usually `default` hota hai.

Example:

```bash
kubectl get pods
```

Ye default namespace ke Pods show karta hai.

Testing namespace ke Pods:

```bash
kubectl get pods -n testing
```

Delete karte waqt bhi namespace specify karna hoga:

```bash
kubectl delete pod my-pod -n testing
```

Otherwise Kubernetes default namespace mein Pod search karega.

---

## 19. Deleting Resources Using YAML

Agar resource YAML manifest se create kiya gaya hai, toh usi manifest ko use karke delete bhi kar sakte hain.

Command:

```bash
kubectl delete -f pod.yaml
```

Ye manifest ke through identify hone wale resource ko delete karega.

Namespace manifest delete karne ka example:

```bash
kubectl delete -f namespace.yaml
```

Warning:

Namespace delete karne se uske andar ke namespaced resources bhi delete ho sakte hain.

### Delete Using Command

```bash
kubectl delete pod my-pod -n testing
```

Difference:

| Method | Command |
|---|---|
| YAML method | `kubectl delete -f pod.yaml` |
| Command method | `kubectl delete pod my-pod -n testing` |

---

## 20. Imperative vs Declarative Approach

Ye Kubernetes ka bahut important concept hai.

### Imperative Approach

Hum directly Kubernetes ko batate hain ki kya operation perform karna hai.

Example:

```bash
kubectl create namespace developer
```

```bash
kubectl run nginx --image=nginx
```

Hum action specify kar rahe hain.

### Declarative Approach

Hum YAML file mein desired state define karte hain.

Example:

```yaml
apiVersion: v1
kind: Namespace

metadata:
  name: developer
```

Apply:

```bash
kubectl apply -f namespace.yaml
```

Kubernetes desired configuration ko current state ke saath reconcile karta hai.

### Comparison

| Feature | Imperative | Declarative |
|---|---|---|
| Method | Commands | YAML manifests |
| Configuration | Command arguments | Configuration file |
| Reusability | Comparatively limited | High |
| Version Control | Commands ko separately track karna padta hai | YAML directly Git mein store hoti hai |
| CI/CD | Possible | Very suitable |
| Production Usage | Specific tasks ke liye useful | Generally preferred |

---

## 21. Complete Command Revision

| Task | Command |
|---|---|
| List namespaces | `kubectl get ns` |
| Create namespace | `kubectl create namespace developer` |
| Delete namespace | `kubectl delete ns developer` |
| List Pods | `kubectl get pods` |
| List Pods in namespace | `kubectl get pods -n testing` |
| Create Pod | `kubectl run nginx --image=nginx` |
| Apply YAML | `kubectl apply -f pod.yaml` |
| Delete YAML resources | `kubectl delete -f pod.yaml` |
| Describe Pod | `kubectl describe pod my-pod -n testing` |
| Edit Pod | `kubectl edit pod my-pod -n testing` |
| Get detailed Pod output | `kubectl get pods -o wide -n testing` |
| Show labels | `kubectl get ns --show-labels` |
| Filter by label | `kubectl get pods -l app=nginx` |
| List API resources | `kubectl api-resources` |
| List API versions | `kubectl api-versions` |
| Get system Pods | `kubectl get pods -n kube-system` |

---

## 22. Important Technical Points to Remember

1. Kubernetes manifest ek configuration file hoti hai.
2. YAML indentation hierarchy define karti hai.
3. YAML mein key-value pair ke liye colon use hota hai.
4. Lists ke liye hyphen use hota hai.
5. Nested objects indentation ke through define hote hain.
6. `apiVersion` API group/version specify karta hai.
7. `kind` resource type specify karta hai.
8. `metadata` resource ki identity aur labels define karta hai.
9. `spec` desired configuration define karta hai.
10. Har resource mein `spec` mandatory nahi hota.
11. Pod core API group ka resource hai, isliye `apiVersion: v1` use hota hai.
12. Deployment ke liye `apiVersion: apps/v1` use hota hai.
13. Namespace specify na karne par namespaced resources default namespace mein create hote hain.
14. `kubectl apply -f` declarative configuration apply karta hai.
15. `kubectl delete -f` manifest ke resources delete karta hai.
16. `kubectl api-resources` resource discovery ke liye useful hai.
17. `{{ }}` plain YAML syntax nahi, templating syntax hai.
18. Namespace logical organization provide karta hai, complete security isolation nahi.

---

## 23. Interview Questions and Answers

### Q1. Why does Kubernetes use YAML?

Kubernetes uses YAML to define resource configurations in a human-readable and declarative format. It allows teams to maintain configurations in version control, reuse manifests, and integrate deployments with CI/CD pipelines.

### Q2. What are the four main fields in a Kubernetes manifest?

- `apiVersion`
- `kind`
- `metadata`
- `spec`

### Q3. What is the difference between apiVersion and kind?

`apiVersion` specifies the API group and version used for a resource, whereas `kind` specifies the type of resource being created.

### Q4. What is metadata in Kubernetes?

Metadata contains resource identification and organizational information, such as name, namespace, labels, and annotations.

### Q5. What is spec in Kubernetes?

`spec` defines the desired configuration of a Kubernetes resource.

### Q6. What is the difference between imperative and declarative approaches?

In the imperative approach, we specify the operation through commands. In the declarative approach, we define the desired state in a manifest, and Kubernetes reconciles the actual state with it.

### Q7. What is a namespace?

A namespace is a logical mechanism for organizing and separating namespaced resources within a Kubernetes cluster.

### Q8. What happens if we don't specify a namespace?

For namespaced resources, Kubernetes uses the current namespace configured for the request. By default, this is generally the `default` namespace.

### Q9. What is the purpose of labels?

Labels are key-value pairs used to identify, organize, group, and select Kubernetes resources.

### Q10. How do you find the API version of a resource?

We can use:

```bash
kubectl api-resources
```

We can also inspect supported API versions using:

```bash
kubectl api-versions
```

### Q11. Why is kubectl edit not always preferred in production?

Because it directly modifies live resources and can create configuration drift between the cluster and Git-managed manifests. Declarative configuration is generally easier to review, track, and reproduce.

### Q12. Does containerPort expose a Pod to the internet?

No. `containerPort` documents the container port in the Pod specification. It does not automatically expose the Pod externally. A Service or other networking configuration is required.

---

## 24. Practical Learning Tracker

### YAML Fundamentals

- [ ] Understand YAML key-value pairs.
- [ ] Understand indentation.
- [ ] Understand YAML lists.
- [ ] Understand nested objects.
- [ ] Understand document markers.
- [ ] Understand templating vs normal YAML.

### Kubernetes YAML

- [ ] Understand apiVersion.
- [ ] Understand kind.
- [ ] Understand metadata.
- [ ] Understand labels.
- [ ] Understand spec.
- [ ] Understand namespaces.
- [ ] Understand imperative vs declarative.

### Hands-on Practice

- [ ] Create namespace using command.
- [ ] Create namespace using YAML.
- [ ] Apply namespace YAML.
- [ ] Add labels to namespace.
- [ ] Verify labels.
- [ ] Create Pod using YAML.
- [ ] Create Pod in a specific namespace.
- [ ] Inspect Pod using describe.
- [ ] Delete Pod using YAML.
- [ ] Delete Pod using command.

---

## 25. Final Revision

Is lecture ka main objective YAML samajhna aur Kubernetes resources ko YAML manifests ke through create karna tha.

Humne seekha:

- YAML kya hai aur Kubernetes ise kyun use karta hai.
- Imperative aur declarative approaches.
- Key-value pairs, lists aur nested objects.
- YAML indentation.
- Kubernetes manifest ke four important fields.
- Namespace aur labels.
- `kubectl api-resources` se API version discover karna.
- YAML se Namespace create karna.
- YAML se Pod create karna.
- `kubectl apply -f` aur `kubectl delete -f` use karna.

**Architect's Perspective:**

Production environment mein Kubernetes YAML sirf resource create karne ka format nahi hai. Ye infrastructure configuration ko version control, review, audit aur repeatable deployment ke liye maintain karne ka important foundation hai.

Agla important step hai YAML ke through Deployment aur Service create karna. Lekin usse pehle Pod aur Namespace manifests par hands-on practice complete karni chahiye.
