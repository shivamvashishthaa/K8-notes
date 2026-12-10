# Kubernetes Networking – Ingress, Annotations & Gateway API

---

# 1. Introduction: Kubernetes Networking

Previous lessons mein humne Kubernetes Services ke different types dekhe the:

- ClusterIP
- NodePort
- LoadBalancer
- Ingress

Is lesson mein hum Kubernetes networking ke do important topics cover karenge:

1. Ingress Annotations
2. Gateway API

Hum ek practical example ke through samjhenge ki external user ki request Kubernetes cluster ke andar Frontend aur Backend applications tak kaise pahunchti hai.

## 1.1 Practical Scenario

Suppose humare paas do applications hain:

- Frontend Application
- Backend Application

Dono Kubernetes cluster ke andar deployed hain.

Humein external users ke liye ek hostname expose karna hai:

`shubham.com`

Required routing:

| Incoming Request | Destination |
|---|---|
| `http://shubham.com/` | Frontend Service |
| `http://shubham.com/api` | Backend Service |

Expected flow:

```text
                  User / Browser
                        |
                        |
                shubham.com
                        |
                        v
               Ingress / Gateway
                        |
                Path-based Routing
                   /        \
                  /          \
                 /            \
                /              \
        Frontend Service    Backend Service
                |                 |
                v                 v
          Frontend Pods      Backend Pods
```

**Important problem:**

Sirf request ko Backend Service tak forward kar dena sufficient nahi hai.

Agar Backend application `/api` path ko understand nahi karti aur sirf `/` handle karti hai, toh `/api` request par 404 aa sakta hai.

Yahi problem hum pehle Ingress Annotations se aur baad mein Gateway API ke through samjhenge.

---

# 2. Creating Frontend and Backend Deployments

Sabse pehle humein Kubernetes cluster ke andar Frontend aur Backend applications deploy karni hain.

## 2.1 Frontend Deployment

Example manifest:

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
          image: nginx
          ports:
            - containerPort: 80
```

### Important fields

| Field | Meaning |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Resource type |
| `metadata` | Resource ki basic information |
| `name` | Deployment ka naam |
| `spec` | Desired configuration |
| `replicas` | Kitne Pods create karne hain |
| `selector` | Kaunse Pods Deployment manage karega |
| `template` | Pod create karne ka template |
| `labels` | Pods ko identify karne ke liye labels |
| `containers` | Container configuration |
| `image` | Container image |
| `containerPort` | Container ke andar application port |

Yahan humne 2 replicas define kiye hain. Iska matlab Kubernetes 2 Frontend Pods maintain karega.

## 2.2 Backend Deployment

Backend ke liye bhi similar Deployment create karenge.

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
          image: nginx
          ports:
            - containerPort: 80
```

Yahan bhi 2 replicas hain, lekin label `app: backend` hai.

## 2.3 Apply and Verify

```bash
kubectl apply -f frontend-deployment.yaml
kubectl apply -f backend-deployment.yaml
```

Deployments verify karne ke liye:

```bash
kubectl get deployments
kubectl get pods
kubectl get pods --show-labels
```

**Important concept:**

Deployment ka selector Pod labels ke saath match hona chahiye.

Agar selector aur Pod labels match nahi karenge, toh Deployment expected Pods ko manage nahi kar payega.

---

# 3. Creating Frontend and Backend Services

Abhi tak humne Deployments create kiye hain.

Lekin hum directly Pod IPs par depend nahi karna chahte, kyunki Pods recreate hone par unke IP addresses change ho sakte hain.

Isliye hum Services create karenge.

## 3.1 Frontend Service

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

## 3.2 Backend Service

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

### Service ke important fields

| Field | Meaning |
|---|---|
| `kind: Service` | Kubernetes Service create karta hai |
| `selector` | Matching Pod labels select karta hai |
| `port` | Service ka port |
| `targetPort` | Pod/container par destination port |

**Important: `selector` singular hota hai, `selectors` nahi.**

## 3.3 Apply and Verify Services

```bash
kubectl apply -f frontend-service.yaml
kubectl apply -f backend-service.yaml
```

Services check:

```bash
kubectl get svc
```

Endpoints check:

```bash
kubectl get endpoints frontend-service
kubectl get endpoints backend-service
```

Endpoints mein selected Pods ke IP addresses aur ports dikhte hain.

Isse verify hota hai ki Service correct Pods ko select kar rahi hai.

### Service ka role

```text
        Client
           |
           v
    Frontend Service
           |
      +----+----+
      |         |
      v         v
   Pod 1      Pod 2
```

Client ko individual Pod IPs remember karne ki zaroorat nahi hoti.

Service stable networking endpoint provide karti hai.

---

# 4. Installing NGINX Ingress Controller

