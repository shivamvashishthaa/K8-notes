# Kubernetes Network Policies – Ingress & Egress

## 1. Introduction: Controlling Pod-to-Pod Traffic

Kubernetes cluster mein multiple applications run kar sakti hain:

- Frontend Application
- Backend Application
- Database

Normally in applications ke beech network communication possible hota hai. Lekin production environment mein humein control chahiye ki kaun-si application kis application se communicate kar sakti hai.

### Example: Frontend → Backend → Database

```text
       Frontend Pod
             |
             | HTTP Request
             v
        Backend Pod
             |
             | Database Request
             v
        Database Pod
```

**Requirement:**

- Frontend sirf Backend se communicate kare.
- Backend Database se communicate kare.
- Frontend directly Database ko access na kar sake.
- Koi random Pod Backend ya Database ko access na kar sake.

Is tarah ke network-level restrictions implement karne ke liye Kubernetes mein **NetworkPolicy** resource use hota hai.

NetworkPolicy humein define karne deta hai ki selected Pods ke liye incoming aur outgoing network traffic kaise control hoga.

---

## 2. What is a NetworkPolicy?

NetworkPolicy Kubernetes ka ek resource hai jo Pod-level network communication ko control karta hai.

Iske through hum define kar sakte hain:

1. Kaun-se Pods selected Pod ko traffic bhej sakte hain?
2. Selected Pod kin destinations ko traffic bhej sakta hai?
3. Kaun-se ports aur protocols par communication allowed hoga?

NetworkPolicy primarily labels aur selectors ka use karta hai.

### Example

Suppose humare paas ye Pods hain:

| Pod | Label |
|---|---|
| Frontend | `app: frontend` |
| Backend | `app: backend` |
| Database | `app: database` |

Hum Database ke liye policy bana sakte hain jo sirf Backend Pods se incoming traffic allow kare.

```text
Frontend  ───────X──────> Database
                         ^
                         |
Backend   ───────────────┘
```

Iska matlab Database ko directly Frontend se traffic accept nahi karna chahiye.

**Important:** NetworkPolicy rules selected Pod ke perspective se evaluate hote hain. Isi wajah se Ingress aur Egress ko samajhna important hai.

---

## 3. Ingress vs Egress

NetworkPolicy mein primarily do traffic directions hoti hain:

1. Ingress
2. Egress

### 3.1 Ingress – Incoming Traffic

Ingress ka matlab hai kisi selected Pod ke andar aane wala network traffic.

Example:

```text
Client Pod
    |
    | HTTP Request
    v
Backend Pod
```

Yahan Client Pod se Backend Pod ko bheja gaya request, Backend ke perspective se **Ingress Traffic** hai.

Ingress NetworkPolicy control karti hai:

- Kaun-se Pods selected Pod ko request bhej sakte hain?
- Kaun-se namespaces se traffic aa sakta hai?
- Kaun-se ports par incoming traffic allowed hai?

### 3.2 Egress – Outgoing Traffic

Egress ka matlab hai kisi selected Pod se bahar jaane wala network traffic.

Example:

```text
Backend Pod
    |
    | Database Request
    v
Database Pod
```

Yahan Backend Pod se Database Pod ko bheja gaya request, Backend ke perspective se **Egress Traffic** hai.

Egress NetworkPolicy control karti hai:

- Selected Pod kin Pods se communicate kar sakta hai?
- Kin destinations ko traffic bhej sakta hai?
- Kaun-se ports par outgoing traffic allowed hai?

### 3.3 Difference

| Ingress | Egress |
|---|---|
| Incoming traffic | Outgoing traffic |
| Pod ke andar aane wala traffic | Pod se bahar jaane wala traffic |
| Source ko control karta hai | Destination ko control karta hai |
| Example: Client → Backend | Example: Backend → Database |

**Remember:**

- Ingress = Traffic entering a Pod.
- Egress = Traffic leaving a Pod.

Dono selected Pod ke perspective se evaluate hote hain.

---

## 4. Creating a Minikube Cluster with Calico CNI

Ab practical implementation start karte hain.

NetworkPolicy enforcement ke liye aisa networking implementation chahiye jo NetworkPolicy support karta ho.

Is practical mein hum **Calico CNI** use karenge.

### 4.1 What is CNI?

CNI ka full form hai **Container Network Interface**.

CNI Kubernetes environment mein Pod networking provide karne ke liye use hota hai.

Ye networking plugin Pods ko network connectivity provide karta hai.

Examples:

- Calico
- Cilium
- Flannel

**Important:** Har CNI plugin NetworkPolicy enforcement support nahi karta. Sirf NetworkPolicy YAML create kar dene se traffic filtering automatically work nahi karegi. Cluster ka networking implementation NetworkPolicy support karna chahiye.

### 4.2 Create Minikube Profile

```bash
minikube start \
  --driver=docker \
  --cni=calico \
  -p network-policy-demo
```

Command explanation:

| Option | Meaning |
|---|---|
| `minikube start` | Minikube cluster start/create karta hai |
| `--driver=docker` | Docker ko virtualization/container driver banata hai |
| `--cni=calico` | Calico CNI configure karta hai |
| `-p network-policy-demo` | Cluster ka profile name set karta hai |

### 4.3 Switch Context

```bash
kubectl config use-context network-policy-demo
```

Ye command kubectl ko newly created Minikube profile ke context mein switch karti hai.

### 4.4 Verify Nodes

```bash
kubectl get nodes
kubectl get nodes -o wide
```

Expected state:

```text
NAME                  STATUS
network-policy-demo   Ready
```

Minikube ka single-node cluster control-plane aur worker responsibilities dono handle kar sakta hai.

### 4.5 Verify Calico Components

```bash
kubectl get pods -A
```

Calico components ke ready hone ka wait karo.

Cluster components verify karne ke liye:

```bash
kubectl get pods -n kube-system
```

Calico installation ke time kuch Pods Pending ya Initializing state mein ho sakte hain. Isliye cluster ko ready hone ka sufficient time do.

**Important:** NetworkPolicy practical start karne se pehle:

- Node `Ready` hona chahiye.
- Calico Pods `Running` hone chahiye.
- Networking components healthy hone chahiye.

---

## 5. Creating Namespace & Setting Context

Hum is practical ke liye separate Namespace create karenge.

### 5.1 Create Namespace

```bash
kubectl create namespace network-policy-demo
```

Namespace ka purpose resources ko logically isolate aur organize karna hai.

### 5.2 Set Default Namespace in Current Context

```bash
kubectl config set-context --current \
  --namespace=network-policy-demo
```

Ab humare kubectl context ka default Namespace `network-policy-demo` hoga.

Iska benefit ye hai ki har command mein baar-baar `-n network-policy-demo` specify nahi karna padega.

### 5.3 Verify Current Context

```bash
kubectl config view --minify
```

Current Namespace verify karne ke liye:

```bash
kubectl config view --minify \
  -o jsonpath='{..namespace}{"\n"}'
```

Agar Namespace configured hai, toh output:

```text
network-policy-demo
```

### Important

Agar manifest mein explicitly Namespace mention karte ho, toh Namespace pehle exist karna chahiye.

---

## 6. Creating Backend Deployment

Ab hum Backend application create karenge.

Demo ke liye Nginx image use karenge.

### 6.1 Create backend.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend
  namespace: network-policy-demo
  labels:
    app: backend

spec:
  replicas: 1

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### 6.2 Understand the Manifest

**API Version**

```yaml
apiVersion: apps/v1
```

Deployment resource ke liye API version.

**Kind**

```yaml
kind: Deployment
```

Kubernetes ko batata hai ki hum Deployment create kar rahe hain.

**Metadata**

```yaml
metadata:
  name: backend
  namespace: network-policy-demo
  labels:
    app: backend
```

Deployment ka naam, Namespace aur labels define karta hai.

**Replicas**

```yaml
replicas: 1
```

Deployment ek Pod maintain karega.

**Selector**

```yaml
selector:
  matchLabels:
    app: backend
```

Deployment un Pods ko manage karega jinke labels match karte hain.

**Pod Template**

```yaml
template:
  metadata:
    labels:
      app: backend
```

Deployment jo Pod create karega, usko `app: backend` label milega.

**Container**

```yaml
containers:
  - name: nginx
    image: nginx:1.27
    ports:
      - containerPort: 80
```

Pod ke andar Nginx container run hoga aur container port 80 use karega.

### 6.3 Apply Deployment

```bash
kubectl apply -f backend.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods -o wide
```

Expected Deployment state:

```text
NAME      READY
backend   1/1
```

---

## 7. Creating Backend Service

Deployment create karne ke baad Backend Pod ko stable network endpoint provide karne ke liye Service create karenge.

### 7.1 Why Service?

Pod IP permanent nahi hota.

Agar existing Pod terminate ho jaye aur Deployment new Pod create kare, toh new Pod ka IP different ho sakta hai.

Service ek stable DNS name provide karti hai jiske through hum Backend ko access kar sakte hain.

```text
Client Pod
    |
    | HTTP Request
    v
Backend Service
    |
    v
Backend Pod
    |
    v
Nginx Container
```

### 7.2 Append Service to backend.yaml

Deployment ke neeche three dashes (`---`) add karke second resource define kar sakte hain.

```yaml
---
apiVersion: v1
kind: Service

metadata:
  name: backend-service
  namespace: network-policy-demo

spec:
  type: ClusterIP

  selector:
    app: backend

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

### 7.3 Understand Service Configuration

**Service Type**

```yaml
type: ClusterIP
```

Cluster ke andar internal access provide karta hai.

**Selector**

```yaml
selector:
  app: backend
