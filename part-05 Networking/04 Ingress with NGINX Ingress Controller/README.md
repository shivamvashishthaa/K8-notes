# Kubernetes Ingress

## 1. The Problem with Multiple Load Balancers

Pichhle topic mein humne Kubernetes Services ke 3 important types samjhe:

- ClusterIP
- NodePort
- LoadBalancer

Ab ek real-world application imagine karo jisme multiple components hain:

- Frontend
- Backend API
- Products API
- Payment Gateway

In sabhi applications ko internet se access karna hai.

### 1.1 Separate LoadBalancer ki problem

Ek approach ye ho sakti hai ki har application ke liye separate LoadBalancer Service create kar dein.

Example:

| Application | External Entry Point |
|---|---|
| Frontend | LoadBalancer 1 |
| Backend API | LoadBalancer 2 |
| Products API | LoadBalancer 3 |
| Payment Gateway | LoadBalancer 4 |

Is approach mein problems:

1. Multiple external entry points manage karne padenge.
2. Har service ke liye separate LoadBalancer infrastructure ho sakta hai.
3. HTTP traffic ko hostname ya URL path ke basis par centrally route karna difficult ho sakta hai.
4. Configuration aur management complexity increase hoti hai.

### 1.2 Humein kya chahiye?

Hum chahte hain ki ek centralized HTTP/HTTPS entry point ho jo request ko hostname ya URL path ke basis par correct Kubernetes Service tak route kar sake.

Example:

```text
https://website.com
        |
        v
    Frontend

https://website.com/api
        |
        v
    Backend API

https://website.com/payment
        |
        v
    Payment Service
```

Yahi problem Kubernetes Ingress solve karne mein help karta hai.

---

## 2. What is Kubernetes Ingress?

**Ingress ek Kubernetes API resource hai jo HTTP aur HTTPS traffic ko different Kubernetes Services tak route karne ke rules define karta hai.**

Important points:

- Ingress routing rules define karta hai.
- Ye application run nahi karta.
- Ye Pods create nahi karta.
- Ye Services ko replace nahi karta.
- Iske rules ko implement karne ke liye Ingress Controller chahiye.

Example:

```text
User / Browser
      |
      v
Ingress Controller
      |
      v
Ingress Rules
      |
      +-------------------+
      |                   |
      v                   v
Frontend Service     Backend Service
      |                   |
      v                   v
Frontend Pods        Backend Pods
```

### 2.1 Components ki responsibility

| Component | Responsibility |
|---|---|
| Pod | Application run karta hai |
| Service | Pods ko stable network access deta hai |
| Ingress | HTTP/HTTPS routing rules define karta hai |
| Ingress Controller | Ingress rules ko implement karta hai |

**Important:** Ingress resource create kar dene se automatically working HTTP server start nahi hota.

Uske liye Ingress Controller required hai.

---

## 3. Ingress vs Ingress Controller

Ye dono concepts alag hain, inhe confuse nahi karna hai.

### 3.1 Ingress

Ingress ek Kubernetes API object hai.

Ismein hum define karte hain:

- Kaunsa hostname match karna hai?
- Kaunsa URL path match karna hai?
- Matching request kis Service par forward hogi?
- Service ka kaunsa port use hoga?

Example:

```text
Host: website.com
Path: /

Destination:
frontend-service:80
```

### 3.2 Ingress Controller

Ingress Controller actual component hai jo:

1. Kubernetes Ingress resources ko watch karta hai.
2. Unmein defined routing rules read karta hai.
3. Incoming HTTP/HTTPS requests ko handle karta hai.
4. Matching rules ke basis par request ko correct Service tak forward karta hai.

### 3.3 Difference

| Ingress | Ingress Controller |
|---|---|
| Kubernetes API resource | Running controller component |
| Routing rules define karta hai | Rules implement karta hai |
| YAML manifest se create hota hai | Usually Deployment/Pod ke form mein run karta hai |
| Khud traffic process nahi karta | Actual traffic handle karta hai |

**Interview point:** Ingress resource controller ke bina exist kar sakta hai, lekin uski routing rules implement nahi hongi.

---

## 4. Building Application Infrastructure

