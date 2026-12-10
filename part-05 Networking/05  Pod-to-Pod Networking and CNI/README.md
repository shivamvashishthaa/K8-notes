# Kubernetes Pod Networking

## 1. Introduction: Kubernetes mein Pod Networking kaise work karti hai?

Pichhle topics mein humne Kubernetes ke networking resources dekhe the:

- ClusterIP Service
- NodePort Service
- LoadBalancer Service
- Ingress

Lekin ek fundamental question abhi baaki tha:

**Ek Pod doosre Pod se communicate kaise karta hai?**

Is video mein humne networking ko 4 levels par samjha:

1. Container-to-Container communication (same Pod)
2. Pod-to-Pod communication (same Node)
3. Pod-to-Pod communication (different Nodes)
4. CNI (Container Network Interface) ka role

Saath mein Services, DNS aur DaemonSet ko bhi ek end-to-end practical example mein connect kiya.

---

# 2. Kubernetes Pod Networking ka Fundamental Rule

Kubernetes networking ka sabse important rule:

> Every Pod gets its own IP address, and all containers inside that Pod share the same network namespace.

Iska matlab:

- Har Pod ka apna unique Pod IP hota hai.
- Same Pod ke containers ek hi network namespace share karte hain.
- Same Pod ke containers same Pod IP use karte hain.
- Same Pod ke containers same port space share karte hain.
- Ek container doosre container ko `localhost` ke through access kar sakta hai.

### Example

Maan lo ek Pod ke andar do containers hain:

- Container A: NGINX
- Container B: Curl Client

NGINX port `80` par listen kar raha hai.

Curl container request karega:

```bash
curl http://localhost:80
```

Request NGINX container tak pahunch jayegi.

**Aisa kyun?**

Kyunki dono containers same Pod ke andar hain aur same network namespace share karte hain.

### Important: Same Pod vs Separate Pods

| Property | Same Pod | Separate Pods |
|---|---|---|
| Network namespace | Shared | Separate |
| Pod IP | Same | Different |
| Port space | Shared | Separate |
| Communication | localhost | Pod IP / Service |
| Network isolation | Same Pod network | Different Pod networks |

### Important Port Conflict

Agar same Pod ke do containers dono port `80` par listen karne ki koshish karenge, toh port conflict hoga.

Example:

- NGINX container → port 80
- Another container → port 80

Dono same network namespace share kar rahe hain, isliye same IP aur same port par normally dono simultaneously bind nahi kar sakte.

Isi wajah se sidecar containers ko application ke saath compatible, alag ports use karne pad sakte hain.

---

# 3. Practical 1: Multi-Container Pod

Ab hum ek Pod create karenge jisme do containers honge:

1. `web` → NGINX
2. `client` → Curl image

Curl container ka purpose NGINX ko localhost ke through access karna hai.

### Step 1: Pod manifest create karo

File: `two-containers.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: two-containers-pod

spec:
  containers:
    - name: web
      image: nginx:latest

    - name: client
      image: curlimages/curl
      command: ["sleep", "3600"]
```

### YAML Explanation

**apiVersion: v1**

Pod Kubernetes ke core API group mein aata hai.

**kind: Pod**

Kubernetes ko batata hai ki hum Pod resource create kar rahe hain.

**metadata.name**

Pod ka naam define karta hai.

**spec.containers**

Pod ke andar chalne wale containers define karta hai.

**name**

Container ka naam define karta hai.

**image**

Container ke liye Docker image specify karta hai.

**command: ["sleep", "3600"]**

Curl container ko 3600 seconds tak alive rakhta hai, taaki hum manually uske andar jaakar commands execute kar saken.

### API Version kaise check karein?

API version yaad rakhna compulsory nahi hai.

```bash
kubectl api-resources | grep pod
```

Deployment ke liye:

```bash
kubectl api-resources | grep deployment
```

DaemonSet ke liye:

```bash
kubectl api-resources | grep daemonset
```

### Step 2: Pod create karo

```bash
kubectl apply -f two-containers.yaml
```

### Step 3: Pod status check karo

```bash
kubectl get pods
```

Expected readiness:

```text
NAME                  READY
two-containers-pod    2/2
```

`2/2` ka matlab dono containers ready hain.

### Step 4: Pod details inspect karo

```bash
kubectl describe pod two-containers-pod
```

Isme dono containers aur unki images verify kar sakte ho.