```

Service un Pods ko traffic forward karegi jinke paas `app: backend` label hai.

**Port**

```yaml
port: 80
```

Service ka port.

**Target Port**

```yaml
targetPort: 80
```

Backend container ka destination port.

### 7.4 Apply Manifest

```bash
kubectl apply -f backend.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get services
kubectl get pods -o wide
```

Backend Service ready honi chahiye.

---

## 8. Creating a BusyBox Client Pod

Ab ek Client Pod create karenge jo Backend Service ko HTTP request bhejega.

Iske liye BusyBox image use karenge.

BusyBox lightweight image hai jisme basic Linux aur networking utilities available hoti hain.

### 8.1 Create Client Pod

```bash
kubectl run client \
  --image=busybox:1.36 \
  --labels="app=client" \
  --restart=Never \
  --command -- sh -c "sleep 3600"
```

### 8.2 Command Explanation

| Option | Meaning |
|---|---|
| `kubectl run client` | Client naam ka Pod create karta hai |
| `--image=busybox:1.36` | BusyBox image use karta hai |
| `--labels="app=client"` | Pod ko label assign karta hai |
| `--restart=Never` | Standalone Pod create karta hai |
| `--command` | Image ke default command ke bajaye specified command run karta hai |
| `sh -c "sleep 3600"` | Container ko 1 hour tak running rakhta hai |

### 8.3 Verify Client Pod

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get pods -A
```

Expected Pods:

```text
NAME      READY   STATUS
backend   1/1     Running
client    1/1     Running
```

Dono Pods same Namespace mein hone chahiye.

---

## 9. Baseline: Testing Communication Without NetworkPolicy

Abhi tak humne koi NetworkPolicy create nahi ki hai.

Isliye baseline test karenge ki Client Backend Service ko access kar sakta hai ya nahi.

### 9.1 Send HTTP Request

```bash
kubectl exec client -- \
  wget -T 3 -qO- http://backend-service
```

### Command Explanation

| Option | Meaning |
|---|---|
| `kubectl exec client` | Client Pod ke andar command execute karta hai |
| `--` | kubectl options aur container command ko separate karta hai |
| `wget` | HTTP request send karta hai |
| `-T 3` | 3 seconds ka timeout |
| `-q` | Quiet mode |
| `-O-` | Response output ko terminal par print karta hai |

Expected output Nginx welcome page ka HTML hoga.

### 9.2 What Did We Verify?

```text
Client Pod
    |
    | HTTP Request
    v
Backend Service
    |
    v
Backend Pod
    |
    v
Nginx Welcome Page
```

Is test se confirm hua:

- Client Pod running hai.
- Backend Pod running hai.
- Backend Service properly configured hai.
- Client Backend se communicate kar sakta hai.

Ye humara baseline hai.

Ab NetworkPolicy apply karne ke baad isi communication ko dobara test karenge.

---

## 10. Deny All Ingress Traffic to Backend

Ab requirement hai:

Backend Pod kisi bhi Pod se incoming traffic accept nahi karega, jab tak hum explicitly allow na karein.

Iske liye NetworkPolicy create karenge jo Backend Pods ko select karegi aur Ingress rules ki empty list define karegi.

### 10.1 Create deny-backend-ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: deny-backend-ingress
  namespace: network-policy-demo

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress: []
```

### 10.2 Understand NetworkPolicy Manifest

**API Version**

```yaml
apiVersion: networking.k8s.io/v1
```

NetworkPolicy resource ka API version.

**Kind**

```yaml
kind: NetworkPolicy
```

Kubernetes ko batata hai ki hum NetworkPolicy create kar rahe hain.

**Metadata**

```yaml
metadata:
  name: deny-backend-ingress
  namespace: network-policy-demo
```

Policy ka naam aur Namespace.

**Pod Selector**

```yaml
podSelector:
  matchLabels:
    app: backend
```

Ye policy sirf un Pods par apply hogi jinke paas label `app: backend` hai.

**Policy Types**

```yaml
policyTypes:
  - Ingress
```

Batata hai ki policy incoming traffic ko control karegi.

**Ingress**

```yaml
ingress: []
```

Empty list ka matlab is policy ke through selected Pods ke liye koi incoming connection allow nahi hai.

### 10.3 Apply Policy

```bash
kubectl apply -f deny-backend-ingress.yaml
```

Verify:

```bash
kubectl get networkpolicies
kubectl describe networkpolicy deny-backend-ingress
```

### 10.4 Test Client Connection Again

```bash
kubectl exec client -- \
  wget -T 3 -qO- http://backend-service
```

Ab request timeout ya fail honi chahiye.

**Why?**

Pehle Client se Backend tak traffic allowed thi.

Ab Backend Pod par Ingress isolation apply ho gayi hai aur koi ingress rule traffic allow nahi kar raha.

```text
Client Pod
    |
    | HTTP Request
    X
Backend Pod
```

<ins>Important Concept:</ins>

`ingress: []` ka matlab selected Pod ke liye is policy mein zero ingress allow rules hain.

Ye poore Namespace ya cluster ke saare Pods ko block nahi karta. Sirf selected Pods ki incoming traffic policy affect hoti hai.

---

## 11. Allow Traffic from Trusted Client

Ab requirement change hoti hai.

Backend ko sabhi Pods se traffic block karni hai, lekin trusted Client Pod ko allow karna hai.

Trusted Client ki identification:

```yaml
app: client
```

Iske liye ek additional NetworkPolicy create karenge.

### 11.1 Create allow-client-ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-client-ingress
  namespace: network-policy-demo

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client

      ports:
        - protocol: TCP
          port: 80
```

