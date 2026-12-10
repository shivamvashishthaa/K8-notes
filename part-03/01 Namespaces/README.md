# Kubernetes – Namespaces

## 1. What is a Namespace?

A Namespace is a logical partition inside a Kubernetes cluster.

It helps us organize and isolate Kubernetes resources such as:
- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Jobs
- Ingress

### Simple Example

Imagine ek company ke paas ek Kubernetes cluster hai aur usmein 3 teams kaam kar rahi hain:

1. Development Team
2. Testing Team
3. Production Team

Agar teeno teams same namespace use karti hain, toh resource naming conflict ho sakta hai.

Example:

Development team creates:
`nginx` pod

Testing team also wants to create:
`nginx` pod

Same namespace ke andar same resource type ke do objects ka same name nahi ho sakta.

Kubernetes error dega because that Pod already exists.

### Solution: Namespaces

Hum separate namespaces create kar sakte hain:

- dev-team
- test-team
- prod-team

Ab teeno namespaces ke andar same naam ka Pod create ho sakta hai:

- dev-team → nginx
- test-team → nginx
- prod-team → nginx

**Important:** Namespace ke andar resource names unique hote hain, lekin different namespaces mein same resource name allowed hai.

---

## 2. Namespace – Apartment Analogy

Imagine ek apartment building hai.

- Entire apartment building = Kubernetes Cluster
- Individual apartments = Namespaces
- Apartment ke andar rehne wale resources = Pods, Services, Deployments etc.

Har apartment ka apna independent space hota hai.

Similarly, Kubernetes namespaces resources ko logically separate karte hain.

**Remember:** Namespace logical isolation provide karta hai, complete security isolation nahi.

---

## 3. Why Do We Need Namespaces?

Namespaces ke important use cases:

1. **Resource Organization:** Resources ko teams aur applications ke according organize karna.
2. **Name Isolation:** Different namespaces mein same naam ke resources create karna.
3. **Environment Separation:** Dev, Testing, Staging aur Production ko logically separate rakhna.
4. **Access Control:** RBAC ke through specific users/teams ko namespace-level permissions dena.
5. **Resource Management:** ResourceQuota aur LimitRange ke through namespace-level resource limits apply karna.

### Production Example

Ek company ke cluster mein:

- dev namespace → developers ke applications
- test namespace → QA testing applications
- staging namespace → production-like testing
- prod namespace → live applications

Isse resources manage karna easier ho jata hai.

---

## 4. Creating Namespaces Using kubectl

### Create namespace

```bash
kubectl create namespace dev-team
kubectl create namespace test-team
kubectl create namespace prod-team
```

Short form:

```bash
kubectl create ns dev-team
```

### List namespaces

```bash
kubectl get namespaces
```

Short form:

```bash
kubectl get ns
```

### Get pods from a specific namespace

```bash
kubectl get pods -n dev-team
```

Equivalent:

```bash
kubectl get pods --namespace=dev-team
```

### Get pods from all namespaces

```bash
kubectl get pods -A
```

Equivalent:

```bash
kubectl get pods --all-namespaces
```

**Important:** `kubectl get pods` by default current namespace ke Pods show karta hai. Agar koi namespace specify nahi kiya hai, normally current context ka namespace use hota hai, jo by default `default` hota hai.

---

## 5. Creating Same Pod Name in Different Namespaces

Development namespace:

```bash
kubectl run nginx --image=nginx:1.31 -n dev-team
```

Testing namespace:

```bash
kubectl run nginx --image=nginx:1.31 -n test-team
```

Production namespace:

```bash
kubectl run nginx --image=nginx:1.31 -n prod-team
```

Teeno commands successfully execute ho sakti hain.

Verify:

```bash
kubectl get pods -A
```

Expected logical result:

| Namespace | Pod Name |
|---|---|
| dev-team | nginx |
| test-team | nginx |
| prod-team | nginx |

---

## 6. Default Kubernetes Namespaces

Kubernetes cluster mein kuch namespaces automatically available hote hain.

### 1. default

- Default namespace for namespaced resources.
- Jab hum namespace specify nahi karte, current context ka namespace use hota hai.
- Fresh Kubernetes context mein normally `default` namespace selected hota hai.

