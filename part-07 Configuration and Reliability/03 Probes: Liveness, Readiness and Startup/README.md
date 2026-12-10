# Kubernetes Probes – Startup, Readiness & Liveness Probe

## 1. Introduction – Is a Running Pod Really Healthy?

Kubernetes mein jab hum command run karte hain:

```bash
kubectl get pods
```

Aur output mein Pod ka status `Running` dikhta hai, toh kya iska matlab hai ki application completely healthy hai aur traffic receive karne ke liye ready hai?

**Nahi.**

`Running` status ka matlab sirf itna hai ki Pod node par run ho raha hai aur uske containers start ho chuke hain. Iska matlab ye guarantee nahi karta ki application:

- Completely start ho chuki hai.
- Traffic receive karne ke liye ready hai.
- Internally properly function kar rahi hai.
- Kisi deadlock ya internal failure mein stuck nahi hai.

### Example

Maan lo tumhari Spring Boot application start ho gayi, lekin:

1. Application ko database connection establish karne mein time lag raha hai.
2. Application ko initial cache load karna hai.
3. Application ka internal thread deadlock mein chala gaya.
4. Application running hai, lekin requests process nahi kar paa rahi.

In situations mein Pod `Running` ho sakta hai, lekin application ki actual health different ho sakti hai.

Yahi problem solve karne ke liye Kubernetes mein **Probes** use hote hain.

### What is Probing?

Probing Kubernetes ka health-check mechanism hai.

Kubernetes ka Kubelet periodically container ki health check karta hai. Probe ke result ke basis par Kubernetes decide karta hai:

- Container ko restart karna hai ya nahi.
- Pod ko Service traffic receive karne dena hai ya nahi.
- Application startup complete hui hai ya nahi.

Kubernetes mein three important probes hain:

1. Startup Probe
2. Readiness Probe
3. Liveness Probe

---

## 2. Understanding the Three Types of Probes

Teenon probes ka purpose different hai.

| Probe | Main Question | Kubernetes Action |
|---|---|---|
| Startup Probe | Kya application start ho chuki hai? | Startup complete hone tak other probes wait karte hain. Failure par container restart ho sakta hai. |
| Readiness Probe | Kya application traffic receive kar sakti hai? | Failure par Pod Service ke ready endpoints se remove hota hai. |
| Liveness Probe | Kya application abhi bhi properly function kar rahi hai? | Failure par container restart hota hai. |

In teen questions ko yaad rakho:

- Startup = Have you finished starting?
- Readiness = Can you receive traffic?
- Liveness = Are you still functioning?

---

## 3. Startup Probe Explained

Startup Probe ka purpose check karna hai ki application ne successfully startup complete kiya hai ya nahi.

### Problem Statement

Maan lo tumhari application ko start hone mein 30 seconds lagte hain.

Application ke startup ke time:

- JVM initialize ho rahi hai.
- Spring context load ho raha hai.
- Database connections establish ho rahe hain.
- Initial configuration load ho rahi hai.

Agar Kubernetes startup ke initial phase mein hi application ko unhealthy samajhkar restart karne lage, toh application ko properly start hone ka time hi nahi milega.

### Startup Probe ka Solution

Startup Probe Kubernetes ko batata hai ki application ko startup complete karne ke liye time do.

Example:

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  failureThreshold: 15
  periodSeconds: 2
```

Iska meaning:

- Kubernetes `/startup` endpoint ko check karega.
- Request container ke port `8080` par jayegi.
- Har 2 seconds mein probe execute hogi.
- 15 consecutive failures ke baad startup probe fail consider hogi.

Is configuration mein approximately 30 seconds ka failure window milta hai, actual timing probe scheduling aur timeout par depend karegi.

### Important Behaviour

Agar Startup Probe configured hai, toh Kubernetes Startup Probe successful hone tak Liveness aur Readiness probes execute nahi karta.

Jab Startup Probe successfully pass ho jaati hai:

- Startup phase complete maana jata hai.
- Readiness Probe execute hona start hoti hai.
- Liveness Probe execute hona start hoti hai.

Agar Startup Probe configured failure threshold tak fail hoti rahe, toh Kubelet container ko restart karta hai, Pod ki restart policy ke according.

**Remember:** Startup Probe slow-starting applications ko unnecessary restarts se protect karta hai.

---

## 4. Readiness Probe Explained

Readiness Probe check karta hai ki application traffic receive karne ke liye ready hai ya nahi.

### Problem Statement

Maan lo application successfully start ho gayi.

Startup Probe bhi successful ho gayi.

Lekin application ko abhi:

- Initial data load karna hai.
- Cache warm-up karna hai.
- Required dependencies initialize karni hain.
- Background initialization complete karni hai.

Application technically running hai, lekin abhi users ki requests handle karne ke liye ready nahi hai.

Kya Kubernetes ko is situation mein container restart karna chahiye?

**Nahi.**

Application ko restart karne ki zarurat nahi hai. Sirf traffic temporarily stop karna hai.

### Readiness Probe ka Solution

Readiness Probe Kubernetes ko batata hai:

> Application running hai, lekin abhi traffic receive karne ke liye ready nahi hai.

Example:

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  failureThreshold: 1
  periodSeconds: 2
```