### 11.2 Understand the Configuration

**Pod Selector**

```yaml
podSelector:
  matchLabels:
    app: backend
```

Policy Backend Pods par apply hogi.

**Policy Type**

```yaml
policyTypes:
  - Ingress
```

Incoming traffic control hogi.

**From**

```yaml
from:
  - podSelector:
      matchLabels:
        app: client
```

Traffic sirf un Pods se allow hogi jinke paas `app: client` label hai.

Yahan `namespaceSelector` specify nahi kiya gaya, isliye `podSelector` same Namespace ke Pods ko match karega.

**Ports**

```yaml
ports:
  - protocol: TCP
    port: 80
```

Sirf TCP port 80 par traffic allow hogi.

### 11.3 Apply Policy

```bash
kubectl apply -f allow-client-ingress.yaml
```

Verify:

```bash
kubectl get networkpolicies
kubectl describe networkpolicy allow-client-ingress
```

### 11.4 Important: NetworkPolicies Are Additive

Kubernetes NetworkPolicies additive hoti hain.

Iska matlab:

- Ek policy traffic deny kar rahi hai.
- Dusri policy selected traffic allow kar rahi hai.
- Dono policies ka effect combine hota hai.
- Ek policy dusri policy ko overwrite nahi karti.

Is example mein:

```text
deny-backend-ingress
          |
          v
  No ingress allowed
          |
          +
          |
allow-client-ingress
          |
          v
Allow app=client on TCP 80
```

Backend ke liye effective allowed ingress traffic ab trusted Client se TCP port 80 par hai.

### 11.5 Test Trusted Client

```bash
kubectl exec client -- \
  wget -T 3 -qO- http://backend-service
```

Expected result: Nginx welcome page.

**Why?**

Client Pod ka label `app=client` hai aur allow policy isi label ko match kar rahi hai.

Isliye Client Backend ko access kar sakta hai.

---

## 12. Testing with an Untrusted Client

Ab verify karenge ki koi doosra Pod Backend ko access kar sakta hai ya nahi.

Untrusted Client ka label hoga:

```yaml
app: untrusted
```

Ye trusted Client ke label se different hai.

### 12.1 Create Untrusted Client

```bash
kubectl run untrusted-client \
  --image=busybox:1.36 \
  --labels="app=untrusted" \
  --restart=Never \
  --command -- sh -c "sleep 3600"
```

### 12.2 Verify Pod

```bash
kubectl get pods --show-labels
```

Expected labels:

```text
NAME              LABELS
backend           app=backend
client            app=client
untrusted-client  app=untrusted
```

### 12.3 Test Untrusted Client

```bash
kubectl exec untrusted-client -- \
  wget -T 3 -qO- http://backend-service
```

Expected result: Request fail ya timeout hogi.

### 12.4 Why Does It Fail?

Allow policy mein selector hai:

```yaml
podSelector:
  matchLabels:
    app: client
```

Untrusted Client ke paas label hai:

```yaml
app: untrusted
```

Dono labels match nahi karte.

Isliye Untrusted Client ko Backend par TCP port 80 access nahi milega.

### 12.5 Final Ingress Flow

```text
                    Backend Pod
                         |
              Ingress Policy: TCP 80
                         |
             +-----------+-----------+
             |                       |
             v                       v
       app=client              app=untrusted
             |                       |
             v                       v
          ALLOWED                  BLOCKED
```

Is practical se humne verify kiya ki selected trusted Pods ko allow karke baaki Pods ko block kar sakte hain.

---

## 13. Egress: Creating a Database Pod

Ab tak humne Ingress demonstrate kiya.

Ab Egress implement karenge.

Requirement:

Client Pod ko:

- Database endpoint par TCP port `5432` access karna chahiye.
- Backend endpoint par outgoing connection nahi milna chahiye.

Is practical mein actual PostgreSQL database use nahi kar rahe. Hum Python se ek lightweight TCP server create karenge jo port 5432 par listen karega.

**Important:** Ye sirf network connectivity demonstration hai, real database nahi.

### 13.1 Create database.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: database
  namespace: network-policy-demo
  labels:
    app: database

spec:
  containers:
    - name: database-server
      image: python:3.12-alpine

      command:
        - python
        - -u
        - -c
        - |
          import socket

          server = socket.socket(
              socket.AF_INET,
              socket.SOCK_STREAM
          )

          server.setsockopt(
              socket.SOL_SOCKET,
              socket.SO_REUSEADDR,
              1
          )

          server.bind(("0.0.0.0", 5432))
          server.listen()

          print("Demo TCP server listening on port 5432")

          while True:
              connection, address = server.accept()

              print("Connection received from:", address)

              connection.sendall(
                  b"Database TCP connection successful\n"
              )

              connection.close()

      ports:
        - containerPort: 5432
          protocol: TCP