### Step 5: Client container ke andar jao

```bash
kubectl exec -it two-containers-pod -c client -- sh
```

Command breakdown:

- `exec` → Running Pod ke andar command execute karta hai.
- `-it` → Interactive terminal provide karta hai.
- `two-containers-pod` → Pod ka naam.
- `-c client` → Specific container select karta hai.
- `-- sh` → Container ke andar shell start karta hai.

### Step 6: NGINX ko localhost se access karo

Container ke andar:

```bash
curl http://localhost:80
```

Expected output mein NGINX welcome page milega.

**Experiment ka result:**

Humne NGINX ko access karne ke liye:

- Pod IP use nahi kiya.
- Service create nahi ki.
- Ingress use nahi kiya.

Sirf `localhost` use kiya, kyunki dono containers same Pod ka network namespace share kar rahe hain.

### Step 7: Container se bahar aaye bina external command execute karna

Terminal se bahar:

```bash
exit
```

Ab directly NGINX version check kar sakte hain:

```bash
kubectl exec two-containers-pod -c web -- nginx -v
```

---

# 4. Pod-to-Pod Communication

Ab scenario change karte hain.

Pehle humne ek Pod ke andar do containers rakhe the.

Ab hum do separate Pods create karenge:

- Backend Pod → NGINX
- Client Pod → Curl

Dono alag network namespaces aur alag Pod IPs use karenge.

## 4.1 Backend Pod create karo

File: `backend.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: backend-pod
  labels:
    app: backend

spec:
  containers:
    - name: backend
      image: nginx:latest
```

### Important Concepts

**metadata.labels**

Pod ko identify karne ke liye labels attach karta hai.

Example:

```yaml
labels:
  app: backend
```

Baad mein Service isi label ko selector ke through target kar sakti hai.

### Backend Pod create karo

```bash
kubectl apply -f backend.yaml
```

### Pod IP check karo

```bash
kubectl get pods -o wide
```

`-o wide` additional information deta hai, jaise:

- Pod IP
- Node name
- Pod status
- Pod ki placement

Example Pod IP:

```text
10.244.0.5
```

Tumhare cluster mein IP alag ho sakta hai.

## 4.2 Client Pod create karo

File: `client-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: client-pod

spec:
  containers:
    - name: client
      image: curlimages/curl
      command: ["sleep", "3600"]
```

Apply:

```bash
kubectl apply -f client-pod.yaml
```

Verify:

```bash
kubectl get pods -o wide
```

Ab humare paas do separate Pods hain.

## 4.3 Client se Backend Pod ko access karo

Client Pod ke andar enter karo:

```bash
kubectl exec -it client-pod -c client -- sh
```

Backend Pod ka IP use karke request bhejo:

```bash
curl http://<BACKEND_POD_IP>
```

Example:

```bash
curl http://10.244.0.5
```

Expected response:

```text
Welcome to nginx!
```

### Experiment ka conclusion

Ek Pod doosre Pod ko directly Pod IP ke through communicate kar sakta hai.

Is experiment mein:

- Service nahi thi.
- Ingress nahi tha.
- Client ne directly backend Pod IP access kiya.

Ye Kubernetes ke Pod networking model ko demonstrate karta hai.

---

# 5. Direct Pod IP use kyun nahi karna chahiye?

Ab important question:

Agar Pod-to-Pod communication directly work karti hai, toh Service ki zaroorat kyun hai?

Answer: **Pod IP stable nahi hota.**

### Example

Initially:

```text
Backend Pod
IP: 10.244.0.5
```

Client application mein agar humne IP hardcode kar diya:

```text
BACKEND_URL=http://10.244.0.5
```

Ab backend Pod delete ho gaya.

Naya Pod create hua:

```text
Backend Pod
IP: 10.244.0.7
```

Ab application purane IP `10.244.0.5` ko access karne ki koshish karegi, jo ab valid backend Pod nahi hai.

Isliye Pod IP ko application configuration mein hardcode karna reliable approach nahi hai.

### Practical: Pod delete karke IP change observe karo

```bash
kubectl get pods -o wide
```

Backend Pod delete karo:

```bash
kubectl delete pod backend-pod
```

Ab dobara check karo:

```bash
kubectl get pods -o wide
```

Manual Pod delete hone ke baad woh automatically recreate nahi hoga, kyunki humne Deployment nahi banaya tha.

