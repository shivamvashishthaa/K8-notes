# Kubernetes Service Types – Complete Notes

## 1. Introduction – Kubernetes mein Application ko Expose Kaise Karte Hain?

Previous concepts mein humne samjha tha ki Kubernetes Pods ephemeral hote hain.

Iska matlab:
- Pod delete ho sakta hai.
- Deployment automatically replacement Pod create kar sakta hai.
- Replacement Pod ko naya IP address mil sakta hai.
- Isliye directly Pod IP par depend karna reliable approach nahi hai.

Isi problem ko solve karne ke liye Kubernetes mein **Service** ka concept hota hai.

Service application ke liye ek stable network endpoint provide karti hai. Ye endpoint backend Pods tak traffic forward karne mein help karta hai.

Ab ek important question:

**Application ko kaun access karega?**

Kubernetes mein generally teen requirements ho sakti hain:

1. Ek Pod ko doosre Pod se communicate karna hai.
2. Humein apne laptop ya development environment se application access karni hai.
3. Internet par available users ko application access karni hai.

In requirements ke liye hum teen important Service Types use karte hain:

| Service Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Kubernetes Node ke port ke through access |
| LoadBalancer | External Load Balancer integration |

Important: Koi Service Type doosre se universally better nahi hai. Correct choice is baat par depend karti hai ki application ko access kaun karega.

---

## 2. Common Deployment – Nginx Application

Teeno Service Types ko practically samajhne ke liye hum ek hi Deployment create karenge.

Is Deployment mein Nginx ke 4 replicas honge.

### 2.1 Deployment Manifest

File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx

spec:
  replicas: 4

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

### 2.2 Manifest ko samjho

**apiVersion**

```yaml
apiVersion: apps/v1
```

Kubernetes ko batata hai ki Deployment resource ke liye kaunsa API version use ho raha hai.

**kind**

```yaml
kind: Deployment
```

Batata hai ki hum Kubernetes mein Deployment resource create kar rahe hain.

**metadata**

```yaml
metadata:
  name: nginx
```

Resource ka naam define karta hai.

**spec**

Deployment ki desired configuration define karta hai.

**replicas**

```yaml
replicas: 4
```

Kubernetes ko 4 Pods maintain karne ke liye kehta hai.

**selector**

```yaml
selector:
  matchLabels:
    app: nginx
```

Deployment ko batata hai ki woh kin Pods ko manage karega.

**template**

Pod create karne ka template define karta hai.

**labels**

```yaml
labels:
  app: nginx
```

Har created Pod ko `app=nginx` label milega.

Ye label bahut important hai, kyunki hamari Services isi label ke through backend Pods ko identify karengi.

**containerPort**

```yaml
containerPort: 80
```

Nginx container ke expected listening port ko describe karta hai.

Important: `containerPort` declare karne se application automatically externally expose nahi hoti. External ya stable network access ke liye Service jaise resources chahiye.

### 2.3 Deployment Apply Karna

```bash
kubectl apply -f deployment.yaml
```

Deployment check:

```bash
kubectl get deployments
```

Pods check:

```bash
kubectl get pods -o wide
```

`-o wide` ka use additional information dekhne ke liye hota hai, jaise Pod IP aur Node.

API resource information:

```bash
kubectl api-resources | grep deployment
```

Services ke liye:

```bash
kubectl api-resources | grep services
```

---

## 3. Pod Delete Hone Par IP Change Hota Hai

Ab maan lo hamare paas 4 Nginx Pods hain.

Har Pod ka apna IP address hai.

Example:

| Pod | Pod IP |
|---|---|
| nginx-pod-1 | 10.244.0.7 |
| nginx-pod-2 | 10.244.0.8 |
| nginx-pod-3 | 10.244.0.9 |
| nginx-pod-4 | 10.244.0.10 |

Ab ek Pod delete karte hain:

```bash
kubectl delete pod <pod-name>
```

Deployment apni desired replica count maintain karne ke liye replacement Pod create karega.

Example:

| Pod | Old IP | New IP |
|---|---|---|
| nginx-pod-4 | 10.244.0.10 | 10.244.0.11 |

Yahan important observation:

- Pod delete ho gaya.
- Deployment ne replacement Pod create kiya.
- Naye Pod ko different IP mila.

Agar doosri application directly old Pod IP use kar rahi thi, toh uska connection break ho sakta hai.

