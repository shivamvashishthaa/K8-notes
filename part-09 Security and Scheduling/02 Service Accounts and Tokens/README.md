# Kubernetes ServiceAccount

## 1. Introduction – ServiceAccount ki zaroorat kyun hai?

Kubernetes mein jab koi application Pod ke andar run kar rahi hoti hai aur usse Kubernetes API Server se communicate karna hota hai, tab Kubernetes ko do cheezein pata honi chahiye:

1. **Application ki identity kya hai?**
2. **Application ko kaun-se operations perform karne ki permission hai?**

Example:

Maan lo cluster mein ek monitoring application run ho rahi hai. Ye application Pods ki information collect karti hai aur unki health monitor karti hai.

Is application ko Kubernetes API Server se Pods ki information retrieve karni hai.

Ab Kubernetes ko kaise pata chalega ki request kis application ki taraf se aayi hai?

Yahan **ServiceAccount** ka role aata hai.

ServiceAccount application ya Pod ko ek identity provide karta hai, jiske through Kubernetes uski request ko identify kar sakta hai.

Lekin sirf identity milne ka matlab ye nahi ki application cluster mein kuch bhi kar sakti hai. Uske liye RBAC permissions configure karni padti hain.

Is topic mein hum cover karenge:

- ServiceAccount kya hai?
- Identity vs Authorization
- Default ServiceAccount
- ServiceAccount Token
- JWT Token ke andar kya hota hai?
- Token automount disable kaise karein?
- Custom ServiceAccount create karna
- ServiceAccount ko RBAC Role aur RoleBinding se connect karna
- ServiceAccount ko Pod ke saath attach karna
- `kubectl auth can-i` se permissions verify karna

---

## 2. What is a ServiceAccount? – Identity vs Authorization

Kubernetes mein broadly do tarah ki identities hoti hain:

### 2.1 Normal User

Normal users generally humans hote hain jo Kubernetes cluster access karte hain.

Examples:

- Developer
- Kubernetes Administrator
- DevOps Engineer

Normal user identity ko Kubernetes cluster ke bahar ke authentication systems ke through manage kiya ja sakta hai.

### 2.2 ServiceAccount

ServiceAccount ek identity hai jo applications ya Kubernetes ke andar run hone wale processes ke liye hoti hai.

Example:

- Monitoring application
- Logging application
- Deployment automation
- Pod ke andar run hone wala application process

Jab application Kubernetes API Server ko request bhejti hai, toh ServiceAccount us application ki identity represent kar sakta hai.

### 2.3 Identity vs Authorization

Ye dono concepts alag hain aur inhe confuse nahi karna chahiye.

| Concept | Responsibility | Kubernetes mechanism |
|---|---|---|
| Identification | Request kis identity ki taraf se aayi hai? | ServiceAccount |
| Authentication | Identity/credential genuine hai ya nahi? | ServiceAccount Token |
| Authorization | Identity ko kya karne ki permission hai? | RBAC |

Example:

Maan lo monitoring application ko Pods ki information read karni hai.

1. ServiceAccount application ko identity provide karega.
2. Token ke through application API Server ke saamne authenticate karegi.
3. RBAC check karega ki application ko Pods read karne ki permission hai ya nahi.

**Important:** ServiceAccount khud permissions grant nahi karta. Permissions RBAC Role aur RoleBinding ke through milti hain.

### 2.4 Complete request flow

```text
Monitoring Application
        |
        v
       Pod
        |
        v
  ServiceAccount
        |
        v
 ServiceAccount Token
        |
        v
 Kubernetes API Server
        |
        v
 Authentication
        |
        v
 Authorization (RBAC)
        |
        v
 Check Role + RoleBinding
        |
        v
 Allow / Deny Request
```

**Mental Model:**

- ServiceAccount = Identity
- Token = Authentication Credential
- RBAC = Authorization / Permissions

---

## 3. The Default ServiceAccount

Kubernetes automatically har namespace mein ek `default` ServiceAccount create karta hai.

Jab hum Pod create karte hain aur usmein explicitly koi ServiceAccount specify nahi karte, toh Kubernetes us namespace ka default ServiceAccount assign kar deta hai.

### 3.1 Pod create karna

Imperative command:

```bash
kubectl run my-pod --image=nginx:stable
```