```

### 13.2 Understand Database Pod

**Image**

```yaml
image: python:3.12-alpine
```

Lightweight Python Alpine image use ho rahi hai.

**Command**

Python script ek TCP server create karti hai.

**Bind**

```python
server.bind(("0.0.0.0", 5432))
```

Server sabhi network interfaces par port 5432 listen karega.

**Listen**

```python
server.listen()
```

Incoming TCP connections accept karega.

**Response**

```python
connection.sendall(
    b"Database TCP connection successful\n"
)
```

Connection successful hone par client ko response send karega.

### 13.3 Apply Manifest

```bash
kubectl apply -f database.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

Logs check karo:

```bash
kubectl logs database
```

Expected log:

```text
Demo TCP server listening on port 5432
```

---

## 14. Egress Baseline: Test Before Applying Policy

Egress policy apply karne se pehle verify karenge ki Client dono endpoints ko access kar sakta hai.

### 14.1 Get Database Pod IP

```bash
DB_IP=$(kubectl get pod database \
  -o jsonpath='{.status.podIP}')

echo "$DB_IP"
```

Ye command Database Pod ka IP address variable mein store karegi.

### 14.2 Get Backend Pod IP

```bash
BACKEND_IP=$(kubectl get pods \
  -l app=backend \
  -o jsonpath='{.items[0].status.podIP}')

echo "$BACKEND_IP"
```

Ye command `app=backend` label wale Pod ka IP address retrieve karegi.

### 14.3 Test Database TCP Connectivity

```bash
kubectl exec client -- \
  nc -w 3 -v "$DB_IP" 5432
```

Expected output:

```text
Database TCP connection successful
```

Agar BusyBox build mein `nc` available nahi hai, toh pehle `kubectl exec client -- nc --help` se verify karo.

### 14.4 Test Backend Connectivity Directly

```bash
kubectl exec client -- \
  wget -T 3 -qO- "http://$BACKEND_IP"
```

Expected result: Nginx welcome page.

### 14.5 Baseline Conclusion

Policy apply karne se pehle:

| Connection | Result |
|---|---|
| Client → Database:5432 | Allowed |
| Client → Backend:80 | Allowed |

Dono connections successful hain.

Ab Egress NetworkPolicy apply karenge.

---

## 15. Creating the Egress NetworkPolicy

Ab hum Client Pod ki outgoing traffic restrict karenge.

Requirement:

- Client ko Database Pod ke TCP port 5432 par connect karne dena hai.
- Client ko Backend Pod ke port 80 par connect nahi karne dena hai.

### 15.1 Create client-egress-policy.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: client-egress-policy
  namespace: network-policy-demo

spec:
  podSelector:
    matchLabels:
      app: client

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database

      ports:
        - protocol: TCP
          port: 5432
```

### 15.2 Understand Egress Policy

**Pod Selector**

```yaml
podSelector:
  matchLabels:
    app: client
```

Ye policy sirf Client Pod ko select karegi.

**Policy Types**

```yaml
policyTypes:
  - Egress
```

Outgoing traffic control hogi.

**Egress Destination**

```yaml
egress:
  - to:
      - podSelector:
          matchLabels:
            app: database
```

Outgoing traffic sirf `app: database` label wale Pods ki taraf allow hogi.

Yahan Namespace selector nahi diya gaya hai, isliye destination Pod same Namespace mein match hoga.

**Ports**

```yaml
ports:
  - protocol: TCP
    port: 5432
```

Sirf TCP port 5432 allow hoga.

### 15.3 Apply Policy

```bash
kubectl apply -f client-egress-policy.yaml
```

Verify:

```bash
kubectl get networkpolicies
kubectl describe networkpolicy client-egress-policy
```

---

## 16. Testing Egress Policy

Ab verify karenge ki Egress policy expected behavior follow kar rahi hai ya nahi.

### 16.1 Test Database Connectivity

```bash
kubectl exec client -- \
  nc -w 3 -v "$DB_IP" 5432
```

Expected output:

```text
Database TCP connection successful
```

**Why successful?**

Egress policy explicitly allow kar rahi hai:

- Destination label: `app=database`
- Protocol: TCP
- Port: 5432

Isliye Client Database TCP server ko access kar sakta hai.

### 16.2 Test Backend Connectivity

```bash
kubectl exec client -- \
  wget -T 3 -qO- "http://$BACKEND_IP"
```

Expected result: Request timeout ya fail hogi.

**Why failed?**

Egress policy mein sirf Database destination allowed hai.

Backend ka label hai:

```yaml
app: backend
```

Database ka label hai:

```yaml
app: database
```

Backend destination Egress rule se match nahi karta.

Isliye Client se Backend ki outgoing connection block ho jaati hai.

### 16.3 Important: Source and Destination Both Must Permit Traffic

Network communication ke successful hone ke liye source aur destination dono ki applicable NetworkPolicies ko connection allow karna hota hai.

Example:

```text
Client Pod
    |
    | Egress: TCP 5432 allowed
    v