Iska meaning:

- Kubernetes `/ready` endpoint check karega.
- Endpoint successful response deta hai toh container ready maana jayega.
- Probe fail hone par Pod ready endpoints se remove ho jayega.

### Readiness Probe Fail Hone Par Kya Hota Hai?

Important point:

**Readiness Probe fail hone par Kubernetes container restart nahi karta.**

Instead:

1. Pod running rehta hai.
2. Pod ka Ready status false ho jata hai.
3. Kubernetes Service ke ready endpoints mein woh Pod available nahi rehta.
4. Service naye traffic ko us Pod par route nahi karti.
5. Jab Readiness Probe dobara successful hoti hai, Pod wapas ready endpoints mein aa sakta hai.

### Example

Suppose tumhare paas 3 application Pods hain:

| Pod | Running | Ready |
|---|---|---|
| Pod-1 | Yes | Yes |
| Pod-2 | Yes | No |
| Pod-3 | Yes | Yes |

Service normally ready Pods ko traffic distribute karegi.

Pod-2 running hai, lekin currently traffic receive nahi karega.

**Remember:** Readiness Probe traffic control karta hai, container restart nahi.

---

## 5. Liveness Probe Explained

Liveness Probe check karta hai ki application abhi bhi properly function kar rahi hai ya nahi.

### Problem Statement

Maan lo application successfully start ho gayi aur traffic bhi receive kar rahi hai.

Lekin kuch time baad:

- Application deadlock mein chali gayi.
- Internal processing stuck ho gayi.
- Application requests process nahi kar paa rahi.
- Application kisi unrecoverable internal state mein chali gayi.

Ab application running hai, lekin properly work nahi kar rahi.

Aisi situation mein sirf traffic stop karna sufficient nahi ho sakta. Humein application container restart karwana hai.

### Liveness Probe ka Solution

Liveness Probe Kubernetes ko batata hai ki application abhi bhi healthy hai ya nahi.

Example:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 3
  periodSeconds: 2
