# Kubernetes RBAC (Role-Based Access Control)

## 1. Introduction: Why Do We Need RBAC?

Imagine ek company hai jisme multiple departments hain:

- Development Team
- Operations Team
- DevOps Team
- Security Team

Ab tum Kubernetes cluster ke administrator ho aur sabhi teams ke access permissions manage kar rahe ho.

Development team ka ek developer tumse kehta hai:

> Mujhe Pods dekhne ka access chahiye.

Kya tum us developer ko complete cluster ka admin access de doge?

**Bilkul nahi!**

Agar tumne admin access de diya, toh developer:
- Pods dekh sakta hai.
- Pods delete kar sakta hai.
- Secrets read kar sakta hai.
- Deployments modify kar sakta hai.
- Cluster ke doosre resources ko bhi modify kar sakta hai.

Ye unnecessary security risk hai.

Humein aisa mechanism chahiye jisme hum precisely define kar sakein:

- Kaun access karega?
- Kis resource ko access karega?
- Kaunse operations perform kar sakta hai?
- Access kis scope tak limited rahega?

Isi problem ko solve karta hai **RBAC – Role-Based Access Control**.

### RBAC kya hai?

RBAC Kubernetes ka authorization mechanism hai jo define karta hai ki kisi identity ko kaunse Kubernetes resources par kaunse actions perform karne ki permission hai.

Example:

Developer ko:
- Pods list karne ki permission.
- Pods get karne ki permission.
- Pods watch karne ki permission.

Lekin:
- Pods delete karne ki permission nahi.
- Secrets read karne ki permission nahi.

Is tarah hum unnecessary permissions avoid kar sakte hain.

**Important:** RBAC authorization control karta hai. Ye authentication ka replacement nahi hai.

---

## 2. RBAC ke 4 Important Components

Kubernetes RBAC samajhne ke liye chaar important objects samajhna zaroori hai:

1. Role
2. RoleBinding
3. ClusterRole
4. ClusterRoleBinding

Inke alawa ek identity bhi chahiye jise permission grant karni hai. Is demonstration mein hum ServiceAccount use karenge.

### RBAC ke 3 basic questions

Permission assign karne se pehle teen questions clear hone chahiye:

| Question | Kubernetes concept |
|---|---|
| Who needs access? | User, Group, ServiceAccount |
| What permissions are required? | Role / ClusterRole |
| How will permissions be connected to identity? | RoleBinding / ClusterRoleBinding |

Yaad rakho:

- Identity batati hai **kaun**.
- Role batata hai **kya allowed hai**.
- Binding batati hai **permission kisko deni hai**.

---

## 3. What is a Role?

Role define karta hai ki kisi particular namespace ke andar kaunse resources par kaunse actions allowed hain.

Simple example:

Maan lo `dev-team` namespace hai.

Tum chahte ho ki developer:
- Pods dekh sake.
- Pods list kar sake.
- Pods watch kar sake.

Lekin:
- Pods delete na kar sake.
- Secrets read na kar sake.

Iske liye hum ek Role create karenge.

Role ko ek permission document ki tarah samjho.

**Important:** Role create karne se kisi identity ko automatically permission nahi milti. Role sirf permissions define karta hai.

### Role namespace-scoped hota hai

Agar Role `dev-team` namespace mein create hua hai, toh uske permissions usi namespace ke resources par apply honge.

Example:

```text
Cluster
│
├── default namespace
│   └── Pods
│
├── dev-team namespace
│   └── Pods
│
└── production namespace
    └── Pods
```

Agar Role `dev-team` namespace mein hai, toh woh automatically `default` ya `production` namespace ke Pods ka access nahi deta.

---

## 4. What is a RoleBinding?

RoleBinding ek Role ko kisi identity ke saath connect karta hai.

Identity ho sakti hai:

- User
- Group
- ServiceAccount

Example:

```text
Role
  |
  | Defines permissions
  |
  v
RoleBinding
  |
  | Assigns permissions to identity
  |
  v
ServiceAccount
```

Office example:

- Role = Employee ki job responsibilities.
- RoleBinding = Employee ko woh responsibilities assign karna.
- ServiceAccount = Kubernetes mein employee ki identity.

### RoleBinding namespace-scoped hota hai