### 2. kube-system

- Kubernetes ke system components yahan run karte hain.
- Example: CoreDNS, kube-proxy aur control-plane components (depending on cluster setup).

### 3. kube-public

- Publicly readable namespace.
- Iska purpose cluster-wide publicly readable information ke liye hai.
- Iska matlab ye nahi ki is namespace ke har resource ko bina restriction access kiya ja sakta hai.

### 4. kube-node-lease

- Nodes ke Lease objects yahan store hote hain.
- Kubernetes node heartbeats aur node health tracking mein inka use karta hai.

### 5. kubernetes-dashboard

- Ye standard built-in namespace nahi hai.
- Agar Kubernetes Dashboard install kiya gaya hai, toh uske resources kisi namespace mein run ho sakte hain, often `kubernetes-dashboard`.

---

## 7. Understanding kube-system

Command:

```bash
kubectl get pods -n kube-system
```

Ismein cluster setup ke according components dikh sakte hain:

- CoreDNS
- kube-apiserver
- kube-controller-manager
- kube-scheduler
- etcd
- kube-proxy

Note: Har cluster mein exact components aur unki deployment location same nahi hoti. Managed Kubernetes clusters mein kuch control-plane components provider manage karta hai.

---

## 8. Namespace-Scoped vs Cluster-Scoped Resources

Ye namespace concept ka bahut important part hai.

### A. Namespace-Scoped Resources

Ye resources kisi particular namespace ke andar exist karte hain.

Examples:

- Pods
- Deployments
- ReplicaSets
- Services
- ConfigMaps
- Secrets
- Jobs
- CronJobs
- Ingress
- PersistentVolumeClaims (PVCs)

Example:

`dev-team` namespace mein ek Service create kar sakte hain aur `prod-team` mein same naam ki another Service create kar sakte hain.

### B. Cluster-Scoped Resources

Ye kisi particular namespace ke andar belong nahi karte. Ye entire cluster ke scope mein hote hain.

Examples:

- Nodes
- Namespaces
- PersistentVolumes (PVs)
- StorageClasses
- ClusterRoles
- ClusterRoleBindings

**Important distinction:**

PVC namespace-scoped hai, lekin PV cluster-scoped hai.

### How to verify resource scope?

```bash
kubectl api-resources
```

Output mein important columns:

- NAME
- SHORTNAMES
- APIVERSION
- NAMESPACED
- KIND

`NAMESPACED` column batata hai ki resource namespace-scoped hai ya cluster-scoped.

---

## 9. Creating Namespace Using YAML Manifest

File: `namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: devops-team
```

### Explanation

**apiVersion: v1**
- Kubernetes API version.
- Namespace resource ke liye `v1` use hota hai.

**kind: Namespace**
- Batata hai ki hum Namespace resource create kar rahe hain.

**metadata:**
- Resource ki identifying information.

**name: devops-team**
- Namespace ka naam.

**Why no spec?**

Namespace create karne ke liye is example mein additional `spec` required nahi hai.

### Apply manifest

```bash
kubectl apply -f namespace.yaml
```

Verify:

```bash
kubectl get namespaces
```

---

## 10. Creating Pod Inside a Specific Namespace Using YAML

File: `nginx-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx
  namespace: devops-team

spec:
  containers:
    - name: nginx-container
      image: nginx:1.31
      ports:
        - containerPort: 80
```

### Important Fields

- `apiVersion`: Kubernetes API version.
- `kind`: Resource type.
- `metadata.name`: Pod name.
- `metadata.namespace`: Namespace in which Pod will be created.
- `spec`: Desired configuration of the Pod.
- `containers`: Containers that will run inside the Pod.
- `name`: Container name.
- `image`: Container image.
- `containerPort`: Port the container is expected to listen on.

### Apply

```bash
kubectl apply -f nginx-pod.yaml
```

Verify:

```bash
kubectl get pods -n devops-team
```

### What happens if namespace is not specified?

Agar manifest mein `metadata.namespace` nahi diya gaya, resource current kubectl context namespace mein create hoga.