Practical demonstration mein do applications banayi gayi hain:

1. Frontend
2. Backend

Dono ke liye Nginx image use ki gayi hai, taaki networking aur routing ko easily demonstrate kiya ja sake.

Har application ke liye:

- 1 Deployment
- 2 Replicas
- 1 ClusterIP Service

### 4.1 Frontend Deployment

File: `frontend-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: frontend

spec:
  replicas: 2

  selector:
    matchLabels:
      app: frontend

  template:
    metadata:
      labels:
        app: frontend

    spec:
      containers:
        - name: frontend
          image: nginx:latest

          ports:
            - containerPort: 80
```

### 4.2 YAML Explanation

**apiVersion**

```yaml
apiVersion: apps/v1
```

Deployment resource ke liye API version specify karta hai.

**kind**

```yaml
kind: Deployment
```

Kubernetes ko batata hai ki hum Deployment create kar rahe hain.

**metadata**

```yaml
metadata:
  name: frontend
```

Deployment ka naam define karta hai.

**replicas**

```yaml
replicas: 2
```

Kubernetes ko 2 frontend Pods maintain karne hain.

**selector.matchLabels**

```yaml
selector:
  matchLabels:
    app: frontend
```

Deployment un Pods ko manage karega jinke labels match karte hain.

**template.metadata.labels**

```yaml
template:
  metadata:
    labels:
      app: frontend
```

Deployment se create hone wale Pods ko ye label milega.

Selector aur Pod template labels match hone chahiye.

**containers**

```yaml
containers:
  - name: frontend
    image: nginx:latest
```

Container ka naam aur image specify hoti hai.

**containerPort**

```yaml
ports:
  - containerPort: 80
```

Container ke expected listening port ko document karta hai. Nginx default HTTP port 80 use karta hai.

### 4.3 Apply and Verify

```bash
kubectl apply -f frontend-deployment.yaml
```

Deployment create/update karta hai.

```bash
kubectl get deployments
```

Deployments verify karta hai.

```bash
kubectl get pods
```

Pods ka status check karta hai.

Expected: frontend ke 2 Pods.

---

## 5. Backend Deployment

File: `backend-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: backend

spec:
  replicas: 2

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

          ports:
            - containerPort: 80
```

Frontend aur Backend Deployment mein main differences:

| Property | Frontend | Backend |
|---|---|---|
| Deployment name | frontend | backend |
| Pod label | app: frontend | app: backend |
| Container name | frontend | backend |
| Image | nginx:latest | nginx:latest |
| Replicas | 2 | 2 |
| Container port | 80 | 80 |

Apply:

```bash
kubectl apply -f backend-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

Ab cluster mein total 4 application Pods hone chahiye.

---

## 6. Configuring Services for Traffic Routing

Ingress normally directly Pods ko target nahi karta.

Ingress ke routing rules mein hum Kubernetes Service ka naam aur port define karte hain.

Isliye frontend aur backend dono ke liye Services create karni hongi.

### 6.1 Frontend Service

File: `frontend-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: frontend-service

spec:
  selector:
    app: frontend

  ports:
    - port: 80
      targetPort: 80
```

### Explanation

**selector**

```yaml
selector:
  app: frontend
```

Service un Pods ko traffic forward karegi jinke paas `app: frontend` label hai.

**port**

```yaml
port: 80
```

Service ka port.

**targetPort**

```yaml
targetPort: 80
```

Target Pod/container ka application port.

Service port aur targetPort dono yahan 80 hain, lekin dono ka meaning different hai.

Agar `type` specify nahi kiya gaya, to Service ka default type ClusterIP hota hai.

### 6.2 Backend Service

File: `backend-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  selector:
    app: backend

  ports:
    - port: 80
      targetPort: 80
```

Yahan selector `app: backend` hai, isliye ye backend Pods ko target karegi.

### 6.3 Apply and Verify

```bash
kubectl apply -f frontend-service.yaml

kubectl apply -f backend-service.yaml
```

Services verify:

```bash
kubectl get services
```

Short command:

```bash
kubectl get svc
```

Expected architecture:

```text
Frontend Deployment
       |
       v
Frontend Pods (2)
       ^
       |