Explanation:

- `kubectl run` – Pod create karne ke liye.
- `my-pod` – Pod ka naam.
- `--image=nginx:stable` – Container image.

Pod verify karo:

```bash
kubectl get pods
```

Pod inspect karo:

```bash
kubectl describe pod my-pod
```

Output mein ye fields dekho:

```text
Service Account: default
```

Aur Volumes / Mounts section mein ServiceAccount token ka mount path bhi dikh sakta hai.

Example:

```text
/var/run/secrets/kubernetes.io/serviceaccount
```

Iska matlab:

- Humne koi custom ServiceAccount specify nahi kiya.
- Kubernetes ne namespace ka default ServiceAccount assign kar diya.
- Token automatically mount karne ki configuration enabled hone par credential Pod ke andar available hota hai.

### 3.2 Har Namespace ka apna Default ServiceAccount

Default ServiceAccount sirf `default` namespace mein nahi hota.

Har namespace ka apna `default` ServiceAccount hota hai.

Check karo:

```bash
kubectl get serviceaccounts -A
```

Short form:

```bash
kubectl get sa -A
```

Output example:

```text
NAMESPACE     NAME      SECRETS
default       default   ...
kube-system   default   ...
```

Actual output Kubernetes version aur cluster configuration ke according different ho sakta hai.

Important commands:

```bash
# Current namespace ke ServiceAccounts
kubectl get sa

# Specific namespace ke ServiceAccounts
kubectl get sa -n kube-system

# All namespaces ke ServiceAccounts
kubectl get sa -A

# ServiceAccount details
kubectl describe sa default
```

**Important:** `kubectl get pods` aur `kubectl get sa` dono current namespace ke resources dikhate hain, jab tak `-A` ya `-n` specify na kiya ho.

---

## 4. The Mounted ServiceAccount Token

Ab question hai ki Kubernetes ServiceAccount identity Pod ko provide toh kar deta hai, lekin application API Server ke saamne apni identity prove kaise karegi?

Iske liye Kubernetes ServiceAccount Token provide kar sakta hai.

### 4.1 Token ka mount path

Pod ke andar ServiceAccount credential generally is location par available hota hai:

```text
/var/run/secrets/kubernetes.io/serviceaccount
```

Pod inspect karne ke liye:

```bash
kubectl describe pod my-pod
```

Volumes aur Mounts section mein path check karo.

### 4.2 Pod ke andar enter karna

```bash
kubectl exec -it my-pod -- sh
```

Command explanation:

- `kubectl exec` – Running Pod ke andar command execute karna.
- `-i` – Interactive input enable karta hai.
- `-t` – Terminal allocate karta hai.
- `--` – Kubectl options ke baad container command start karta hai.
- `sh` – Shell open karta hai.

Ab mount directory mein jao:

```bash
cd /var/run/secrets/kubernetes.io/serviceaccount
```

Files list karo:

```bash
ls -l
```

Generally teen files mil sakti hain:

```text
ca.crt
namespace
token
```

### 4.3 ca.crt

```bash
cat ca.crt
```

Ye CA certificate hota hai.

Purpose:

- Kubernetes API Server ke TLS certificate ko verify karne mein help karta hai.
- Application ko API Server ke saath trusted TLS connection establish karne mein help milti hai.

### 4.4 namespace

```bash
cat namespace
```

Is file mein Pod ka namespace hota hai.

Example:

```text
default
```

Application is information ka use apne namespace context ko understand karne ke liye kar sakti hai.

### 4.5 token

```bash
cat token
```

Is file mein ServiceAccount token hota hai.

Application is token ko Kubernetes API Server ke saamne authentication credential ke roop mein use kar sakti hai.

**Security Warning:**

Token ek sensitive credential hai.

- Isse GitHub par commit mat karo.
- Public chat ya screenshots mein share mat karo.
- Logs mein print mat karo.
- Production token ko kisi third-party website par paste mat karo.

Modern Kubernetes mein ServiceAccount token generally projected volume ke through provide hota hai aur short-lived hota hai.

Shell se bahar aane ke liye:

```bash
exit
```

---

## 5. What's Inside the Token? – JWT

ServiceAccount Token generally JWT (JSON Web Token) format mein ho sakta hai.

JWT ka full form:

**JSON Web Token**

JWT ke teen parts hote hain:

```text
HEADER.PAYLOAD.SIGNATURE
```

### 5.1 Header

Header mein token type aur signing algorithm jaise metadata ho sakte hain.

### 5.2 Payload

Payload mein claims hote hain.

Kubernetes ServiceAccount token ke claims mein configuration aur token type ke according information ho sakti hai:

- ServiceAccount identity
- Namespace
- Token validity period
- Audience
- Pod identity / binding information, agar token Pod-bound ho

### 5.3 Signature

Signature token ki integrity aur authenticity verify karne mein use hoti hai.

### 5.4 JWT decode karna aur verify karna alag hai

Ye bahut important concept hai.

**Decode karna:**

JWT ke header aur payload ko readable format mein convert karna.

**Verify karna:**

Token ki signature, validity, issuer, audience aur required conditions validate karna.

Sirf JWT decode kar lene ka matlab ye nahi ki token valid hai.

JWT payload generally encrypted nahi hota. Isliye token ko sensitive credential treat karna zaroori hai.

### 5.5 Production mein token decode mat karo

Learning ke liye JWT structure samajhna useful hai, lekin production token ko online JWT decoder jaise third-party websites par paste nahi karna chahiye.

Agar token inspect karna ho, toh approved local tools aur secure environment use karo.

**Key takeaway:** Token application ko API Server ke saamne apni identity prove karne mein help karta hai. Token ke claims identity aur context ke baare mein information carry kar sakte hain.

---

## 6. Disable Automatic Token Mounting

Ab maan lo hamari application ko Kubernetes API Server se communicate hi nahi karna.

Example:

Ek simple Nginx application sirf HTTP requests serve kar rahi hai. Use Pods, Deployments ya Kubernetes resources ko read karne ki zaroorat nahi hai.

Toh kya usko ServiceAccount token automatically mount karna zaroori hai?

**Nahi.**

Kubernetes automatic ServiceAccount token mounting disable karne ka option provide karta hai.

### 6.1 Pod YAML

File create karo:

```bash
vim my-pod.yaml
```

Manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  automountServiceAccountToken: false
  containers:
    - name: nginx
      image: nginx:stable
```

### 6.2 Important configuration

```yaml
automountServiceAccountToken: false
```

Iska meaning:

Kubernetes is Pod ke liye ServiceAccount token ko automatically mount nahi karega.

Notice karo ki humne yahan custom ServiceAccount specify nahi kiya.

Isliye Pod ko phir bhi namespace ka default ServiceAccount assign ho sakta hai.

Lekin token automount disabled rahega.

### 6.3 Apply manifest

```bash
kubectl apply -f my-pod.yaml
```

Verify:

```bash
kubectl get pods
```

Inspect:

```bash
kubectl describe pod my-pod
```

Expected observation:

```text
Service Account: default
```

Lekin ServiceAccount token volume/mount automatically present nahi hoga.

### 6.4 Important distinction

| Configuration | Result |
|---|---|
| ServiceAccount specify nahi kiya | Default ServiceAccount assign hota hai |
| `automountServiceAccountToken: false` | Automatic token mount disabled |
| Custom ServiceAccount specify kiya | Pod custom identity use karta hai |
| Custom ServiceAccount + automount false | Custom identity assigned, automatic token mount disabled |

**Important:** ServiceAccount assignment aur token mounting do separate cheezein hain.

### 6.5 Automount Pod level aur ServiceAccount level

Token automount configuration do jagah control ki ja sakti hai:

Pod level:

```yaml
spec:
  automountServiceAccountToken: false
```

ServiceAccount level:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-sa
automountServiceAccountToken: false
```

Agar dono specify kiye gaye hain, toh Pod-level setting ServiceAccount-level setting ko override karti hai.

Security best practice:

Jis application ko Kubernetes API access ki zaroorat nahi hai, uske liye automatic token mounting disable karne par consider karo.

---

## 7. Create Your Own ServiceAccount

Ab hum default ServiceAccount ke bajaye apna custom ServiceAccount create karenge.

### 7.1 Existing Pod delete karo

```bash
kubectl delete pod my-pod
```

### 7.2 Imperative method se ServiceAccount create karo

```bash
kubectl create serviceaccount my-sa
```

Explanation:

- `kubectl create serviceaccount` – ServiceAccount create karta hai.
- `my-sa` – ServiceAccount ka naam.

### 7.3 Verify

```bash
kubectl get sa
```

Detailed information:

```bash
kubectl describe sa my-sa
```

Output mein check karo:

- Name: `my-sa`
- Namespace: `default`

Humne namespace specify nahi kiya, isliye current namespace use hua.

### 7.4 Declarative YAML method

ServiceAccount ko YAML manifest se bhi create kar sakte hain.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-sa
  namespace: default
```

Apply:

```bash
kubectl apply -f service-account.yaml
```

**Note:** Agar `my-sa` pehle se exist karta hai, toh `kubectl apply` existing resource ko manage karega. Duplicate ServiceAccount create nahi hoga.

---

## 8. Request a ServiceAccount Token

Modern Kubernetes mein ServiceAccount token handling pehle se kaafi improve ho chuki hai.

Purane Kubernetes tutorials mein manually permanent token Secret create karne ke examples mil sakte hain.

Modern Kubernetes generally short-lived, automatically managed ServiceAccount tokens use karta hai.

### 8.1 Explicitly token request karna

Command:

```bash
kubectl create token my-sa
```

Ye command `my-sa` ServiceAccount ke liye token request karti hai aur token terminal par print karti hai.

Token ko terminal par print karna sensitive operation hai.

Is output ko:

- Public repository mein commit mat karo.
- Logs mein store mat karo.
- Kisi ke saath share mat karo.

### 8.2 Token request aur automatic projection mein difference

| `kubectl create token` | Automatic token projection |
|---|---|
| Explicitly token request karta hai | Pod ke liye Kubernetes token project karta hai |
| Token terminal par print hota hai | Token Pod ke mounted volume mein available hota hai |
| Manual token handling ki zaroorat pad sakti hai | Kubernetes lifecycle manage karta hai |

Example: token request with custom duration:

```bash
kubectl create token my-sa --duration=10m
```

Note: Requested duration actual token lifetime ki guarantee nahi hai. API Server aur cluster configuration ke according actual expiration vary kar sakti hai.

**Important:** Modern Kubernetes mein ServiceAccount create karne par automatically permanent Secret token create hona expected behavior nahi hai.

---

## 9. RBAC – Create a Role

Ab hamare paas custom ServiceAccount `my-sa` hai.

Maan lo application ko `default` namespace ke Pods read karne hain.

Required permissions:

| Operation | Allowed? |
|---|---|
| Get Pods | Yes |
| List Pods | Yes |
| Watch Pods | Yes |
| Delete Pods | No |
| Read Secrets | No |

Iske liye RBAC use karenge.

### 9.1 Role YAML

File create karo:

```bash
vim role.yaml
```

Manifest:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs:
      - get
      - list
      - watch
```

### 9.2 YAML explanation

**apiVersion**

```yaml
apiVersion: rbac.authorization.k8s.io/v1
```

Role Kubernetes RBAC API group ka resource hai.

**kind**

```yaml
kind: Role
```

Hum Role resource create kar rahe hain.

**metadata**

```yaml
metadata:
  name: pod-reader
  namespace: default
```

Role ka naam `pod-reader` hai aur ye `default` namespace mein applicable hai.

**apiGroups**

```yaml
apiGroups: [""]
```

Empty string Kubernetes ke core API group ko represent karti hai.

Pods, Services, Secrets jaise resources core API group mein aate hain.

**resources**

```yaml
resources: ["pods"]
```

Permissions sirf Pods resource ke liye define ki gayi hain.

**verbs**

```yaml
verbs:
  - get
  - list
  - watch
```

Allowed operations:

| Verb | Meaning |
|---|---|
| get | Individual resource retrieve karna |
| list | Resources ki list retrieve karna |
| watch | Resource changes observe karna |
| create | New resource create karna |
| update | Existing resource update karna |
| patch | Partial update karna |
| delete | Resource delete karna |

Is Role mein sirf `get`, `list`, `watch` allowed hain.

Isliye ServiceAccount ko Pods delete karne ki permission nahi milegi.

### 9.3 Apply Role

```bash
kubectl apply -f role.yaml
```

Verify:

```bash
kubectl get roles
```

Detailed information:

```bash
kubectl describe role pod-reader
```

### 9.4 API version discover karna

Agar API version ya resource information yaad nahi hai:

```bash
kubectl api-resources | grep -i role
```

Ya:

```bash
kubectl explain role
```

---

## 10. RBAC – Create a RoleBinding

Abhi humne Role create kiya hai.

Lekin Role create karne se permissions automatically kisi ServiceAccount ko assign nahi hoti.

Role ko ServiceAccount ke saath associate karne ke liye **RoleBinding** use hota hai.

### 10.1 RoleBinding YAML

File create karo:

```bash
vim role-binding.yaml
```

Manifest:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pod
  namespace: default
subjects:
  - kind: ServiceAccount
    name: my-sa
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

### 10.2 YAML explanation

**metadata**

```yaml
metadata:
  name: read-pod
  namespace: default
```

RoleBinding ka naam `read-pod` hai.

Ye binding `default` namespace mein permissions grant karegi.

**subjects**

```yaml
subjects:
  - kind: ServiceAccount
    name: my-sa
    namespace: default
```

Subject woh identity hai jise permissions deni hain.

Yahan:

- `kind: ServiceAccount` – Identity ServiceAccount hai.
- `name: my-sa` – ServiceAccount ka naam.
- `namespace: default` – ServiceAccount ka namespace.

**roleRef**

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

Ye batata hai ki kaunsa Role bind karna hai.

Important:

```yaml
apiGroup: rbac.authorization.k8s.io
```

Yahan `/v1` nahi likhna hai.

RoleBinding ke `roleRef` mein API group aata hai, API version nahi.

### 10.3 Apply RoleBinding

```bash
kubectl apply -f role-binding.yaml
```

Verify:

```bash
kubectl get rolebindings
```

Inspect:

```bash
kubectl describe rolebinding read-pod
```

Ab relationship ye hai:

```text
ServiceAccount: my-sa
        |
        v
RoleBinding: read-pod
        |
        v
Role: pod-reader
        |
        v
Permissions:
get, list, watch
        |
        v
Resource: pods
        |
        v
Namespace: default
```

**Important RBAC points:**

- Role permissions define karta hai.
- RoleBinding identity ko Role se connect karta hai.
- Role aur RoleBinding dono namespace-scoped hain.
- RoleBinding kisi ClusterRole ko bhi reference kar sakta hai, lekin us case mein bhi permission sirf RoleBinding ke namespace mein apply hogi.
- RoleBinding ka `roleRef` immutable hota hai. Galat Role reference ho gaya toh binding delete karke recreate karni pad sakti hai.

---

## 11. Attach ServiceAccount to a Pod

Ab humne:

1. Custom ServiceAccount create kar liya.
2. Role create kar liya.
3. RoleBinding create kar liya.

Ab Kubernetes ko batana hai ki Pod kis ServiceAccount ke under run karega.

Iske liye Pod specification mein `serviceAccountName` use hota hai.

### 11.1 Pod YAML

File create karo:

```bash
vim my-pod.yaml
```

Manifest:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: my-sa
  containers:
    - name: nginx
      image: nginx:stable
```

### 11.2 Important configuration

```yaml
serviceAccountName: my-sa
```

Ye line Kubernetes ko batati hai ki Pod ko `my-sa` ServiceAccount ke saath run karna hai.

Ab Pod default ServiceAccount ke bajaye custom ServiceAccount use karega.

### 11.3 Apply

```bash
kubectl apply -f my-pod.yaml
```

Verify:

```bash
kubectl get pods
```

Inspect:

```bash
kubectl describe pod my-pod
```

Expected:

```text
Service Account: my-sa
```

Ye confirm karta hai ki Pod custom ServiceAccount use kar raha hai.

### 11.4 Common mistake – ServiceAccount not found

Agar Pod create karte waqt error aaye:

```text
serviceaccount "my-sq" not found
```

Toh check karo:

```bash
kubectl get sa
```

Aur YAML mein exact name verify karo:

```yaml
serviceAccountName: my-sa
```

ServiceAccount ka naam aur namespace dono correct hone chahiye.

Pod ko jis namespace mein create kar rahe ho, us namespace mein referenced ServiceAccount exist karna chahiye.

**Important:** Pod ke `serviceAccountName` ko set karne se permissions directly define nahi hoti. Permissions ab bhi RBAC Role aur RoleBinding se hi milti hain.

---

## 12. Verify Permissions with kubectl auth can-i

Ab hum verify karenge ki `my-sa` ko actual mein wahi permissions mili hain jo humne Role mein define ki thi.

Iske liye command:

```bash
kubectl auth can-i
```

Ye Kubernetes authorization check karta hai.

### 12.1 ServiceAccount identity format

ServiceAccount ki identity ka standard format:

```text
system:serviceaccount:<namespace>:<serviceaccount-name>
```

Hamare example mein:

```text
system:serviceaccount:default:my-sa
```

### 12.2 Get Pods permission check

```bash
kubectl auth can-i get pods \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Expected:

```text
yes
```

### 12.3 List Pods permission check

```bash
kubectl auth can-i list pods \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Expected:

```text
yes
```

### 12.4 Watch Pods permission check

```bash
kubectl auth can-i watch pods \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Expected:

```text
yes
```

### 12.5 Negative testing – Delete Pods

Ab check karte hain ki ServiceAccount Pods delete kar sakta hai ya nahi.

```bash
kubectl auth can-i delete pods \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Expected:

```text
no
```

Kyun?

Kyunki Role mein `delete` verb define hi nahi kiya.

### 12.6 Secrets access check

```bash
kubectl auth can-i get secrets \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Expected:

```text
no
```

Kyunki Role mein sirf `pods` resource define hai, `secrets` nahi.

### 12.7 Permissions list karna

```bash
kubectl auth can-i --list \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

Ye impersonated identity ke liye namespace context mein allowed permissions list karne mein help karta hai.

### 12.8 Important: --as ka meaning

```bash
--as=system:serviceaccount:default:my-sa
```

Ye kubectl ko batata hai ki authorization check `my-sa` identity ke perspective se karna hai.

Isko impersonation kehte hain.

Current user ke paas impersonate karne ki permission honi chahiye. Minikube ke admin context mein generally ye test work karta hai.

**Important distinction:**

`kubectl auth can-i` authorization decision check karta hai. Ye actual Pod read ya delete operation perform nahi karta.

Aur ek aur important point: `kubectl auth can-i` mein `--as` use karna Pod ke andar mounted token ko test karne ke equivalent nahi hai. Ye API Server se impersonated identity ka authorization check karwata hai.

---

## 13. Troubleshooting

### Problem 1: Pod mein default ServiceAccount show ho raha hai

Possible reason:

Pod YAML mein `serviceAccountName` specify nahi kiya.

Solution:

```yaml
spec:
  serviceAccountName: my-sa
```

Phir apply karo:

```bash
kubectl apply -f my-pod.yaml
```

### Problem 2: ServiceAccount not found

Possible reason:

- ServiceAccount name typo.
- Pod aur ServiceAccount ke namespace alag hain.
- ServiceAccount create nahi hua.

Check:

```bash
kubectl get sa -A
```

### Problem 3: `kubectl auth can-i` unexpected `no` de raha hai

Possible reasons:

- RoleBinding missing hai.
- RoleBinding ka subject incorrect hai.
- `roleRef.name` wrong hai.
- Role ke verbs incorrect hain.
- Resource name galat hai.
- Namespace mismatch hai.

Check:

```bash
kubectl describe role pod-reader
kubectl describe rolebinding read-pod
kubectl get sa -A
```

### Problem 4: Role create karte waqt API version error

Role aur RoleBinding ke liye:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
```

API version discover karne ke liye:

```bash
kubectl api-resources | grep -i role
```

### Problem 5: RoleBinding create karte waqt roleRef error

Correct:

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

Incorrect:

```yaml
roleRef:
  apiGroup: rbac.authorization.k8s.io/v1
```

`roleRef.apiGroup` mein `/v1` nahi aata.

### Problem 6: Token mount nahi ho raha

Check:

```bash
kubectl describe pod my-pod
```

Verify:

```yaml
automountServiceAccountToken: false
```

Agar ye false hai, automatic token mount disabled hona expected behavior hai.

ServiceAccount level par bhi automount setting check karo.

### Problem 7: `kubectl auth can-i --as` forbidden

Possible reason:

Current user ke paas impersonation permission nahi hai.