Ab humein external traffic ko cluster ke andar route karna hai.

Iske liye video mein NGINX Ingress Controller install kiya gaya.

Installation Helm ke through ki gayi.

> Note: Video mein exact Helm installation command refer ki gayi documentation se li gayi hai. Isliye installation ke liye controller ki official documentation follow karni chahiye.

Installation ke baad controller ko verify karna hai.

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

Controller ke ready hone ka wait:

```bash
kubectl wait \
  --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

## 4.1 Minikube LoadBalancer Problem

Cloud Kubernetes environment mein LoadBalancer Service ko cloud provider external IP provide kar sakta hai.

Lekin local Minikube environment mein automatically external LoadBalancer IP available nahi hota.

Isliye Service ka external IP `pending` reh sakta hai.

Video mein iska solution hai:

```bash
minikube tunnel
```

Tunnel start hone ke baad LoadBalancer Service ko local external address mil sakta hai.

Video ke example mein address:

```text
127.0.0.1
```

**Important:** `minikube tunnel` ko running terminal session mein open rakhna hota hai.

## 4.2 Configure Local Hostname

Linux machine par:

```bash
sudo vim /etc/hosts
```

Entry:

```text
127.0.0.1 shubham.com
```

Iska meaning:

Jab local machine `shubham.com` ko resolve karegi, toh woh `127.0.0.1` par request bhejegi.

**Important:** `/etc/hosts` entry public DNS record create nahi karti. Ye sirf local machine ke hostname resolution ko affect karti hai.

---

# 5. Creating an Ingress Resource

Ingress resource ke through hum host-based aur path-based routing define kar sakte hain.

Example requirement:

| Host | Path | Backend |
|---|---|---|
| `shubham.com` | `/` | Frontend Service |
| `shubham.com` | `/api` | Backend Service |

## 5.1 Find IngressClass

```bash
kubectl get ingressclass
```

Video mein IngressClass ka naam:

```text
nginx
```

## 5.2 Ingress Manifest

Example:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress

spec:
  ingressClassName: nginx

  rules:
    - host: shubham.com

      http:
        paths:
          - path: /
            pathType: Prefix

            backend:
              service:
                name: frontend-service
                port:
                  number: 80

          - path: /api
            pathType: Prefix

            backend:
              service:
                name: backend-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f ingress.yaml
```

Verify:

```bash
kubectl get ingress
kubectl describe ingress application-ingress
```

## 5.3 Ingress Routing Flow

```text
                 User
                   |
                   v
            shubham.com
                   |
                   v
            NGINX Ingress
                   |
             Check URL Path
                   |
            +------+------+
            |             |
            v             v
           /api            /
            |             |
            v             v
      Backend Service  Frontend Service
            |             |
            v             v
       Backend Pods    Frontend Pods
```

## 5.4 Problem: Backend Returns 404

Ab hum `/api` request bhejte hain.

```bash
curl http://shubham.com/api
```

Request Backend Service tak pahunch sakti hai, lekin Backend NGINX default page sirf `/` par serve kar raha hai.

Isliye `/api` par 404 mil sakta hai.

Yahan important distinction hai:

**Ingress routing aur application path handling do alag responsibilities hain.**

Ingress request ko correct Service tak forward karta hai. Lekin application ko incoming path handle karna bhi aana chahiye.

---

# 6. Ingress Annotations

Ab hum Ingress ke saath annotations use karke path rewriting karenge.

## 6.1 Annotation kya hota hai?

Annotation Kubernetes resource ke metadata mein extra information ya instructions attach karne ka mechanism hai.

Controllers annotations ko read karke additional behavior configure kar sakte hain.

Example:

```yaml
metadata:
  name: application-ingress

  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
```

Yahan annotations NGINX Ingress Controller ko instructions de rahi hain.

## 6.2 Regex and Rewrite

Video mein path example:

```text
/api(/|$)(.*)
```

Aur path type:

```yaml
pathType: ImplementationSpecific
```

Relevant configuration ka intent:

```yaml
annotations:
  nginx.ingress.kubernetes.io/use-regex: "true"
  nginx.ingress.kubernetes.io/rewrite-target: /$2
```

Iska purpose incoming `/api` prefix ko backend application ke liye rewrite karna hai.

Example:

```text
Incoming Request: /api
          |
          v
   Ingress Controller
          |
     Regex Matching
          |
          v
  Rewrite Target: /
          |
          v
    Backend Service
```

`$2` second regex capture group ko represent karta hai.

Video ke example mein `/api` ko `/` mein rewrite karne ka intention hai.

## 6.3 Verify Annotations

```bash
kubectl describe ingress application-ingress
```

Describe output mein check karna hai:

- Rules
- Backend Services
- Endpoints
- Annotations
- Events