Frontend Service (ClusterIP)


Backend Deployment
       |
       v
Backend Pods (2)
       ^
       |
Backend Service (ClusterIP)
```

Dono Services internal ClusterIP Services hain.

---

## 7. Installing Ingress Controller with Helm

Abhi tak humne create kiya:

- Frontend Deployment
- Backend Deployment
- Frontend Service
- Backend Service

Lekin Ingress rules ko implement karne wala Ingress Controller abhi install nahi hua.

Demonstration mein NGINX Ingress Controller use kiya gaya hai.

### 7.1 What is Helm?

Helm Kubernetes ka package manager hai.

Iska use Kubernetes applications aur components install, upgrade aur manage karne ke liye hota hai.

Is demonstration mein Helm ka use NGINX Ingress Controller install karne ke liye kiya gaya hai.

### 7.2 Verify Helm

```bash
helm version
```

Installed Helm version check karta hai.

### 7.3 Verify Kubernetes Cluster

```bash
kubectl cluster-info
```

Kubernetes control plane ki information show karta hai.

```bash
kubectl get nodes
```

Cluster ke nodes show karta hai.

### 7.4 Install NGINX Ingress Controller

Demonstration mein Helm chart installation ka command:

```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --wait
```

Command breakdown:

| Part | Meaning |
|---|---|
| `helm upgrade --install` | Release nahi hai to install, hai to upgrade |
| `ingress-nginx` | Helm release ka naam |
| `ingress-nginx/ingress-nginx` | Chart name |
| `--repo` | Chart repository URL |
| `--namespace` | Installation namespace |
| `--create-namespace` | Namespace nahi hai to create karo |
| `--wait` | Resources ready hone tak wait karo |

### 7.5 Verify Installation

```bash
kubectl get namespaces
```

Namespaces check karo.

```bash
kubectl get all -n ingress-nginx
```

Ingress Controller namespace ke resources check karo.

```bash
kubectl get pods -n ingress-nginx
```

Controller Pod verify karo.

```bash
kubectl get deployments -n ingress-nginx
```

Controller Deployment verify karo.

```bash
kubectl get svc -n ingress-nginx
```

Controller Services check karo.

Ingress Controller ke saath generally ek LoadBalancer type Service bhi create ho sakti hai.

**Important:** Local Minikube environment mein LoadBalancer Service create hone ka matlab ye nahi ki real cloud LoadBalancer automatically provision ho gaya.

---

## 8. Understanding IngressClass

Ingress resource ko ye pata hona chahiye ki uske rules kis Ingress Controller ne handle karne hain.

Iske liye IngressClass use hoti hai.

Verify:

```bash
kubectl get ingressclass
```

Example output mein class ka naam `nginx` ho sakta hai.

Ingress manifest mein:

```yaml
spec:
  ingressClassName: nginx
```

Yahan `nginx` example hai. Apne cluster mein actual class name check karke use karo.

**IngressClass ka purpose:** Kubernetes ko batana ki particular Ingress resource ko kaunsa controller handle karega.

---

## 9. Creating the First Ingress Resource

File: `ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: website.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

### 9.1 YAML Explanation

**apiVersion**

```yaml
apiVersion: networking.k8s.io/v1
```

Ingress networking API ka resource hai.

**kind**

```yaml
kind: Ingress
```

Kubernetes ko batata hai ki Ingress resource create karna hai.

**metadata**

```yaml
metadata:
  name: application-ingress
```

Ingress resource ka naam.

**ingressClassName**

```yaml
ingressClassName: nginx
```

Ingress ko NGINX Ingress Controller se associate karta hai, agar cluster mein isi naam ki IngressClass available hai.

**rules**

```yaml
rules:
  - host: website.com
```

Incoming request ka hostname match karta hai.

**http.paths**

```yaml
http:
  paths:
    - path: /
      pathType: Prefix
```

HTTP URL path ke basis par routing define karta hai.

**pathType: Prefix**

Path prefix matching use karta hai.

Example: `/` prefix ke saath root se shuru hone wale paths match ho sakte hain.

**backend.service.name**

```yaml
name: frontend-service
```

Matching traffic `frontend-service` ko forward hoga.