Database Pod
```

Client ke Egress rules allow kar rahe hain aur Database par koi restrictive Ingress policy nahi hai, toh connection successful ho sakta hai.

Ab Backend connection dekho:

```text
Client Pod
    |
    | Egress: Backend not allowed
    X
Backend Pod
```

Client ki Egress policy hi connection block kar deti hai.

Aur Backend ki Ingress policy bhi sirf trusted Client label `app=client` se TCP port 80 allow karti hai.

**Key Takeaway:**

Destination ki Ingress permission, source ki Egress restriction ko override nahi karti.

Isi tarah source ki Egress permission destination ki Ingress restriction ko override nahi karti.

Dono sides ki applicable policies connection permit karni chahiye.

---

## 17. Complete NetworkPolicy Recap

Is video mein humne do major network controls implement kiye:

### 17.1 Ingress

Ingress selected Pod ke incoming traffic ko control karta hai.

Example:

```yaml
policyTypes:
  - Ingress

ingress:
  - from:
      - podSelector:
          matchLabels:
            app: client

    ports:
      - protocol: TCP
        port: 80
```

Meaning:

`app=client` wale Pods se TCP port 80 par incoming traffic allow karo.

### 17.2 Egress

Egress selected Pod ke outgoing traffic ko control karta hai.

Example:

```yaml
policyTypes:
  - Egress

egress:
  - to:
      - podSelector:
          matchLabels:
            app: database

    ports:
      - protocol: TCP
        port: 5432
```

Meaning:

Selected source Pod ko `app=database` wale Pods ke TCP port 5432 par outgoing traffic allow karo.

### 17.3 Complete Practical Flow

```text
                  INGRESS DEMO

Client (app=client)
        |
        | TCP 80
        v
   Backend Pod
        ^
        |
        X
Untrusted Client (app=untrusted)


                  EGRESS DEMO

      Client Pod
          |
          | TCP 5432
          v
     Database Pod
          |
       ALLOWED


      Client Pod
          |
          | TCP 80
          X
      Backend Pod
          |
       BLOCKED
```

### 17.4 Labels and Selectors Are Critical

NetworkPolicy ka behavior labels aur selectors par depend karta hai.

Example:

```yaml
podSelector:
  matchLabels:
    app: backend
```

Agar actual Pod ka label `app=back-end` hai, toh policy us Pod ko select nahi karegi.

Isliye labels aur selectors mein exact matching bahut important hai.

---

## 18. Important Concepts to Remember

### 18.1 NetworkPolicies Are Additive

Multiple NetworkPolicies ek saath apply ho sakti hain.

Allow rules combine hoti hain. Ek policy ka empty rule set dusri policy ke explicitly allowed traffic ko cancel nahi karta.

### 18.2 NetworkPolicy Is Pod-Level

NetworkPolicy selected Pods par apply hoti hai, directly Deployment ya Service par nahi.

Hum Deployment ke Pods ko labels ke through select karte hain.

### 18.3 Ingress and Egress Are Independent

Agar source Pod ki Egress allowed hai, iska matlab destination Pod ki Ingress automatically allowed nahi ho jaati.

Dono directions ko independently evaluate karna hota hai.

### 18.4 Empty Ingress Rules

```yaml
policyTypes:
  - Ingress

ingress: []
```

Selected Pod ke liye koi ingress connection allow nahi karta.

### 18.5 Empty Egress Rules

```yaml
policyTypes:
  - Egress

egress: []
```

Selected Pod ke liye koi egress connection allow nahi karta.

### 18.6 NetworkPolicy Enforcement Depends on CNI

NetworkPolicy resource Kubernetes API mein create ho sakta hai, lekin enforcement ke liye NetworkPolicy-compatible networking implementation chahiye.

Is practical mein humne Calico use kiya.

### 18.7 NetworkPolicy Does Not Replace Application Security

NetworkPolicy network-level protection provide karti hai.

Ye application authentication, authorization, TLS, database credentials ya application-level validation ka replacement nahi hai.

Production mein in sabhi security layers ki zarurat hoti hai.

---

## 19. Troubleshooting

### Problem 1: NetworkPolicy Create Ho Gayi, Lekin Traffic Block Nahi Ho Raha

Possible reasons:

- CNI NetworkPolicy enforcement support nahi karta.
- Calico components healthy nahi hain.
- Pod selector incorrect hai.
- Namespace mismatch hai.
- Policy expected Pod ko select nahi kar rahi.

Commands:

```bash
kubectl get pods -A
kubectl get networkpolicies
kubectl describe networkpolicy <policy-name>
kubectl get pods --show-labels
```

### Problem 2: Trusted Client Bhi Connect Nahi Kar Pa Raha

Check karo:

1. Client ka label correct hai?
2. Backend ka label correct hai?
3. NetworkPolicy same Namespace mein hai?
4. Ingress port 80 hai?
5. Protocol TCP hai?
6. Backend Service correct Pod ko select kar rahi hai?

Commands:

```bash
kubectl get pods --show-labels