Controller configuration ko reconcile karta hai. Video mein `Sync` jaise events bhi dikhaye gaye.

## 6.4 Labels vs Annotations

| Labels | Annotations |
|---|---|
| Resources ko identify karte hain | Extra information/instructions store karte hain |
| Selectors ke through use hote hain | Controllers/tools inhe interpret kar sakte hain |
| Deployment aur Service Pod selection mein useful | Controller-specific configuration mein useful |
| Example: `app: frontend` | Example: `nginx.ingress.kubernetes.io/rewrite-target` |

Dono resource ke `metadata` section ke andar define hote hain.

## 6.5 Annotation ki Limitation

Video mein use ki gayi annotations NGINX Ingress Controller specific hain.

Agar hum kisi doosre Ingress Controller ka use karte hain, toh same annotation necessarily work nahi karegi.

Iska matlab controller-specific configuration portability ko affect kar sakti hai.

Yahi ek reason hai jiske liye Gateway API important hai.

---

# 7. Introduction to Gateway API

Gateway API Kubernetes networking ke liye ek structured API hai.

Iska purpose traffic entry aur routing configuration ko clearly define karna hai.

Ingress ke example mein humne path rewriting ke liye controller-specific annotations use ki thi.

Gateway API mein routing behavior ko dedicated resources ke through describe kiya ja sakta hai.

## 7.1 Three Important Gateway API Resources

Gateway API ke three core resources:

| Resource | Responsibility |
|---|---|
| GatewayClass | Kaun Gateway manage karega? |
| Gateway | Traffic cluster mein kahan aur kaise enter karega? |
| HTTPRoute | Incoming request ko kahan route karna hai? |

Inhe yaad rakhne ka simple formula:

```text
GatewayClass = WHO manages it?

Gateway      = WHERE traffic enters?

HTTPRoute    = WHERE request goes?
```

### Gateway API Architecture

```text
                  External User
                        |
                        v
                     Gateway
                        |
                        v
                    HTTPRoute
                        |
                  Path Matching
                     /     \
                    /       \
                   v         v
              Frontend    Backend
               Service    Service
                  |          |
                  v          v
              Frontend    Backend
                Pods        Pods
```

---

# 8. Installing Envoy Gateway

Video mein Gateway API implement karne ke liye Envoy Gateway use kiya gaya.

Envoy Gateway controller Gateway API resources ko watch karta hai aur unke according required infrastructure configure karta hai.

Installation Helm ke through ki gayi.

Installation ke baad:

```bash
kubectl get pods -n envoy-gateway-system
```

Namespace ka naam video ke example mein `envoy-gateway-system` hai.

Pods ready hone ke baad Gateway API resources verify karenge.

## 8.1 Verify Gateway API Resources

```bash
kubectl api-resources | grep gateway
```

Expected important resources:

```text
gatewayclasses
gateways
httproutes
```

In resources ka available hona indicate karta hai ki Gateway API resources cluster mein registered hain.

## 8.2 What is CRD?

CRD stands for:

**Custom Resource Definition**

Kubernetes mein CRD ke through hum custom resource types define kar sakte hain.

Normally Kubernetes built-in resources provide karta hai, jaise:

- Pod
- Deployment
- Service
- ConfigMap

Lekin jab kisi extension ko apne custom resource types introduce karne hote hain, tab CRDs use ki ja sakti hain.

Gateway API bhi CRDs ke through apne resources Kubernetes API mein register karta hai.

Check:

```bash
kubectl get crd | grep gateway
```

Video mein Gateway API se related CRDs verify ki gayi.

**Important distinction:**

- CRD resource type define karta hai.
- Custom Resource us defined type ka actual object hota hai.

Example:

- Gateway API ki CRD `Gateway` resource type define karti hai.
- Hum apni YAML manifest se `kind: Gateway` ka actual object create karte hain.

---

# 9. Creating GatewayClass

Gateway API implementation ka first resource hai:

`GatewayClass`

Iska purpose define karna hai ki Gateway ko kaunsa controller manage karega.

Video mein controller:

**Envoy Gateway**

## 9.1 GatewayClass Manifest

File:

```text
gateway-class.yaml
```

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass

metadata:
  name: example

spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

> Controller name Envoy Gateway documentation se lena chahiye. Isse manually memorize karne ki zaroorat nahi hai.

## 9.2 Understand the Manifest

### `apiVersion`

```yaml
apiVersion: gateway.networking.k8s.io/v1
```

Gateway API resource ki API version define karta hai.

Version verify karne ke liye:

```bash
kubectl api-resources | grep gatewayclass
```

### `kind`

```yaml
kind: GatewayClass
```

Kubernetes ko batata hai ki hum GatewayClass resource create kar rahe hain.

### `metadata`