**backend.service.port.number**

```yaml
number: 80
```

Destination Service ka port.

### 9.2 Plain English Meaning

Is manifest ka meaning:

> Agar HTTP request `website.com` host ke saath aaye aur path `/` se match kare, to request ko `frontend-service` ke port 80 par forward karo.

### 9.3 Apply and Verify

```bash
kubectl apply -f ingress.yaml
```

Ingress resource create/update karta hai.

```bash
kubectl get ingress
```

Ingress list karta hai.

```bash
kubectl describe ingress application-ingress
```

Ingress ki detailed information show karta hai.

`describe` mein important details:

- Ingress Class
- Host
- Path
- Backend Service
- Service Port
- Events

---

## 10. Understanding the Complete Request Flow

Ingress ko samajhne ka sabse important part request flow hai.

```text
             Browser
                |
                v
       website.com request
                |
                v
        Ingress Controller
                |
                v
         Ingress Rules
                |
                v
       frontend-service
                |
                v
        Frontend Pods
                |
                v
          Application
```

Step-by-step:

1. User browser mein `website.com` enter karta hai.
2. Request Ingress Controller tak pahunchti hai.
3. Controller request ka Host header aur URL path check karta hai.
4. Controller matching Ingress rule identify karta hai.
5. Rule ke according request `frontend-service` ko forward hoti hai.
6. Service matching labels wale eligible Pods tak traffic route karti hai.
7. Frontend Pod request process karta hai.

Backend request ke liye bhi same flow hoga, bas destination Service different hogi.

---

## 11. Exposing Ingress Controller with Minikube Tunnel

Ingress resource create karne se browser automatically Kubernetes cluster tak nahi pahunch sakta.

Do separate problems hain:

1. User/browser Ingress Controller tak kaise pahunchega?
2. Ingress Controller request ko correct Service tak kaise route karega?

Ingress rules second problem solve karte hain.

First problem controller ke exposure par depend karti hai.

### 11.1 What is minikube tunnel?

`minikube tunnel` Minikube ki utility hai jo local environment mein LoadBalancer Services ko reachable banane mein help karti hai.

Demonstration mein NGINX Ingress Controller ki LoadBalancer Service ko local machine se reachable banaya gaya.

Run:

```bash
minikube tunnel
```

**Important:**

- Is command ko separate terminal mein run karo.
- Terminal open rehna chahiye.
- Process stop kar doge to tunnel accessibility affect ho sakti hai.
- Environment ke according elevated permissions maangi ja sakti hain.

### 11.2 Verify External IP

```bash
kubectl get svc -n ingress-nginx
```

Controller Service ka External IP check karo.

Minikube tunnel active hone ke baad local environment mein External IP populate ho sakta hai.

---

## 12. Mapping Domain in /etc/hosts

Ab browser ko batana hai ki `website.com` kis IP address par resolve hona chahiye.

Real DNS setup mein ye mapping DNS server karta hai.

Local demonstration mein `/etc/hosts` use kiya gaya.

### 12.1 Edit hosts file

Linux/macOS:

```bash
sudo vim /etc/hosts
```

File ke end mein entry add karo:

```text
127.0.0.1 website.com
```

Agar second hostname bhi use karna hai:

```text
127.0.0.1 api.website.com
```

Save and exit.

### 12.2 /etc/hosts ka purpose

Ye local machine par hostname-to-IP mapping define karta hai.

Example:

```text
website.com -> 127.0.0.1
```

Ab jab browser `website.com` access karega, local machine us hostname ko `127.0.0.1` se resolve karegi.

**Important distinction:**

| Component | Responsibility |
|---|---|
| `/etc/hosts` | Local hostname resolution |
| minikube tunnel | Local LoadBalancer endpoint ko reachable banana |
| Ingress | HTTP routing rules |
| Ingress Controller | Routing rules implement karna |
| Service | Pods tak stable traffic routing |

`/etc/hosts` Kubernetes resources create ya configure nahi karta.

Note: `127.0.0.1` is demonstration ke local tunnel setup ka mapping hai. Har cluster/environment mein blindly isi IP ko use nahi karna. Controller ke actual reachable endpoint ke according mapping honi chahiye.

