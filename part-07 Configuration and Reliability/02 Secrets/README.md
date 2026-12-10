# Kubernetes Secrets

## 1. Introduction to Kubernetes Secrets

Previous topic mein humne **ConfigMaps** padha tha. ConfigMap ka use hum application ki non-sensitive configuration store karne ke liye karte hain.

Examples:
- Application environment (`dev`, `test`, `production`)
- Application name
- Database hostname
- Logging level
- Application port

Lekin application ko kuch sensitive information bhi chahiye hoti hai, jaise:

- Database username
- Database password
- API keys / API tokens
- SSH private keys
- TLS certificates
- Private registry credentials

In sensitive values ko store aur manage karne ke liye Kubernetes **Secrets** provide karta hai.

### What is a Kubernetes Secret?

Kubernetes Secret ek API object hai jo sensitive information ko store karne aur Pods ke andar securely provide karne ke liye use hota hai.

Iska main purpose hai credentials ko application code aur container image se separate rakhna.

**Important:** Kubernetes Secret automatically complete security provide nahi karta. Secret mein stored values normally Base64 encoded hoti hain, encrypted nahi.

Encoding aur encryption alag concepts hain:

| Encoding | Encryption |
|---|---|
| Data ka representation change karta hai | Data ko cryptographically protect karta hai |
| Base64 easily decode ho sakta hai | Decryption ke liye appropriate key chahiye |
| Security mechanism nahi hai | Confidentiality provide karta hai |
| Kubernetes Secret mein Base64 representation use hota hai | Encryption at rest separately configure ki ja sakti hai |

---

## 2. What Problem Do Kubernetes Secrets Solve?

Suppose humari application ko MySQL database se connect karna hai.

Database connection ke liye application ko generally ye credentials chahiye:

```properties
spring.datasource.username=admin
spring.datasource.password=MyPassword123
```

Ab question hai ki credentials application ko kaise provide karein?

### Option 1: Credentials directly application code mein rakhna

```java
String username = "admin";
String password = "MyPassword123";
```

**Problem:**
- Credentials source code ka part ban jaate hain.
- Git repository mein accidentally commit ho sakte hain.
- Code access karne wala developer credentials bhi dekh sakta hai.
- Password change karne ke liye code modify karna padega.

<badge color="danger">Not recommended</badge>

### Option 2: Credentials container image mein store karna

Docker image build karte waqt credentials include kar dena.

**Problem:**
- Credentials image ke andar permanently include ho sakte hain.
- Image multiple environments mein share ho sakti hai.
- Password rotate karne ke liye image rebuild karni pad sakti hai.
- Image registry access karne wale logon ke liye exposure ka risk hota hai.

<badge color="danger">Not recommended</badge>

### Option 3: Credentials Pod manifest mein directly rakhna

```yaml
env:
  - name: DB_PASSWORD
    value: "MyPassword123"
```

**Problem:**
- Actual password manifest mein visible hai.
- YAML file Git mein commit ho sakti hai.
- Logs, code reviews aur deployment pipelines mein credentials expose ho sakte hain.

<badge color="danger">Avoid hardcoding credentials</badge>

### Option 4: Kubernetes Secret use karna

Credentials ko separate Secret object mein store karo aur Pod ko us Secret ka reference provide karo.

```text
                Kubernetes Cluster
                        
                 ┌──────────────┐
                 │   Secret     │
                 │              │
                 │ DB_USERNAME  │
                 │ DB_PASSWORD  │
                 └──────┬───────┘
                        │
                  Secret Reference
                        │
                 ┌──────▼───────┐
                 │     Pod      │
                 │              │
                 │ Application  │
                 │  Container   │
                 └──────────────┘
```

Benefits:
- Credentials application code ka part nahi bante.
- Credentials container image mein bake nahi karne padte.
- Same Secret ko multiple Pods reference kar sakte hain.
- Credentials ko centrally manage kiya ja sakta hai.

**Important:** Secret use karne ka matlab ye nahi hai ki credentials automatically protected ho gaye. Access control aur encryption bhi configure karni hoti hai.

### House Key Analogy

Imagine karo tumhare ghar mein ek important key hai.

- House = Application
- House key = Sensitive credential
- Dedicated key storage = Kubernetes Secret

Application ko key ki zarurat hai, lekin key ko application ke code ya image mein permanently rakhne ki zarurat nahi.

Kubernetes Secret isi separation ko enable karta hai.

---

## 3. ConfigMap vs Secret

Dono Kubernetes API objects hain aur dono ka purpose application configuration ko application image se separate rakhna hai.

Fundamental difference stored information ki sensitivity ka hai.

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive information |
| Examples | App name, environment, log level | Password, API token, SSH key |
| Typical data representation | Plain text strings | Base64 representation in `data` |
| Encryption | Automatically encrypted nahi | Automatically encrypted nahi; encryption at rest configure karni hoti hai |
| Pod consumption | Env variables / Volume | Env variables / Volume |
| Size limit | 1 MiB | 1 MiB |
| Namespace scoped | Yes | Yes |
| Immutable support | Yes | Yes |

### ConfigMap mein kya store karenge?

```yaml
data:
  APP_ENV: "production"
  APP_NAME: "order-service"
  LOG_LEVEL: "INFO"
```

### Secret mein kya store karenge?

```yaml
stringData:
  DB_USERNAME: "admin"
  DB_PASSWORD: "MyPassword123"
  API_TOKEN: "my-sensitive-token"
```

**Golden Rule:**

- Non-sensitive configuration → ConfigMap
- Sensitive credentials → Secret

---

## 4. Base64 Encoding vs Encryption

Ye Kubernetes Secrets ka sabse important security concept hai.

Kubernetes Secret ke `data` field mein values Base64 encoded representation mein hoti hain.

Suppose original password hai:

```text
admin
```

Base64 encoding ke baad:

```text
YWRtaW4=
```

Ye encrypted password nahi hai.

Koi bhi person Base64 decode karke original value recover kar sakta hai.

### Linux command se Base64 encoding

```bash
# Encode a text value into Base64
echo -n "admin" | base64
```

Output:

```text
YWRtaW4=
```

### Base64 decoding

```bash
# Decode Base64 value into original text
echo -n "YWRtaW4=" | base64 --decode
```

Output:

```text
admin
```

### Encoding aur Encryption mein difference

```text
Original Password
       |
       v
  Base64 Encoding
       |
       v
Encoded Representation
       |
       v
  Base64 Decoding
       |
       v
Original Password
```

Base64 mein koi secret encryption key required nahi hoti.

Encryption mein cryptographic algorithm aur key ka use hota hai.

**Production Security Note:**

Kubernetes Secret ko production mein use karte waqt:
1. Encryption at rest enable karo.
2. RBAC ke through access restrict karo.
3. Least privilege principle follow karo.
4. Secret values Git mein commit mat karo.
5. External Secret Manager consider karo, jaise HashiCorp Vault ya cloud provider secret management service.
6. Secret access aur rotation audit karo.

---

## 5. Creating Your First Kubernetes Secret

Ab hum ek practical example implement karenge.

Scenario:

Humari application ko MySQL database se connect karna hai. Iske liye hum username aur password ko Kubernetes Secret mein store karenge.

Secret ka naam:

```text
db-credentials
```

Secret ke andar do keys hongi:

```text
username
password
```

### Step 1: Create YAML file

```bash
# Create a Secret manifest file
vim db-secrets.yaml
```

### Step 2: Define Secret manifest

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: db-credentials

type: Opaque

stringData:
  username: "admin"
  password: "MyPassword123"
```

### Step 3: Apply the manifest

```bash
kubectl apply -f db-secrets.yaml
```

Expected output:

```text
secret/db-credentials created
```

### Understanding YAML fields

**1. apiVersion**

```yaml
apiVersion: v1
```

Secret Kubernetes core API group ka part hai, isliye API version `v1` use hota hai.

**2. kind**

```yaml
kind: Secret
```

Kubernetes ko batata hai ki hum Secret resource create karna chahte hain.

**3. metadata**

```yaml
metadata:
  name: db-credentials
```

Secret ka name define karta hai.

**4. type**

```yaml
type: Opaque
```

Secret ka type define karta hai.

`Opaque` general-purpose Secret type hai. Iska use arbitrary user-defined key-value credentials store karne ke liye hota hai.

**5. stringData**

```yaml
stringData:
  username: "admin"
  password: "MyPassword123"
```

`stringData` ki help se hum normal readable strings provide kar sakte hain.

Kubernetes internally in values ko `data` representation mein convert karke store karta hai.

Humein manually Base64 encoding karne ki zarurat nahi hai.

### Important: stringData vs data

| `stringData` | `data` |
|---|---|
| Normal plain text values accept karta hai | Base64 encoded values expect karta hai |
| Readable manifest | Encoded representation |
| Kubernetes internally convert karta hai | Values already encoded honi chahiye |

Example using `data`:

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: db-credentials

type: Opaque

data:
  username: YWRtaW4=
  password: TXlQYXNzd29yZDEyMw==
```

Dono manifests equivalent Secret values represent kar sakte hain.

**Note:** `stringData` convenience field hai. Kubernetes API ise write input ke liye use karta hai; retrieved object mein values generally `data` ke andar dikhengi.

---

## 6. Inspecting and Verifying a Secret

Secret create karne ke baad humein verify karna hai ki resource successfully create hua ya nahi.

### List all Secrets

```bash
kubectl get secrets
```

Example output:

```text
NAME            TYPE     DATA   AGE
db-credentials  Opaque   2      10s
```

Output ka meaning:

- `NAME`: Secret ka naam.
- `TYPE`: Secret type.
- `DATA`: Secret mein kitni keys hain.
- `AGE`: Secret kitna purana hai.

Yahan `DATA = 2` ka matlab hai Secret mein do keys hain.

### Describe Secret

```bash
kubectl describe secret db-credentials
```

Example output:

```text
Name:         db-credentials
Namespace:    default
Type:         Opaque

Data
====
password:  14 bytes
username:  5 bytes
```

Notice karo:

- Secret ka name visible hai.
- Secret ka type visible hai.
- Keys ke names visible hain.
- Actual values display nahi hoti.
- Value ki byte length show hoti hai.

Ye `describe` output ka behavior hai. Iska matlab ye nahi hai ki Secret values inaccessible ya encrypted hain.

### Get complete Secret YAML

```bash
kubectl get secret db-credentials -o yaml
```

Example output:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  password: TXlQYXNzd29yZDEyMw==
  username: YWRtaW4=
```

Ab values Base64 encoded form mein visible hain.

**Important:** `kubectl get secret -o yaml` bhi sensitive information expose kar sakta hai. Production terminal, CI/CD logs aur shared screens par ise casually execute mat karna.

---

## 7. Decoding Kubernetes Secrets

Kubernetes Secret ke `data` field mein stored Base64 values ko decode kiya ja sakta hai.

### Decode username

```bash
kubectl get secret db-credentials \
  -o jsonpath='{.data.username}' | base64 --decode
```

Output:

```text
admin
```

### Decode password

```bash
kubectl get secret db-credentials \
  -o jsonpath='{.data.password}' | base64 --decode