```yaml
metadata:
  name: example
```

GatewayClass ka naam define karta hai.

### `spec.controllerName`

```yaml
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

Ye important field hai.

Ye Kubernetes ko batata hai ki is GatewayClass ko kaunsa controller manage karega.

Is example mein Envoy Gateway controller GatewayClass ko manage karega.

## 9.3 Apply and Verify

```bash
kubectl apply -f gateway-class.yaml
```

Check:

```bash
kubectl get gatewayclass
```

Detailed information:

```bash
kubectl describe gatewayclass example
```

Video mein GatewayClass ke liye `Accepted=True` condition verify ki gayi.

## 9.4 Understanding GatewayClass Describe Output

Important fields:

| Field | Meaning |
|---|---|
| Name | GatewayClass ka naam |
| Namespace | GatewayClass cluster-scoped hai, namespace-specific nahi |
| Labels | Resource identification labels |
| Annotations | Extra metadata/instructions |
| API Version | Resource ki API version |
| Kind | Resource type |
| Creation Timestamp | Resource kab create hua |
| Generation | Desired configuration ki generation |
| Resource Version | Kubernetes internal resource version |
| UID | Unique resource identifier |
| Spec | Desired configuration |
| Status | Controller ka reported current state |
| Conditions | Resource ki acceptance/validity state |
| Events | Resource se related events |

### Important Status Fields

Video mein ye fields explain ki gayi:

- `lastTransitionTime`: Condition last time kab change hui.
- `message`: Human-readable status information.
- `observedGeneration`: Controller ne kaunsi generation process ki.
- `reason`: Condition ka reason.
- `status`: Condition true hai ya false.
- `type`: Condition ka type, example `Accepted`.

**Important validation:**

```text
Accepted = True
```

Iska matlab GatewayClass controller ne accept kar li hai.

Generation aur observedGeneration ko compare karna bhi useful hai. Agar resource update hua hai aur controller ne latest generation process nahi ki, toh controller abhi latest configuration observe nahi kar paya ho sakta hai.

---

# 10. Creating Gateway

Ab GatewayClass ready hai.

Next resource:

`Gateway`

Gateway define karta hai ki traffic cluster mein kahan aur kaise enter karega.

Video mein Gateway:

- GatewayClass: `example`
- Listener name: `http`
- Protocol: `HTTP`
- Port: `80`

## 10.1 Gateway Manifest

File:

```text
gateway.yaml
```

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway

metadata:
  name: example

spec:
  gatewayClassName: example

  listeners:
    - name: http
      protocol: HTTP
      port: 80
```

## 10.2 Understand the Manifest

### `gatewayClassName`

```yaml
gatewayClassName: example
```

Ye Gateway ko previously created GatewayClass ke saath associate karta hai.

Yahan GatewayClass ka naam `example` hai.

### `listeners`

```yaml
listeners:
  - name: http
    protocol: HTTP
    port: 80
```

Listener define karta hai ki Gateway kis protocol aur port par traffic accept karega.

| Field | Meaning |
|---|---|
| `name` | Listener ka naam |
| `protocol` | Traffic protocol |
| `port` | Listening port |

Is example mein Gateway HTTP traffic port 80 par accept karega.

## 10.3 Apply and Verify

```bash
kubectl apply -f gateway.yaml
```

Check:

```bash
kubectl get gateway
kubectl describe gateway example
```

Important fields:

- GatewayClass name
- Listeners
- Supported kinds
- Address
- Conditions
- Events

Video mein `Supported Kinds` ke andar `HTTPRoute` aur `Accepted` condition verify ki gayi.

## 10.4 What Happens Behind the Scenes?

Humne manually Envoy Proxy create nahi kiya.

Humne sirf GatewayClass aur Gateway resources define kiye.

Envoy Gateway controller in resources ko watch karta hai.

Jab controller dekhta hai ki:

- GatewayClass ka naam `example` hai.
- Gateway usi GatewayClass ko reference kar raha hai.
- Gateway listener configuration valid hai.

Toh controller required infrastructure create/configure karta hai.

Conceptually:

```text
       User creates GatewayClass
                  |
                  v
       User creates Gateway
                  |
                  v
       Envoy Gateway Controller
                  |
          Watches Resources
                  |
                  v
       Reconciles Desired State
                  |
                  v
       Creates/Configures
       Required Infrastructure
```

**Core Kubernetes pattern:**

Hum desired state describe karte hain, controller actual state ko desired state ke according maintain karta hai.

Ye reconciliation pattern Deployments aur ReplicaSets mein bhi dekha tha.

---

# 11. Inspecting the Cluster

Video mein Gateway create hone ke baad cluster inspect kiya gaya.

All Pods:

```bash
kubectl get pods -A
```

All Services:

```bash
kubectl get services -A
```