Admin context use karo ya cluster administrator se required impersonation permission configure karwao.

### Problem 8: Default ServiceAccount ko custom ServiceAccount samajhna

Yaad rakho:

- Har namespace mein default ServiceAccount hota hai.
- Custom ServiceAccount explicitly create karna padta hai.
- Pod mein `serviceAccountName` se custom identity attach hoti hai.

---

## 14. Practical Checklist

### Part A – Default ServiceAccount

- [ ] Nginx Pod create kiya.
- [ ] `kubectl describe pod` se ServiceAccount verify kiya.
- [ ] Default ServiceAccount inspect kiya.
- [ ] `kubectl get sa -A` run kiya.
- [ ] Token mount path identify kiya.

### Part B – Token

- [ ] Pod ke andar `kubectl exec` se enter kiya.
- [ ] `ca.crt` inspect kiya.
- [ ] `namespace` file inspect ki.
- [ ] Token file identify ki.
- [ ] JWT structure samjha.
- [ ] Token ko sensitive credential samjha.

### Part C – Disable Automount

- [ ] `automountServiceAccountToken: false` configure kiya.
- [ ] Pod recreate kiya.
- [ ] `kubectl describe pod` se mount verify kiya.
- [ ] ServiceAccount assignment aur token mount ka difference samjha.

### Part D – Custom ServiceAccount

- [ ] `my-sa` create kiya.
- [ ] `kubectl get sa` se verify kiya.
- [ ] `kubectl describe sa my-sa` run kiya.
- [ ] `kubectl create token my-sa` ka purpose samjha.

### Part E – RBAC

- [ ] `pod-reader` Role create kiya.
- [ ] `get`, `list`, `watch` configure kiya.
- [ ] `read-pod` RoleBinding create kiya.
- [ ] RoleBinding ko `my-sa` ke saath connect kiya.
- [ ] Pod mein `serviceAccountName: my-sa` configure kiya.

### Part F – Permission Verification

- [ ] Get Pods = yes
- [ ] List Pods = yes
- [ ] Watch Pods = yes
- [ ] Delete Pods = no
- [ ] Get Secrets = no
- [ ] `kubectl auth can-i --list` execute kiya.

---

## 15. Important Commands – Cheat Sheet

| Command | Purpose |
|---|---|
| `kubectl get sa` | Current namespace ke ServiceAccounts |
| `kubectl get sa -A` | All namespaces ke ServiceAccounts |
| `kubectl describe sa my-sa` | ServiceAccount details |
| `kubectl create serviceaccount my-sa` | ServiceAccount create karna |
| `kubectl create token my-sa` | Token explicitly request karna |
| `kubectl exec -it my-pod -- sh` | Pod ke andar shell open karna |
| `kubectl describe pod my-pod` | Pod details inspect karna |
| `kubectl get roles` | Roles list karna |
| `kubectl get rolebindings` | RoleBindings list karna |
| `kubectl describe role pod-reader` | Role permissions inspect karna |
| `kubectl describe rolebinding read-pod` | Binding inspect karna |
| `kubectl auth can-i get pods` | Authorization check |
| `kubectl auth can-i --list` | Allowed permissions list karna |
| `kubectl api-resources` | API resources aur API groups discover karna |

---

## 16. Interview Questions and Answers

### Q1. What is a ServiceAccount in Kubernetes?

A ServiceAccount is an identity provided to applications and processes running inside Kubernetes Pods. It allows workloads to authenticate when communicating with the Kubernetes API Server.

### Q2. What is the difference between a User and a ServiceAccount?

A User generally represents a human or external identity, whereas a ServiceAccount represents an identity used by applications and workloads running inside Kubernetes.

### Q3. Does creating a ServiceAccount automatically grant permissions?

No. A ServiceAccount provides an identity, not permissions. Permissions must be granted through Kubernetes authorization mechanisms such as RBAC.

### Q4. What happens if we do not specify `serviceAccountName` in a Pod?

Kubernetes assigns the namespace's default ServiceAccount to the Pod.

### Q5. Does every namespace have its own default ServiceAccount?

Yes. Kubernetes creates a default ServiceAccount in every namespace.

### Q6. What is the purpose of a ServiceAccount token?

It acts as an authentication credential that an application can use to authenticate with the Kubernetes API Server.

