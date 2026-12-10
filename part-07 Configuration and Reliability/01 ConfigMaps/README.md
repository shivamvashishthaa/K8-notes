# Kubernetes ConfigMap

## 1. Introduction to ConfigMap

Kubernetes mein application deploy karte waqt humein sirf application code aur container image manage nahi karni hoti, balki uski configuration bhi manage karni hoti hai.

Configuration aisi values hoti hain jo different environments ke according change hoti hain.

For example:

| Configuration | Development | Production |
|---|---|---|
| APP_ENV | development | production |
| DATABASE_HOST | mysql-dev | mysql-prod |
| LOG_LEVEL | debug | info |
| APP_PORT | 8080 | 8080 |
| FEATURE_FLAG | true | false |

Ab imagine karo ki humare paas ek Docker image hai:

```text
app:v1
```

Hum isi image ko Development, Testing aur Production tino environments mein use karna chahte hain.

Lekin har environment ki configuration different ho sakti hai.

Agar configuration ko directly application code ya Docker image ke andar hardcode kar diya, toh har environment ke liye alag image build karni padegi.

Ye unnecessary complexity create karega.

**Humein aisa solution chahiye jisme application image same rahe aur configuration independently change ho sake.**

Kubernetes mein isi problem ko solve karne ke liye ConfigMap use hota hai.

## 2. Why Do We Need ConfigMap?

Suppose humari application ko do configuration values chahiye:

```text
APP_ENV=development
DATABASE_HOST=mysql
```

Development environment mein database host `mysql-dev` ho sakta hai, jabki Production mein `mysql-prod`.

Agar ye values application image ke andar hardcode hain, toh configuration change karne ke liye:

1. Application code change karna padega.
2. Docker image rebuild karni padegi.
3. Nayi image push karni padegi.
4. Deployment update karna padega.

Ye process unnecessary hai, kyunki sirf configuration change hui hai, application code nahi.

**Desired approach:**

- Application image same rahe.
- Configuration separately maintain ho.
- Environment ke according configuration change ho.
- Application ko configuration Kubernetes provide kare.

### Real-life example: Television

TV ko ek application samajh lo.

TV ki brightness, volume aur picture mode uski configuration hain.

Agar brightness change karni hai, toh TV ka hardware ya software dobara build nahi karte.

Sirf uski setting change karte hain.

Same concept Kubernetes ConfigMap mein apply hota hai.

Application image same rahegi, lekin configuration change ho sakti hai.

## 3. What is ConfigMap?

ConfigMap Kubernetes ka ek object hai jo **non-sensitive configuration data ko key-value pairs ke form mein store karta hai.**

Simple definition:

> ConfigMap allows us to keep non-sensitive configuration separate from the application image and make that configuration available to Pods.

Example:

```yaml
data:
  APP_ENV: development
  APP_NAME: core
```

Yahan:

- `APP_ENV` ek key hai.
- `development` uski value hai.
- `APP_NAME` ek key hai.
- `core` uski value hai.

ConfigMap application data store nahi karta. Ye sirf configuration store karta hai.

### ConfigMap mein kya store kar sakte hain?

- Environment variables
- Database hostname
- Application port
- Log level
- Feature flags
- Application-specific settings
- Configuration files, jaise `application.properties`

### ConfigMap mein kya store nahi karna chahiye?

Sensitive information ko ConfigMap mein store nahi karna chahiye.

For example:

- Database passwords
- API tokens
- Private keys
- Authentication credentials

In values ke liye Kubernetes **Secret** resource use karta hai.

Secret bhi sensitive data manage karne ke liye hai, lekin production mein uski security ke liye encryption at rest, RBAC aur proper access controls configure karna important hai.

### Important: ConfigMap is not a Storage Volume

ConfigMap ko PersistentVolume ya HostPath ki tarah storage solution mat samajhna.

| Resource | Purpose |
|---|---|
| ConfigMap | Non-sensitive configuration store karta hai |
| Secret | Sensitive configuration store karta hai |
| EmptyDir | Pod ke andar temporary storage |
| HostPath | Node filesystem ka path mount karta hai |
| PersistentVolume | Persistent storage represent karta hai |

ConfigMap ko Kubernetes different methods se Pod ke andar available karata hai:

1. Environment variables ke through.
2. Environment variables ke group ke through.
3. Mounted files ke through.

## 4. Creating Your First ConfigMap

Ab hum YAML manifest ke through apna first ConfigMap create karenge.

File create karo:

```bash
vim app-config.yaml
```

### app-config.yaml

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_ENV: development
  APP_NAME: core