Pod ko dobara create karo:

```bash
kubectl apply -f backend.yaml
```

Phir:

```bash
kubectl get pods -o wide
```

Naye Pod ka IP pehle wale se different ho sakta hai.

**Conclusion:** Pod IP dynamic hai. Stable access ke liye Kubernetes Service use karte hain.

---

# 6. Deployment ka Role: Pod Automatically Recreate kaise hota hai?

Ab hum direct Pod ke bajaye Deployment create karenge.

Deployment desired number of replicas maintain karta hai.

Example:

```text
Desired replicas = 3
```

Agar ek Pod delete ho jata hai, toh Deployment ka controller replacement Pod create karwata hai.

Deployment ReplicaSet ke through Pods manage karta hai.

## 6.1 Backend Deployment YAML

File: `backend-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend

spec:
  replicas: 3

  selector:
    matchLabels:
      app: backend

  template:
    metadata:
      labels:
        app: backend

    spec:
      containers:
        - name: backend
          image: nginx:latest
```

### Line-by-Line Explanation

**apiVersion: apps/v1**

Deployment apps API group ka resource hai.

**kind: Deployment**

Kubernetes ko batata hai ki Deployment create karna hai.

**metadata.name**

Deployment ka naam `backend` hai.

**replicas: 3**

Deployment ko 3 Pods maintain karne hain.

**selector.matchLabels**

Deployment un Pods ko select karega jinke labels match karte hain:

```yaml
app: backend
```

**template**

Ye Pod template define karta hai. Deployment isi template ke according Pods create karta hai.

**template.metadata.labels**

Create hone wale Pods ko `app: backend` label milega.

**template.spec.containers**

Pod ke andar kaunsa container aur image run hogi, woh define karta hai.

### Important: Selector aur Template Labels Match Hone Chahiye

Deployment selector:

```yaml
selector:
  matchLabels:
    app: backend
```

Pod template:

```yaml
template:
  metadata:
    labels:
      app: backend
```

Dono matching hone chahiye.

## 6.2 Deployment apply karo

```bash
kubectl apply -f backend-deployment.yaml
```

Verify:

```bash
kubectl get deployments
```

Pods check karo:

```bash
kubectl get pods -o wide
```

Expected:

```text
backend-xxxxx    Running
backend-yyyyy    Running
backend-zzzzz    Running
```

## 6.3 Pod delete karke self-healing verify karo

```bash
kubectl delete pod <BACKEND_POD_NAME>
```

Phir:

```bash
kubectl get pods -o wide
```

Deployment replacement Pod create kar dega.

Naye Pod ko different IP mil sakta hai.

### Deployment ka mental model

```text
Deployment
    |
    v
ReplicaSet
    |
    v
3 Backend Pods
```

Agar ek Pod delete hota hai:

```text
Desired replicas = 3
Current replicas = 2
        |
        v
ReplicaSet creates replacement
        |
        v
Current replicas = 3
```

**Important:** Deployment Pods ki lifecycle manage karta hai. Stable network identity provide karna Service ka role hai.

---

# 7. Networking Across Multiple Kubernetes Nodes

Ab tak humne Pod-to-Pod communication same Node par test ki thi.

Ab important question:

**Agar Pod A Node 1 par hai aur Pod B Node 2 par hai, toh kya dono communicate kar sakte hain?**

Answer: Yes.

Kubernetes networking model ke according, cluster network properly configured hone par Pods different Nodes ke across bhi directly communicate kar sakte hain.

Iske liye cluster networking implementation responsible hoti hai.

## 7.1 Multi-Node Minikube Cluster create karo

Existing cluster ko disturb kiye bina separate Minikube profile create kar sakte hain.

```bash
minikube start -p networking-demo --nodes 2
```

Command breakdown:

- `minikube start` → Cluster start karta hai.
- `-p networking-demo` → Cluster ka profile name.
- `--nodes 2` → Two-node cluster create karta hai.

Profile list:

```bash
minikube profile list
```

Specific profile ke nodes:

```bash
kubectl --context networking-demo get nodes -o wide
```

Ya profile switch karne ke baad:

```bash
kubectl config use-context networking-demo
kubectl get nodes -o wide
```

Context ka matlab: kubectl ko batana ki kis Kubernetes cluster aur context ke against commands execute karni hain.

> Note: Minikube profile aur context ke exact names environment ke according differ kar sakte hain.