```

Output:

```text
MyPassword123
```

### Understanding the command

Command ko parts mein samjho:

**1. Get Secret**

```bash
kubectl get secret db-credentials
```

Cluster se Secret retrieve karta hai.

**2. Output JSONPath**

```bash
-o jsonpath='{.data.password}'
```

Secret object ke andar `data.password` field select karta hai.

**3. Pipe**

```bash
|
```

Previous command ka output next command ko pass karta hai.

**4. Base64 decode**

```bash
base64 --decode
```

Encoded value ko original text mein convert karta hai.

### JSONPath ka meaning

```text
.data.username
```

- `data` = Secret object ka data field.
- `username` = Data ke andar specific key.

Similarly:

```text
.data.password
```

Password key ko reference karta hai.

**Security Warning:** Ye commands actual credentials terminal output mein print karti hain. Production environments mein unnecessary decoding aur logging avoid karo.

---

## 8. Kubernetes Secret Types Explained

Kubernetes different use cases ke liye built-in Secret types provide karta hai.

### 1. Opaque

```yaml
type: Opaque
```

<badge color="success">General purpose</badge>

Use case:
- Database username/password
- API tokens
- Application credentials
- Arbitrary user-defined key-value data

Ye default general-purpose Secret type hai.

### 2. kubernetes.io/dockerconfigjson

```yaml
type: kubernetes.io/dockerconfigjson
```

Use case:

Private container registry se Docker image pull karne ke liye authentication credentials store karna.

Example:
- Private Docker registry
- Private container image repository

Pod mein `imagePullSecrets` ke through reference kiya ja sakta hai.

### 3. kubernetes.io/basic-auth

```yaml
type: kubernetes.io/basic-auth
```

Use case:

HTTP Basic Authentication credentials store karne ke liye.

Common keys:
- `username`
- `password`

### 4. kubernetes.io/ssh-auth

```yaml
type: kubernetes.io/ssh-auth
```

Use case:

SSH authentication ke liye private key store karna.

Common key:
- `ssh-privatekey`

### 5. kubernetes.io/tls

```yaml
type: kubernetes.io/tls
```

Use case:

TLS certificate aur private key store karna.

Common keys:
- `tls.crt`
- `tls.key`

Example: HTTPS enable karne ke liye Ingress TLS configuration mein use ho sakta hai.

### 6. kubernetes.io/service-account-token

```yaml
type: kubernetes.io/service-account-token
```

Use case:

Service Account authentication token se associated Secret type.

**Important:** Modern Kubernetes mein manually long-lived Service Account token Secrets create karna generally recommended nahi hai. Short-lived tokens ke liye TokenRequest API aur projected Service Account tokens prefer kiye jaate hain.

### 7. bootstrap.kubernetes.io/token

Use case:

Kubernetes cluster bootstrapping ke time bootstrap token information store karna.

### Older Docker Secret type

```text
kubernetes.io/dockercfg
```

Ye older Docker registry authentication format ke liye tha. Modern use cases mein `kubernetes.io/dockerconfigjson` prefer kiya jata hai.

### Quick Comparison

| Secret Type | Purpose |
|---|---|
| Opaque | General application credentials |
| dockerconfigjson | Private registry authentication |
| basic-auth | HTTP Basic Authentication |
| ssh-auth | SSH private key |
| tls | TLS certificate and key |
| service-account-token | Service Account token |
| bootstrap token | Cluster bootstrapping |

---

## 9. Using Secrets as Environment Variables – secretKeyRef

Ab tak humne Secret create aur inspect karna seekha.

Ab question hai:

**Application container Secret ke andar stored credentials ko consume kaise karega?**

Ek approach hai Secret values ko environment variables ke through inject karna.

### Step 1: Create Pod manifest

```bash
vim secret-env-pod.yaml
```

### Step 2: Define Pod YAML

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secret-env-pod

spec:
  containers:
    - name: app
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

### Step 3: Apply Pod

```bash
kubectl apply -f secret-env-pod.yaml
```

### Understanding the important fields

**1. env**

```yaml
env:
```

Container ke andar environment variables define karta hai.

**2. name**

```yaml
- name: DB_USERNAME
```

Container ke andar environment variable ka naam define karta hai.

**3. valueFrom**

```yaml
valueFrom:
```

Kubernetes ko batata hai ki value directly manifest se nahi, kisi doosre Kubernetes object se leni hai.

**4. secretKeyRef**

```yaml
secretKeyRef:
```

Secret object ko reference karta hai.

**5. name**

```yaml
name: db-credentials
```

Kis Secret se value leni hai, uska naam.

**6. key**

```yaml
key: username
```

Secret ke andar kis key ki value chahiye.

### Complete flow

```text
Secret: db-credentials
        |
        | secretKeyRef
        |
        ├── username ──────> DB_USERNAME
        |
        └── password ──────> DB_PASSWORD
                                  |
                                  v
                            Application
                              Container
```

Notice karo:

Secret mein key ka naam `username` hai, lekin container ke environment variable ka naam `DB_USERNAME` hai.

Hum environment variable ka naam independently define kar sakte hain.

### Step 4: Verify Pod

```bash
kubectl get pods
```

### Step 5: Verify environment variables

```bash
kubectl exec secret-env-pod -- \
  sh -c 'printenv | grep -E "DB_USERNAME|DB_PASSWORD"'
```

Is command se injected environment variables verify ho jayenge.

**Production warning:** Is command se actual credentials terminal mein print honge. Real production secrets ke saath aisa casually mat karna.

### Important: optional field

Agar Secret ya key missing hone par Pod ko start hone se rokna nahi hai, toh optional reference use kar sakte hain:

```yaml
valueFrom:
  secretKeyRef:
    name: db-credentials
    key: username
    optional: true
```

Default behavior `optional: false` hai.

---

## 10. Importing All Secret Keys Using envFrom

Previous section mein humne individual keys ko `secretKeyRef` se inject kiya.

Lekin agar Secret mein multiple keys hain aur humein sabhi keys ko ek saath environment variables ke roop mein import karna hai, toh `envFrom` use kar sakte hain.

### Pod manifest

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secret-envfrom-pod

spec:
  containers:
    - name: application
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      envFrom:
        - secretRef:
            name: db-credentials
```

### Understanding envFrom

```yaml
envFrom:
  - secretRef:
      name: db-credentials
```

Iska meaning:

- `envFrom` = Multiple environment variables import karo.
- `secretRef` = Secret object ko reference karo.
- `name` = Secret ka naam.

Kubernetes Secret ki keys ko environment variable names ke roop mein use karta hai.

Example:

```text
Secret Keys             Container Environment Variables

username       --->     username
password       --->     password
```

Yahan environment variables ke names `DB_USERNAME` aur `DB_PASSWORD` nahi honge.

Ye names tabhi milenge jab Secret ke keys bhi wahi hon ya `prefix` use kiya jaye.

### Optional prefix

```yaml
envFrom:
  - prefix: DB_
    secretRef:
      name: db-credentials
```