Fresh context mein normally ye `default` hota hai.

**Production tip:** Important application manifests mein namespace explicitly specify karo, ya deployment process mein namespace clearly define karo.

---

## 11. What Happens When We Delete a Namespace?

Command:

```bash
kubectl delete namespace devops-team
```

Namespace delete karne par us namespace ke namespaced resources bhi deletion ke liye mark ho jaate hain aur eventually remove ho jaate hain.

Examples:
- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- PVCs

**Very Important:** Namespace delete karna destructive operation hai.

PVC delete hone par underlying storage ka actual behavior PV reclaim policy aur storage provisioner par depend karta hai. Isliye ye assume mat karna ki namespace delete karne se har case mein physical storage bhi delete ho jayegi.

Verify:

```bash
kubectl get namespaces
kubectl get pods -A
```

---

## 12. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `kubectl get ns` | List namespaces |
| `kubectl create ns dev` | Create namespace |
| `kubectl get pods` | Current namespace ke Pods |
| `kubectl get pods -n dev` | Specific namespace ke Pods |
| `kubectl get pods -A` | All namespaces ke Pods |
| `kubectl delete ns dev` | Delete namespace |
| `kubectl api-resources` | Available API resources |
| `kubectl get pods -n kube-system` | System namespace ke Pods |
| `kubectl apply -f file.yaml` | Manifest apply karna |

---

## 13. Namespace Best Practices

1. Application environments ke liye separate namespaces rakho.
2. Production aur development resources logically separate rakho.
3. Namespace-level RBAC permissions configure karo.
4. ResourceQuota aur LimitRange use karo.
5. Production namespace delete karne se pehle impact verify karo.
6. Important resources ke manifests mein namespace explicitly define karo.
7. `default` namespace ko production organization ka substitute mat banao.

**Architect-level point:** Namespace alone security boundary nahi hai. Proper isolation ke liye RBAC, NetworkPolicies, ResourceQuotas aur Pod Security controls bhi important hain.

---

## 14. Interview Questions

**Q1. What is a Kubernetes Namespace?**

A namespace is a logical partition within a Kubernetes cluster used to organize and isolate namespaced resources.

**Q2. Can two namespaces have Pods with the same name?**

Yes. Resource names need to be unique within their namespace, not across the entire cluster.

**Q3. What happens if we don't specify a namespace?**

Kubernetes uses the namespace configured in the current kubectl context. By default, this is usually the `default` namespace.

**Q4. What happens when we delete a namespace?**

Kubernetes deletes the namespace and its namespaced resources. This is a destructive operation.

**Q5. Is a Node namespace-scoped or cluster-scoped?**

Node is cluster-scoped.

**Q6. Is PersistentVolume namespace-scoped?**

No. PersistentVolume is cluster-scoped, while PersistentVolumeClaim is namespace-scoped.

**Q7. Does Namespace provide complete security isolation?**

No. Namespace provides logical isolation. Security requires additional controls such as RBAC and NetworkPolicies.

**Q8. What is the difference between kube-system and kube-public?**

`kube-system` is used for Kubernetes system components, while `kube-public` is intended for publicly readable cluster information.

---

## 15. Practical Learning Checklist

- [ ] Create dev-team namespace.
- [ ] Create test-team namespace.
- [ ] Create prod-team namespace.
- [ ] Verify all namespaces.
- [ ] Create same-name Pod in dev-team and test-team.
- [ ] Verify Pods using `kubectl get pods -A`.
- [ ] Create namespace using YAML.
- [ ] Create Pod using YAML inside a namespace.
- [ ] Verify namespace-scoped vs cluster-scoped resources.
- [ ] Understand the impact of namespace deletion.

---

## 16. Final Takeaway

Kubernetes Namespace ek logical partition hai jo ek cluster ke resources ko organize aur isolate karta hai.

Different namespaces mein same resource name allowed hota hai.

Namespace-scoped resources namespaces ke andar exist karte hain, jabki cluster-scoped resources entire cluster ke liye hote hain.

Production Kubernetes environments mein namespaces ke saath RBAC, ResourceQuota aur NetworkPolicies ka use bhi important hai.