---

# 8. DaemonSet: Har Eligible Node par Pod

Ab requirement hai:

Har Node par ek networking test Pod run karna hai.

Iske liye DaemonSet useful hai.

### DaemonSet kya karta hai?

DaemonSet ensure karta hai ki har eligible Node par uske managed Pod ki ek copy run ho.

Example:

```text
Kubernetes Cluster

Node 1                 Node 2
  |                      |
  v                      v
Network Test Pod      Network Test Pod
```

Agar eligible Node add hota hai, DaemonSet us par bhi Pod create karne ka kaam karta hai.

## 8.1 DaemonSet YAML

File: `network-test.yaml`

```yaml
apiVersion: apps/v1
kind: DaemonSet

metadata:
  name: network-test

spec:
  selector:
    matchLabels:
      app: network-test

  template:
    metadata:
      labels:
        app: network-test

    spec:
      containers:
        - name: web
          image: nginx:latest
```

### Explanation

**apiVersion: apps/v1**

DaemonSet apps/v1 API group mein aata hai.

**kind: DaemonSet**

Kubernetes ko DaemonSet resource create karne ke liye batata hai.

**metadata.name**

DaemonSet ka naam.

**selector.matchLabels**

DaemonSet ke managed Pods ko identify karta hai.

**template**

DaemonSet ke Pods ka template define karta hai.

**template.metadata.labels**

Pods ko `app: network-test` label deta hai.

**containers**

Har managed Pod ke andar NGINX container run hoga.

### Step 2: DaemonSet apply karo

```bash
kubectl apply -f network-test.yaml
```

### Step 3: DaemonSet verify karo

```bash
kubectl get daemonsets
```

### Step 4: Pods aur Nodes check karo

```bash
kubectl get pods -o wide -l app=network-test
```

Yahan:

- `-o wide` → Node name aur Pod IP bhi show karta hai.
- `-l app=network-test` → Sirf matching label wale Pods show karta hai.

Expected arrangement:

```text
Node 1 → One network-test Pod
Node 2 → One network-test Pod
```

Actual Node names aur Pod IPs different ho sakte hain.

---

# 9. Different Nodes ke Pods ke Beech Communication Test

Ab hum ek temporary Curl Pod create karenge.

```bash
kubectl run curl \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Command breakdown:

- `run curl` → curl naam ka Pod create karta hai.
- `--image` → Curl container image specify karta hai.
- `--restart=Never` → Pod create karta hai, Deployment nahi.
- `--command` → Image ke default command ko override karta hai.
- `-- sleep 3600` → Container ko alive rakhta hai.

Pods check karo:

```bash
kubectl get pods -o wide
```

Network test Pods ke IPs aur Node placement identify karo:

```bash
kubectl get pods -o wide -l app=network-test
```

Curl Pod ke andar enter karo:

```bash
kubectl exec -it curl -- sh
```

Ab dono Nodes par running NGINX Pods ko access karo:

```bash
curl http://<NODE_1_POD_IP>
```

```bash
curl http://<NODE_2_POD_IP>
```

Expected response:

```text
Welcome to nginx!
```

### Experiment ka conclusion

Client Pod se humne:

- Same Node ke Pod ko access kiya.
- Different Node ke Pod ko access kiya.

Isse prove hota hai ki cluster networking Pods ke beech cross-node communication provide karti hai.

Traffic ko source Node se destination Node tak pahunchane mein cluster network ki implementation ka role hota hai.

---

# 10. CNI – Container Network Interface

Ab main question:

**Pod ko IP address kaun deta hai? Pods ko network se kaun connect karta hai? Different Nodes ke beech connectivity kaun implement karta hai?**

Yahan CNI aata hai.

CNI ka full form:

**Container Network Interface**

CNI ek standard interface hai jiske through container runtime networking plugins ke saath interact kar sakta hai.

Kubernetes networking model define karta hai, lekin actual networking implementation cluster ke networking solution aur runtime ke through provide hoti hai.

### CNI Plugin ke Responsibilities

CNI implementation networking setup mein help karti hai:

1. Pod ke liye network interface configure karna.
2. Pod ko IP address assign karne mein help karna.
3. Pod ko network se connect karna.
4. Pods ke beech connectivity implement karna.
5. Network configuration aur cleanup mein help karna.

### Common CNI Implementations

Video mein kuch examples mention kiye gaye:

- Calico
- Cilium
- Flannel

In sabko yaad karne se zyada important hai CNI ka purpose samajhna.

### Important Difference

Incorrect understanding:

```text
Kubernetes Networking = Calico
```

Correct understanding:

```text
Kubernetes
    |
    | Defines networking expectations
    v