Isse variables ke names prefix ke saath import honge:

```text
username  ---> DB_username
password  ---> DB_password
```

Environment variable names ke liye valid keys use karna important hai.

### Verify

```bash
kubectl apply -f secret-envfrom-pod.yaml

kubectl get pods
```

Environment variable names verify karne ke liye:

```bash
kubectl exec secret-envfrom-pod -- \
  sh -c 'printenv | grep -E "username|password"'
```

Again, actual credential values production mein print mat karna.

### secretKeyRef vs envFrom

| Feature | secretKeyRef | envFrom |
|---|---|---|
| Purpose | Individual key import | All keys import |
| Control | Selected keys | Entire Secret |
| Environment variable name | Custom define kar sakte hain | Secret key name |
| Flexibility | More selective | Convenient |
| Use case | Specific credentials | Entire configuration set |

**Architect's Perspective:** Production applications mein individual `secretKeyRef` useful hota hai jab application ko sirf selected credentials ki zarurat ho. Isse unnecessary environment variables expose nahi hote.

---

## 11. Mounting Secrets as Files – Secret Volume

Environment variables ke alawa Kubernetes Secrets ko files ke form mein bhi container ke andar mount kar sakta hai.

Kuch applications credentials ko environment variable ke bajaye files se read karti hain.

Examples:
- TLS certificate files
- SSH private key files
- Database credential files
- Application authentication files

### Step 1: Create Pod manifest

```bash
vim secret-volume-pod.yaml
```

### Step 2: Define Pod YAML

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: secret-volume-pod

spec:
  containers:
    - name: application
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      volumeMounts:
        - name: secret-volume
          mountPath: /etc/credentials
          readOnly: true

  volumes:
    - name: secret-volume
      secret:
        secretName: db-credentials
```

### Understanding the YAML

Is example mein do important sections hain:

1. `volumes`
2. `volumeMounts`

### A. volumes

```yaml
volumes:
  - name: secret-volume
    secret:
      secretName: db-credentials
```

Yahan hum Pod ke liye volume define kar rahe hain.

- `name`: Volume ka logical name.
- `secret`: Batata hai ki volume ka source Secret hai.
- `secretName`: Actual Kubernetes Secret ka naam.

Yahan `db-credentials` Secret volume ka source hai.

### B. volumeMounts

```yaml
volumeMounts:
  - name: secret-volume
    mountPath: /etc/credentials
    readOnly: true
```

Ye define karta hai ki volume container ke andar kahan mount hoga.

- `name`: Volume ka name, jo `volumes` mein defined name se match hona chahiye.
- `mountPath`: Container ke andar directory.
- `readOnly`: Container is mounted Secret ko modify nahi kar sakta.

**Important YAML placement:**

- `volumeMounts` container ke andar hota hai.
- `volumes` Pod ke `spec` ke andar hota hai, containers ke parallel.

### Step 3: Apply Pod

```bash
kubectl apply -f secret-volume-pod.yaml
```

### How Secret volume works

Secret mein do keys hain:

```text
username
password
```

Jab Secret volume `/etc/credentials` par mount hota hai, Kubernetes har key ko ek file ke roop mein expose karta hai.

```text
Container Filesystem

/etc/credentials/
        |
        ├── username
        |
        └── password
```

File names Secret ki keys ke names se bante hain.

### Step 4: Verify files

```bash
kubectl exec secret-volume-pod -- \
  ls -l /etc/credentials
```

Expected files:

```text
username
password
```

### Step 5: Read username file

```bash
kubectl exec secret-volume-pod -- \
  cat /etc/credentials/username
```

### Step 6: Read password file

```bash
kubectl exec secret-volume-pod -- \
  cat /etc/credentials/password
```

**Security warning:** Ye commands actual credentials print karengi. Production mein secret content terminal ya CI/CD output mein expose mat karo.

### Important points

- Har Secret key ek file ban sakti hai.
- File ka name Secret key ke name se match karta hai.
- Volume `readOnly` mount kiya ja sakta hai.
- Ek Secret ko multiple Pods reference kar sakte hain.
- Secret volume read-only hota hai.
- Secret volume container ke filesystem mein Secret content expose karta hai, lekin application ko khud file read karni hoti hai.

---

## 12. Secret Volumes Use tmpfs (RAM)

Kubernetes Secret volumes ke saath ek important Linux security detail associated hai.

Linux nodes par Secret volumes generally `tmpfs` filesystem ke through expose hote hain.

`tmpfs` ek temporary filesystem hai jo memory-based hota hai.

Iska matlab mounted Secret files normal persistent disk filesystem par store nahi hoti.

### Verify tmpfs

```bash
kubectl exec secret-volume-pod -- \
  df -hT /etc/credentials
```

Output mein filesystem type `tmpfs` dikh sakta hai.

Example:

```text
Filesystem  Type   Size  Used  Avail  Mounted on
tmpfs       tmpfs  ...   ...   ...    /etc/credentials
```

### tmpfs ka benefit

- Secret volume files normal persistent filesystem par store nahi hoti.
- Temporary memory-backed filesystem use hota hai.
- Pod ke lifecycle ke saath mounted Secret data ka lifecycle associated hota hai.

### Important clarification

`tmpfs` ka matlab ye nahi hai ki Secret completely secure ho gaya.

Secret phir bhi:
- Kubernetes API ke through accessible ho sakta hai.
- Node memory mein present hota hai.
- Authorized processes ke through read ho sakta hai.
- Application logs ya debugging output se leak ho sakta hai.

Isliye RBAC, encryption at rest aur least privilege ab bhi required hain.

---

## 13. Updating Secrets – Environment Variables vs Mounted Files

Ab ek important practical scenario consider karte hain.

Suppose organization ki password rotation policy hai.

Database password periodically change hota hai.

Question:

**Agar hum Kubernetes Secret update kar dein, toh kya existing Pods automatically new password consume karenge?**

Answer depend karta hai ki Secret consume kaise ho raha hai.

### Scenario 1: Secret consumed as Environment Variable

Suppose Pod Secret ko environment variable ke through consume kar raha hai.

Initial Secret:

```yaml
stringData:
  username: "admin"
  password: "OldPassword123"