---

## 13. Testing with ping, curl and Verification Checklist

### 13.1 Test hostname resolution

```bash
ping website.com
```

Ye check karne mein help karta hai ki hostname resolve ho raha hai ya nahi.

Important: Ping successful hona HTTP routing successful hone ka proof nahi hai.

### 13.2 Test HTTP connectivity

```bash
curl -v http://website.com
```

Ye actual HTTP request send karta hai aur response details show karta hai.

Expected response demonstration mein NGINX welcome page tha.

### 13.3 Verify all Kubernetes components

Pods:

```bash
kubectl get pods
```

Deployments:

```bash
kubectl get deployments
```

Services:

```bash
kubectl get svc
```

Ingress:

```bash
kubectl get ingress
```

Ingress details:

```bash
kubectl describe ingress application-ingress
```

Ingress Controller Pods:

```bash
kubectl get pods -n ingress-nginx
```

Ingress Controller Services:

```bash
kubectl get svc -n ingress-nginx
```

IngressClass:

```bash
kubectl get ingressclass
```

### 13.4 Verification Checklist

- [ ] Frontend Deployment ready hai.
- [ ] Backend Deployment ready hai.
- [ ] Frontend Pods Running hain.
- [ ] Backend Pods Running hain.
- [ ] Frontend Service available hai.
- [ ] Backend Service available hai.
- [ ] Ingress Controller Pod Running hai.
- [ ] Ingress Controller Service available hai.
- [ ] IngressClass available hai.
- [ ] Ingress resource create hua hai.
- [ ] Minikube tunnel active hai.
- [ ] Hostname correct IP par resolve ho raha hai.
- [ ] `curl` se HTTP response aa raha hai.

---

## 14. Host-Based Routing

Abhi tak humne ek hostname use kiya tha:

```text
website.com
```

Ab imagine karo ki frontend aur backend ko separate hostnames se access karna hai.

Example:

```text
website.com
      |
      v
Frontend Service

api.website.com
      |
      v
Backend Service
```

Is approach ko Host-Based Routing kehte hain.

### 14.1 Ingress YAML – Host-Based Routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress

spec:
  ingressClassName: nginx

  rules:
    # Frontend hostname
    - host: website.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80

    # Backend hostname
    - host: api.website.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```

### 14.2 Explanation

First rule:

```yaml
host: website.com
```

Request ka hostname `website.com` hone par frontend rule apply hoga.

Destination:

```yaml
name: frontend-service
```

Second rule:

```yaml
host: api.website.com
```

Request ka hostname `api.website.com` hone par backend rule apply hoga.

Destination:

```yaml
name: backend-service
```

Dono routing rules ek hi Ingress resource mein define kiye gaye hain.

### 14.3 Testing

Hosts file mein dono entries available honi chahiye:

```text
127.0.0.1 website.com
127.0.0.1 api.website.com
```

Apply:

```bash
kubectl apply -f ingress.yaml
```

Test:

```bash
curl -v http://website.com
```

```bash
curl -v http://api.website.com
```

Demonstration mein dono applications NGINX image use kar rahi thi, isliye dono same NGINX welcome page show kar sakti hain.

Lekin routing destinations different Services hain.

**Important:** Response page same hone ka matlab ye nahi ki routing same hai. Actual routing ko Service aur Ingress configuration se verify karo.

---

## 15. Path-Based Routing

Host-Based Routing mein hostname decide karta hai ki request kahan jayegi.

Path-Based Routing mein URL path decide karta hai ki request kahan jayegi.

Example:

```text
website.com/
      |
      v
Frontend Service

website.com/api
      |
      v