**Solution: Service**

Service ek stable endpoint provide karti hai aur eligible backend Pods ko select karke traffic forward karti hai.

---

## 4. Service Manifest ka Basic Structure

Kubernetes Service manifest mein bhi same four important fields hote hain:

1. apiVersion
2. kind
3. metadata
4. spec

Service ka API version:

```yaml
apiVersion: v1
```

Resource type:

```yaml
kind: Service
```

Service configuration:

```yaml
spec:
```

Service ke andar generally ye important properties hoti hain:

- `type`
- `selector`
- `ports`
- `port`
- `targetPort`
- `nodePort` (NodePort configuration mein)

---

## 5. ClusterIP Service

### 5.1 ClusterIP Kya Hai?

ClusterIP Kubernetes ki default Service Type hai.

Agar hum Service create karte waqt `type` specify nahi karte, toh Kubernetes default mein ClusterIP Service create karta hai.

ClusterIP ek stable internal endpoint provide karta hai.

Iska use tab hota hai jab application ko sirf Kubernetes cluster ke andar accessible hona chahiye.

Examples:
- Frontend Pod ko Backend API se communicate karna hai.
- Backend ko Database Service se communicate karna hai.
- Ek microservice ko doosri microservice access karni hai.

### 5.2 ClusterIP Manifest

File: `cluster-ip.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-cluster-ip

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
```

### 5.3 Manifest Explanation

**type**

```yaml
type: ClusterIP
```

Kubernetes ko batata hai ki internal ClusterIP Service create karni hai.

**selector**

```yaml
selector:
  app: nginx
```

Ye Service un Pods ko select karegi jinke paas label `app=nginx` hai.

Hamare Deployment ke Pod template mein bhi same label define kiya gaya tha.

Isliye Service Nginx Pods ko identify kar sakti hai.

**port**

```yaml
port: 80
```

Ye Service ka port hai. Clients Service ke is port par request bhejte hain.

**targetPort**

```yaml
targetPort: 80
```

Ye backend Pod/container application ka target port hai, jahan Service traffic forward karegi.

### 5.4 Service Create Karna

```bash
kubectl apply -f cluster-ip.yaml
```

Services check:

```bash
kubectl get svc
```

Detailed information:

```bash
kubectl describe svc nginx-cluster-ip
```

Output mein Service ka apna ClusterIP address dikhega.

Important:

**Ye IP kisi individual Pod ka IP nahi hai. Ye Service ka stable internal IP hai.**

Pod replace hone par Pod IP change ho sakta hai, lekin Service ka ClusterIP us Service ke lifetime mein stable rehta hai.

### 5.5 ClusterIP ko Test Karna

Cluster ke andar se Service access karne ke liye temporary curl Pod create kar sakte hain.

```bash
kubectl run curl \
  --image=curlimages/curl \
  -it \
  --rm \
  -- sh
```

Ab curl Pod ke shell ke andar:

```bash
curl http://nginx-cluster-ip
```

Ya Service ke ClusterIP se:

```bash
curl http://<cluster-ip>
```

Agar Nginx response milta hai, toh internal connectivity work kar rahi hai.

Traffic flow:

```text
Temporary Curl Pod
        |
        v
ClusterIP Service
        |
        v
One Eligible Nginx Pod
        |
        v
Nginx Response
```

### 5.6 Kya ClusterIP ko Laptop se Access Kar Sakte Hain?

Normally nahi.

ClusterIP internal cluster communication ke liye hota hai.

Agar hum apne laptop ke browser mein ClusterIP enter karte hain, toh laptop normally us internal Service IP tak directly route nahi kar sakta.

Example:

```text
Laptop Browser
      |
      v
ClusterIP Address
      |
      X
```

Isliye agar requirement hai ki external users application access karein, toh sirf ClusterIP sufficient nahi hai.

---

## 6. NodePort Service

### 6.1 NodePort Kya Hai?

NodePort Service application ko Kubernetes Node ke ek specific port ke through accessible banati hai.

Client request bhej sakta hai:

```text
http://<NODE-IP>:<NODE-PORT>
```

Kubernetes request ko Service aur phir eligible backend Pod tak forward karta hai.

NodePort generally useful hai:

- Development
- Testing
- Learning
- Simple external integration