Agar RoleBinding `dev-team` namespace mein create kiya gaya hai, toh us binding se granted permissions `dev-team` namespace tak limited rahengi.

Ek important detail:

RoleBinding same namespace ke Role ko reference kar sakta hai, ya kisi ClusterRole ko reference kar sakta hai.

Lekin agar RoleBinding kisi ClusterRole ko reference karta hai, tab bhi us binding se granted access namespace-scoped hi rahega.

---

## 5. What is a ClusterRole?

ClusterRole bhi permissions define karta hai, lekin iska scope Role se broader hota hai.

ClusterRole define kar sakta hai:

- Cluster-scoped resources par permissions.
- Namespace-scoped resources par reusable permissions.

Example cluster-scoped resource:

- Nodes
- PersistentVolumes
- Namespaces

Example namespace-scoped resources:

- Pods
- Services
- Deployments
- ConfigMaps

ClusterRole ka ek important benefit hai: same permission definition ko multiple namespaces mein reuse kar sakte hain.

Example:

```text
ClusterRole: pod-reader
       |
       ├── RoleBinding in dev-team
       |
       ├── RoleBinding in testing
       |
       └── RoleBinding in staging
```

Har namespace mein same permission dobara define karne ki zaroorat nahi.

**Important:** ClusterRole ka matlab sirf cluster-level resources nahi hai. Ismein namespaced resources ke permissions bhi define kiye ja sakte hain.

---

## 6. What is a ClusterRoleBinding?

ClusterRoleBinding ek ClusterRole ko kisi identity ke saath bind karta hai aur permission ko cluster-wide scope mein grant karta hai.

Example:

```text
ClusterRole
     |
     | Defines cluster-wide permissions
     |
     v
ClusterRoleBinding
     |
     | Grants permissions
     |
     v
User / Group / ServiceAccount
```

Agar ClusterRoleBinding kisi identity ko Pods list karne ki permission deta hai, toh woh permission cluster ke different namespaces mein apply ho sakti hai.

### Four RBAC objects comparison

| Object | Defines / Assigns | Scope |
|---|---|---|
| Role | Permissions define karta hai | One namespace |
| RoleBinding | Role/ClusterRole assign karta hai | One namespace |
| ClusterRole | Reusable permissions define karta hai | Cluster-level definition |
| ClusterRoleBinding | ClusterRole assign karta hai | Cluster-wide |

### Sabse important difference

```text
Role + RoleBinding
    = Namespace-scoped access

ClusterRole + ClusterRoleBinding
    = Cluster-wide access

ClusterRole + RoleBinding
    = Namespace-scoped access
```

---

## 7. What Are Verbs in RBAC?

RBAC mein `verbs` ka matlab hai kisi resource par perform kiye ja sakne wale actions.

Common Kubernetes verbs:

| Verb | Meaning |
|---|---|
| get | Specific resource read karna |
| list | Resources ki list read karna |
| watch | Resource changes observe karna |
| create | Resource create karna |
| update | Existing resource update karna |
| patch | Partial update karna |
| delete | Resource delete karna |
| deletecollection | Multiple resources delete karna |

Example:

```yaml
verbs:
  - get
  - list
  - watch
```

Iska matlab identity resource ko:
- Read kar sakti hai.
- List kar sakti hai.
- Changes watch kar sakti hai.

Lekin delete nahi kar sakti.

### API Groups kya hote hain?

Kubernetes resources different API groups mein organize hote hain.

Example:

| Resource | API Group |
|---|---|
| Pods | Core API group (`""`) |
| Services | Core API group (`""`) |
| Secrets | Core API group (`""`) |
| Deployments | `apps` |
| ReplicaSets | `apps` |
| HorizontalPodAutoscalers | `autoscaling` |

Core API group ke liye `apiGroups` mein empty string use hoti hai.

Example:

```yaml
apiGroups:
  - ""
```

Deployments ke liye:

```yaml
apiGroups:
  - apps
```

**Important:** `apiGroups` aur `resources` alag cheezein hain.

- `apiGroups` batata hai resource kis API group ka hai.
- `resources` batata hai kaunsa resource target karna hai.
- `verbs` batata hai kaunsa action allowed hai.

---

## 8. Hands-on: Create a Fresh Minikube Profile

Is demonstration mein hum ek fresh Kubernetes environment create karenge.

### Step 1: Create Minikube profile