```

### YAML Explanation

**apiVersion: v1**

ConfigMap Kubernetes ke core API group ka part hai, isliye API version `v1` use hota hai.

**kind: ConfigMap**

Hum Kubernetes ko bata rahe hain ki humein ConfigMap resource create karna hai.

**metadata.name: app-config**

ConfigMap ka naam define karta hai.

**data**

Is section mein hum actual configuration key-value pairs define karte hain.

Yahan ek important difference hai:

ConfigMap mein `spec` section nahi hota. Configuration directly `data` ke andar define hoti hai.

### Apply ConfigMap

```bash
kubectl apply -f app-config.yaml
```

Expected output:

```text
configmap/app-config created
```

### Verify ConfigMap

```bash
kubectl get configmaps
```

Ya short command:

```bash
kubectl get cm
```

Expected output conceptually:

```text
NAME         DATA   AGE
app-config   2      ...
```

Yahan `DATA = 2` ka matlab hai ConfigMap mein do keys stored hain.

### Describe ConfigMap

```bash
kubectl describe configmap app-config
```

Is command se ConfigMap ki details aur uske andar stored data dekh sakte hain.

### Get Complete YAML

```bash
kubectl get configmap app-config -o yaml
```

`-o yaml` Kubernetes mein stored resource ka YAML representation show karta hai.

**Important difference:**

- `describe`: Human-readable details aur events/context show karta hai.
- `get -o yaml`: Resource ka complete YAML representation show karta hai.

Abhi humne sirf ConfigMap create kiya hai. Koi Pod abhi is configuration ko consume nahi kar raha.

## 5. Using ConfigMap as Environment Variables

Ab hum ek Pod create karenge jo ConfigMap ki values ko environment variables ke form mein consume karega.

Is approach mein hum explicitly select karte hain ki ConfigMap ki kaunsi key container ke andar environment variable banegi.

File create karo:

```bash
vim configmap-env-pod.yaml
```

### configmap-env-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: configmap-env-pod

spec:
  containers:
    - name: application-container
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_ENV

        - name: APP_NAME
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_NAME
```

### YAML Explanation

**containers**

Pod ke andar container define karta hai.

**image: busybox**

Hum BusyBox image use kar rahe hain.

**command**

```yaml
command: ["sh", "-c", "sleep 3600"]
```

- `sh`: Shell start karta hai.
- `-c`: Shell ko batata hai ki next argument ko command ki tarah execute karo.
- `sleep 3600`: Container ko approximately one hour tak running rakhta hai.

**env**

Container ke environment variables define karta hai.

**name**

Container ke andar environment variable ka naam define karta hai.

**valueFrom**

Direct value dene ki jagah kisi Kubernetes object se value lene ke liye use hota hai.

**configMapKeyRef**

ConfigMap se kisi specific key ki value read karta hai.

Iske andar:

- `name: app-config` — ConfigMap ka naam.
- `key: APP_ENV` — ConfigMap ke andar jis key ko read karna hai.

Overall Kubernetes ko instruction milta hai:

1. `app-config` ConfigMap find karo.
2. Uske andar `APP_ENV` key find karo.
3. Uski value read karo.
4. Container ke andar `APP_ENV` environment variable set karo.

Same process `APP_NAME` ke liye bhi follow hota hai.

### Apply Pod

```bash
kubectl apply -f configmap-env-pod.yaml
```

### Verify Pod

```bash
kubectl get pods
```

Pod Running state mein aana chahiye.

### Verify Environment Variables

```bash
kubectl exec configmap-env-pod -- printenv
```

Specific variables check karne ke liye:

```bash
kubectl exec configmap-env-pod -- printenv APP_ENV
kubectl exec configmap-env-pod -- printenv APP_NAME
```

Expected output:

```text
development
core
```

Yahan values ConfigMap se aa rahi hain, humne Pod manifest mein directly values hardcode nahi ki.

### Important: Namespace Relationship

ConfigMap aur Pod dono namespaced resources hain.

Isliye Pod jis namespace mein run ho raha hai, usse ConfigMap bhi usi namespace mein available hona chahiye.

Example:

```text
Namespace: development
    |
    |-- ConfigMap: app-config
    |
    |-- Pod: configmap-env-pod
```

Same ConfigMap name different namespaces mein use ho sakta hai, lekin har namespace mein uska data independently maintained hota hai.

**Important:** ConfigMap ko different namespace se directly reference nahi kar sakte.

## 6. Importing All Keys with envFrom

Pichhle example mein humne har environment variable ke liye separately `configMapKeyRef` define kiya tha.

Agar ConfigMap mein 20 keys hain aur humein sabhi keys container mein expose karni hain, toh har key individually define karna lengthy ho sakta hai.

Kubernetes iska simpler solution provide karta hai:

`envFrom`

Iska use karke hum ConfigMap ki saari keys ek saath environment variables ke form mein import kar sakte hain.