Container Runtime + CNI Plugin
    |
    | Implements networking
    v
Pod Network
```

Kubernetes networking model define karta hai.

CNI-based networking implementation us model ko actual cluster environment mein implement karne mein help karti hai.

---

# 11. CNI, Pod Networking aur Service ka Relationship

Ab tak humne do different problems dekhi hain.

### Problem 1: Pod-to-Pod Connectivity

Ek Pod doosre Pod se kaise communicate karega?

Solution:

**Pod Network**, jiska implementation cluster networking solution provide karta hai.

### Problem 2: Stable Application Access

Pod IP change ho jaye toh application backend ko kaise access karegi?

Solution:

**Kubernetes Service**

Service ek stable network endpoint provide karti hai aur matching backend Pods tak traffic route karti hai.

### Architecture

```text
Client Pod
    |
    | Calls backend-service
    v
Backend Service
    |
    | Selects matching Pods
    v
-----------------------------
|            |              |
v            v              v
Backend 1   Backend 2      Backend 3
```

Service application execute nahi karti.

Application Pods ke andar run hoti hai.

Service traffic ko eligible backend Pods tak direct karne ka stable abstraction provide karti hai.

---

# 12. Practical: Backend Service Create Karna

Ab hum DaemonSet ke through create hue NGINX Pods ko Service se expose karenge.

File: `backend-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  selector:
    app: network-test

  ports:
    - port: 80
      targetPort: 80

  type: ClusterIP
```

### YAML Explanation

**apiVersion: v1**

Service core Kubernetes API resource hai.

**kind: Service**

Kubernetes ko batata hai ki Service create karni hai.

**metadata.name**

Service ka naam `backend-service` hai.

**spec.selector**

Service matching label wale Pods ko select karegi:

```yaml
selector:
  app: network-test
```

Ye label DaemonSet ke Pod template mein define kiya gaya tha.

**ports.port: 80**

Service jis port par requests receive karegi.

**targetPort: 80**

Backend container ke jis port par traffic forward hoga.

**type: ClusterIP**

Service ko cluster ke andar accessible banata hai.

### Step 1: Service create karo

```bash
kubectl apply -f backend-service.yaml
```

### Step 2: Service verify karo

```bash
kubectl get svc
```

### Step 3: Endpoints check karo

```bash
kubectl get endpoints backend-service
```

Endpoints mein matching backend Pod IPs aur ports dekh sakte ho.

### Step 4: EndpointSlices check karo

```bash
kubectl get endpointslices
```

EndpointSlice Service ke backend endpoints ko represent karta hai aur large endpoint sets ko manage karne ke liye scalable mechanism provide karta hai.

Specific Service ke EndpointSlices:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=backend-service
```

### Important

Agar Service create ho gayi hai lekin endpoints nahi dikh rahe, toh sabse pehle:

- Service selector check karo.
- Pod labels check karo.
- Pods ready hain ya nahi check karo.
- Service ka targetPort verify karo.

---

# 13. Service Name se Backend Access Karna

Ab Curl Pod ke andar jao:

```bash
kubectl exec -it curl -- sh
```

Direct Pod IP ke bajaye Service name use karo:

```bash
curl http://backend-service
```

Expected response:

```text
Welcome to nginx!
```

### Isme kya hua?

Client ne backend Pod ka IP use nahi kiya.

Client ne Service ka DNS name use kiya:

```text
backend-service
```

Kubernetes DNS Service ke liye records provide karta hai.

Same namespace ke andar Service ko uske short name se resolve kiya ja sakta hai.

Different namespace mein generally fully qualified DNS name use hota hai:

```text
backend-service.<namespace>.svc.cluster.local
```

### Service DNS ka benefit

Application configuration mein:

```text
BACKEND_URL=http://backend-service
```

Isse application ko individual Pod IPs track nahi karne padte.

Pods delete aur recreate hone par Service apne eligible backend endpoints ko update kar sakti hai.

---

# 14. Final End-to-End Networking Experiment

Ab hum saare concepts ko ek saath connect karenge.