```bash
minikube start --profile rbac-demo --driver=docker
```

Explanation:

- `minikube start` = Minikube cluster start/create karta hai.
- `--profile rbac-demo` = Cluster ka profile name.
- `--driver=docker` = Docker ko virtualization/container driver ke roop mein use karta hai.

Ye optional isolated environment hai. Existing cluster par bhi RBAC practice kar sakte ho.

### Step 2: Switch kubectl context

```bash
kubectl config get-contexts
```

Available contexts check karne ke liye.

```bash
kubectl config use-context rbac-demo
```

`rbac-demo` context par switch karne ke liye.

### Step 3: Verify cluster

```bash
kubectl get nodes
```

Expected output conceptually:

```text
NAME        STATUS   ROLES           AGE   VERSION
rbac-demo   Ready    control-plane   ...   ...
```

Minikube ka single node control-plane aur worker dono responsibilities handle kar sakta hai.

---

## 9. What is a Namespace?

Namespace Kubernetes resources ko logically organize aur isolate karne mein help karta hai.

Office example:

```text
Company
│
├── Development Department
├── Operations Department
└── HR Department
```

Kubernetes mein:

```text
Kubernetes Cluster
│
├── dev-team namespace
├── ops-team namespace
└── production namespace
```

Har namespace ke andar independent namespaced resources ho sakte hain.

Example:

```text
dev-team
   └── pod-1

production
   └── pod-1
```

Dono Pods ka naam same ho sakta hai, kyunki woh different namespaces mein hain.

**Important:** Namespace logical isolation provide karta hai. Ye complete security boundary nahi hai. RBAC aur NetworkPolicy jaise controls se access restrictions implement karni hoti hain.

### Step 1: Create namespace

```bash
kubectl create namespace rbac-demo
```

### Step 2: Verify namespaces

```bash
kubectl get namespaces
```

Short command:

```bash
kubectl get ns
```

Expected namespace:

```text
rbac-demo
```

Aage ke saare demonstration resources isi namespace mein create honge.

---

## 10. Hands-on: Four Resources We Will Create

Is practical mein hum chaar resources create karenge:

| Resource | Purpose |
|---|---|
| ServiceAccount | Identity represent karega |
| Pod | Permission testing ke liye resource |
| Role | Allowed actions define karega |
| RoleBinding | Identity ko Role assign karega |

Overall flow:

```text
ServiceAccount
     |
     | Identity
     |
     v
RoleBinding
     |
     | Connects identity and permission
     |
     v
Role
     |
     | Defines allowed actions
     |
     v
Pods
```

Target:

`pod-reader` ServiceAccount ko sirf Pods read/list/watch karne ka access dena hai.

---

## 11. Resource 1: ServiceAccount (pod-reader)

ServiceAccount Kubernetes mein ek identity represent karta hai.

Kubernetes applications aur automation processes bhi ServiceAccount use kar sakte hain.

Is demo mein hum ServiceAccount ko developer ki identity ke roop mein use karenge.

### Step 1: Create `sa.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-reader
  namespace: rbac-demo
```

### YAML explanation

**apiVersion: v1**

ServiceAccount core Kubernetes API group ka resource hai.

**kind: ServiceAccount**

Kubernetes ko batata hai ki humein ServiceAccount create karna hai.

**metadata.name: pod-reader**

ServiceAccount ka naam.

**metadata.namespace: rbac-demo**

ServiceAccount kis namespace mein create hoga.

### Step 2: Apply manifest

```bash
kubectl apply -f sa.yaml
```

### Step 3: Verify ServiceAccount

```bash
kubectl get serviceaccounts -n rbac-demo
```

Short command:

```bash
kubectl get sa -n rbac-demo
```

Expected:

```text
NAME         SECRETS   AGE
pod-reader   ...       ...
default      ...       ...
```

Modern Kubernetes versions mein ServiceAccount tokens automatically permanent Secret ke roop mein create hona guaranteed nahi hai. Token management alag mechanism se handle hota hai.

**Important:** ServiceAccount create karne se automatically Pods read karne ki permission nahi milti. Permission hum Role aur RoleBinding se denge.

---

## 12. Resource 2: Pod (demo-pod)

Ab hum ek sample Pod create karenge jiske against RBAC permissions test karenge.

### Step 1: Create `pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo-pod
  namespace: rbac-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command:
        - /bin/sh
        - -c
        - sleep 3600