### envFrom Pod YAML

File create karo:

```bash
vim env-from-pod.yaml
```

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: env-from-demo-pod

spec:
  containers:
    - name: application-env
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      envFrom:
        - configMapRef:
            name: app-config
```

### YAML Explanation

**envFrom**

ConfigMap ki saari keys ko environment variables ke form mein import karta hai.

**configMapRef**

Batata hai ki configuration kis ConfigMap se import karni hai.

**name: app-config**

Hum `app-config` ConfigMap ki saari keys import kar rahe hain.

### Apply Pod

```bash
kubectl apply -f env-from-pod.yaml
```

### Verify Environment Variables

```bash
kubectl exec env-from-demo-pod -- printenv APP_ENV
kubectl exec env-from-demo-pod -- printenv APP_NAME
```

Expected output:

```text
development
core
```

Dono values ek hi `envFrom` configuration se available ho gayi.

### configMapKeyRef vs envFrom

| Feature | configMapKeyRef | envFrom |
|---|---|---|
| Purpose | Specific key import karna | Saari keys import karna |
| Control | Individual key selection | Complete ConfigMap import |
| YAML | Har key ke liye separate entry | Ek reference |
| Best use | Selected configuration chahiye | Saari configuration chahiye |

**Mental Model:**

- `configMapKeyRef` = Dictionary se specific key select karna.
- `envFrom` = Complete dictionary import karna.

## 7. ConfigMap as Mounted Files

Abhi tak humne ConfigMap ko environment variables ke form mein consume kiya.

Lekin har application environment variables se configuration read nahi karti.

Kuch applications configuration files expect karti hain.

For example:

```text
application.properties
application.yaml
nginx.conf
```

Aisi situations mein Kubernetes ConfigMap ko Pod ke andar volume ke form mein mount kar sakta hai.

Is approach mein ConfigMap ke andar defined keys files ban jaati hain.

### Create File-Based ConfigMap

File create karo:

```bash
vim app-file-config.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-file-config

data:
  app.properties: |
    app.name=cart-api
    app.environment=development
```

### YAML Explanation

Yahan ek important difference hai.

```yaml
data:
  app.properties: |
```

`app.properties` ConfigMap ki key hai.

Uske andar jo multiline content hai, woh us key ki value hai.

YAML mein `|` ka use multiline string define karne ke liye hota hai.

Jab is ConfigMap ko volume ke form mein mount karenge, toh Kubernetes `app.properties` naam ki file create karega.

File ke andar ye content available hoga:

```properties
app.name=cart-api
app.environment=development
```

### Apply ConfigMap

```bash
kubectl apply -f app-file-config.yaml
```

### Verify ConfigMap

```bash
kubectl get configmaps
```

Expected output mein:

```text
NAME              DATA
app-config        2
app-file-config   1
```

Yahan `app-file-config` ka DATA count `1` hai, kyunki usmein ek key `app.properties` define hai.

Us key ke andar multiple configuration values hain.

## 8. Mounting ConfigMap as a Volume Inside Pod

Ab hum is ConfigMap ko Pod ke andar mount karenge.

File create karo:

```bash
vim configmap-volume-pod.yaml
```

### configmap-volume-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: configmap-volume-pod

spec:
  containers:
    - name: app-volume
      image: busybox

      command: ["sh", "-c", "sleep 3600"]

      volumeMounts:
        - name: config-volume
          mountPath: /etc/myapp

  volumes:
    - name: config-volume
      configMap:
        name: app-file-config
```

### YAML Explanation

Is manifest mein do important sections hain:

**1. volumes**

```yaml
volumes:
  - name: config-volume
    configMap:
      name: app-file-config
```

Yahan hum Pod ke liye ek volume define kar rahe hain.

- `name`: Volume ka naam.
- `configMap`: Volume ka source ConfigMap hai.
- `name: app-file-config`: Kis ConfigMap se data lena hai.

**2. volumeMounts**

```yaml
volumeMounts:
  - name: config-volume
    mountPath: /etc/myapp
```

Yahan hum volume ko container ke andar mount kar rahe hain.

- `name`: Wahi volume name jo `volumes` mein define kiya tha.
- `mountPath`: Container ke andar directory jahan volume mount hoga.

Kubernetes ConfigMap ki keys ko files ke form mein mount karta hai.

Result:

```text
/etc/myapp/
    |
    |-- app.properties
```

**Important:** `volumes` Pod specification ke andar hota hai, jabki `volumeMounts` container specification ke andar hota hai.

Dono mein volume ka name match hona chahiye.

### Apply Pod

```bash
kubectl apply -f configmap-volume-pod.yaml
```

### Verify Pod

```bash
kubectl get pods
```

### Check Mounted File

```bash
kubectl exec configmap-volume-pod -- ls -la /etc/myapp
```