Backend Service
```

Yahan same hostname use ho raha hai, lekin paths different hain.

### 15.1 Ingress YAML – Path-Based Routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: website.com

      http:
        paths:

          # Backend route
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80

          # Frontend route
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

### 15.2 Explanation

Backend rule:

```yaml
- path: /api
```

`/api` prefix se match hone wali requests backend Service par forward hongi.

Frontend rule:

```yaml
- path: /
```

Root path se match hone wali requests frontend Service par forward hongi.

### 15.3 Why is /api more specific than /?

`/api` ek specific path hai.

`/` ek broad prefix hai.

Kubernetes Ingress path matching mein longest matching path ko precedence milti hai.

Isliye `/api` request backend route se match hogi, jabki `/` frontend ke liye fallback route ki tarah kaam karega.

### 15.4 Testing

```bash
curl -v http://website.com/
```

Expected destination: `frontend-service`.

```bash
curl -v http://website.com/api
```

Expected destination: `backend-service`.

**Important practical observation:** Demonstration mein `/api` request backend NGINX Service tak route hui, lekin NGINX ne 404 return kiya. Ye expected ho sakta hai kyunki default NGINX image mein `/api` application endpoint configured nahi hai.

Yahan 404 ka matlab zaroori nahi ki Ingress routing fail hui. Request backend tak pahunch sakti hai, lekin backend application ke paas `/api` route exist na karta ho.

---

## 16. Host-Based vs Path-Based Routing

| Feature | Host-Based Routing | Path-Based Routing |
|---|---|---|
| Routing decision | Hostname | URL path |
| Example | api.website.com | website.com/api |
| Hostname | Different ho sakte hain | Same ho sakta hai |
| Use case | Separate domains/subdomains | Same domain par multiple services |
| Destination | Different Services | Different Services |

### Real-World Example

Host-based:

```text
shop.example.com
api.example.com
admin.example.com
```

Path-based:

```text
example.com/
example.com/api
example.com/admin
example.com/payment
```

Real applications mein host-based aur path-based routing dono use kiye ja sakte hain.

Ingress ek centralized place provide karta hai jahan ye HTTP/HTTPS routing rules define hote hain.

---

## 17. Troubleshooting Ingress

Video mein Ingress YAML banate waqt indentation aur list structure ki mistakes aayi thi.

### 17.1 YAML indentation issue

YAML indentation-sensitive hota hai.

Incorrect structure ya missing indentation ki wajah se Kubernetes manifest reject kar sakta hai.

### 17.2 Missing dash in paths

`paths` ek list hai.

Isliye har path entry ke aage `-` hona chahiye.

Correct:

```yaml
paths:
  - path: /
    pathType: Prefix
    backend:
      service:
        name: frontend-service
        port:
          number: 80
```

### 17.3 Incorrect Service Name

Ingress mein Service ka naam exactly existing Service se match hona chahiye.

Verify:

```bash
kubectl get svc
```

### 17.4 Incorrect Service Port

Ingress mein Service port specify hota hai, container port nahi.

Verify:

```bash
kubectl describe svc frontend-service
```

### 17.5 Wrong IngressClass

Verify:

```bash
kubectl get ingressclass
```

Manifest mein correct class name use karo.

### 17.6 Ingress Controller Not Running

Check:

```bash
kubectl get pods -n ingress-nginx
```

Agar controller Pod ready nahi hai, to controller logs check karo:

```bash
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

Deployment ka naam apne installed chart ke according verify karna.

### 17.7 Minikube Tunnel Stopped

Agar connection refused ya endpoint unreachable aa raha hai, to check karo:

- Minikube cluster running hai?
- `minikube tunnel` active hai?
- Controller Service ka External IP populated hai?
- Browser hostname correct endpoint par resolve ho raha hai?

Tunnel stop hone par pehle usko verify karo. Har connection error ka solution YAML edit karna nahi hota.

### 17.8 Browser mein 404

Check:

1. Hostname correct hai?
2. Ingress rule mein same hostname hai?
3. Path correct hai?
4. Service name aur port correct hain?
5. Backend application requested route support karti hai?

404 application/backend se bhi aa sakta hai. Sirf 404 dekhkar Ingress ko faulty assume mat karo.

### 17.9 Troubleshooting ka correct order

```text
1. Pods
   |
   v
2. Deployments
   |
   v
3. Services
   |
   v
4. Ingress Controller
   |
   v
5. IngressClass
   |
   v
6. Ingress Rules
   |
   v
7. External Endpoint / Tunnel
   |
   v
8. Hostname Resolution
   |
   v
9. curl / Browser Test
```

---

## 18. Ingress vs Service vs LoadBalancer