```

### YAML explanation

**apiVersion: v1**

Pod core API group ka resource hai.

**kind: Pod**

Kubernetes ko batata hai ki Pod create karna hai.

**metadata.name: demo-pod**

Pod ka naam.

**metadata.namespace: rbac-demo**

Pod `rbac-demo` namespace mein create hoga.

**spec.containers**

Pod ke andar run hone wale containers ki list.

**image: busybox:1.36**

Lightweight Linux container image.

**command**

Container start hone par command execute hogi.

```bash
/bin/sh -c "sleep 3600"
```

- `/bin/sh` = Shell start karta hai.
- `-c` = Next argument ko shell command ke roop mein execute karta hai.
- `sleep 3600` = 3600 seconds, yani one hour tak process alive rakhta hai.

Agar container immediately exit ho jayega toh Pod testing ke liye available nahi rahega.

### Step 2: Apply Pod manifest

```bash
kubectl apply -f pod.yaml
```

### Step 3: Verify Pod

```bash
kubectl get pods -n rbac-demo
```

Expected:

```text
NAME       READY   STATUS    RESTARTS
demo-pod   1/1     Running   0
```

### Important namespace observation

Agar tum ye command run karoge:

```bash
kubectl get pods
```

Toh default namespace ke Pods show honge.

Hamare Pod ko dekhne ke liye:

```bash
kubectl get pods -n rbac-demo
```

`-n` ka matlab `--namespace` hai.

**Learning:** Kubernetes commands mein namespace specify karna important hai, warna tum wrong namespace mein resources search kar sakte ho.

---

## 13. Resource 3: Role (pod-reader-role)

Ab hum actual permissions define karenge.

Requirement:

| Action | Permission |
|---|---|
| Get Pods | Allowed |
| List Pods | Allowed |
| Watch Pods | Allowed |
| Delete Pods | Not allowed |
| Get Secrets | Not allowed |

### Step 1: Find Role API version

```bash
kubectl api-resources | grep -i roles
```

RBAC resources ka API group:

```text
rbac.authorization.k8s.io/v1
```

Role aur RoleBinding dono isi API group ko use karte hain.

API version memorize karne ke bajaye cluster se verify kar sakte ho.

### Step 2: Create `role.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader-role
  namespace: rbac-demo
rules:
  - apiGroups:
      - ""
    resources:
      - pods
    verbs:
      - get
      - list
      - watch
```

### YAML explanation – Line by Line

**apiVersion**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
```

RBAC resources ka API group aur version.

**kind**

```yaml
kind: Role
```

Hum Role object create kar rahe hain.

**metadata.name**

```yaml
name: pod-reader-role
```

Role ka naam.

**metadata.namespace**

```yaml
namespace: rbac-demo
```

Role ka scope isi namespace tak limited hai.

### rules

Yahan hum permissions define karte hain.

**apiGroups**

```yaml
apiGroups:
  - ""
```

Empty string ka matlab Core API Group.

Pods aur Secrets jaise resources Core API Group mein aate hain.

**resources**

```yaml
resources:
  - pods
```

Permission sirf Pods resource par apply hogi.

**verbs**

```yaml
verbs:
  - get
  - list
  - watch
```

Identity ko ye teen actions allowed honge.

### Role kya allow nahi karega?

Humne `delete` verb define nahi kiya.

Isliye is Role ke through Pod delete karne ki permission nahi milegi.

Humne `secrets` resource define nahi kiya.

Isliye is Role ke through Secrets read karne ki permission nahi milegi.

### Step 3: Apply Role

```bash
kubectl apply -f role.yaml
```

### Step 4: Verify Role

```bash
kubectl get roles -n rbac-demo
```

Detailed information:

```bash
kubectl describe role pod-reader-role -n rbac-demo
```

**Important:** Role sirf permission definition hai. Abhi tak ServiceAccount ko permission nahi mili hai.

---

## 14. Resource 4: RoleBinding (pod-reader-binding)

Ab hum ServiceAccount aur Role ko connect karenge.

RoleBinding ka kaam:

- Identity select karna.
- Role select karna.
- Dono ko connect karna.

### Step 1: Create `rolebinding.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: rbac-demo