kubectl describe networkpolicy allow-client-ingress

kubectl describe pod backend
kubectl get svc backend-service
```

### Problem 3: Egress Policy Apply Karne Ke Baad DNS Fail Ho Raha Hai

Agar kisi Pod par Egress isolation apply kar di aur sirf ek destination allow kiya, toh DNS queries bhi block ho sakti hain.

DNS usually UDP/TCP port 53 use karta hai.

Agar application ko DNS resolution chahiye, toh appropriate DNS destination aur port ke liye additional Egress rule allow karna padega.

Example:

```yaml
egress:
  - to:
      - podSelector:
          matchLabels:
            k8s-app: kube-dns

    ports:
      - protocol: UDP
        port: 53

      - protocol: TCP
        port: 53
```

**Important:** Ye selector example common kube-dns labeling ko assume karta hai. Actual cluster mein CoreDNS Pods ke labels aur Namespace verify karna zaroori hai. Cross-Namespace DNS access ke liye `namespaceSelector` bhi configure karna hoga.

### Problem 4: Backend Service Work Nahi Kar Rahi

Check:

```bash
kubectl get svc backend-service
kubectl get endpoints backend-service
kubectl get pods -o wide
```

Modern Kubernetes mein EndpointSlices bhi inspect kar sakte ho:

```bash
kubectl get endpointslices
```

Service selector aur Pod labels match hone chahiye.

### Problem 5: Database TCP Connection Fail Ho Raha Hai

Check:

```bash
kubectl get pod database -o wide
kubectl logs database
kubectl describe pod database
```

Verify:

- Database Pod Running hai.
- Python TCP server port 5432 par listen kar raha hai.
- Egress policy destination selector match kar raha hai.
- TCP port 5432 allow hai.
- Destination ki applicable Ingress policy connection block nahi kar rahi.

### Problem 6: YAML Apply Error

Commands:

```bash
kubectl apply -f <file-name>.yaml
kubectl describe networkpolicy <policy-name>
kubectl get networkpolicies -o yaml
```

Common mistakes:

- Incorrect API version.
- `policyTypes` ki spelling galat.
- `Ingress` ki jagah `ingress` likhna.
- `Egress` ki jagah `egress` likhna.
- Incorrect indentation.
- `ports` ka wrong nesting.
- Pod label mismatch.

Canonical values:

```yaml
policyTypes:
  - Ingress
  - Egress
```

`policyTypes` ke values case-sensitive hain.

---

## 20. Cleanup

Practical complete hone ke baad resources clean kar sakte ho.

```bash
kubectl delete namespace network-policy-demo
```

Ye Namespace ke andar created resources delete kar dega.

Agar Minikube cluster bhi remove karna hai:

```bash
minikube delete -p network-policy-demo
```

**Warning:** Minikube profile delete karne se us cluster ke saare resources remove ho jayenge. Agar cluster ko future practical ke liye preserve karna hai, toh delete command execute mat karna.

---

## 21. Interview Questions & Answers

### Q1. What is Kubernetes NetworkPolicy?

NetworkPolicy is a Kubernetes resource used to control network communication to and from selected Pods based on labels, namespaces, ports, and protocols.

### Q2. What is Ingress in Kubernetes NetworkPolicy?

Ingress refers to incoming network traffic to a selected Pod. Ingress rules define which sources can communicate with that Pod.

### Q3. What is Egress in Kubernetes NetworkPolicy?

Egress refers to outgoing network traffic from a selected Pod. Egress rules define which destinations the selected Pod can communicate with.

### Q4. What is the difference between Ingress and Egress?

Ingress controls incoming traffic to a Pod, whereas Egress controls outgoing traffic from a Pod.

### Q5. Does NetworkPolicy apply to Deployments or Pods?

NetworkPolicy selects Pods using `podSelector`. A Deployment's Pods can be selected using their labels.

### Q6. What happens when we create a NetworkPolicy with an empty Ingress rule?

```yaml
policyTypes:
  - Ingress