Ye teeno alag responsibilities handle karte hain.

| Feature | Service | LoadBalancer Service | Ingress |
|---|---|---|---|
| Main purpose | Pods ko stable access | Service ko externally expose karna | HTTP/HTTPS routing rules |
| Pod selection | Selector ke through | Service ke through | Directly Pods select nahi karta |
| Host-based routing | Normally nahi | Normally nahi | Haan |
| Path-based routing | Normally nahi | Normally nahi | Haan |
| External access | Type par depend | Haan, supported infrastructure ke saath | Controller exposure par depend |
| Ingress Controller required | No | No | Yes, rules implement karne ke liye |

### 18.1 Does Ingress Replace Service?

**No.**

Ingress aur Service ek doosre ko replace nahi karte.

Correct architecture:

```text
User
 |
 v
Ingress Controller
 |
 v
Ingress Rules
 |
 +----------------------+
 |                      |
 v                      v
Frontend Service    Backend Service
 |                      |
 v                      v
Frontend Pods       Backend Pods
```

Ingress traffic ko correct Service tak route karta hai.

Service traffic ko eligible Pods tak forward karti hai.

Dono ki responsibilities different hain.

### 18.2 Ingress vs LoadBalancer

Agar har application ko alag LoadBalancer Service se expose karoge, to multiple external entry points ho sakte hain.

Ingress approach mein ek Ingress Controller ke through multiple HTTP/HTTPS Services ko hostname aur path ke basis par route kiya ja sakta hai.

Ingress architecture:

```text
                 Internet
                    |
                    v
            Ingress Controller
                    |
              Ingress Rules
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
    Frontend     Backend     Payment
     Service     Service     Service
        |           |           |
        v           v           v
      Pods        Pods        Pods
```

Ingress khud Service ya Controller ke bina kaam nahi karega.

---

## 19. When Should We Use Ingress?

Ingress useful hai jab:

1. Application HTTP/HTTPS based ho.
2. Multiple Kubernetes Services ko externally expose karna ho.
3. Host-based routing required ho.
4. Path-based routing required ho.
5. Centralized HTTP/HTTPS entry point chahiye.
6. Har application ke liye separate external routing configuration avoid karni ho.

Example:

```text
example.com/           -> Frontend Service
example.com/api        -> Backend Service
example.com/payment    -> Payment Service
api.example.com        -> Backend Service
admin.example.com      -> Admin Service
```

---

## 20. Important Commands Cheat Sheet

### Cluster and Helm

```bash
helm version
kubectl cluster-info
kubectl get nodes
```

### Deployments and Pods

```bash
kubectl get deployments
kubectl get pods
kubectl describe deployment frontend
```

### Services

```bash
kubectl get svc
kubectl describe svc frontend-service
```

### Ingress

```bash
kubectl get ingress
kubectl describe ingress application-ingress
kubectl get ingressclass
```

### Ingress Controller

```bash
kubectl get pods -n ingress-nginx
kubectl get deployments -n ingress-nginx
kubectl get svc -n ingress-nginx
kubectl get all -n ingress-nginx
```

### Apply and Test

```bash
kubectl apply -f frontend-deployment.yaml
kubectl apply -f backend-deployment.yaml
kubectl apply -f frontend-service.yaml
kubectl apply -f backend-service.yaml
kubectl apply -f ingress.yaml

curl -v http://website.com
curl -v http://website.com/api
```

### Local Minikube

```bash
minikube status
minikube tunnel
```

Tunnel ko separate terminal mein running rakho.

---

## 21. Interview Questions and Answers

### Q1. What is Kubernetes Ingress?

Ingress is a Kubernetes API resource that defines HTTP and HTTPS routing rules to forward incoming requests to Kubernetes Services.

### Q2. What is the difference between Ingress and Ingress Controller?

Ingress defines routing rules, whereas Ingress Controller watches those rules and implements them by handling incoming traffic.

### Q3. Can Ingress work without an Ingress Controller?

Ingress resource can exist without a controller, but its routing rules will not be implemented.

### Q4. Does Ingress replace Kubernetes Service?

No. Ingress routes HTTP/HTTPS traffic to Services, and Services provide stable access to the backend Pods.