```

Pod create hua aur container start ho gaya.

Ab Secret update karte hain:

```yaml
stringData:
  username: "admin"
  password: "NewPassword456"
```

Apply:

```bash
kubectl apply -f db-secrets.yaml
```

Secret update ho jayega.

Lekin existing container ke environment variable mein old password hi rahega.

**Why?**

Environment variables container creation ke time inject hote hain. Existing process ke environment variables automatically update nahi hote.

### New value consume karne ke liye

Deployment use kar rahe ho:

```bash
kubectl rollout restart deployment/<deployment-name>
```

Ye Deployment ke Pods ko recreate karne ka rollout trigger karta hai.

Standalone Pod use kar rahe ho:

```bash
kubectl delete pod secret-env-pod

kubectl apply -f secret-env-pod.yaml
```

Naya Pod latest Secret value consume karega.

### Scenario 2: Secret consumed as Mounted Volume

Agar Secret normal volume ke through mount hai, toh Kubernetes eventually mounted files ko update karta hai.

Example:

```text
Secret Updated
      |
      v
Kubernetes Kubelet
      |
      v
Mounted Secret Files Updated
      |
      v
Application Reads New Value
```

Yahan existing Pod ko recreate karna generally necessary nahi hai.

Lekin ek important condition hai:

**Application ko updated file dobara read karni hogi.**

Agar application startup par hi file read karti hai aur value memory mein cache kar leti hai, toh file update hone ke baad bhi application old value use kar sakti hai.

Application ko file reload mechanism implement karna hoga ya restart karna hoga.

### Comparison

| Behavior | Environment Variable | Mounted Secret Volume |
|---|---|---|
| Initial value | Container startup par | Volume mount ke through |
| Secret update | Existing env var change nahi hota | Mounted files eventually update hoti hain |
| Pod restart | New env value ke liye required | File update ke liye generally required nahi |
| Application reload | New container/process required | Application ko file reread karni hogi |
| `subPath` behavior | Not applicable | Automatic updates nahi milte |

### Important: subPath limitation

Agar Secret volume ko `subPath` ke through mount kiya gaya hai, toh automatic Secret updates us mount par reflect nahi hote.

Example:

```yaml
volumeMounts:
  - name: secret-volume
    mountPath: /etc/credentials/password
    subPath: password
```

Is case mein Secret update hone par mounted file automatically refresh nahi hogi.

**Interview point:** Normal Secret volume eventually update hota hai, lekin `subPath` mount automatic updates receive nahi karta.

---

## 14. Kubernetes Secret Security – RBAC and Least Privilege

Secret ek sensitive Kubernetes object hai.

Isliye sirf Secret create karna sufficient nahi hai.

Humein ye bhi control karna hoga ki kaun Secret read, list, update ya delete kar sakta hai.

Iske liye Kubernetes **RBAC (Role-Based Access Control)** provide karta hai.

### What is RBAC?

RBAC ek authorization mechanism hai jo decide karta hai ki particular user ya Service Account Kubernetes resources par kya actions perform kar sakta hai.

Example:

Suppose cluster mein three teams hain:

```text
Developer
DevOps Engineer
Application Service Account
```

Har person ya identity ko same permissions dena dangerous ho sakta hai.

Example permissions:

| Identity | Possible Permission |
|---|---|
| Application Service Account | Required Secret access |
| Developer | Limited access |
| DevOps Engineer | Operational permissions |
| Unauthorized User | No Secret access |

### Secret access ke important RBAC verbs

| Verb | Meaning |
|---|---|
| get | Specific resource read karna |
| list | Resources ki list retrieve karna |
| watch | Resource changes observe karna |
| create | Resource create karna |
| update | Existing resource update karna |
| patch | Partial update karna |
| delete | Resource delete karna |

### Example: Secret read permission

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  name: secret-reader
  namespace: default

rules:
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["db-credentials"]
    verbs: ["get"]
```

Is Role mein:
- `apiGroups: [""]` core API group ko represent karta hai.
- `resources: ["secrets"]` Secret resources ko target karta hai.
- `resourceNames` specific Secret ko restrict karta hai.
- `verbs: ["get"]` sirf read access provide karta hai.

Iske baad RoleBinding ke through appropriate user ya Service Account ko Role assign karna hota hai.

**Important:** Secret access ke liye unnecessary `list` aur `watch` permissions mat do. `get` access bhi sensitive hai, kyunki isse Secret ki actual value retrieve ho sakti hai.

### Least Privilege Principle

User ya application ko sirf utni permissions do jitni uske kaam ke liye required hain.

Example:

Agar application ko sirf `db-credentials` Secret read karna hai, toh use cluster ke saare Secrets read karne ki permission nahi deni chahiye.

```text
Required Permission
        |
        v
Only Required Secret
        |
        v
No Unnecessary Access
```

---

## 15. Encryption at Rest and Never Commit Secrets to Git

### A. Encryption at Rest

Kubernetes Secret objects etcd mein store hote hain.

Default configuration mein Secret data etcd mein necessarily encrypted nahi hota.

Production cluster mein administrator ko **Encryption at Rest** configure karni chahiye.

Encryption at rest ka purpose hai stored Secret data ko protect karna, taaki etcd storage ka unauthorized access milne par data directly readable na ho.

### Encryption at rest flow

```text
Secret Created
      |
      v
Kubernetes API Server
      |
      v
Encryption Configuration
      |
      v
Encrypted Data
      |
      v
etcd Storage
```

Important:
- Encryption at rest cluster administrator configure karta hai.
- Encryption provider aur key management properly configure hone chahiye.
- Key rotation aur backup strategy bhi important hai.
- Encryption at rest, RBAC ka replacement nahi hai.

### B. Never Commit Real Secrets to Git

Ye bahut important production practice hai.

Suppose hum YAML mein ye define karte hain:

```yaml
stringData:
  username: "admin"
  password: "MyPassword123"
```

Agar hum ise GitHub par commit kar dete hain, toh credentials expose ho sakte hain.