Expected file:

```text
app.properties
```

### Read Configuration File

```bash
kubectl exec configmap-volume-pod -- cat /etc/myapp/app.properties
```

Expected output:

```properties
app.name=cart-api
app.environment=development
```

Ab application normal file ki tarah configuration read kar sakti hai.

### Important Difference: ConfigMap Volume vs Persistent Volume

| ConfigMap Volume | Persistent Volume |
|---|---|
| Configuration files provide karta hai | Persistent application data store karta hai |
| ConfigMap se backed hota hai | Storage backend se backed hota hai |
| Configuration ke liye | Database files, uploads, application data ke liye |
| Persistent data storage ka replacement nahi | Persistent storage provide karta hai |

ConfigMap volume ko database files ya large application data store karne ke liye use nahi karna chahiye.

### Multiple Files in One ConfigMap

Ek ConfigMap mein multiple keys define kar sakte hain.

Example:

```yaml
data:
  app.properties: |
    app.name=cart-api
    app.environment=development

  logging.properties: |
    logging.level=INFO

  nginx.conf: |
    server {
      listen 80;
    }
```

Jab ye ConfigMap volume ke form mein mount hoga, toh teen files available hongi:

```text
/etc/myapp/
    |
    |-- app.properties
    |-- logging.properties
    |-- nginx.conf
```

## 9. Dynamic Updates and ConfigMap Behavior

Ye ConfigMap ka bahut important concept hai.

Suppose humne ConfigMap mein ye value define ki:

```yaml
data:
  APP_ENV: development
```

Ab Pod is value ko consume kar raha hai.

Kuch time baad hum ConfigMap update kar dete hain:

```yaml
data:
  APP_ENV: production
```

Ab question hai:

**Kya already running Pod automatically updated value receive karega?**

Answer depend karta hai ki ConfigMap consume kaise kiya gaya hai.

Humne do approaches dekhi hain:

1. Environment variables.
2. Mounted volume files.

Dono ka behavior different hai.

### 9.1 Updating ConfigMap Mounted as a File

Sabse pehle file-based ConfigMap update karte hain.

```bash
kubectl edit configmap app-file-config
```

Existing configuration:

```properties
app.name=cart-api
app.environment=development
```

Updated configuration:

```properties
app.name=cart-api
app.environment=production
```

Save karne ke baad ConfigMap update ho jayega.

Ab running Pod ke andar file check karo:

```bash
kubectl exec configmap-volume-pod -- cat /etc/myapp/app.properties
```

Kubernetes eventually mounted file ko updated content ke saath refresh kar sakta hai.

Isliye file ke andar updated value dikhegi:

```properties
app.name=cart-api
app.environment=production
```

**Important: File update does not mean Application Reload.**

Kubernetes mounted file update kar sakta hai, lekin application automatically apni configuration reload karegi, ye guaranteed nahi hai.

Example:

1. Application start hui.
2. Application ne `app.properties` read ki.
3. Application ne values memory mein store kar li.
4. ConfigMap update ho gaya.
5. Mounted file update ho gayi.
6. Lekin application abhi bhi old values memory mein use kar sakti hai.

Application ko updated configuration use karne ke liye apna reload mechanism support karna hoga.

For example:

- File watcher
- Application-level configuration refresh
- Application restart/redeployment

**Important limitation:** ConfigMap ko `subPath` mount ke through single file ke roop mein mount karne par normal projected-volume automatic updates apply nahi hote. Isliye live update expect karte waqt direct ConfigMap volume mount aur `subPath` ke difference ko samajhna zaroori hai.

### 9.2 Updating ConfigMap Consumed as Environment Variables

Ab doosra scenario dekhte hain.

Existing ConfigMap:

```yaml
data:
  APP_ENV: development
  APP_NAME: core
```

Pod ne `configMapKeyRef` ke through values consume ki hain.

Ab ConfigMap update karte hain:

```bash
kubectl edit configmap app-config
```

Updated values:

```yaml
data:
  APP_ENV: production
  APP_NAME: v1
```

Ab ConfigMap verify karo:

```bash
kubectl get configmap app-config -o yaml
```

Kubernetes ConfigMap mein updated values show hongi.

Lekin existing running Pod ke andar:

```bash
kubectl exec configmap-env-pod -- printenv APP_ENV
kubectl exec configmap-env-pod -- printenv APP_NAME
```

Output abhi bhi:

```text
development
core
```

Kyun?

Kyunki environment variables container process start hote waqt set hote hain.

Kubernetes already running container ke environment variables ko automatically rewrite nahi karta.

### 9.3 Recreate Pod to Get Updated Environment Variables

Ab Pod recreate karte hain.

```bash
kubectl delete -f configmap-env-pod.yaml
```