ingress: []
```

The selected Pods become ingress-isolated by that policy, and no incoming connections are allowed through its rules.

### Q7. Are Kubernetes NetworkPolicies additive?

Yes. Multiple NetworkPolicies selecting the same Pod combine their allowed traffic rules. An additional allow policy can allow traffic that another policy does not allow.

### Q8. Does an Ingress allow rule automatically allow outgoing traffic?

No. Ingress and Egress are independent. The source Pod's applicable Egress policy must also allow the connection.

### Q9. Does an Egress allow rule automatically allow incoming traffic at the destination?

No. The destination Pod's applicable Ingress policy must also allow the connection.

### Q10. Does Kubernetes enforce NetworkPolicies by itself?

Kubernetes provides the NetworkPolicy API, but enforcement depends on a networking implementation that supports NetworkPolicy, such as Calico or Cilium.

### Q11. What is the purpose of podSelector?

`podSelector` identifies which Pods a NetworkPolicy applies to.

### Q12. What is the purpose of namespaceSelector?

`namespaceSelector` selects source or destination Namespaces using Namespace labels.

### Q13. What happens if we enable Egress isolation but don't allow DNS traffic?

DNS resolution can fail because DNS requests are outgoing traffic and may be blocked by the Egress policy.

### Q14. Can NetworkPolicy replace application-level authentication?

No. NetworkPolicy provides network-level access control. Application-level authentication and authorization are still required.

### Q15. What is the default NetworkPolicy behavior?

By default, Pods are non-isolated for ingress and egress. They can communicate unless applicable NetworkPolicies isolate them and restrict the traffic.

---

## 22. Practical Checklist

- [ ] Minikube cluster Calico CNI ke saath create kiya.
- [ ] Correct Minikube context select kiya.
- [ ] NetworkPolicy Namespace create kiya.
- [ ] Namespace ko current context mein configure kiya.
- [ ] Backend Deployment create kiya.
- [ ] Backend Service create ki.
- [ ] BusyBox Client Pod create kiya.
- [ ] NetworkPolicy se pehle baseline connectivity verify ki.
- [ ] Backend ke liye deny-all Ingress policy apply ki.
- [ ] Client connection block hone ko verify kiya.
- [ ] Trusted Client ke liye allow Ingress policy create ki.
- [ ] Trusted Client connection successful verify ki.
- [ ] Untrusted Client create kiya.
- [ ] Untrusted Client connection block verify ki.
- [ ] Python TCP Database Pod create kiya.
- [ ] Database port 5432 baseline connectivity verify ki.
- [ ] Backend port 80 baseline connectivity verify ki.
- [ ] Client Egress policy apply ki.
- [ ] Database port 5432 connection successful verify ki.
- [ ] Backend connection block verify ki.
- [ ] NetworkPolicy resources aur labels inspect kiye.

---

## 23. Kubernetes NetworkPolicy Cheat Sheet

### Important Commands

```bash
# Current cluster nodes
kubectl get nodes

# All Pods across Namespaces
kubectl get pods -A

# Current Namespace Pods
kubectl get pods

# Pods with labels
kubectl get pods --show-labels

# Create Namespace
kubectl create namespace network-policy-demo

# Apply NetworkPolicy
kubectl apply -f network-policy.yaml

# List NetworkPolicies
kubectl get networkpolicies

# Describe NetworkPolicy
kubectl describe networkpolicy <policy-name>

# Get NetworkPolicy YAML
kubectl get networkpolicy <policy-name> -o yaml

# Test HTTP connectivity
kubectl exec client -- wget -T 3 -qO- http://backend-service

# Execute command inside Pod
kubectl exec <pod-name> -- <command>

# Pod IP
kubectl get pod <pod-name> -o wide

# Pod logs
kubectl logs <pod-name>

# Delete Namespace
kubectl delete namespace network-policy-demo
```

### Ingress Template

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-ingress
  namespace: network-policy-demo

spec:
  podSelector:
    matchLabels:
      app: backend

  policyTypes:
    - Ingress

  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: client

      ports:
        - protocol: TCP
          port: 80
```

### Egress Template

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy

metadata:
  name: allow-egress
  namespace: network-policy-demo

spec:
  podSelector:
    matchLabels:
      app: client

  policyTypes:
    - Egress

  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database

      ports:
        - protocol: TCP
          port: 5432
```

---

## 24. Final Mental Model

NetworkPolicy ko samajhne ka sabse simple way:

**Ingress = Kaun mere Pod ke andar aa sakta hai?**

**Egress = Mera Pod kahan bahar ja sakta hai?**

Example:

```text
                 INGRESS

       Client Pod
            |
            | Allowed
            v
       Backend Pod


                 EGRESS

       Client Pod
            |
            | Allowed: TCP 5432
            v
       Database Pod
```

Production environment mein NetworkPolicy ka use karke hum application communication ko restrict kar sakte hain.

For example:

- Frontend → Backend: Allowed
- Frontend → Database: Blocked
- Backend → Database: Allowed
- Untrusted Pod → Backend: Blocked

Lekin yaad rakho:

1. NetworkPolicy selected Pods par apply hoti hai.
2. Labels aur selectors correct hone chahiye.
3. Ingress aur Egress independent directions hain.
4. Multiple NetworkPolicies additive hoti hain.
5. NetworkPolicy enforcement ke liye compatible CNI required hai.
6. Source ki Egress aur destination ki Ingress dono connection ko permit karni chahiye.

**Final Formula:**

`NetworkPolicy = Pod Selection + Traffic Direction + Source/Destination + Port + Protocol`

---

## 25. Next Topic

**Recommended next topic: Kubernetes NetworkPolicy – Namespace Selector, IPBlock & Advanced Rules**

Ismein hum cover karenge:

- `namespaceSelector`
- `podSelector` vs `namespaceSelector`
- `ipBlock`
- `except`
- Same Namespace vs Cross-Namespace communication
- DNS Egress rules
- Frontend → Backend → Database complete production-style traffic restrictions

Ye concepts NetworkPolicy ko real production microservices architecture mein effectively implement karne ke liye important hain.