### Current Setup

```text
Kubernetes Cluster
|
|-- Node 1
|     |
|     |-- Network Test Pod
|
|-- Node 2
|     |
|     |-- Network Test Pod
|
|-- Curl Client Pod
|
|-- Backend Service
```

Network Test Pods DaemonSet se manage ho rahe hain.

Backend Service `app: network-test` label wale Pods ko select kar rahi hai.

### Step 1: Nodes verify karo

```bash
kubectl get nodes
```

### Step 2: DaemonSet Pods verify karo

```bash
kubectl get pods -o wide -l app=network-test
```

Check karo ki har eligible Node par Pod run ho raha hai.

### Step 3: Service verify karo

```bash
kubectl get svc backend-service
```

### Step 4: Client Pod ke andar jao

```bash
kubectl exec -it curl -- sh
```

### Step 5: Direct Pod IP se test karo

```bash
curl http://<POD_IP>
```

Expected:

```text
Welcome to nginx!
```

### Step 6: Service DNS se test karo

```bash
curl http://backend-service
```

Expected:

```text
Welcome to nginx!
```

Ab dono requests successful honi chahiye.

Difference:

- First request directly specific Pod IP ko target karti hai.
- Second request Service ko target karti hai.

### Step 7: Ek Backend Pod delete karo

Client shell se bahar aao:

```bash
exit
```

Network test Pods check karo:

```bash
kubectl get pods -o wide -l app=network-test
```

Kisi ek Pod ko delete karo:

```bash
kubectl delete pod <NETWORK_TEST_POD_NAME>
```

DaemonSet replacement Pod create karega.

Dobara check karo:

```bash
kubectl get pods -o wide -l app=network-test
```

Replacement Pod ka IP different ho sakta hai.

### Step 8: New Pod IP se direct request test karo

```bash
kubectl exec -it curl -- sh
```

```bash
curl http://<NEW_POD_IP>
```

### Step 9: Service name se request test karo

```bash
curl http://backend-service
```

Expected:

```text
Welcome to nginx!
```

### Final Experiment ka Result

Humne verify kiya:

1. DaemonSet har eligible Node par Pod maintain kar raha hai.
2. Pods ke beech direct Pod IP communication work kar rahi hai.
3. Pod delete hone par DaemonSet replacement Pod create kar raha hai.
4. Replacement Pod ko new IP mil sakta hai.
5. Service backend Pods ko select karti hai.
6. Service DNS name ke through application stable access kar sakti hai.

---

# 15. Complete Kubernetes Networking Flow

Ab poore topic ko ek diagram mein samjho:

```text
                  CLIENT APPLICATION
                         |
                         |
                         v
                backend-service
                   (DNS Name)
                         |
                         v
                 Kubernetes Service
                         |
                  Service Selector
                         |
              app = network-test
                         |
            +------------+------------+
            |                         |
            v                         v
       Backend Pod 1             Backend Pod 2
       Node 1                    Node 2
            |                         |
            +------------+------------+
                         |
                         v
                  Cluster Pod Network
                         |
                         v
                   CNI Plugin
```

### Har Component ka Role

| Component | Responsibility |
|---|---|
| Container | Application process run karta hai |
| Pod | Shared network namespace provide karta hai |
| Pod IP | Pod ki network identity |
| Pod Network | Pods ke beech connectivity |
| CNI | Networking implementation mein help karta hai |
| DaemonSet | Har eligible Node par Pod maintain karta hai |
| Deployment | Desired replica count maintain karta hai |
| Service | Stable endpoint aur backend routing |
| DNS | Service ko name se discover karna |

---

# 16. Important Commands Cheat Sheet

## Pods

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod <POD_NAME>
kubectl delete pod <POD_NAME>
kubectl apply -f pod.yaml
```

## Containers inside a Pod

```bash
kubectl exec -it <POD_NAME> -c <CONTAINER_NAME> -- sh
kubectl exec <POD_NAME> -c <CONTAINER_NAME> -- nginx -v
```

## Deployments

```bash
kubectl get deployments
kubectl describe deployment <DEPLOYMENT_NAME>
kubectl apply -f deployment.yaml
```

## DaemonSets

```bash
kubectl get daemonsets
kubectl describe daemonset <DAEMONSET_NAME>
kubectl get pods -o wide -l app=network-test
```

## Services

```bash
kubectl get svc
kubectl describe svc backend-service
kubectl get endpoints backend-service
kubectl get endpointslices
```

## Nodes

```bash
kubectl get nodes
kubectl get nodes -o wide
```

## Contexts

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context networking-demo
```