Phir:

```bash
kubectl apply -f configmap-env-pod.yaml
```

Ab verify karo:

```bash
kubectl exec configmap-env-pod -- printenv APP_ENV
kubectl exec configmap-env-pod -- printenv APP_NAME
```

Expected output:

```text
production
v1
```

Ab newly created container ko updated ConfigMap values mil gayi.

**Important:** Pod recreate karne se updated environment variables milte hain. Production mein Deployment use karte waqt rollout restart ya updated Pod template ke through controlled replacement karna better hai.

### 9.4 ConfigMap Update Behavior – Final Comparison

| Behavior | Environment Variables | Mounted Files |
|---|---|---|
| ConfigMap update | Existing env vars unchanged | Mounted files eventually update |
| Running Pod recreate | New values available | Usually unnecessary for file projection update |
| Application reload | Restart/refresh required | Application reload mechanism required |
| Automatic process environment update | No | Not applicable |

**Interview Point:**

ConfigMap consumed as environment variables does not update automatically inside an already running container.

ConfigMap mounted as a volume can reflect updates eventually, but application reload is a separate responsibility.

## 10. Creating ConfigMap Imperatively

Abhi tak humne ConfigMap YAML manifest ke through create kiya.

Kubernetes `kubectl` ke through imperative creation bhi support karta hai.

Example:

```bash
kubectl create configmap example-config \
  --from-literal=APP_NAME=shop-api \
  --from-literal=APP_ENV=development
```

### Command Explanation

**kubectl create configmap**

Kubernetes ko ConfigMap create karne ka instruction deta hai.

**example-config**

ConfigMap ka naam.

**--from-literal**

Direct command line se key-value pair provide karta hai.

Example:

```text
--from-literal=APP_NAME=shop-api
```

Yahan:

- Key = `APP_NAME`
- Value = `shop-api`

Multiple `--from-literal` arguments dekar multiple keys create kar sakte hain.

### Verify

```bash
kubectl get configmap example-config
```

```bash
kubectl describe configmap example-config
```

### Create ConfigMap from an Existing File

Agar already configuration file available hai, toh usse bhi ConfigMap create kar sakte hain.

Example:

```bash
kubectl create configmap file-based-config \
  --from-file=app.properties
```

Is command mein:

- `file-based-config` ConfigMap ka naam hai.
- `--from-file` local file ka content ConfigMap mein store karta hai.
- File ka naam default key ban sakta hai.

Multiple files bhi provide kar sakte hain:

```bash
kubectl create configmap application-config \
  --from-file=app.properties \
  --from-file=logging.properties
```

**Important:** Imperative commands quick testing ke liye useful hain. Production configuration ko version control mein maintain karne ke liye declarative YAML manifests generally better approach hain.

## 11. ConfigMap Storage Limitations

ConfigMap ko database ya large data repository samajhna galat hoga.

Kubernetes ConfigMap ki maximum data size limit approximately **1 MiB** hoti hai.

Isliye ConfigMap ko sirf configuration store karne ke liye use karna chahiye.

Suitable examples:

- Application properties
- Small YAML configuration
- Environment-specific values
- Nginx configuration
- Logging configuration

Not suitable:

- Large files
- Images
- Videos
- Database backups
- Large application datasets

**Remember:** ConfigMap configuration management ke liye hai, general-purpose storage ke liye nahi.

## 12. Immutable ConfigMaps

Ab imagine karo ki hum Production environment mein application run kar rahe hain.

Hum nahi chahte ki koi accidentally ConfigMap edit karke production configuration change kar de.

Kubernetes is problem ke liye **Immutable ConfigMap** provide karta hai.

Immutable ka meaning hai: resource ka data create hone ke baad modify nahi kiya ja sakta.

### Create Immutable ConfigMap

File create karo:

```bash
vim immutable-config.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: immutable-config

data:
  APP_ENV: production

immutable: true
```

### YAML Explanation

**immutable: true**

Is setting se ConfigMap immutable ban jata hai.

Ek baar create hone ke baad uske data ko modify nahi kar sakte.

### Apply ConfigMap

```bash
kubectl apply -f immutable-config.yaml
```

### Verify

```bash
kubectl get configmap immutable-config -o yaml
```

Output mein:

```yaml
immutable: true
```

### Try Updating Immutable ConfigMap

```bash
kubectl edit configmap immutable-config
```

Ab:

```yaml
APP_ENV: production
```

ko change karke:

```yaml
APP_ENV: development
```

karne ki koshish karo.

Kubernetes update reject karega, kyunki ConfigMap immutable hai.

### What if Configuration Needs to Change?

Agar immutable ConfigMap ki configuration change karni hai, toh existing ConfigMap ko modify nahi kar sakte.