```

Iska meaning:

- Kubernetes `/healthz` endpoint check karega.
- Har 2 seconds mein check hoga.
- 3 consecutive failures ke baad probe fail consider hogi.
- Kubelet container ko restart karega.

### Liveness Probe Fail Hone Par Kya Hota Hai?

1. Application health endpoint fail karta hai.
2. Kubernetes consecutive failures observe karta hai.
3. Failure threshold reach hoti hai.
4. Kubelet container restart karta hai.
5. Container restart hone ke baad application dobara start hoti hai.

**Remember:** Liveness Probe application ke internal health issue ko recover karne ke liye container restart kar sakta hai.

---

## 6. Startup vs Readiness vs Liveness – Complete Difference

Ye Kubernetes interview ka important topic hai.

| Feature | Startup | Readiness | Liveness |
|---|---|---|---|
| Purpose | Startup complete hua? | Traffic receive kar sakti hai? | Application function kar rahi hai? |
| Main focus | Initialization | Traffic management | Recovery |
| Failure action | Container restart after threshold | Pod not ready | Container restart |
| Traffic control | Directly nahi | Yes | Directly nahi |
| Startup phase mein | Executes first | Startup success tak wait | Startup success tak wait |
| Typical use case | Slow application startup | Cache/data initialization | Deadlock or stuck application |

### Ek Real-World Example

Maan lo tumhari Spring Boot application start hoti hai.

**Phase 1 – Startup**

JVM start hui, Spring context load hua aur database connection initialize hua.

Startup Probe check karega ki application startup complete kar chuki hai ya nahi.

**Phase 2 – Readiness**

Application start ho gayi, lekin initial product cache load ho raha hai.

Readiness Probe fail rahega, isliye Service traffic send nahi karegi.

Cache load hone ke baad Readiness Probe successful ho jayega.

**Phase 3 – Liveness**

Ab application properly requests process kar rahi hai.

Kuch time baad internal deadlock ho gaya.

Liveness Probe fail hoga aur Kubernetes container restart karega.

---

## 7. Practical Demo – What We Are Going to Build

Ab hum ek practical demonstration create karenge jisme three probes ka actual behaviour observe karenge.

Is demo mein hum use karenge:

- BusyBox container image.
- BusyBox HTTP server.
- Three HTTP endpoints.
- Startup Probe.
- Readiness Probe.
- Liveness Probe.
- Kubernetes Service.

### Three HTTP Endpoints

| Endpoint | Purpose |
|---|---|
| `/startup` | Application startup complete hua ya nahi |
| `/ready` | Application traffic receive karne ke liye ready hai ya nahi |
| `/healthz` | Application healthy hai ya nahi |

Hum ek hi Pod manifest mein teeno probes configure karenge.

Saath mein same YAML file mein Service bhi create karenge.

### Demo ka Expected Flow

1. Container start hoga.
2. HTTP server start hoga.
3. Initial 10 seconds tak `/startup` endpoint unavailable rahega.
4. 10 seconds ke baad `/startup` create hoga.
5. Uske agle 10 seconds tak `/ready` unavailable rahega.
6. Uske baad `/ready` create hoga.
7. Application 30 seconds tak healthy rahegi.
8. 30 seconds baad `/healthz` file delete ho jayegi.
9. Liveness Probe fail hogi.
10. Kubernetes container restart karega.

Is tarah hum practically observe karenge ki teeno probes ka behaviour kaise different hai.

---

## 8. Creating the Pod Manifest – BusyBox HTTP Server

Sabse pehle ek YAML manifest create karenge.

File name:

```bash
vim probes-demo.yaml
```

### Complete Pod Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: probes-demo
  labels:
    app: probes-demo

spec:
  containers:
    - name: app
      image: busybox

      command:
        - sh
        - -c
        - |
          mkdir -p /www

          # Initially startup and readiness endpoints unavailable.
          rm -f /www/startup
          rm -f /www/ready

          # Initially application is healthy.
          echo "OK" > /www/healthz

          # Start BusyBox HTTP server on port 8080.
          httpd -f -p 8080 -h /www &

          # Simulate application startup time.
          sleep 10
          echo "STARTED" > /www/startup

          # Simulate application initialization.
          sleep 10
          echo "READY" > /www/ready

          # Keep application healthy for 30 seconds.
          sleep 30

          # Simulate application becoming unhealthy.
          rm -f /www/healthz

          # Keep the main container process running.
          wait

      ports:
        - containerPort: 8080

      # Startup Probe
      startupProbe:
        httpGet:
          path: /startup
          port: 8080
        failureThreshold: 15
        periodSeconds: 2

      # Readiness Probe
      readinessProbe:
        httpGet:
          path: /ready
          port: 8080
        failureThreshold: 1
        periodSeconds: 2

      # Liveness Probe
      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
        failureThreshold: 3
        periodSeconds: 2
```

### Understanding the YAML

**1. apiVersion**

```yaml
apiVersion: v1
```

Pod Kubernetes core API group ka resource hai, isliye API version `v1` use hota hai.

**2. kind**

```yaml
kind: Pod
```

Kubernetes ko batata hai ki hum Pod create karna chahte hain.

**3. metadata**

```yaml
metadata:
  name: probes-demo
  labels:
    app: probes-demo
```

- `name`: Pod ka naam.
- `labels`: Pod ko identify karne ke liye key-value metadata.

Labels baad mein Service ko Pod select karne mein help karenge.

**4. spec**

```yaml
spec:
  containers:
```

Pod ke andar run hone wale containers ki configuration yahan define hoti hai.

**5. image**

```yaml
image: busybox
```

BusyBox ek lightweight Linux image hai.

Is demo mein hum BusyBox use kar rahe hain kyunki ismein shell aur basic HTTP server available hain.

**6. command**

```yaml
command:
  - sh
  - -c
  - |
```

- `sh`: Shell start karta hai.
- `-c`: Shell ko batata hai ki next argument ko command ke roop mein execute karna hai.
- `|`: YAML multiline string define karta hai.

Iske andar hum multiple Linux commands execute kar rahe hain.

**7. mkdir**

```bash
mkdir -p /www
```

`/www` directory create karta hai.

`-p` parent directories ko bhi create kar sakta hai aur existing directory hone par error nahi deta.

**8. rm -f**

```bash
rm -f /www/startup
rm -f /www/ready
```

Initially startup aur readiness files remove kar rahe hain.