subjects:
  - kind: ServiceAccount
    name: pod-reader
    namespace: rbac-demo

roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader-role
```

### YAML explanation – Line by Line

**apiVersion**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
```

RBAC API group ka version.

**kind**

```yaml
kind: RoleBinding
```

Hum RoleBinding create kar rahe hain.

**metadata.name**

```yaml
name: pod-reader-binding
```

RoleBinding ka naam.

**metadata.namespace**

```yaml
namespace: rbac-demo
```

Binding isi namespace mein create hoga.

### subjects

```yaml
subjects:
  - kind: ServiceAccount
    name: pod-reader
    namespace: rbac-demo
```

`subjects` define karta hai ki permission kisko grant karni hai.

**kind: ServiceAccount**

Subject ek ServiceAccount hai.

**name: pod-reader**

ServiceAccount ka exact naam.

**namespace: rbac-demo**

ServiceAccount jis namespace mein present hai.

### roleRef

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader-role
```

`roleRef` batata hai ki kaunsa Role grant karna hai.

- `apiGroup` = RBAC API group.
- `kind` = Role.
- `name` = pod-reader-role.

**Important correction:**

`roleRef.apiGroup` mein sirf:

```yaml
apiGroup: rbac.authorization.k8s.io
```

Likha jayega.

Yahan `/v1` nahi likhna hai, kyunki `apiGroup` field API group name expect karta hai, versioned API path nahi.

### Step 2: Apply RoleBinding

```bash
kubectl apply -f rolebinding.yaml
```

### Step 3: Verify RoleBinding

```bash
kubectl get rolebindings -n rbac-demo
```

Detailed output:

```bash
kubectl describe rolebinding pod-reader-binding -n rbac-demo
```

Ab hamara RBAC setup complete hai.

---

## 15. Complete RBAC Relationship

Ab tak humne ye resources create kiye:

```text
Namespace: rbac-demo
│
├── ServiceAccount
│     └── pod-reader
│
├── Pod
│     └── demo-pod
│
├── Role
│     └── pod-reader-role
│           └── pods: get, list, watch
│
└── RoleBinding
      └── pod-reader-binding
            ├── Subject: pod-reader
            └── RoleRef: pod-reader-role
```

Is relationship ko samajhna RBAC ka sabse important part hai.

- ServiceAccount = Identity.
- Role = Permission definition.
- RoleBinding = Identity aur permission ka connection.
- Pod = Target resource.

Ab humein test karna hai ki permissions correctly apply hui hain ya nahi.

---

## 16. Testing RBAC Using kubectl auth can-i

Kubernetes mein ek useful command hai:

```bash
kubectl auth can-i
```

Ye check karta hai ki current identity ya specified identity kisi action ko perform kar sakti hai ya nahi.

Basic syntax:

```bash
kubectl auth can-i VERB RESOURCE
```

ServiceAccount impersonation ke liye hum `--as` use karenge.

### ServiceAccount identity format

```text
system:serviceaccount:NAMESPACE:SERVICEACCOUNT_NAME
```

Hamare example mein:

```text
system:serviceaccount:rbac-demo:pod-reader
```

Har test mein ye identity use hogi.

### Important: --as ka meaning

`--as` impersonation karta hai.

Matlab administrator Kubernetes API se query karta hai:

> Agar main is ServiceAccount ki identity se request karta, toh kya ye action allowed hota?

Iske liye current administrator identity ke paas impersonation permission honi chahiye.

Minikube ke default administrator context mein normally ye permission available hoti hai.

**Note:** `kubectl auth can-i` permission check karta hai. Ye actual Pod delete ya Secret read nahi karta.

---

## 17. Test 1: Can ServiceAccount List Pods?

Command:

```bash
kubectl auth can-i list pods \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
yes
```

Why?

Kyunki Role mein humne define kiya tha:

```yaml
verbs:
  - get
  - list
  - watch
```

Aur resource:

```yaml
resources:
  - pods