## CNI / API Resources

```bash
kubectl api-resources | grep pod
kubectl api-resources | grep deployment
kubectl api-resources | grep daemonset
kubectl api-resources | grep service
```

---

# 17. Troubleshooting Guide

## Problem 1: Pod READY 1/2 show ho raha hai

Possible reasons:

- Ek container start nahi hua.
- Image pull issue.
- Container crash ho raha hai.
- Readiness probe fail ho rahi hai.

Commands:

```bash
kubectl describe pod <POD_NAME>
kubectl logs <POD_NAME> -c <CONTAINER_NAME>
```

## Problem 2: localhost se NGINX access nahi ho raha

Check:

- Kya dono containers same Pod mein hain?
- Kya NGINX running hai?
- Kya NGINX port 80 par listen kar raha hai?
- Kya Curl command correct hai?

```bash
kubectl logs <POD_NAME> -c web
```

## Problem 3: Pod IP se communication fail ho rahi hai

Check:

- Destination Pod running hai?
- Correct Pod IP use ho raha hai?
- Container expected port par listen kar raha hai?
- Cluster networking/CNI healthy hai?
- Koi NetworkPolicy traffic block toh nahi kar rahi?

## Problem 4: Service create ho gayi, lekin endpoints empty hain

Check:

```bash
kubectl get pods --show-labels
kubectl describe svc backend-service
kubectl get endpoints backend-service
```

Common issue:

Service selector aur Pod labels match nahi kar rahe.

## Problem 5: Service DNS resolve nahi ho raha

Check:

```bash
kubectl exec -it curl -- sh
```

```bash
nslookup backend-service
```

Agar `nslookup` image mein available nahi hai, toh kisi DNS debugging image/container ka use karo.

Check:

- CoreDNS Pods healthy hain?
- Service correct namespace mein hai?
- Service name correct hai?
- Client Pod DNS configuration sahi hai?

## Problem 6: DaemonSet har Node par Pod nahi bana raha

Check:

```bash
kubectl get daemonsets
kubectl describe daemonset network-test
kubectl get nodes
```

Possible reasons:

- Node taints.
- Node selectors.
- Node affinity.
- Resource constraints.
- Pod scheduling restrictions.

DaemonSet har Node par blindly Pod nahi chalata; woh eligible Nodes par Pods schedule karta hai.

## Problem 7: YAML apply karte waqt error

Common mistakes:

- Incorrect indentation.
- `selector` ki spelling.
- `matchLabels` ki spelling.
- `labels` ki spelling.
- `containers` ki spelling.
- Incorrect API version.
- Incorrect `ports` structure.

YAML mein indentation bahut important hai.

Validation:

```bash
kubectl apply --dry-run=client -f network-test.yaml
```

---

# 18. Interview Questions and Answers

## Q1. What is Pod networking in Kubernetes?

Every Pod gets its own IP address. Kubernetes networking model allows Pods to communicate with other Pods across the cluster, including Pods running on different Nodes, provided networking is correctly configured.

## Q2. Do containers inside the same Pod share the same IP address?

Yes. Containers inside the same Pod share the Pod's network namespace and therefore use the same Pod IP address.

## Q3. How do containers inside the same Pod communicate?

They can communicate through `localhost` because they share the same network namespace.

## Q4. Can two containers inside the same Pod listen on the same port?

Normally, no. They share the same network namespace and port space. Binding the same IP and port creates a conflict.

## Q5. Can two Pods communicate directly without a Service?

Yes. Pods can communicate using their Pod IP addresses, assuming cluster networking allows the traffic.

## Q6. Why should we avoid hardcoding Pod IP addresses?

Pod IPs are dynamic. When a Pod is replaced, its new instance may receive a different IP address. Hardcoded IPs can become invalid.

## Q7. What is the role of a Kubernetes Service?

A Service provides a stable endpoint and routes traffic to eligible backend Pods selected through labels.

## Q8. What is CNI?

CNI stands for Container Network Interface. It defines a standard interface through which container runtimes interact with networking plugins to configure container networking.

## Q9. Does Kubernetes itself implement all networking?

Kubernetes defines the networking model and expectations. The actual networking implementation is provided by the cluster's networking solution, commonly through CNI plugins.