Instead:

1. New configuration ke saath naya ConfigMap create karo.
2. Deployment/Pod manifest mein naye ConfigMap ka reference update karo.
3. Application ko controlled manner mein rollout karo.
4. Old ConfigMap ko tab remove karo jab koi workload usse use nahi kar raha ho.

Example naming convention:

```text
app-config-v1
app-config-v2
app-config-v3
```

### When Should We Use Immutable ConfigMaps?

- Production configurations ko accidental modification se protect karna.
- Configuration changes ko versioned manner mein manage karna.
- Predictable deployment behavior maintain karna.
- Configuration drift reduce karna.

**Important:** Immutable ConfigMap optional feature hai. Har ConfigMap ko immutable banana compulsory nahi hai.

## 13. Important Differences and Comparisons

### 13.1 ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive information |
| Examples | APP_ENV, LOG_LEVEL | Passwords, tokens |
| Data representation | Key-value data | Key-value data |
| Pod consumption | Env variables / Volume | Env variables / Volume |
| Sensitive data storage | Not recommended | Intended for sensitive data |

Remember: Secret ka naam Secret hone ka matlab ye nahi ki data automatically har security risk se protected hai. Proper encryption, access control aur RBAC required hain.

### 13.2 configMapKeyRef vs envFrom

| Feature | configMapKeyRef | envFrom |
|---|---|---|
| Selection | Specific key | All keys |
| Configuration control | More granular | Complete import |
| YAML size | Multiple keys ke liye longer | Shorter |
| Use case | Selected values | All values |

### 13.3 Environment Variables vs Mounted Files

| Feature | Environment Variables | Mounted Files |
|---|---|---|
| Access | Process environment | Filesystem |
| ConfigMap update | Existing values unchanged | Files eventually update |
| Application reload | Required | Required if application caches config |
| Best for | Simple key-value config | Properties/YAML/config files |

### 13.4 Mutable vs Immutable ConfigMap

| Feature | Mutable | Immutable |
|---|---|---|
| Data modification | Allowed | Not allowed |
| Configuration update | Existing object update | New ConfigMap create |
| Flexibility | Higher | Lower |
| Accidental modification protection | No | Yes |

### 13.5 ConfigMap vs Storage Volume

ConfigMap volume configuration files expose karta hai. Ye PersistentVolume ka alternative nahi hai.

Application configuration aur application data ko separately manage karna chahiye.

## 14. Important Kubernetes Concepts to Remember

### ConfigMap is a Kubernetes Object

ConfigMap cluster API mein stored resource hai.

### ConfigMap is Namespaced

ConfigMap aur Pod same namespace mein hone chahiye, agar Pod us ConfigMap ko consume kar raha hai.

### ConfigMap Does Not Rebuild the Image

Same Docker image different environments mein use kar sakte hain.

### ConfigMap Does Not Automatically Restart Pods

ConfigMap update hone se Deployment automatically restart nahi hota.

### Environment Variables are Set at Container Startup

Already running container ke environment variables automatically update nahi hote.

### Mounted Files Can Update Eventually

Normal ConfigMap volume projection updated content reflect kar sakti hai, lekin application ko reload karna alag responsibility hai.

### ConfigMap is Not for Sensitive Information

Passwords, tokens aur private keys ke liye Secret use karo.

## 15. Troubleshooting Common ConfigMap Issues

| Problem | Possible Reason | What to Check |
|---|---|---|
| ConfigMap not found | Wrong name | `kubectl get cm` |
| Pod creation issue | Incorrect YAML | `kubectl describe pod` |
| Environment variable missing | Wrong key reference | `kubectl get cm app-config -o yaml` |
| Environment variable old value | Existing container process | Pod recreate / rollout |
| Mounted file missing | Incorrect mount path | `kubectl describe pod` |
| Mounted file old value | Projection update pending or subPath used | Check volume configuration |
| Pod cannot consume ConfigMap | Namespace mismatch | `kubectl get cm -n <namespace>` |
| Immutable ConfigMap update rejected | `immutable: true` | Create new ConfigMap |

### Useful Debugging Commands