```

Isliye ServiceAccount Pods list kar sakta hai.

---

## 18. Test 2: Can ServiceAccount Get a Pod?

Command:

```bash
kubectl auth can-i get pods \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
yes
```

Why?

Kyunki Role mein `get` verb allowed hai.

---

## 19. Test 3: Can ServiceAccount Watch Pods?

Command:

```bash
kubectl auth can-i watch pods \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
yes
```

Why?

Kyunki Role mein `watch` verb allowed hai.

---

## 20. Test 4: Can ServiceAccount Delete Pods?

Command:

```bash
kubectl auth can-i delete pods \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
no
```

Why?

Kyunki humne Role mein `delete` verb define nahi kiya.

Isliye ServiceAccount Pods delete nahi kar sakta.

**Important:** Kisi resource ko read karne ki permission hone ka matlab ye nahi hai ki usko delete karne ki permission bhi hogi.

---

## 21. Test 5: Can ServiceAccount Read Secrets?

Command:

```bash
kubectl auth can-i get secrets \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
no
```

Why?

Kyunki Role mein humne sirf ye resource define kiya:

```yaml
resources:
  - pods
```

Secrets ka naam resources list mein nahi hai.

Isliye ServiceAccount Secrets read nahi kar sakta.

Secrets mein sensitive information ho sakti hai, jaise:

- Passwords
- API keys
- Tokens
- Credentials

Isi wajah se unnecessary Secret access dena dangerous ho sakta hai.

---

## 22. Test 6: Can ServiceAccount List Pods in Another Namespace?

Ab ek important test karte hain.

Hamari permission `rbac-demo` namespace mein granted hui hai.

Check karte hain ki kya ServiceAccount default namespace mein Pods list kar sakta hai.

Command:

```bash
kubectl auth can-i list pods \
  -n default \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

Expected:

```text
no
```

Why?

Kyunki hamara RoleBinding `rbac-demo` namespace mein create hua hai.

Us binding se granted permissions default namespace par apply nahi hongi.

**Ye RBAC ka ek important practical concept hai: RoleBinding namespace-scoped hota hai.**

---

## 23. All Permission Tests – Quick Reference

| Test | Expected result | Reason |
|---|---|---|
| List Pods in rbac-demo | yes | `list` allowed |
| Get Pods in rbac-demo | yes | `get` allowed |
| Watch Pods in rbac-demo | yes | `watch` allowed |
| Delete Pods in rbac-demo | no | `delete` not allowed |
| Get Secrets in rbac-demo | no | Secrets not included |
| List Pods in default | no | Binding scope limited |

Ek saath manually test karne ke liye:

```bash
# Allowed
kubectl auth can-i list pods -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

kubectl auth can-i get pods -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

kubectl auth can-i watch pods -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

# Not allowed
kubectl auth can-i delete pods -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

kubectl auth can-i get secrets -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

kubectl auth can-i list pods -n default \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

---

## 24. Important RBAC Security Concepts

### 24.1 Principle of Least Privilege

Kisi identity ko sirf utni hi permissions deni chahiye jitni uske kaam ke liye required hain.

Example:

Developer ko Pods inspect karne hain.

Toh usko:
- `get`
- `list`
- `watch`

Permissions do.

Usko unnecessary:
- `delete`
- `create`
- `update`
- `secrets get`

Permissions mat do.

Is principle ko **Principle of Least Privilege** kehte hain.

### 24.2 Role does not grant permission by itself

Role sirf permission define karta hai.

RoleBinding ke bina woh permission kisi identity ko assign nahi hoti.

### 24.3 RoleBinding namespace-scoped hota hai

RoleBinding jis namespace mein create hota hai, uske through granted permissions usi namespace mein apply hoti hain.

### 24.4 ClusterRole can be reused

Same ClusterRole ko multiple namespaces mein RoleBinding ke through reuse kiya ja sakta hai.

### 24.5 ClusterRoleBinding grants cluster-wide access

ClusterRoleBinding se granted permissions cluster-wide scope mein apply ho sakti hain.

### 24.6 RBAC permissions are additive

Kubernetes RBAC mein normal allow-based authorization hota hai.

Ek Role permission grant karta hai, toh doosra Role us permission ko explicitly deny nahi karta.

Agar kisi identity ko multiple bindings se permissions mil rahi hain, toh un permissions ka combined effect hota hai.

Isliye ek RoleBinding se `delete` deny kar dene ka concept nahi hai. Agar kisi doosre binding se `delete` permission mil gayi, toh identity delete kar sakti hai.

---

## 25. Common Errors and Troubleshooting

### Error 1: Pods not visible

Command:

```bash
kubectl get pods
```

Output:

```text
No resources found
```

Reason:

Pod kisi doosre namespace mein create hua hai.

Solution:

```bash
kubectl get pods -n rbac-demo
```

### Error 2: Role manifest apply failure

Incorrect:

```yaml
rules:
  - apiGroups:
      - ""
    resource:
      - pods