Isse hum simulate kar rahe hain ki application abhi startup complete nahi hui aur traffic receive karne ke liye ready nahi hai.

**9. Create health endpoint**

```bash
echo "OK" > /www/healthz
```

`/www/healthz` file create karta hai.

HTTP server is file ko `/healthz` endpoint ke through serve karega.

**10. Start HTTP Server**

```bash
httpd -f -p 8080 -h /www &
```

- `httpd`: BusyBox HTTP server.
- `-f`: Server ko foreground mode mein run karta hai.
- `-p 8080`: HTTP server port.
- `-h /www`: Web root directory.
- `&`: Server ko background mein execute karta hai.

**11. Simulate startup**

```bash
sleep 10
echo "STARTED" > /www/startup
```

10 seconds wait karne ke baad startup endpoint create hota hai.

**12. Simulate readiness**

```bash
sleep 10
echo "READY" > /www/ready
```

Startup ke baad additional 10 seconds wait karte hain.

Phir readiness endpoint create hota hai.

**13. Simulate liveness failure**

```bash
sleep 30
rm -f /www/healthz
```

Application 30 seconds tak healthy rahegi.

Uske baad health endpoint delete ho jayega.

Liveness Probe ko successful response nahi milega.

**14. wait**

```bash
wait
```

Shell ko background process ke complete hone ka wait karwata hai.

Yahan HTTP server background mein run ho raha hai, isliye `wait` main container process ko alive rakhta hai.

**15. containerPort**

```yaml
ports:
  - containerPort: 8080
```

Container ka application port declare karta hai.

---

## 9. Configuring the Startup Probe

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  failureThreshold: 15
  periodSeconds: 2
```

### Important Properties

| Property | Meaning |
|---|---|
| `startupProbe` | Startup health check configuration |
| `httpGet` | HTTP request ke through health check |
| `path` | HTTP endpoint |
| `port` | Container ka port |
| `failureThreshold` | Consecutive failures ki allowed limit |
| `periodSeconds` | Probe execute hone ke beech ka interval |

### Demo mein Kya Hoga?

Initially `/startup` file exist nahi karti.

Isliye HTTP request unsuccessful hogi.

10 seconds ke baad file create hogi.

Ab `/startup` endpoint successful response dega aur Startup Probe pass ho jayegi.

### Failure Threshold

```yaml
failureThreshold: 15
```

15 consecutive failures ke baad Startup Probe fail hogi.

Agar `periodSeconds: 2` hai, toh approximate failure window 30 seconds ke aas-paas hogi. Actual timing probe scheduling aur timeout ke according vary kar sakti hai.

---

## 10. Configuring the Readiness Probe

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  failureThreshold: 1
  periodSeconds: 2
```

Readiness Probe `/ready` endpoint check karega.

Initially `/ready` file exist nahi karti.

Isliye:

- Readiness Probe fail hogi.
- Pod running rahega.
- Pod Ready status false rahega.
- Service Pod ko ready endpoint ke roop mein use nahi karegi.

Additional 10 seconds ke baad `/ready` file create hogi.

Ab Readiness Probe successful ho jayegi.

Pod traffic receive karne ke liye ready ho jayega.

### Important Point

```yaml
failureThreshold: 1
```

Ek consecutive failure ke baad Pod not-ready ho sakta hai.

Lekin container restart nahi hoga.

**Readiness failure ka matlab application ko restart karna nahi hai.**

---

## 11. Configuring the Liveness Probe

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 3
  periodSeconds: 2
```

Liveness Probe `/healthz` endpoint check karega.

Initially `/healthz` file exist karti hai.

Isliye health check successful rahega.

Lekin 30 seconds ke baad humne file delete kar di:

```bash
rm -f /www/healthz
```

Ab HTTP server successful response nahi dega.

Kubernetes 3 consecutive failures observe karega.

Failure threshold reach hone ke baad Kubelet container restart karega.

Container restart hone par uska startup command dobara execute hoga.

### Important Point

Container restart hone ka matlab Pod ka naam ya Pod object necessarily change hona nahi hai.

Same Pod ke andar container restart ho sakta hai aur restart count increase hota hai.

---

## 12. Adding a Kubernetes Service

Ab isi YAML file mein ek Service resource add karenge.

YAML mein `---` separator use karke ek file ke andar multiple Kubernetes resources define kar sakte hain.

Pod manifest ke baad add karo:

```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: probes-service

spec:
  selector:
    app: probes-demo

  ports:
    - port: 8080
      targetPort: 8080