Even agar hum `data` field mein Base64 encoded values store karte hain, tab bhi credentials secure nahi hote.

Reason: Base64 easily decode ho sakta hai.

### Recommended approach

- Real secrets source control mein commit mat karo.
- Git mein sirf templates ya non-sensitive references rakho.
- Secret values deployment ke time inject karo.
- External Secret Manager use kar sakte ho.
- CI/CD pipeline mein secrets ko masked variables ke through handle karo.
- Secret values ko logs mein print mat karo.
- Git repository mein accidental secret commit ho jaye toh sirf commit delete karna sufficient nahi hai; credential rotate/revoke karna bhi zaroori hai.

---

## 16. Kubernetes Secret Size Limit

Kubernetes ConfigMaps ki tarah Secrets ki bhi size limit hoti hai.

<badge color="warning">Maximum size: 1 MiB</badge>

Secret ka total data size approximately 1 MiB tak limited hota hai.

### Why this limit?

Secrets ka purpose small sensitive configuration aur credentials store karna hai.

Ye general-purpose file storage system nahi hai.

Examples of suitable data:
- Passwords
- API keys
- Tokens
- Certificates
- SSH keys

Large files ya bulk data store karne ke liye Secret use nahi karna chahiye.

Large data ke liye:
- External Secret Manager
- Object storage
- Dedicated file storage
- Appropriate volume-based storage

consider kar sakte hain.

---

## 17. Immutable Kubernetes Secrets

Previous ConfigMap topic mein humne Immutable ConfigMap padha tha.

Similarly Kubernetes Secrets bhi immutable ho sakte hain.

### What is an Immutable Secret?

Immutable Secret ek aisa Secret hota hai jiske data ko creation ke baad in-place modify nahi kiya ja sakta.

### Step 1: Create YAML

```bash
vim immutable-secret.yaml
```

### Step 2: Define manifest

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: immutable-secret

type: Opaque

stringData:
  API_TOKEN: "my-sensitive-token"

immutable: true
```

### Step 3: Apply manifest

```bash
kubectl apply -f immutable-secret.yaml
```

### Understanding immutable

```yaml
immutable: true
```

Ye field Secret ko immutable mark karti hai.

Iska matlab:
- Existing Secret ka data update nahi kar sakte.
- Data change karne ki API request reject hogi.
- Secret ko delete karna aur naya Secret create karna alag operation hai.
- Delete permission rakhne wala authorized user ise delete kar sakta hai.

### Step 4: Verify

```bash
kubectl get secret immutable-secret -o yaml
```

Output mein:

```yaml
immutable: true
```

### Step 5: Try editing

```bash
kubectl edit secret immutable-secret
```

Agar tum data change karne ki koshish karoge, Kubernetes update reject karega.

### How to update an Immutable Secret?

Suppose existing Secret:

```text
app-secret-v1
```

Ab credentials update karne hain.

New Secret create karo:

```text
app-secret-v2
```

Workload manifest mein Secret reference update karo aur Deployment rollout perform karo.

```text
app-secret-v1
       |
       v
app-secret-v2
       |
       v
Update Deployment Reference
       |
       v
New Pods Created
```

**Important:** Existing immutable Secret ko `immutable: false` karke mutable nahi bana sakte. Naya Secret create karna padega.

### Why use Immutable Secrets?

- Accidental data modification prevent hota hai.
- Secret lifecycle predictable hota hai.
- Kubernetes ko immutable object ke liye unnecessary change tracking/watch overhead kam karne mein help milti hai.
- Versioned Secret deployment strategy implement kar sakte hain.

---

## 18. Creating Secrets Using kubectl Commands

Ab tak humne YAML manifest se Secret create kiya.

Lekin Kubernetes imperative command ke through bhi Secret create karne ka option deta hai.

### A. Create Generic Secret using literal values

```bash
kubectl create secret generic app-secret \
  --from-literal=username=admin \
  --from-literal=password=MyPassword123
```

Understanding command:

- `create`: Resource create karta hai.
- `secret`: Secret resource.
- `generic`: General-purpose Opaque Secret.
- `app-secret`: Secret ka name.
- `--from-literal`: Direct key-value pair provide karta hai.

### B. Create Secret from file

Suppose file ka naam hai:

```text
password.txt
```

Command:

```bash
kubectl create secret generic file-secret \
  --from-file=password.txt
```

Kubernetes:
- File ka content read karega.
- File name ko key ke roop mein use karega.
- File content ko value ke roop mein store karega.

Default key:

```text
password.txt
```

### C. Specify custom key for file

```bash
kubectl create secret generic file-secret \
  --from-file=db-password=./password.txt
```

Yahan key `db-password` hogi, chahe original file ka naam `password.txt` ho.

### D. Create Secret from multiple files

```bash
kubectl create secret generic app-files-secret \
  --from-file=username.txt \
  --from-file=password.txt
```

Dono files Secret mein separate keys ban jayengi.

### E. Verify Secret

```bash
kubectl get secrets
```

```bash
kubectl describe secret app-secret
```

**Important:** `--from-literal` command mein actual password shell history, process arguments ya terminal output mein expose ho sakta hai. Production mein safer secret injection methods prefer karo.

### Imperative vs Declarative

| Imperative | Declarative |
|---|---|
| Direct command se create | YAML manifest se create |
| Quick testing ke liye useful | Version control ke liye better |
| Command mein values hoti hain | Manifest mein values hoti hain |
| Repeatability limited ho sakti hai | Desired state clearly define hoti hai |

---

## 19. Important Kubernetes Commands

Ye commands quick revision ke liye important hain.

```bash
# Check current Kubernetes context
kubectl config current-context

# Discover Secret resource
kubectl api-resources | grep -i secret

# List all Secrets in current namespace
kubectl get secrets

# List Secrets from all namespaces
kubectl get secrets -A

# Create Secret using YAML manifest
kubectl apply -f db-secrets.yaml

# Describe Secret metadata and key information
kubectl describe secret db-credentials

# Get complete Secret YAML (sensitive output)
kubectl get secret db-credentials -o yaml

# Get Secret in JSON format (sensitive output)
kubectl get secret db-credentials -o json