```

Correct:

```yaml
rules:
  - apiGroups:
      - ""
    resources:
      - pods
```

Field ka naam `resources` hai, `resource` nahi.

### Error 3: RoleBinding API version missing

RoleBinding manifest mein API version define karna mandatory hai.

Correct:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
```

### Error 4: Incorrect roleRef apiGroup

Incorrect:

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io/v1
```

Correct:

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io
```

`roleRef.apiGroup` mein version include nahi hota.

### Error 5: ServiceAccount not found

Check:

```bash
kubectl get sa -n rbac-demo
```

Ensure:
- ServiceAccount name correct ho.
- ServiceAccount namespace correct ho.
- RoleBinding subject mein exact same name ho.

### Error 6: Permission expected yes but getting no

Check:

```bash
kubectl describe role pod-reader-role -n rbac-demo
```

```bash
kubectl describe rolebinding pod-reader-binding -n rbac-demo
```

Verify:
- Correct Role reference.
- Correct ServiceAccount.
- Correct namespace.
- Correct API group.
- Required verb present hai ya nahi.

### Error 7: Impersonation forbidden

Agar `--as` use karne par impersonation forbidden error aaye, toh current kubectl identity ke paas impersonate permission nahi hai.

Administrator context ya appropriately authorized identity se test karo.

---

## 26. Useful Kubernetes RBAC Commands

```bash
# Check available API resources
kubectl api-resources | grep -i role

# Get namespaces
kubectl get ns

# Get ServiceAccounts
kubectl get sa -n rbac-demo

# Get Roles
kubectl get roles -n rbac-demo

# Get RoleBindings
kubectl get rolebindings -n rbac-demo

# Describe Role
kubectl describe role pod-reader-role -n rbac-demo

# Describe RoleBinding
kubectl describe rolebinding pod-reader-binding -n rbac-demo

# Check permission
kubectl auth can-i list pods -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader

# Check all permissions for an identity
kubectl auth can-i --list -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

---

## 27. Practical Checklist

- [ ] Minikube `rbac-demo` profile create kiya.
- [ ] kubectl context switch kiya.
- [ ] Cluster node verify kiya.
- [ ] `rbac-demo` namespace create kiya.
- [ ] `pod-reader` ServiceAccount create kiya.
- [ ] `demo-pod` create kiya.
- [ ] `pod-reader-role` create kiya.
- [ ] Role mein `get`, `list`, `watch` define kiya.
- [ ] `pod-reader-binding` create kiya.
- [ ] ServiceAccount ko Role ke saath connect kiya.
- [ ] Pods list permission verify ki.
- [ ] Pods get permission verify ki.
- [ ] Pods watch permission verify ki.
- [ ] Pods delete permission denied verify ki.
- [ ] Secrets read permission denied verify ki.
- [ ] Default namespace mein access denied verify ki.

### Cleanup

Demo resources remove karne ke liye:

```bash
kubectl delete namespace rbac-demo
```

Namespace delete karne se uske andar ke resources bhi delete ho jayenge.

Agar complete Minikube profile remove karna hai:

```bash
minikube delete --profile rbac-demo
```

**Warning:** Ye command `rbac-demo` Minikube cluster aur uske associated data ko permanently delete kar dega.

---

## 28. Interview Questions and Answers

### Q1. What is RBAC in Kubernetes?

RBAC stands for Role-Based Access Control. It is a Kubernetes authorization mechanism used to control which users, groups, or ServiceAccounts can perform specific actions on Kubernetes resources.

### Q2. What is the difference between Role and RoleBinding?

A Role defines permissions within a namespace, whereas a RoleBinding assigns those permissions to a user, group, or ServiceAccount within that namespace.

### Q3. Does creating a Role automatically grant permissions?

No. A Role only defines permissions. A RoleBinding is required to associate those permissions with an identity.

### Q4. What is the difference between Role and ClusterRole?

Role defines permissions within a specific namespace.

ClusterRole defines reusable permissions that can apply to cluster-scoped resources or namespaced resources.

### Q5. What is the difference between RoleBinding and ClusterRoleBinding?

RoleBinding grants permissions within a specific namespace.

ClusterRoleBinding grants permissions across the cluster according to the referenced ClusterRole.

### Q6. Can a RoleBinding reference a ClusterRole?

Yes. A RoleBinding can reference a ClusterRole. However, the permissions granted through that RoleBinding remain limited to the RoleBinding's namespace.

### Q7. What are verbs in Kubernetes RBAC?

Verbs define the actions an identity can perform on a resource.

Examples include get, list, watch, create, update, patch, and delete.

### Q8. What does an empty apiGroups value mean?

An empty string represents the core Kubernetes API group, which includes resources such as Pods, Services, and Secrets.

### Q9. Why should we use ServiceAccounts?

ServiceAccounts provide identities for applications, Pods, and automation running inside Kubernetes.

They can receive permissions through RoleBindings or ClusterRoleBindings.

### Q10. How can we test RBAC permissions?

We can use:

```bash
kubectl auth can-i list pods \
  -n rbac-demo \
  --as=system:serviceaccount:rbac-demo:pod-reader