```bash
# List ConfigMaps
kubectl get configmaps

# Get complete ConfigMap YAML
kubectl get configmap app-config -o yaml

# Describe ConfigMap
kubectl describe configmap app-config

# Describe Pod
kubectl describe pod configmap-env-pod

# Check Pod logs
kubectl logs configmap-env-pod

# Check Pod environment variables
kubectl exec configmap-env-pod -- printenv

# Check mounted files
kubectl exec configmap-volume-pod -- ls -la /etc/myapp

# Read mounted configuration
kubectl exec configmap-volume-pod -- cat /etc/myapp/app.properties

# Check events
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 16. Important Kubernetes Commands

Ye commands us machine par execute karna jahan `kubectl` ka context target Kubernetes cluster ko point kar raha ho.

### Check API Resources

```bash
kubectl api-resources | grep -i configmap
```

### Create ConfigMap Using YAML

```bash
kubectl apply -f app-config.yaml
```

### List ConfigMaps

```bash
kubectl get configmaps
```

### Describe ConfigMap

```bash
kubectl describe configmap app-config
```

### Get ConfigMap YAML

```bash
kubectl get configmap app-config -o yaml
```

### Create ConfigMap Imperatively

```bash
kubectl create configmap example-config \
  --from-literal=APP_NAME=shop-api
```

### Create ConfigMap from File

```bash
kubectl create configmap file-based-config \
  --from-file=app.properties
```

### Edit ConfigMap

```bash
kubectl edit configmap app-config
```

### Apply Environment Variable Pod

```bash
kubectl apply -f configmap-env-pod.yaml
```

### Apply envFrom Pod

```bash
kubectl apply -f env-from-pod.yaml
```

### Apply Volume Mount Pod

```bash
kubectl apply -f configmap-volume-pod.yaml
```

### Verify Environment Variables

```bash
kubectl exec configmap-env-pod -- printenv APP_ENV
```

### Verify Mounted Files

```bash
kubectl exec configmap-volume-pod -- ls -la /etc/myapp
```

### Read Mounted File

```bash
kubectl exec configmap-volume-pod -- cat /etc/myapp/app.properties
```

### Delete Resources

```bash
kubectl delete -f configmap-env-pod.yaml
kubectl delete -f env-from-pod.yaml
kubectl delete -f configmap-volume-pod.yaml