### Q5. What is IngressClass?

IngressClass identifies which Ingress Controller should handle a particular Ingress resource.

### Q6. What is Host-Based Routing?

Host-Based Routing forwards requests to different Services based on the hostname.

Example:

```text
website.com     -> Frontend
api.website.com -> Backend
```

### Q7. What is Path-Based Routing?

Path-Based Routing forwards requests based on the URL path.

Example:

```text
website.com/       -> Frontend
website.com/api    -> Backend
```

### Q8. What is the purpose of pathType Prefix?

It tells Kubernetes to match the URL path based on prefix matching rules.

### Q9. Why do we need minikube tunnel?

In the demonstrated local Minikube setup, it makes the LoadBalancer Service reachable by providing the local external endpoint.

### Q10. Why do we need /etc/hosts?

For the local demonstration, `/etc/hosts` maps a hostname to an IP address so that the browser can resolve the domain.

### Q11. Does creating an Ingress automatically expose an application to the internet?

No. An appropriate Ingress Controller must be running, and that controller itself must be reachable through the required networking infrastructure.

### Q12. What is the difference between Ingress and LoadBalancer Service?

LoadBalancer Service exposes a Service externally through supported load-balancing infrastructure. Ingress provides HTTP/HTTPS routing based on hostname and path rules through an Ingress Controller.

---

## 22. Practical Learning Checklist

### Infrastructure

- [ ] Frontend Deployment created
- [ ] Backend Deployment created
- [ ] Frontend replicas verified
- [ ] Backend replicas verified
- [ ] Frontend ClusterIP Service created
- [ ] Backend ClusterIP Service created

### Ingress Controller

- [ ] Helm installed and verified
- [ ] Kubernetes cluster verified
- [ ] NGINX Ingress Controller installed
- [ ] Controller Pod verified
- [ ] Controller Service verified
- [ ] IngressClass verified

### Ingress Configuration

- [ ] Ingress resource created
- [ ] Host-based routing configured
- [ ] Path-based routing configured
- [ ] Service names verified
- [ ] Service ports verified
- [ ] Ingress describe output checked

### Local Testing

- [ ] Minikube tunnel started
- [ ] External IP verified
- [ ] `/etc/hosts` entry configured
- [ ] Hostname resolution tested
- [ ] curl request tested
- [ ] Browser request tested
- [ ] Backend path response checked

### Troubleshooting

- [ ] YAML indentation understood
- [ ] Missing list dash issue understood
- [ ] IngressClass mismatch understood
- [ ] Service name/port mismatch understood
- [ ] Controller status verified
- [ ] Tunnel failure understood
- [ ] 404 vs connection refused distinction understood

---

## 23. Final Summary – Mental Model

Kubernetes Ingress ko samajhne ke liye ye responsibilities yaad rakho:

```text
POD
 |
 | Application run karta hai
 |
 v
SERVICE
 |
 | Pods ko stable access deta hai
 |
 v
INGRESS
 |
 | HTTP/HTTPS routing rules define karta hai
 |
 v
INGRESS CONTROLLER
 |
 | Routing rules implement karta hai
 |
 v
INCOMING HTTP/HTTPS TRAFFIC
```

Actual request flow:

```text
Browser
   |
   v
Hostname Resolution
   |
   v
Ingress Controller Endpoint
   |
   v
Ingress Controller
   |
   v
Ingress Rules
   |
   +----------------------+
   |                      |
   v                      v
Frontend Service      Backend Service
   |                      |
   v                      v
Frontend Pods         Backend Pods
```

**5 most important takeaways:**

1. Ingress is a Kubernetes API resource that defines HTTP/HTTPS routing rules.
2. Ingress Controller implements those rules.
3. Ingress does not replace Services.
4. Host-Based Routing uses hostname, while Path-Based Routing uses URL path.
5. In a local Minikube setup, controller exposure, tunnel and hostname resolution are separate things that must work together.

**One-line interview answer:**

Kubernetes Ingress provides a centralized way to define HTTP and HTTPS routing rules that route external requests to different Kubernetes Services based on hostnames and URL paths, while an Ingress Controller implements those rules.