Isse hum identify kar sakte hain:

- Frontend Pods
- Backend Pods
- Envoy Gateway Pods
- Gateway-related Services

Gateway create hone ke baad Envoy Proxy infrastructure aur Gateway Service cluster mein appear ho sakte hain.

---

# 12. Creating HTTPRoute

Ab hum third Gateway API resource create karenge:

`HTTPRoute`

HTTPRoute ka purpose incoming HTTP request ko match karna aur usse correct backend Service tak forward karna hai.

Video mein pehle sirf Frontend routing create ki gayi.

## 12.1 HTTPRoute Manifest – Frontend Only

File:

```text
http-route.yaml
```

Example:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: frontend-route

spec:
  parentRefs:
    - name: example

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /

      backendRefs:
        - name: frontend-service
          port: 80
```

## 12.2 Understand the Manifest

### `parentRefs`

```yaml
parentRefs:
  - name: example
```

Ye define karta hai ki HTTPRoute kis Gateway ke saath attach hoga.

Yahan Gateway ka naam `example` hai.

### `rules`

```yaml
rules:
```

Incoming traffic ke matching aur forwarding rules define karta hai.

### `matches`

```yaml
matches:
  - path:
      type: PathPrefix
      value: /
```

Ye define karta hai ki request ko kis condition ke basis par match karna hai.

### `PathPrefix`

```yaml
type: PathPrefix
value: /
```

Path prefix matching use karta hai.

`/` prefix se match hone wali requests is rule ke liye eligible hongi.

### `backendRefs`

```yaml
backendRefs:
  - name: frontend-service
    port: 80
```

Ye define karta hai ki matched request ko kis Service aur port par forward karna hai.

## 12.3 Apply and Verify

```bash
kubectl apply -f http-route.yaml
```

Check:

```bash
kubectl get httproute
kubectl describe httproute frontend-route
```

Video mein manifest apply karte waqt `parentRef` ki capitalization issue aayi thi.

Correct field:

```yaml
parentRefs:
```

Kubernetes YAML field names case-sensitive hote hain.

## 12.4 HTTPRoute Describe Mein Kya Check Karna Hai?

Do important sections:

### 1. Parent References

Verify karo ki route correct Gateway se attached hai.

```text
Parent Reference:
  Gateway: example
```

### 2. Backend References

Verify karo ki matched request correct backend Service ko forward hogi.

```text
Backend Reference:
  Service: frontend-service
  Port: 80
```

### 3. Accepted Condition

HTTPRoute describe output mein check karo ki route accepted hai ya nahi.

Agar route accepted nahi hai, toh testing start karne se pehle issue investigate karo.

**Validation rule:**

```text
HTTPRoute Accepted = True
```

Saath hi `ResolvedRefs` condition bhi check karna useful hai, taaki referenced Gateway aur backend resources resolve ho rahe hain ya nahi.

---

# 13. Updating HTTPRoute for Backend

Abhi tak humne sirf Frontend Service configure ki thi.

Ab humein same HTTPRoute mein Backend Service ka rule bhi add karna hai.

Required routing:

| Path | Backend Service |
|---|---|
| `/api` | backend-service |
| `/` | frontend-service |

## 13.1 Updated HTTPRoute Manifest

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: frontend-route

spec:
  parentRefs:
    - name: example

  rules:

    # Backend routing
    - matches:
        - path:
            type: PathPrefix
            value: /api

      backendRefs:
        - name: backend-service
          port: 80

    # Frontend routing
    - matches:
        - path:
            type: PathPrefix
            value: /

      backendRefs:
        - name: frontend-service
          port: 80
```

Apply:

```bash
kubectl apply -f http-route.yaml
```

Verify:

```bash
kubectl describe httproute frontend-route
```

## 13.2 Routing Flow

```text
                 Incoming Request
                         |
                         v
                       Gateway
                         |
                         v
                     HTTPRoute
                         |
                   Match Request
                         |
                +--------+--------+
                |                 |
                v                 v
              /api                /
                |                 |
                v                 v
         Backend Service    Frontend Service
                |                 |
                v                 v
          Backend Pods      Frontend Pods
```

Example:

```text
GET /api
   |
   v
Gateway
   |
   v
HTTPRoute
   |
   v
PathPrefix /api
   |
   v
backend-service:80
```

Similarly:

```text
GET /
   |
   v
Gateway
   |
   v
HTTPRoute
   |
   v
PathPrefix /
   |
   v
frontend-service:80
```

**Important:** Gateway API ka HTTPRoute path match karke request forward karta hai. Sirf `backendRefs` define karne se `/api` automatically `/` mein rewrite nahi hota.

---

# 14. Customizing Frontend and Backend Responses

Ab ek testing problem hai.