### 6.2 NodePort Manifest

File: `node-port.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-node-port

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### 6.3 NodePort Manifest Explanation

**type**

```yaml
type: NodePort
```

Kubernetes ko batata hai ki Service NodePort type ki honi chahiye.

**selector**

```yaml
selector:
  app: nginx
```

Nginx Pods ko select karta hai.

**port**

```yaml
port: 80
```

Service ka port.

**targetPort**

```yaml
targetPort: 80
```

Backend Pod ka application port.

**nodePort**

```yaml
nodePort: 30080
```

Kubernetes Node par expose hone wala port.

Default NodePort range generally `30000–32767` hoti hai.

### 6.4 Traffic Flow

```text
External Client
      |
      v
Node IP : 30080
      |
      v
Kubernetes Service
      |
      v
Pod IP : 80
      |
      v
Nginx Application
```

Is example mein:

| Field | Port | Meaning |
|---|---:|---|
| nodePort | 30080 | Node par exposed port |
| port | 80 | Service port |
| targetPort | 80 | Backend Pod port |

### 6.5 NodePort Apply Karna

```bash
kubectl apply -f node-port.yaml
```

Verify:

```bash
kubectl get svc
```

NodePort Service ke output mein ports kuch is tarah dikhenge:

```text
80:30080/TCP
```

Iska matlab:
- Service port = 80
- NodePort = 30080

Node details:

```bash
kubectl get nodes -o wide
```

Ab node IP aur NodePort ke through application access kar sakte hain, agar networking aur firewall configuration allow karti hai.

### 6.6 Minikube mein NodePort Access

Video mein Minikube use kiya gaya tha.

Minikube ke saath Service URL obtain karne ke liye:

```bash
minikube service nginx-node-port --url
```

Ye Service ke liye accessible URL deta hai.

Us URL ko browser ya curl se test kar sakte hain.

### 6.7 Kya Pod Same Node par Hona Zaroori Hai?

Nahi.

Maan lo cluster mein 3 Nodes hain:

- Node 1
- Node 2
- Node 3

Nginx Pods Node 2 aur Node 3 par running hain.

Client Node 1 ke IP aur NodePort par request bhejta hai.

Iska matlab ye nahi hai ki Nginx Pod Node 1 par bhi hona zaroori hai.

NodePort entry point ka kaam karta hai. Kubernetes Service traffic ko eligible backend Pod tak route kar sakti hai.

```text
Client
  |
  v
Node 1 : 30080
  |
  v
Kubernetes Service
  |
  +-----------> Nginx Pod on Node 2
  |
  +-----------> Nginx Pod on Node 3
```

---

## 7. LoadBalancer Service

### 7.1 LoadBalancer Kya Hai?

LoadBalancer Service Type Kubernetes environment ko external load balancing infrastructure ke saath integration request karti hai.

Iska use tab hota hai jab application ko external users ke liye accessible banana ho aur environment external Load Balancer provide kar sakta ho.

Example:

```text
Internet User
      |
      v
External Load Balancer
      |
      v
Kubernetes Service
      |
      v
Backend Pods
```

Managed cloud Kubernetes environments mein cloud provider external Load Balancer provision kar sakta hai.

### 7.2 LoadBalancer Manifest

File: `load-balancer.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-load-balancer

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
```

### 7.3 Manifest Explanation

**type**

```yaml
type: LoadBalancer
```

Kubernetes ko batata hai ki Service ke liye external Load Balancer integration chahiye.

**selector**

```yaml
selector:
  app: nginx