```

### Understanding the Service YAML

**1. Separator**

```yaml
---
```

Ek YAML document ko doosre YAML document se separate karta hai.

Yahan hum ek file mein Pod aur Service define kar rahe hain.

**2. kind**

```yaml
kind: Service
```

Kubernetes ko batata hai ki hum Service resource create karna chahte hain.

**3. metadata**

```yaml
metadata:
  name: probes-service
```

Service ka naam define karta hai.

**4. selector**

```yaml
selector:
  app: probes-demo
```

Service un Pods ko select karegi jinke labels match karte hain:

```yaml
labels:
  app: probes-demo
```

Yahan Pod aur Service ke selector labels exactly match hone chahiye.

**5. ports**

```yaml
ports:
  - port: 8080
    targetPort: 8080
```

| Property | Meaning |
|---|---|
| `port` | Service ka port |
| `targetPort` | Pod/container ka destination port |

Service port `8080` par traffic receive karegi aur selected Pod ke port `8080` par forward karegi.

---

## 13. Understanding the Complete Demo Flow

Ab teeno probes aur Service ko ek saath samajhte hain.

### Phase 1 – Container Starts

Container start hota hai.

BusyBox HTTP server port `8080` par start hota hai.

Initially:

- `/startup` unavailable.
- `/ready` unavailable.
- `/healthz` available.

Startup Probe fail ho sakti hai, lekin configured failure threshold ke andar hai.

Readiness aur Liveness probes Startup Probe successful hone tak execute nahi hoti.

### Phase 2 – Startup Completes

10 seconds ke baad:

```bash
echo "STARTED" > /www/startup
```

Ab `/startup` endpoint successful response deta hai.

Startup Probe pass ho jaati hai.

Ab Readiness aur Liveness probes execute hona start karte hain.

### Phase 3 – Application Not Ready

Abhi `/ready` endpoint unavailable hai.

Readiness Probe fail hoti hai.

Result:

- Container running.
- Pod not ready.
- Service Pod ko ready endpoint ke roop mein use nahi karegi.
- Container restart nahi hoga.

### Phase 4 – Application Ready

Additional 10 seconds ke baad:

```bash
echo "READY" > /www/ready
```

Readiness Probe successful ho jaati hai.

Ab Pod Service traffic receive kar sakta hai.

### Phase 5 – Application Becomes Unhealthy

30 seconds baad:

```bash
rm -f /www/healthz
```

Ab Liveness Probe fail hone lagti hai.

3 consecutive failures ke baad container restart hota hai.

Container restart hone par startup script dobara execute hoti hai.

### Complete Flow

```text
Pod Created
    |
    v
Container Starts
    |
    v
Startup Probe
    |
    |-- Failed but within threshold --> Keep checking
    |
    |-- Threshold exceeded ----------> Restart container
    |
    |-- Successful
            |
            v
       Readiness Probe
            |
            |-- Failed --> Pod Not Ready
            |               |
            |               v
            |          No Service Traffic
            |
            |-- Successful
                    |
                    v
               Pod Ready
                    |
                    v
              Service Traffic
                    |
                    v
               Liveness Probe
                    |
                    |-- Successful --> Continue running
                    |
                    |-- Failed 3 times
                            |
                            v
                     Restart Container
```

---

## 14. Applying the Manifest and Watching Probe Behaviour

Manifest save karne ke baad apply karo:

```bash
kubectl apply -f probes-demo.yaml
```

Pod check karo:

```bash
kubectl get pods
```

Service check karo:

```bash
kubectl get svc
```

### Watch Pod Status

```bash
kubectl get pods -w
```

`-w` ka meaning hai watch.

Kubernetes resource mein changes aane par output continuously update hota rahega.

Tum observe kar sakte ho:

- Initially Pod `Running` but `0/1` Ready ho sakta hai.
- Startup Probe successful hone ke baad Readiness Probe evaluate hogi.
- Readiness Probe successful hone par `1/1` Ready dikhega.
- Liveness failure ke baad restart count increase hoga.

### Check Service Endpoints

```bash
kubectl get endpoints probes-service
```

Ya modern Kubernetes mein:

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=probes-service
```

Readiness successful hone ke baad Pod Service ke ready endpoints mein appear hona chahiye.

Agar Pod not-ready hai, toh uska endpoint ready traffic ke liye available nahi hoga.

---

## 15. Checking Restart Count and Pod Events

Sirf `kubectl get pods` se complete information nahi milti.

Detailed debugging ke liye `describe` command use karte hain.

### Check Restart Count

```bash
kubectl get pods
```

Output mein `RESTARTS` column observe karo.

Example:

```text
NAME          READY   STATUS    RESTARTS
probes-demo   1/1     Running   2
```

`RESTARTS = 2` ka matlab container ab tak 2 baar restart hua hai.

### Describe Pod

```bash
kubectl describe pod probes-demo
```

Is command se tumhe ye information milegi:

- Container status.
- Restart count.
- Startup Probe configuration.
- Readiness Probe configuration.
- Liveness Probe configuration.
- Probe failures.
- Kubernetes events.

### Important Events

Events mein tumhe kuch is type ki information mil sakti hai:

- Startup probe failed.
- Readiness probe failed.
- Liveness probe failed.
- Container started.
- Container killed.
- Back-off restarting failed container.

Exact messages Kubernetes version aur failure situation ke according different ho sakte hain.

### Container Logs

```bash
kubectl logs probes-demo
```

Previous crashed container ke logs:

```bash
kubectl logs probes-demo --previous
```

`--previous` useful hai jab container restart ho chuka ho aur tumhe previous container instance ke logs inspect karne hon.

---

## 16. Troubleshooting – YAML Indentation Errors

Practical mein YAML indentation sabse common problems mein se ek hai.

Agar indentation wrong hai, toh Kubernetes manifest ko parse nahi kar payega ya fields ko wrong location par interpret karega.

### Problem 1 – YAML Parsing Error

Example:

```text
error parsing YAML:
did not find expected key
```

Possible reasons:

- Incorrect indentation.
- Missing `-` before list items.
- Incorrect colon.
- Invalid YAML structure.

### Problem 2 – Unknown Field Error

Example:

```text
unknown field "livenessProbe"
unknown field "readinessProbe"
unknown field "startupProbe"
```

Iska possible reason ye ho sakta hai ki probes ko container ke andar define karne ke bajaye wrong indentation ki wajah se kisi aur level par define kar diya gaya ho.

### Correct Structure

```yaml
spec:
  containers:
    - name: app
      image: busybox

      ports:
        - containerPort: 8080

      startupProbe:
        httpGet:
          path: /startup
          port: 8080

      readinessProbe:
        httpGet:
          path: /ready
          port: 8080

      livenessProbe:
        httpGet:
          path: /healthz
          port: 8080
```

Notice karo:

- `ports` container ke andar hai.
- `startupProbe` container ke andar hai.
- `readinessProbe` container ke andar hai.
- `livenessProbe` container ke andar hai.
- Ye sab same indentation level par hain.

### YAML Validation

Apply karne se pehle dry-run kar sakte ho:

```bash
kubectl apply --dry-run=client -f probes-demo.yaml
```

Ye client-side validation karta hai.

Cluster ke against server-side validation:

```bash
kubectl apply --dry-run=server -f probes-demo.yaml
```

### Editor Recommendation

VS Code use kar sakte ho.

YAML extension aur indentation guides se structure samajhna easy ho jata hai.

**Important:** YAML mein indentation cosmetic nahi hai. Indentation decide karti hai ki configuration kis parent field ke andar belong karti hai.

---

## 17. Important Probe Configuration Parameters

Abhi humne `httpGet`, `failureThreshold` aur `periodSeconds` use kiya.

Lekin probes mein kuch aur important parameters bhi hote hain.

| Parameter | Meaning | Default |
|---|---|---|
| `initialDelaySeconds` | Container start hone ke baad probe start karne se pehle wait | 0 |
| `periodSeconds` | Probe execution interval | 10 |
| `timeoutSeconds` | Probe response ka wait timeout | 1 |
| `successThreshold` | Probe successful maanne ke liye consecutive successes | 1 |
| `failureThreshold` | Probe fail maanne ke liye consecutive failures | 3 |

### Example

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

Is configuration mein:

- Initial 10 seconds ke baad probe start hogi.
- Har 5 seconds mein probe execute hogi.
- Response ke liye maximum 2 seconds wait karegi.
- 3 consecutive failures ke baad container restart ho sakta hai.

**Important:** Agar Startup Probe configured hai, toh application startup ke liye `initialDelaySeconds` par depend karne ki zarurat usually nahi hoti. Startup Probe startup phase ko handle karta hai.

### Probe Types

Kubernetes probes ke liye multiple mechanisms support karta hai:

**1. HTTP GET**

```yaml
httpGet:
  path: /healthz
  port: 8080
```

Application ke HTTP endpoint ko request bhejta hai.

HTTP response status `200` se `399` tak successful maana jata hai.

**2. TCP Socket**

```yaml
tcpSocket:
  port: 8080
```

Check karta hai ki specified TCP port par connection establish ho raha hai ya nahi.