Frontend aur Backend dono NGINX image use kar rahe hain.

By default dono same NGINX welcome page return karenge.

Agar hum browser mein `/` aur `/api` hit karenge, toh dono same response dikha sakte hain.

Isse visually identify karna difficult hoga ki request actual mein kis application tak pahunchi.

Isliye video mein dono applications ka response customize kiya gaya.

## 14.1 Frontend Response

Frontend Deployment mein container startup command configure ki gayi.

Concept:

1. Shell execute karna.
2. `echo` ke through custom HTML content write karna.
3. NGINX default index file replace karna.
4. NGINX foreground mode mein run karna.

Relevant NGINX default HTML location:

```text
/usr/share/nginx/html/index.html
```

Expected frontend response:

```text
Frontend App
```

Deployment apply:

```bash
kubectl apply -f frontend-deployment.yaml
```

Pods verify:

```bash
kubectl get pods -l app=frontend
```

## 14.2 Backend Response

Backend Deployment mein bhi same approach use ki gayi.

Lekin expected response:

```text
Backend App
```

Video mein backend ke liye additional NGINX configuration add ki gayi, taaki `/api` request handle ho sake.

Conceptually:

- NGINX port 80 par listen kare.
- `/api` location define ho.
- `/api` request par HTTP 200 return ho.
- Response body mein `Backend App` aaye.
- Default `/` location ke liye backend page available ho.

Deployment apply:

```bash
kubectl apply -f backend-deployment.yaml
```

Pods verify:

```bash
kubectl get pods -l app=backend
```

**Important:** Video mein custom NGINX configuration ka exact text speech-to-text transcript mein garbled hai. Isliye yahan uska behavior explain kiya gaya hai, exact copied configuration nahi.

---

# 15. Configuring Gateway Hostname

Ab Gateway aur HTTPRoute create ho chuke hain.

Lekin external access ke liye hostname configuration bhi chahiye.

Video mein hostname:

```text
shubham.com
```

## 15.1 Check Gateway Address

```bash
kubectl get gateway
```

Initially Gateway address empty/pending ho sakta hai.

Minikube environment mein Gateway Service ko external address provide karne ke liye:

```bash
minikube tunnel
```

Tunnel start rehne ke baad:

```bash
kubectl get gateway
```

Ab Gateway ka address verify karo.

## 15.2 Configure Gateway Listener Hostname

Gateway manifest update:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway

metadata:
  name: example

spec:
  gatewayClassName: example

  listeners:
    - name: http
      protocol: HTTP
      port: 80
      hostname: shubham.com
```

Apply:

```bash
kubectl apply -f gateway.yaml
```

Verify:

```bash
kubectl describe gateway example
```

Listener hostname check karo.

Iska meaning hai ki listener `shubham.com` hostname ke liye configured hai.

## 15.3 Configure HTTPRoute Hostname

Gateway listener par hostname define karna sufficient nahi hai.

HTTPRoute mein bhi hostname define karenge.

Updated HTTPRoute:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute

metadata:
  name: frontend-route

spec:
  parentRefs:
    - name: example

  hostnames:
    - shubham.com

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api

      backendRefs:
        - name: backend-service
          port: 80

    - matches:
        - path:
            type: PathPrefix
            value: /

      backendRefs:
        - name: frontend-service
          port: 80
```

Apply:

```bash
kubectl apply -f http-route.yaml
```

Verify:

```bash
kubectl describe httproute frontend-route
```

Hostname aur parent reference dono check karo.

---

# 16. Testing Gateway API

Ab configuration complete hai.

Testing se pehle ye ensure karna hai:

- GatewayClass accepted hai.
- Gateway accepted/programmed hai.
- Gateway ka address available hai.
- HTTPRoute accepted hai.
- HTTPRoute correct Gateway se attached hai.
- Backend references correct Services ko point kar rahe hain.
- Frontend aur Backend Pods running hain.

## 16.1 Test Frontend

```bash
curl -v http://shubham.com/
```

Expected response:

```text
Frontend App
```

Request flow:

```text
shubham.com/
      |
      v
    Gateway
      |
      v
  HTTPRoute
      |
      v
PathPrefix /
      |
      v
Frontend Service
      |
      v
Frontend Pods
      |
      v
Frontend App
```

## 16.2 Test Backend

```bash
curl -v http://shubham.com/api
```

Expected response:

```text
Backend App
```

Request flow:

```text
shubham.com/api
      |
      v
    Gateway
      |
      v
  HTTPRoute
      |
      v
PathPrefix /api
      |
      v
Backend Service
      |
      v
Backend Pods
      |
      v
Backend App
```

## 16.3 Testing with Browser

Video mein browser se bhi verify kiya gaya:

| URL | Expected Output |
|---|---|
| `http://shubham.com/` | Frontend App |
| `http://shubham.com/api` | Backend App |

---

# 17. Important Problem: Why Did `/api` Initially Return 404?

Ye video ka important learning point hai.

Initially Gateway API configuration mein:

```yaml
- matches:
    - path:
        type: PathPrefix
        value: /api

  backendRefs:
    - name: backend-service
      port: 80
```

Backend Service correctly reference ho rahi thi.

Lekin request `/api` path ke saath backend tak pahunch rahi thi.

Backend NGINX default configuration `/api` handle nahi kar rahi thi.

Isliye response:

```text
404 Not Found
```

Video mein Backend NGINX configuration modify karke `/api` ko explicitly handle karwaya gaya.

Uske baad:

```text
/api → Backend App
```

**Golden Learning:**

Gateway API HTTPRoute request ko correct Service tak forward karta hai. Ye automatically request path ko rewrite nahi karta.

Path matching aur path rewriting alag concepts hain.

---

# 18. Ingress vs Gateway API

Video ka most important comparison:

| Feature | Ingress | Gateway API |
|---|---|---|
| Main resource | Ingress | GatewayClass, Gateway, HTTPRoute |
| Routing configuration | Ingress rules | HTTPRoute rules |
| Traffic entry | Ingress Controller | Gateway |
| Controller selection | IngressClass | GatewayClass |
| Path-based routing | Yes | Yes |
| Extra configuration | Often controller-specific annotations | Dedicated API fields/resources |
| Path rewriting | Controller-specific annotations commonly used | Dedicated HTTPRoute filters support path modification |
| Configuration structure | Relatively simple | More structured and extensible |

## 18.1 Ingress Flow

```text
User
 |
 v
Ingress Controller
 |
 v
Ingress Resource
 |
 v
Path Matching
 |
 v
Service
 |
 v
Pods
```

Ingress example mein NGINX-specific rewrite annotations use ki gayi thi.

## 18.2 Gateway API Flow

```text
User
 |
 v
Gateway
 |
 v
HTTPRoute
 |
 v
Path Matching
 |
 v
Backend Service
 |
 v
Pods
```

Gateway API mein routing rules dedicated HTTPRoute resource mein define hote hain.

## 18.3 Main Difference

Ingress example:

```yaml
annotations:
  nginx.ingress.kubernetes.io/use-regex: "true"
  nginx.ingress.kubernetes.io/rewrite-target: /$2
```

Gateway API example:

```yaml
rules:
  - matches:
      - path:
          type: PathPrefix
          value: /api

    backendRefs:
      - name: backend-service
        port: 80
```

Second example sirf routing define karta hai, rewrite nahi.

Gateway API mein path rewriting ke liye HTTPRoute filters ka use kiya ja sakta hai. Lekin video ke demonstration mein rewrite filter configure nahi kiya gaya tha; instead Backend NGINX ko `/api` handle karne ke liye customize kiya gaya.

---

# 19. Important Commands Cheat Sheet

## Deployments

```bash
kubectl get deployments
kubectl get pods
kubectl get pods --show-labels
kubectl get pods -A
```

## Services

```bash
kubectl get svc
kubectl get endpoints frontend-service
kubectl get endpoints backend-service
```

## Ingress

```bash
kubectl get ingressclass
kubectl get ingress
kubectl describe ingress application-ingress
```

## Gateway API Resources

```bash
kubectl api-resources | grep gateway
kubectl get crd | grep gateway
```

## GatewayClass

```bash
kubectl get gatewayclass
kubectl describe gatewayclass example
```

## Gateway

```bash
kubectl get gateway
kubectl describe gateway example
```

## HTTPRoute

```bash
kubectl get httproute
kubectl describe httproute frontend-route
```

## Testing

```bash
curl -v http://shubham.com/
curl -v http://shubham.com/api
```

## Minikube

```bash
minikube tunnel
```

---

# 20. Troubleshooting Checklist

| Problem | Kya verify karna hai |
|---|---|
| Deployment Pods nahi aa rahe | Deployment selector, Pod template, image |
| Service endpoints empty hain | Service selector aur Pod labels |
| Ingress create nahi ho raha | YAML indentation, API version, IngressClass |
| Ingress route 404 de raha hai | Path matching aur backend application path |
| Ingress rewrite work nahi kar raha | Controller-specific annotations aur regex |
| GatewayClass accepted nahi hai | `controllerName` aur controller installation |
| Gateway accepted/programmed nahi hai | GatewayClass reference, listener configuration, controller status |
| HTTPRoute attach nahi ho raha | `parentRefs`, listener hostname, supported kinds |
| HTTPRoute backend resolve nahi ho raha | `backendRefs`, Service name, port |
| Gateway address pending hai | Minikube environment mein `minikube tunnel` |
| Hostname resolve nahi ho raha | `/etc/hosts` entry |
| `/api` par 404 | Backend application `/api` handle kar rahi hai ya nahi |