```

This checks whether the specified identity is authorized to perform the requested action.

### Q11. What is the Principle of Least Privilege?

It means granting an identity only the minimum permissions required to perform its task.

### Q12. Can RBAC explicitly deny a permission?

Kubernetes RBAC is allow-based. It does not provide explicit deny rules. Permissions from applicable bindings are additive.

### Q13. Can a ServiceAccount access resources in another namespace?

It can, if it receives appropriate permissions through a binding that grants access in that namespace or through a ClusterRoleBinding with suitable permissions.

### Q14. Does RoleBinding always reference a Role?

No. It can reference either a Role or a ClusterRole.

### Q15. What happens if multiple Roles grant permissions to the same identity?

Their allowed permissions are combined. Kubernetes RBAC permissions are additive.

---

## 29. RBAC Cheat Sheet

| Term | Remember |
|---|---|
| RBAC | Role-Based Access Control |
| Role | Namespace-level permission definition |
| RoleBinding | Grants Role/ClusterRole permissions within one namespace |
| ClusterRole | Reusable permissions; can include cluster-scoped resources |
| ClusterRoleBinding | Grants ClusterRole permissions cluster-wide |
| ServiceAccount | Identity for workloads |
| Subjects | Who receives permission |
| roleRef | Which Role/ClusterRole is granted |
| apiGroups | API group of the resource |
| resources | Target Kubernetes resources |
| verbs | Allowed operations |
| `kubectl auth can-i` | Check authorization |
| Least Privilege | Give only required permissions |

---

## 30. Final Mental Model

RBAC ko hamesha is simple model se yaad rakhna:

```text
                 IDENTITY
              ServiceAccount
                    |
                    |
                    v
               RoleBinding
                    |
                    |
                    v
                   Role
                    |
                    |
                    v
             PERMISSIONS
              get / list
                 watch
                    |
                    |
                    v
               Kubernetes
                Resources
                  Pods
```

- ServiceAccount = Kaun?
- Role = Kya allowed hai?
- RoleBinding = Permission kisko assign hui?
- Namespace = Permission kahan apply hogi?
- Verbs = Kaunse actions allowed hain?

Aur cluster-wide access ke liye:

```text
ClusterRole + ClusterRoleBinding
```

**Golden Rule:**

RBAC mein kisi ko unnecessary admin access dene ke bajaye uske required task ke according minimum permissions grant karo.

---

## 31. Next Topic: Kubernetes ServiceAccounts – Deep Dive

RBAC practical mein humne ServiceAccount ko identity ke roop mein use kiya.

Ab next topic mein detail se samjhenge:

1. ServiceAccount kya hai?
2. Default ServiceAccount kya hota hai?
3. Pod ke saath ServiceAccount kaise associate hota hai?
4. Pod ServiceAccount ki identity kaise use karta hai?
5. ServiceAccount tokens kya hote hain?
6. Token projection aur modern Kubernetes token handling.
7. Pod ko specific ServiceAccount assign kaise karte hain?
8. ServiceAccount aur RBAC ka real-world relationship.

**Current topic completed: Kubernetes RBAC – Role, RoleBinding, ClusterRole and ClusterRoleBinding.**