```

Nginx backend Pods select karta hai.

**port**

```yaml
port: 80
```

Service ka port.

**targetPort**

```yaml
targetPort: 80
```

Backend Pod ka port.

Notice karo: Is manifest mein humne `nodePort` explicitly specify nahi kiya.

### 7.4 Apply and Verify

```bash
kubectl apply -f load-balancer.yaml
```

Check:

```bash
kubectl get svc
```

Detailed information:

```bash
kubectl describe svc nginx-load-balancer
```

### 7.5 External IP Pending Kyon Dikh Sakta Hai?

Agar local Kubernetes cluster mein external Load Balancer integration configured nahi hai, toh output mein External IP `pending` dikh sakta hai.

Example:

```text
NAME                   TYPE           CLUSTER-IP     EXTERNAL-IP
nginx-load-balancer    LoadBalancer   10.x.x.x       <pending>
```

Ye zaroori nahi ki manifest galat hai.

Kubernetes environment external Load Balancer provision karne ke liye integration request kar raha hota hai, lekin local setup mein aisi infrastructure available na ho sakti hai.

Managed cloud environment mein provider integration ke through external IP ya hostname mil sakta hai.

**Important:** Sirf `type: LoadBalancer` likhne se har Kubernetes installation automatically public IP provide nahi karti.

---

## 8. ClusterIP vs NodePort vs LoadBalancer

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Main purpose | Internal access | Node port ke through access | External LB integration |
| Internal communication | Yes | Yes | Yes |
| External access | Directly normally nahi | Node IP + NodePort | External LB endpoint |
| Typical use | Backend, DB, microservices | Dev/testing | Public-facing applications |
| External infrastructure | Not required | Node networking | LB integration required |

### Simple Decision Rule

**ClusterIP:** Agar sirf cluster ke andar applications ko communicate karna hai.

**NodePort:** Agar Kubernetes Node ke IP aur port ke through access chahiye.

**LoadBalancer:** Agar environment external Load Balancer integration provide karta hai aur application externally reachable honi chahiye.

---

## 9. Port, TargetPort aur NodePort – Most Important Concept

Ye teen terms beginners ko confuse karte hain.

Inhe alag-alag samjho.

### 9.1 Port

```yaml
port: 80
```

Service ka port hai.

Client Service ko is port par access karta hai.

### 9.2 TargetPort

```yaml
targetPort: 8080
```

Backend Pod/container application ka port hai jahan request forward hoti hai.

### 9.3 NodePort

```yaml
nodePort: 30080
```

Kubernetes Node par externally exposed port hai.

### 9.4 Different Port Values ka Example

Maan lo:

```yaml
ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

Traffic flow:

```text
Client
  |
  v
Node IP : 30080
  |
  v
Service Port : 80
  |
  v
Pod TargetPort : 8080
  |
  v
Application
```

Important:

In teeno ports ka same hona compulsory nahi hai.

Application agar container ke andar `8080` par listen kar rahi hai, toh `targetPort` ko `8080` hona chahiye, chahe Service port `80` ho.

---

## 10. Production Architecture – Kya Har Service Ko Public Expose Karna Chahiye?

Nahi.

Ye ek important production security principle hai.

Maan lo ek application mein teen components hain:

1. Frontend
2. Backend
3. Database

Inki access requirements alag hain:

| Component | Access Required |
|---|---|
| Frontend | Internet users |
| Backend | Frontend/internal services |
| Database | Backend |

Agar hum teeno ko externally expose kar denge, toh unnecessary attack surface increase hoga.

Better approach:

- Frontend ke liye external LoadBalancer.
- Backend ke liye ClusterIP.
- Database ke liye ClusterIP.

### Architecture

```text
Internet Users
      |
      v
External Load Balancer
      |
      v
Frontend Service
      |
      v
Frontend Pods
      |
      v
Backend ClusterIP Service
      |
      v
Backend Pods
      |
      v
Database ClusterIP Service
      |
      v
Database Pods
```

**Production principle:**

Expose only those components that actually require external access.

Internal services ko public expose karna unnecessary security risk create kar sakta hai.

---

## 11. Real-World Example – E-commerce Application

Maan lo user `amazon.com` open karta hai.

Conceptually request flow:

```text
Internet User
      |
      v
External Load Balancer
      |
      v
Frontend Service
      |
      v
Frontend Pods
      |
      v
Backend Service
      |
      v
Backend Pods
      |
      v
Database Service
      |
      v
Database Pods
```

Is architecture mein:

- User externally application access karta hai.
- Frontend backend se internally communicate karta hai.
- Backend database se internally communicate karta hai.

Isliye har component ke liye same Service Type use karne ki zaroorat nahi hai.

---

## 12. NodePort vs LoadBalancer

Ye dono external access ke context mein important hain.

| NodePort | LoadBalancer |
|---|---|
| Node ke port par Service expose hoti hai | External LB integration request hoti hai |
| Client Node IP + NodePort use karta hai | Client external LB endpoint use karta hai |
| Access ko node networking ke through manage karte hain | Supported environment LB infrastructure manage/provision kar sakta hai |
| Testing aur development mein useful | External-facing applications mein useful |