### Q7. What is the default ServiceAccount token mount path?

The commonly used path is:

```text
/var/run/secrets/kubernetes.io/serviceaccount
```

### Q8. What are `ca.crt`, `namespace`, and `token` files?

- `ca.crt`: CA certificate used to verify the API Server's TLS certificate.
- `namespace`: Namespace associated with the Pod.
- `token`: ServiceAccount authentication credential.

### Q9. What is JWT?

JWT stands for JSON Web Token. It is a token format containing encoded claims and a signature. Kubernetes ServiceAccount tokens can use JWT format.

### Q10. Is decoding a JWT equivalent to verifying it?

No. Decoding only reveals the encoded header and payload. Verification checks the signature and relevant validity conditions.

### Q11. How can we disable automatic ServiceAccount token mounting?

At Pod level:

```yaml
spec:
  automountServiceAccountToken: false
```

### Q12. Can a Pod have a ServiceAccount without an automatically mounted token?

Yes. A Pod can be assigned a ServiceAccount while automatic token mounting is disabled.

### Q13. How do you create a ServiceAccount?

```bash
kubectl create serviceaccount my-sa
```

### Q14. How do you explicitly request a ServiceAccount token?

```bash
kubectl create token my-sa
```

Modern Kubernetes uses short-lived tokens and projected token volumes in normal Pod workflows.

### Q15. What is the purpose of `serviceAccountName`?

It specifies which ServiceAccount identity a Pod should use.

Example:

```yaml
spec:
  serviceAccountName: my-sa
```

### Q16. What is the difference between Role and RoleBinding?

- Role defines permissions.
- RoleBinding associates those permissions with a User, Group or ServiceAccount.

### Q17. How do you verify whether a ServiceAccount can perform an operation?

Using:

```bash
kubectl auth can-i get pods \
  -n default \
  --as=system:serviceaccount:default:my-sa
```

### Q18. What does `--as` do in kubectl?

It requests the operation to be evaluated using an impersonated identity. The current user must have permission to impersonate that identity.

### Q19. Why should we avoid giving unnecessary permissions to ServiceAccounts?

Because excessive permissions increase the impact of a compromised application or Pod. Follow the Principle of Least Privilege.

### Q20. What is the difference between ServiceAccount, Token and RBAC?

| Component | Responsibility |
|---|---|
| ServiceAccount | Identity |
| Token | Authentication credential |
| RBAC | Authorization / permissions |

---

## 17. Final Mental Model

Is poore topic ko ek simple flow mein yaad rakho:

```text
                Kubernetes Pod
                      |
                      v
              ServiceAccount
                      |
                      v
               Token Credential
                      |
                      v
             Kubernetes API Server
                      |
                      v
                Authentication
                      |
                      v
                 Authorization
                      |
                      v
              Role + RoleBinding
                      |
                      v
               Allowed Operations
```

### Complete concept summary

1. Kubernetes har namespace mein default ServiceAccount provide karta hai.
2. Agar Pod mein custom ServiceAccount specify nahi hai, toh default ServiceAccount assign hota hai.
3. ServiceAccount identity provide karta hai.
4. Token application ko API Server ke saamne authenticate karne mein help karta hai.
5. Token automatically mount ho sakta hai, lekin automount disable bhi kiya ja sakta hai.
6. Custom ServiceAccount `kubectl create serviceaccount` se create kar sakte hain.
7. RBAC Role permissions define karta hai.
8. RoleBinding ServiceAccount ko Role se connect karta hai.
9. Pod mein `serviceAccountName` se custom ServiceAccount attach hota hai.
10. `kubectl auth can-i` se authorization verify kar sakte hain.

**Sabse important line:**

> ServiceAccount defines WHO the application is, Token helps authenticate WHO it is, and RBAC defines WHAT it is allowed to do.

---

## 18. Next Topic

ServiceAccount aur RBAC ka basic integration complete.

Next learning step: Kubernetes Security ko aur deeply understand karna — ServiceAccount permissions, least privilege, token security aur workload identity ke practical implications.

Abhi is topic ke liye focus rakho:

- Identity vs Authorization
- Default vs Custom ServiceAccount
- Token vs Token Automount
- Role vs RoleBinding
- `serviceAccountName`
- `kubectl auth can-i`