**3. Exec**

```yaml
exec:
  command:
    - cat
    - /tmp/healthy
```

Container ke andar command execute karta hai.

Command exit code `0` return kare toh probe successful hoti hai.

**4. gRPC**

```yaml
grpc:
  port: 50051
```

gRPC health checking protocol use karke application ki health check kar sakte hain.

---

## 18. Important Production Considerations

### 18.1 Readiness aur Liveness ko Same Endpoint Mat Banao Bina Reason Samjhe

Dono probes ka purpose different hai.

- Readiness batata hai traffic receive karna chahiye ya nahi.
- Liveness batata hai container restart karna chahiye ya nahi.

Agar application temporarily database unavailable hone ki wajah se requests serve nahi kar sakti, toh Readiness fail karna appropriate ho sakta hai.

Lekin agar Liveness bhi database availability par dependent hai, toh database outage ke time saare application containers restart hone lag sakte hain.

Isse problem aur badh sakti hai.

### 18.2 Liveness Probe Overly Aggressive Mat Rakho

Agar failure threshold aur timeout bahut low hain, toh temporary slow response par bhi container restart ho sakta hai.

Production mein appropriate:

- `periodSeconds`
- `timeoutSeconds`
- `failureThreshold`

Configure karo.

### 18.3 Startup Probe Slow Applications ke Liye Useful Hai

Spring Boot applications, large JVM applications aur applications jinki initialization heavy hoti hai, unmein Startup Probe useful ho sakta hai.

### 18.4 Readiness Probe Dependencies Check Kar Sakta Hai

Readiness endpoint application ki actual traffic-serving capability check kar sakta hai.

For example:

- Required database connection available hai?
- Initial cache loaded hai?
- Application initialization complete hai?

Lekin unnecessary external dependency checks se readiness probe ko overcomplicate mat karo.

### 18.5 Liveness Probe ko Shallow Rakho

Liveness ka purpose ye check karna hai ki application stuck toh nahi ho gayi.

Har external dependency ka status check karna iska purpose nahi hai.

### 18.6 Probe Success Ka Matlab Business Functionality Guaranteed Nahi

HTTP `/healthz` successful hone ka matlab ye nahi ki application ki har business operation perfectly work kar rahi hai.

Health endpoints ko carefully design karna chahiye.

---

## 19. Interview Questions & Answers

### Q1. What is a Kubernetes Probe?

A Kubernetes Probe is a health-check mechanism used by the Kubelet to determine the health and availability of a container.

Kubernetes supports Startup, Readiness and Liveness probes.

### Q2. What is the difference between Readiness and Liveness Probe?

Readiness Probe determines whether a container is ready to receive traffic. If it fails, the Pod is removed from the Service's ready endpoints.

Liveness Probe determines whether a container should be restarted. If it fails consistently beyond the configured threshold, Kubernetes restarts the container.

### Q3. What happens when Readiness Probe fails?

The Pod becomes not ready and is removed from the Service's ready endpoints. The container is not restarted merely because the Readiness Probe failed.

### Q4. What happens when Liveness Probe fails?

After the configured consecutive failure threshold is reached, the Kubelet restarts the container according to the Pod's restart policy.

### Q5. Why do we need Startup Probe?

Startup Probe protects slow-starting applications from premature Liveness Probe failures.

It allows the application enough time to complete its initialization.

### Q6. When does Readiness Probe start if Startup Probe is configured?

Readiness and Liveness probes are not executed until the Startup Probe succeeds.

### Q7. Can a Pod be Running but not Ready?

Yes.

A Pod can have `Running` status while its Ready condition is false.

This means the container is running but the Pod is not currently ready to receive Service traffic.

### Q8. Does Readiness Probe restart a container?

No.

Readiness Probe controls traffic eligibility. It does not restart the container simply because the probe fails.

### Q9. What is failureThreshold?

`failureThreshold` specifies how many consecutive probe failures are required before Kubernetes considers the probe unsuccessful.

For Startup and Liveness probes, reaching the failure threshold can cause a container restart.

For Readiness Probe, it causes the Pod to become not ready.

### Q10. What is periodSeconds?

It specifies the interval, in seconds, between probe executions.

### Q11. What is the difference between containerPort and Service port?

`containerPort` declares the port on which the application container listens.

Service `port` is the port exposed by the Service, while `targetPort` is the destination port on the selected Pod.

### Q12. Does Liveness Probe check whether the database is available?

It can be configured to check dependencies, but this is generally not recommended for Liveness.

If the database goes down and all application containers fail their Liveness checks, Kubernetes may restart all of them unnecessarily.