NodePort example:

```text
http://192.168.1.10:30080
```

LoadBalancer example:

```text
https://myapp.example.com
```

LoadBalancer architecture mein DNS/domain setup aur TLS configuration jaise additional components bhi ho sakte hain; Service Type akela domain name create nahi karta.

---

## 13. YAML Comparison – Teeno Manifests Side by Side

### ClusterIP

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-cluster-ip
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

### NodePort

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-node-port
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

### LoadBalancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-load-balancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

### Common Points

Teeno manifests mein:

- `apiVersion` same hai.
- `kind` same hai.
- Basic structure same hai.
- Selector same hai.
- TargetPort same hai.

Main difference:

```yaml
type:
```

Aur NodePort mein additional `nodePort` field.

Yaani backend Pods same reh sakte hain; unhe expose karne ka method change hota hai.

---

## 14. Troubleshooting – Common Issues

### Issue 1: Service ke paas backend Pods nahi hain

Possible reason:

Service selector aur Pod labels match nahi kar rahe.

Service:

```yaml
selector:
  app: nginx
```

Pod:

```yaml
labels:
  app: nginx
```

Dono match hone chahiye.

Check:

```bash
kubectl get pods --show-labels
kubectl describe svc nginx-cluster-ip
```

### Issue 2: YAML Apply karte waqt Error

Example:

```bash
kubectl apply -f node-port.yaml
```

Agar YAML structure invalid hai, toh Kubernetes API validation error de sakta hai.

Check:
- Indentation
- Missing `-` in list
- Incorrect field name
- Wrong capitalization
- Incorrect nesting

YAML mein list ke items ke liye dash important hai:

```yaml
ports:
  - port: 80
    targetPort: 80
```

### Issue 3: NodePort Access Nahi Ho Raha

Check:

```bash
kubectl get svc
kubectl get nodes -o wide
kubectl get pods -o wide
```

Verify:
- Service correctly created hai?
- NodePort expected hai?
- Backend Pods Ready hain?
- Pod application correct targetPort par listen kar rahi hai?
- Node networking/firewall access allow kar raha hai?

### Issue 4: LoadBalancer External IP Pending

Local environment mein external Load Balancer integration missing ho sakti hai.

Check:

```bash
kubectl describe svc nginx-load-balancer
```

Cloud environment mein provider integration aur Load Balancer provisioning status verify karo.

### Issue 5: Service Connection Fail

Check:

```bash
kubectl get endpoints nginx-cluster-ip
```

Modern Kubernetes mein EndpointSlices bhi inspect kar sakte hain:

```bash
kubectl get endpointslices
```

Agar Service ke paas eligible backend endpoints nahi hain, toh selector, Pod labels aur Pod readiness check karo.

---

## 15. Useful Commands – Quick Reference

| Command | Purpose |
|---|---|
| `kubectl get deployments` | Deployments list |
| `kubectl get pods -o wide` | Pods + IP + Node |
| `kubectl get svc` | Services list |
| `kubectl describe svc <name>` | Service details |
| `kubectl get nodes -o wide` | Node information |
| `kubectl get pods --show-labels` | Pod labels |
| `kubectl get endpoints <name>` | Service endpoints |
| `kubectl get endpointslices` | EndpointSlices list |
| `kubectl apply -f file.yaml` | Manifest apply |
| `kubectl delete pod <name>` | Pod delete |
| `kubectl api-resources` | Kubernetes API resources |
| `minikube service <name> --url` | Minikube Service URL |

---

## 16. Interview Questions and Answers

### Q1. What are the three important Kubernetes Service Types?

**Answer:**

The three Service Types covered here are ClusterIP, NodePort, and LoadBalancer.

ClusterIP provides internal communication within the cluster. NodePort exposes a Service through a port on a Kubernetes Node. LoadBalancer requests integration with an external load balancing infrastructure.

### Q2. What is ClusterIP?

**Answer:**

ClusterIP is the default Kubernetes Service Type. It provides a stable internal IP address through which applications inside the Kubernetes cluster can communicate with backend Pods.

It is commonly used for backend APIs, databases, and internal microservices.

### Q3. What is NodePort?

**Answer:**

NodePort exposes a Kubernetes Service through a specific port on the Kubernetes Nodes.