kubectl delete -f app-config.yaml
kubectl delete -f app-file-config.yaml
kubectl delete -f immutable-config.yaml
```

**Command Flags:**

- `-f`: Manifest file specify karta hai.
- `-o yaml`: Resource ka YAML output deta hai.
- `--from-literal`: Command line se key-value pair provide karta hai.
- `--from-file`: Local file ka content ConfigMap mein import karta hai.
- `--sort-by`: Output ko specified field ke according sort karta hai.

## 17. Interview Questions and Answers

**Q1. What is ConfigMap in Kubernetes?**

ConfigMap is a Kubernetes object used to store non-sensitive configuration data in key-value pairs. It allows applications to consume configuration separately from the container image.

**Q2. Why do we need ConfigMap?**

ConfigMap helps separate application configuration from application code and container images. It allows the same image to be deployed across multiple environments with different configurations.

**Q3. What kind of data should be stored in ConfigMap?**

Non-sensitive configuration such as database hostnames, application ports, log levels, feature flags and application properties.

**Q4. Can we store passwords in ConfigMap?**

No. Sensitive information such as passwords, API tokens and private keys should be stored in Kubernetes Secrets.

**Q5. What are the different ways to consume ConfigMap inside a Pod?**

- Individual environment variables using `configMapKeyRef`.
- All environment variables using `envFrom`.
- Mounted files using ConfigMap volumes.

**Q6. What is the difference between configMapKeyRef and envFrom?**

`configMapKeyRef` imports a specific key from a ConfigMap, whereas `envFrom` imports all eligible keys as environment variables.

**Q7. What happens when a ConfigMap is updated?**

It depends on how the ConfigMap is consumed.

- Environment variables in existing containers do not automatically update.
- Normal ConfigMap volume mounts eventually reflect updated files.
- Application reload is not guaranteed and must be handled by the application or deployment strategy.

**Q8. Does updating a ConfigMap automatically restart a Pod?**

No. Updating a ConfigMap does not automatically restart the Pod.

**Q9. What is an immutable ConfigMap?**

An immutable ConfigMap is a ConfigMap whose data cannot be modified after creation. If configuration changes are needed, a new ConfigMap must be created.

**Q10. Can one ConfigMap contain multiple files?**

Yes. Multiple keys can be defined in a ConfigMap. When mounted as a volume, each key can appear as a separate file.

**Q11. Is ConfigMap a persistent storage solution?**

No. ConfigMap is designed for configuration management, not for storing application data or persistent database files.

**Q12. What is the maximum size of a ConfigMap?**

A ConfigMap is limited to approximately 1 MiB of data.

**Q13. Can multiple Pods use the same ConfigMap?**

Yes. Multiple Pods in the same namespace can reference the same ConfigMap.

**Q14. Can a Pod reference a ConfigMap from another namespace?**

No. A Pod references a ConfigMap available in its own namespace.

**Q15. What is the difference between ConfigMap and Secret?**

ConfigMap stores non-sensitive configuration, whereas Secret is intended for sensitive information such as credentials and tokens.

## 18. Practical Checklist

### ConfigMap Fundamentals

- [ ] Understand why configuration should be separated from container images.
- [ ] Understand ConfigMap and its purpose.
- [ ] Understand key-value configuration.
- [ ] Understand ConfigMap vs Secret.
- [ ] Understand ConfigMap is not persistent storage.

### YAML Creation

- [ ] Create ConfigMap using YAML.
- [ ] Apply ConfigMap using `kubectl apply`.
- [ ] Verify using `kubectl get configmaps`.
- [ ] Inspect using `kubectl describe`.
- [ ] Read complete YAML using `-o yaml`.

### Environment Variables

- [ ] Create Pod using `configMapKeyRef`.
- [ ] Verify individual environment variables.
- [ ] Create Pod using `envFrom`.
- [ ] Understand the difference between both approaches.

### Mounted Files

- [ ] Create file-based ConfigMap.
- [ ] Store multiline properties configuration.
- [ ] Mount ConfigMap as a volume.
- [ ] Verify mounted file.
- [ ] Read file from inside the container.
- [ ] Understand multiple files in one ConfigMap.

### Dynamic Updates

- [ ] Update ConfigMap used as a mounted file.
- [ ] Verify updated file inside running Pod.
- [ ] Understand why file update does not guarantee application reload.
- [ ] Update ConfigMap consumed through environment variables.
- [ ] Verify existing Pod still has old environment values.
- [ ] Recreate Pod and verify updated values.

### Advanced Concepts

- [ ] Create ConfigMap using `--from-literal`.
- [ ] Create ConfigMap using `--from-file`.
- [ ] Understand ConfigMap size limitation.
- [ ] Create immutable ConfigMap.
- [ ] Verify immutable ConfigMap cannot be updated.

## 19. ConfigMap Cheat Sheet

| Concept | Meaning |
|---|---|
| ConfigMap | Non-sensitive configuration storage |
| `apiVersion: v1` | Core Kubernetes API |
| `kind: ConfigMap` | ConfigMap resource |
| `data` | Key-value configuration |
| `configMapKeyRef` | Select specific key |
| `envFrom` | Import all eligible keys |
| `configMapRef` | Reference ConfigMap |
| `volumes` | Define Pod volume |
| `configMap` | ConfigMap as volume source |
| `volumeMounts` | Mount volume inside container |
| `mountPath` | Container directory |
| `immutable: true` | Prevent data modification |
| `--from-literal` | Create from direct key-value input |
| `--from-file` | Create from local file |
| 1 MiB | Approximate maximum ConfigMap data size |

### Three Ways to Consume ConfigMap

<pre>
                 ConfigMap
                     |
          +----------+----------+
          |          |          |
          v          v          v
      keyRef       envFrom    Volume
          |          |          |
          v          v          v
      Selected    All Keys    Files
       Keys       Imported    Mounted
          |          |          |
          v          v          v
      Container  Container  Container
</pre>

### Update Behavior

```text
ConfigMap Updated
       |
       +----------------------------+
       |                            |
       v                            v
 Environment Variables          Mounted Files
       |                            |
       v                            v
 Existing Pod unchanged        Files eventually update
       |                            |
       v                            v
 New container needed          Application reload
 for updated values            may be needed
```

## 20. Final Mental Model

ConfigMap ka core purpose application configuration ko application image se separate rakhna hai.

Imagine karo hum ek hi Docker image use kar rahe hain:

```text
app:v1
```

Ab same image different environments mein deploy hoti hai:

```text
              Same Docker Image
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Dev       Test       Prod
          |         |         |
          v         v         v
      ConfigMap ConfigMap ConfigMap
          |         |         |
          v         v         v
      APP_ENV=   APP_ENV=   APP_ENV=
      development testing   production
```

Application image same hai. Sirf configuration different hai.

Kubernetes ConfigMap humein configuration ko independently manage karne ki facility deta hai.

**Five Important Things to Remember:**

1. ConfigMap non-sensitive configuration store karta hai.
2. Configuration application image se separate rehti hai.
3. ConfigMap ko environment variables ya mounted files ke through consume kar sakte hain.
4. Environment variables running container mein automatically update nahi hote, jabki normal mounted files eventually update ho sakti hain.
5. Immutable ConfigMap accidental configuration changes ko prevent karta hai.

**Final Mental Model:**

- Docker Image = Application code.
- ConfigMap = Application configuration.
- Pod = Application run karne ki environment.
- Environment Variables / Volume Mount = Configuration application tak pahunchane ka mechanism.

## Next Topic

Next Kubernetes topic: **Secrets**

ConfigMap mein humne non-sensitive configuration manage karna seekha. Ab Secrets mein sensitive configuration jaise passwords, tokens aur credentials ko manage karna seekhenge.