## Q10. Name some CNI plugins.

Examples:

- Calico
- Cilium
- Flannel

## Q11. Can Pods on different Nodes communicate directly?

Yes. Kubernetes networking model supports Pod-to-Pod communication across Nodes, assuming the cluster networking implementation is functioning correctly and policies do not block the traffic.

## Q12. What is a DaemonSet?

A DaemonSet ensures that a Pod runs on every eligible Node in the cluster. It is commonly useful for node-level agents such as logging, monitoring, and networking components.

## Q13. What happens when a Pod managed by a Deployment is deleted?

The ReplicaSet associated with the Deployment detects that the current replica count is below the desired count and creates a replacement Pod.

## Q14. What is the difference between Deployment and DaemonSet?

Deployment maintains a specified number of replicas.

DaemonSet maintains a Pod on every eligible Node.

## Q15. What is the difference between Pod IP and Service IP?

Pod IP identifies an individual Pod and can change when the Pod is replaced.

Service IP provides a stable endpoint for accessing a group of matching backend Pods.

## Q16. What is Kubernetes DNS?

Kubernetes DNS allows applications to discover Services and other supported DNS records by name instead of hardcoding IP addresses.

## Q17. What is EndpointSlice?

EndpointSlice represents the network endpoints associated with a Service. It provides a scalable way to manage backend endpoint information.

## Q18. Does a Service run the application?

No. The application runs inside Pods. Service provides a stable access point and routes traffic to selected backend Pods.

---

# 19. Practical Revision Checklist

## Theory

- [ ] Every Pod gets its own IP.
- [ ] Containers in the same Pod share a network namespace.
- [ ] Same-Pod containers can communicate through localhost.
- [ ] Same-Pod containers share the port space.
- [ ] Separate Pods have separate network namespaces.
- [ ] Pods can communicate through Pod IP.
- [ ] Pod IP can change after replacement.
- [ ] Deployment maintains desired replicas.
- [ ] DaemonSet runs Pods on eligible Nodes.
- [ ] CNI implements networking functionality.
- [ ] Service provides stable access.
- [ ] Kubernetes DNS enables Service discovery.
- [ ] EndpointSlice represents Service endpoints.

## Practical

- [ ] Create a multi-container Pod.
- [ ] Verify READY 2/2.
- [ ] Execute a command inside a specific container.
- [ ] Access NGINX through localhost.
- [ ] Create separate Backend and Client Pods.
- [ ] Access Backend using Pod IP.
- [ ] Delete a manually created Pod and recreate it.
- [ ] Create a three-replica Deployment.
- [ ] Delete one Deployment-managed Pod and observe replacement.
- [ ] Create a two-node Minikube cluster.
- [ ] Create a DaemonSet.
- [ ] Verify Pods on both eligible Nodes.
- [ ] Test cross-node Pod communication.
- [ ] Create a ClusterIP Service.
- [ ] Verify Endpoints and EndpointSlices.
- [ ] Access backend using Service DNS.
- [ ] Delete a DaemonSet-managed Pod and verify replacement.
- [ ] Test the Service again.

---

# 20. Final Mental Model – Most Important Takeaways

Is poore video ko 4 statements mein yaad rakho:

**1. Same Pod communication**

Containers same network namespace share karte hain, isliye localhost se communicate kar sakte hain.

**2. Pod-to-Pod communication**

Pods cluster Pod network ke through communicate karte hain, chahe woh same Node par ho ya different Nodes par.

**3. CNI**

CNI-based networking implementation Pod networking ko actual cluster mein configure aur implement karne mein help karti hai.

**4. Service + DNS**

Pod IP dynamic ho sakta hai. Service stable access provide karti hai aur DNS application ko Service ko naam se discover karne deta hai.

### Complete Flow

```text
Container
   |
   v
Pod Network Namespace
   |
   v
Pod IP
   |
   v
Cluster Pod Network
   |
   v
CNI Implementation
   |
   v
Other Pod

Client Application
   |
   v
Service DNS Name
   |
   v
Kubernetes Service
   |
   v
Eligible Backend Pods
```

**One-line revision:**

Same Pod ke containers `localhost` use karte hain, different Pods cluster network ke through communicate karte hain, CNI networking implement karta hai, aur Service + DNS changing Pod IPs se application ko isolate karte hain.