Dependency availability is often better handled through Readiness or application-level resilience mechanisms.

### Q13. What are the different probe mechanisms supported by Kubernetes?

- HTTP GET
- TCP Socket
- Exec
- gRPC

### Q14. Can we use all three probes in the same container?

Yes.

A container can have Startup, Readiness and Liveness probes together.

Startup Probe runs first when configured. After it succeeds, Readiness and Liveness checks begin.

### Q15. What is the difference between Pod restart and Container restart?

A container can restart inside the same Pod.

A container restart does not necessarily mean Kubernetes created a completely new Pod. The Pod UID and name can remain the same while the container restart count increases.

---

## 20. Practical Checklist, Commands & Final Mental Model

### Practical Checklist

- [ ] Understand why `Running` does not mean application is healthy.
- [ ] Understand what Kubernetes Probes are.
- [ ] Understand Startup Probe.
- [ ] Understand Readiness Probe.
- [ ] Understand Liveness Probe.
- [ ] Create Pod using BusyBox.
- [ ] Start HTTP server inside container.
- [ ] Create `/startup` endpoint.
- [ ] Create `/ready` endpoint.
- [ ] Create `/healthz` endpoint.
- [ ] Configure all three probes.
- [ ] Create Service in the same YAML file.
- [ ] Understand `---` YAML separator.
- [ ] Apply manifest successfully.
- [ ] Observe Pod Ready status.
- [ ] Observe Service endpoints.
- [ ] Observe container restart count.
- [ ] Debug using `kubectl describe pod`.
- [ ] Understand YAML indentation errors.

### Important Commands Cheat Sheet

```bash
# Check current Kubernetes context
kubectl config current-context

# Check available API resources
kubectl api-resources | grep -i pod
kubectl api-resources | grep -i service

# Create resources from YAML
kubectl apply -f probes-demo.yaml

# Check Pods
kubectl get pods

# Continuously watch Pod status
kubectl get pods -w

# Check Services
kubectl get svc

# Check Service endpoints
kubectl get endpoints probes-service

# Check EndpointSlices
kubectl get endpointslices \
  -l kubernetes.io/service-name=probes-service

# Describe Pod and inspect probe events
kubectl describe pod probes-demo

# Check current container logs
kubectl logs probes-demo

# Check previous container logs after restart
kubectl logs probes-demo --previous

# Check YAML using client-side dry run
kubectl apply --dry-run=client -f probes-demo.yaml

# Validate against Kubernetes API server
kubectl apply --dry-run=server -f probes-demo.yaml

# Delete demo resources
kubectl delete -f probes-demo.yaml
```

### Commands Explanation

| Command / Flag | Meaning |
|---|---|
| `kubectl apply` | YAML manifest se resource create/update karta hai |
| `-f` | Manifest file specify karta hai |
| `-w` | Resource changes continuously watch karta hai |
| `describe` | Detailed resource information aur events show karta hai |
| `logs` | Container logs show karta hai |
| `--previous` | Previous terminated container ke logs show karta hai |
| `--dry-run=client` | Client-side validation |
| `--dry-run=server` | API server ke against validation |
| `grep` | Output mein matching text search karta hai |

**Commands kahan run karni hain?**

Ye commands us machine par run karo jahan `kubectl` configured hai aur current context intended Kubernetes cluster ko point kar raha hai.

### Final Mental Model

Kubernetes mein sirf Pod ka `Running` hona enough nahi hai.

Humein application ke three different states understand karne hote hain:

**1. Startup Probe**

Application ne startup complete kiya ya nahi?

**2. Readiness Probe**

Application users ka traffic receive karne ke liye ready hai ya nahi?

**3. Liveness Probe**

Application abhi bhi properly function kar rahi hai ya restart ki zarurat hai?

```text
             Kubernetes Probes
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Startup  Readiness  Liveness
          |         |         |
          v         v         v
       Startup    Traffic   Container
       Complete   Control    Recovery
```

Ek line mein yaad rakho:

- Startup = Give application time to start.
- Readiness = Send traffic only when application is ready.
- Liveness = Restart application when it becomes unhealthy.

**Production Perspective:** Startup Probe application ko startup ke time protect karta hai, Readiness Probe unnecessary traffic se protect karta hai aur Liveness Probe stuck containers ko recover karne mein help karta hai.

### Next Topic

Kubernetes Probes ke baad next topic ko isi learning sequence mein continue karenge. Focus rahega ki Kubernetes application ki health monitor karne ke baad failures aur recovery ko kaise handle karta hai.