# Decode username (prints sensitive information)
kubectl get secret db-credentials \
  -o jsonpath='{.data.username}' | base64 --decode

# Decode password (prints sensitive information)
kubectl get secret db-credentials \
  -o jsonpath='{.data.password}' | base64 --decode

# Create generic Secret using literals
kubectl create secret generic app-secret \
  --from-literal=username=admin \
  --from-literal=password=MyPassword123

# Create Secret from file
kubectl create secret generic file-secret \
  --from-file=password.txt

# Apply Pod using Secret environment variables
kubectl apply -f secret-env-pod.yaml

# List Pods
kubectl get pods

# Inspect Pod configuration and events
kubectl describe pod secret-env-pod

# Read environment variable names (avoid printing values)
kubectl exec secret-env-pod -- sh -c 'printenv | cut -d= -f1'

# Apply Pod using Secret volume
kubectl apply -f secret-volume-pod.yaml

# List mounted Secret files
kubectl exec secret-volume-pod -- ls -l /etc/credentials

# Check mounted filesystem type
kubectl exec secret-volume-pod -- df -hT /etc/credentials

# Update Secret from YAML
kubectl apply -f db-secrets.yaml

# Restart Deployment to refresh environment variables
kubectl rollout restart deployment/<deployment-name>

# Check Deployment rollout status
kubectl rollout status deployment/<deployment-name>

# Delete demo Pods
kubectl delete pod secret-env-pod secret-envfrom-pod secret-volume-pod

# Delete demo Secrets
kubectl delete secret db-credentials app-secret file-secret immutable-secret
```

### Important command flags

| Flag | Meaning |
|---|---|
| `-f` | Manifest file specify karta hai |
| `-o yaml` | Resource ka YAML output deta hai |
| `-o json` | Resource ka JSON output deta hai |
| `-A` | All namespaces |
| `--from-literal` | Direct key-value pair |
| `--from-file` | File content se Secret create |
| `--` | kubectl arguments aur container command ke beech separator |
| `-c` | Shell ko provided command string execute karne deta hai |

**Machine note:** Ye commands us machine par run karo jahan `kubectl` configured hai aur current context intended Kubernetes cluster ko point kar raha hai.

**Cleanup warning:** Cleanup commands sirf demo resources ke liye run karna. Production Secrets ya Pods delete mat kar dena.

---

## 20. Troubleshooting, Interview Questions, Practical Checklist & Final Mental Model

### A. Common Troubleshooting Scenarios

#### 1. Pod Secret not found error

Possible reason:
- Secret create nahi hua.
- Secret ka name incorrect hai.
- Pod aur Secret different namespaces mein hain.

Check:

```bash
kubectl get secrets
```

```bash
kubectl get secret db-credentials
```

**Solution:** Secret ko correct namespace mein create karo aur Pod manifest mein exact Secret name reference karo.

#### 2. CreateContainerConfigError

Possible reason:
- Secret missing hai.
- Referenced key missing hai.
- Required Secret reference resolve nahi ho raha.

Check:

```bash
kubectl describe pod secret-env-pod
```

Events section mein actual error identify karo.

#### 3. Secret environment variable update nahi ho raha

Reason:

Environment variables container creation ke time inject hote hain.

**Solution:**

Deployment ke liye:

```bash
kubectl rollout restart deployment/<deployment-name>
```

Standalone Pod ke liye Pod recreate karo.

#### 4. Mounted Secret file update nahi ho rahi

Possible reasons:
- Kubelet propagation delay.
- Application file reread nahi kar rahi.
- Volume `subPath` ke through mount hai.
- Wrong Secret ya mount path reference ho raha hai.

Check:

```bash
kubectl describe pod secret-volume-pod
```

Normal Secret volume mein updates eventually propagate hoti hain, instant guarantee nahi hoti.

#### 5. YAML indentation error

Kubernetes YAML indentation ke liye strict hai.

Common mistakes:
- `volumes` ko container ke andar define karna.
- `volumeMounts` ko Pod ke root `spec` level par define karna.
- `secretKeyRef` ka incorrect indentation.
- `envFrom` ko wrong level par define karna.

Correct structure:

```yaml
spec:
  containers:
    - name: app
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password

      volumeMounts:
        - name: secret-volume
          mountPath: /etc/credentials

  volumes:
    - name: secret-volume
      secret:
        secretName: db-credentials