Clients can access the application using the Node IP and NodePort. Kubernetes then routes the traffic to eligible backend Pods.

It is commonly useful for development and testing.

### Q4. What is LoadBalancer Service?

**Answer:**

LoadBalancer Service requests integration with external load balancing infrastructure.

In supported managed Kubernetes environments, the cloud provider can provision an external Load Balancer and provide an externally reachable IP or hostname.

### Q5. What is the difference between port and targetPort?

**Answer:**

`port` is the port exposed by the Kubernetes Service.

`targetPort` is the port on the backend Pod/container where the traffic is forwarded.

Both values can be different.

### Q6. What is nodePort?

**Answer:**

`nodePort` is the port exposed on the Kubernetes Node. Clients can access the Service through the Node IP and this port.

### Q7. Does NodePort require a Pod on the same Node?

**Answer:**

No. The NodePort acts as an entry point on a Kubernetes Node. The Service can route the request to an eligible backend Pod running on another Node.

### Q8. Why does LoadBalancer show External IP as Pending?

**Answer:**

This can happen when the Kubernetes environment does not have an external Load Balancer integration configured or provisioning is not complete.

A local cluster may not automatically provide an external Load Balancer.

### Q9. Should we expose every microservice using LoadBalancer?

**Answer:**

No. Only components that require external access should be exposed externally.

For example, a frontend may use LoadBalancer, while backend and database services can use ClusterIP for internal communication.

### Q10. Which Service Type should we choose for a database?

**Answer:**

If the database is intended to be accessed only by applications inside the Kubernetes cluster, ClusterIP is an appropriate choice.

### Q11. Is LoadBalancer always better than NodePort?

**Answer:**

No. Both serve different requirements. NodePort exposes a Service through a Node port, whereas LoadBalancer requests integration with external load balancing infrastructure.

The correct choice depends on the access requirement and Kubernetes environment.

### Q12. Why do we use Service instead of directly using Pod IP?

**Answer:**

Pod IPs are ephemeral and can change when Pods are replaced. A Service provides a stable endpoint and routes traffic to eligible backend Pods.

---

## 17. Practical Checklist

- [ ] Nginx Deployment manifest create karna.
- [ ] Deployment mein 4 replicas define karna.
- [ ] `app=nginx` label verify karna.
- [ ] Ek Pod delete karke replacement Pod observe karna.
- [ ] Old aur new Pod IP compare karna.
- [ ] ClusterIP manifest create karna.
- [ ] ClusterIP se internal curl test karna.
- [ ] Laptop se direct ClusterIP access ka behavior observe karna.
- [ ] NodePort manifest create karna.
- [ ] NodePort ke through application access karna.
- [ ] LoadBalancer manifest create karna.
- [ ] Local environment mein External IP status observe karna.
- [ ] Teeno Service Types ke manifests compare karna.
- [ ] `port`, `targetPort` aur `nodePort` ka difference explain karna.
- [ ] Selector aur Pod labels ka relationship verify karna.

---

## 18. Final Summary

Kubernetes mein Service Type choose karte waqt sabse important question hai:

**Who needs to access this application?**

| Requirement | Service Type |
|---|---|
| Sirf cluster ke andar communication | ClusterIP |
| Node IP aur specific port se access | NodePort |
| External Load Balancer integration | LoadBalancer |

### Final Mental Model

```text
Cluster ke andar communication
            |
            v
         ClusterIP


Node IP + Specific Port
            |
            v
          NodePort


External Load Balancer Integration
            |
            v
        LoadBalancer
```

### Important Points to Remember

1. Pod IP change ho sakta hai; Service stable endpoint provide karti hai.
2. ClusterIP default Service Type hai.
3. NodePort Node ke through access provide karta hai.
4. LoadBalancer external Load Balancer integration request karta hai.
5. `port` Service ka port hai.
6. `targetPort` backend Pod ka port hai.
7. `nodePort` Node par exposed port hai.
8. NodePort request receive karne wale Node par backend Pod hona compulsory nahi hai.
9. Local Kubernetes environment mein LoadBalancer External IP pending reh sakta hai.
10. Internal services ko unnecessarily public expose nahi karna chahiye.

**Golden Rule:** Kubernetes Service Type ko better/worse ke basis par choose mat karo. Pehle identify karo ki application ko access kaun karega, phir correct Service Type select karo.