**Golden Rule:** Sirf resource create hona enough nahi hai. Uska status bhi verify karna zaroori hai.

---

# 21. Interview Questions

## Q1. What is Kubernetes Ingress?

Ingress is a Kubernetes resource that defines HTTP and HTTPS routing rules for exposing services outside the cluster.

## Q2. What is an Ingress Controller?

Ingress Controller is responsible for observing Ingress resources and implementing the defined routing configuration.

## Q3. What are Ingress Annotations?

Annotations provide additional metadata or controller-specific instructions to customize Ingress behavior.

## Q4. What is the limitation of controller-specific annotations?

Annotations may differ between controllers. A configuration written for NGINX Ingress may not work with another Ingress Controller.

## Q5. What is Gateway API?

Gateway API is a Kubernetes API for defining traffic entry points and routing behavior through structured resources.

## Q6. What are the three important Gateway API resources?

- GatewayClass
- Gateway
- HTTPRoute

## Q7. What is GatewayClass?

GatewayClass identifies the controller implementation responsible for managing Gateways of that class.

## Q8. What is Gateway?

Gateway defines the traffic entry point and its listeners, including protocol, port and hostname.

## Q9. What is HTTPRoute?

HTTPRoute defines how HTTP requests are matched and forwarded to backend Services.

## Q10. What is the purpose of `parentRefs`?

`parentRefs` specifies which Gateway the HTTPRoute should attach to.

## Q11. What is the purpose of `backendRefs`?

`backendRefs` specifies the backend Service and port to which matched requests should be forwarded.

## Q12. What is a CRD?

Custom Resource Definition allows Kubernetes APIs to register new resource types.

## Q13. Does HTTPRoute automatically rewrite `/api` to `/`?

No. Path matching and path rewriting are separate operations. A matching HTTPRoute forwards the request, but it does not automatically remove the `/api` prefix.

## Q14. Why did `/api` return 404 in the demonstration?

Because the Backend NGINX application was not initially configured to handle `/api`. The request reached the backend, but the backend returned 404.

## Q15. What is the difference between GatewayClass and Gateway?

GatewayClass identifies who manages the Gateway. Gateway defines the actual entry point and listeners.

---

# 22. Final Mental Model

Is poore lesson ko ek simple flow mein samjho:

```text
                  EXTERNAL USER
                        |
                        v
                  shubham.com
                        |
                        v
                  GATEWAY API
                        |
                        v
                  GatewayClass
                 (Who manages?)
                        |
                        v
                    Gateway
                (Traffic enters)
                        |
                        v
                   HTTPRoute
                (Match the path)
                        |
                 +------+------+
                 |             |
                 v             v
               /api            /
                 |             |
                 v             v
           Backend Service  Frontend Service
                 |             |
                 v             v
            Backend Pods   Frontend Pods
```

Yaad rakhne wali three lines:

1. **GatewayClass** batata hai kaunsa controller Gateway manage karega.
2. **Gateway** define karta hai traffic kahan aur kaise enter karega.
3. **HTTPRoute** define karta hai incoming request kis backend Service tak jayegi.

Aur sabse important:

**Gateway receives traffic → HTTPRoute matches the request → Backend Service receives the request → Pod handles the request.**

---

# 23. Learning Checklist

- [ ] Frontend Deployment create karna
- [ ] Backend Deployment create karna
- [ ] Frontend Service create karna
- [ ] Backend Service create karna
- [ ] Service Endpoints verify karna
- [ ] NGINX Ingress Controller install karna
- [ ] Minikube tunnel understand karna
- [ ] `/etc/hosts` configure karna
- [ ] Ingress resource create karna
- [ ] Ingress path-based routing understand karna
- [ ] Ingress annotations understand karna
- [ ] Regex and rewrite-target understand karna
- [ ] Labels vs Annotations understand karna
- [ ] Envoy Gateway install karna
- [ ] Gateway API resources verify karna
- [ ] CRDs understand karna
- [ ] GatewayClass create karna
- [ ] Gateway create karna
- [ ] HTTPRoute create karna
- [ ] ParentRefs understand karna
- [ ] BackendRefs understand karna
- [ ] `/api` and `/` routing configure karna
- [ ] Frontend and Backend responses customize karna
- [ ] Gateway hostname configure karna
- [ ] HTTPRoute hostname configure karna
- [ ] Gateway and HTTPRoute status verify karna
- [ ] Frontend request test karna
- [ ] Backend request test karna
- [ ] Ingress vs Gateway API compare karna

---

**End of Notes – Kubernetes Networking: Ingress, Annotations & Gateway API**