```

#### 6. Immutable Secret update rejected

Reason:

Secret ko `immutable: true` mark kiya gaya hai.

Solution:

New version ka Secret create karo aur workload reference update karo.

#### 7. Environment variable expected name se nahi mil raha

Reason:

`envFrom` Secret ki key names ko environment variable names banata hai.

Example:

```text
Secret key: username
Environment variable: username
```

Agar `DB_USERNAME` chahiye toh `secretKeyRef` mein explicitly name define karo ya `envFrom` ke saath prefix use karo.

---

### B. Important Interview Questions & Answers

**Q1. What is a Kubernetes Secret?**

A Kubernetes Secret is an API object used to store sensitive information such as passwords, API tokens, SSH keys and certificates separately from application code and container images.

**Q2. What is the difference between ConfigMap and Secret?**

ConfigMap stores non-sensitive configuration, whereas Secret stores sensitive information such as credentials and tokens.

**Q3. Are Kubernetes Secrets encrypted by default?**

No. Secret values are represented using Base64 encoding, which is not encryption. Encryption at rest must be configured to protect Secret data stored in etcd.

**Q4. What is Base64 encoding?**

Base64 is an encoding mechanism that converts data into a textual representation. It is reversible and does not provide confidentiality.

**Q5. What is the difference between `data` and `stringData`?**

`data` expects Base64-encoded values, whereas `stringData` accepts plain text values that Kubernetes converts into the Secret's stored data representation.

**Q6. What is an Opaque Secret?**

Opaque is the general-purpose Secret type used for arbitrary user-defined sensitive key-value data.

**Q7. How can a Pod consume a Secret?**

A Pod can consume a Secret through:
1. Environment variables using `secretKeyRef` or `envFrom`.
2. Mounted files using a Secret volume.

**Q8. What is `secretKeyRef`?**

`secretKeyRef` references an individual key from a Secret and exposes its value as an environment variable inside a container.

**Q9. What is the difference between `secretKeyRef` and `envFrom`?**

`secretKeyRef` imports selected keys individually, whereas `envFrom` imports all eligible keys from a referenced Secret as environment variables.

**Q10. What happens when a Secret is updated while a Pod is running?**

- Environment variables: Existing container environment variables do not automatically change.
- Normal Secret volume: Mounted files eventually receive updated values.
- `subPath` mount: Automatic updates are not propagated.

**Q11. Do mounted Secret files automatically update the application configuration?**

No. Kubernetes eventually updates normal mounted Secret files, but the application must reread or reload those files to use the new values.

**Q12. Are Secret volumes writable?**

Secret volumes are read-only. Applications can read the mounted Secret data but cannot modify the underlying Secret through the mounted filesystem.

**Q13. What is tmpfs in Kubernetes Secret volumes?**

On Linux nodes, Secret volumes are generally exposed through a memory-backed temporary filesystem called tmpfs rather than a normal persistent filesystem.

**Q14. What is RBAC?**

Role-Based Access Control is Kubernetes' authorization mechanism that controls which users or Service Accounts can perform specific operations on resources.

**Q15. What is the Least Privilege Principle?**

It means providing an identity only the minimum permissions required to perform its task.

**Q16. What is Encryption at Rest?**

Encryption at rest protects stored data, such as Secret data in etcd, using configured encryption mechanisms.

**Q17. What is an Immutable Secret?**

An Immutable Secret is a Secret whose data cannot be modified after creation. To change its values, create a new Secret and update the workload reference.

**Q18. What is the maximum size of a Kubernetes Secret?**

The maximum size of a Kubernetes Secret is 1 MiB.

**Q19. Can the same Secret be used by multiple Pods?**

Yes. Multiple Pods in the same namespace can reference the same Secret, subject to their access and configuration requirements.

**Q20. Can a Pod reference a Secret from another namespace?**

No. Secrets are namespace-scoped. A Pod can reference only a Secret in its own namespace.

**Q21. Why should we never commit actual Secrets to Git?**

Because credentials may be exposed to repository users or through repository history. Base64 encoding does not protect them.

**Q22. What is the recommended way to handle Service Account tokens?**

Prefer short-lived projected Service Account tokens or TokenRequest API instead of manually creating long-lived Service Account token Secrets.

---

### C. Practical Checklist

Concept ko practically samajhne ke liye ye tasks complete karo:

- [ ] Kubernetes Secret ka purpose understand kiya.
- [ ] ConfigMap aur Secret ka difference understand kiya.
- [ ] Base64 encoding aur encryption ka difference samjha.
- [ ] `Opaque` Secret create kiya.
- [ ] `stringData` use karke username/password store kiya.
- [ ] `kubectl get secrets` se verify kiya.
- [ ] `kubectl describe secret` execute kiya.
- [ ] Secret YAML inspect kiya.
- [ ] Base64 value decode karke original value samjhi.
- [ ] Secret types understand kiye.
- [ ] `secretKeyRef` se environment variables inject kiye.
- [ ] `envFrom` se all Secret keys import ki.
- [ ] Secret ko volume ke through mount kiya.
- [ ] Mounted files read ki.
- [ ] tmpfs filesystem concept understand kiya.
- [ ] Secret update karke env variable aur mounted file ka behavior compare kiya.
- [ ] RBAC aur least privilege understand kiya.
- [ ] Encryption at rest ka purpose understand kiya.
- [ ] Immutable Secret create kiya.
- [ ] Imperative command se Secret create kiya.
- [ ] Production Secret handling ke security risks understand kiye.

---

### D. Quick Cheat Sheet

| Concept | Remember This |
|---|---|
| Kubernetes Secret | Sensitive information store karta hai |
| ConfigMap | Non-sensitive configuration |
| Opaque | General-purpose Secret |
| `stringData` | Plain text input |
| `data` | Base64 encoded values |
| `secretKeyRef` | Individual Secret key inject |
| `envFrom` | All Secret keys inject |
| `volumes.secret` | Secret as files |
| `volumeMounts` | Container ke andar mount location |
| `tmpfs` | Memory-backed temporary filesystem |
| RBAC | Access permissions control |
| Least Privilege | Minimum required access |
| Encryption at Rest | Stored data protection |
| Immutable | Data update in-place prohibited |
| Size Limit | 1 MiB |
| Namespace | Pod aur Secret same namespace mein hone chahiye |

---

### E. Final Mental Model

Kubernetes Secrets ka main purpose sensitive information ko application code aur container image se separate rakhna hai.

```text
                Kubernetes Cluster
                        
                 ┌──────────────┐
                 │   Secret     │
                 │              │
                 │  Username    │
                 │  Password    │
                 │  API Token   │
                 └──────┬───────┘
                        |
              ┌─────────┴─────────┐
              |                   |
              v                   v
       Environment Variable   Secret Volume
              |                   |
              v                   v
        Container Env        Mounted Files
              |                   |
              └─────────┬─────────┘
                        |
                        v
                  Application
```

**Sabse important 5 points:**

1. Secret sensitive information store karta hai, ConfigMap non-sensitive configuration.
2. Base64 encoding encryption nahi hoti.
3. Secret ko `secretKeyRef`, `envFrom` ya Volume ke through consume kar sakte hain.
4. Environment variable update ke liye container recreate karna padta hai; normal mounted files eventually update hoti hain, lekin application ko reload karna pad sakta hai.
5. Production security ke liye RBAC, least privilege, encryption at rest aur external secret management important hain.

### Next Topic

Kubernetes Secrets ke baad next topic mein hum **Kubernetes Resource Requests and Limits** cover karenge.

Ismein samjhenge:
- CPU Requests
- Memory Requests
- CPU Limits
- Memory Limits
- Kubernetes scheduling
- Container resource constraints
- CPU throttling
- OOMKilled scenarios

Ye concepts production mein application performance aur stability ke liye bahut important hain.
