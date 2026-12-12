# Kubernetes – Labels & Selectors

## 1. Introduction

Kubernetes mein resources ko organize, group aur identify karne ke liye **Labels and Selectors** use hote hain.

Examples of Kubernetes resources:
- Pods
- Services
- Deployments
- ReplicaSets
- DaemonSets
- StatefulSets

### Real-world analogy

**Airport example:**
- Suitcase = Kubernetes resource
- Tag on suitcase = Label
- Staff searching bags using tags = Selector

**School example:**
- Students = Kubernetes resources
- Red House / Blue House = Labels
- Selecting all Red House students = Selector

Core idea:

- **Label:** Resource ko descriptive tag deta hai.
- **Selector:** Labels ke basis par matching resources find karta hai.

Important: Label sirf resource ka name nahi hai. It is metadata attached to a Kubernetes object.

---

## 2. What Are Labels?

A label is a **key-value pair** attached to a Kubernetes object.

Labels are stored inside:

`metadata.labels`

Example:

```yaml
metadata:
  name: frontend
  labels:
    app: web
    env: dev
```

Here:

| Label key | Label value | Meaning |
|---|---|---|
| app | web | Web application |
| env | dev | Development environment |

Labels help Kubernetes users and components:
- Organize resources.
- Filter resources.
- Select a group of resources.
- Connect resources through selectors.

Labels are not unique identifiers. Multiple Pods can have the same labels.

---

## 3. Kubernetes Manifest Structure

A Kubernetes manifest describes the desired configuration of a resource.

The four important top-level fields are:

```yaml
apiVersion:
kind:
metadata:
spec:
```

| Field | Purpose |
|---|---|
| apiVersion | API version used for the resource |
| kind | Type of Kubernetes object |
| metadata | Information describing the object |
| spec | Desired configuration/state of the object |

### How to find API version and Kind?

```bash
kubectl api-resources
```

Filter for Pods:

```bash
kubectl api-resources | grep pods
```

Important columns:

- NAME
- SHORTNAMES
- APIVERSION
- NAMESPACED
- KIND

For Pods, API version is `v1` and Kind is `Pod`.

---

## 4. Creating a Pod with Labels

File: `pod.yaml`

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: frontend
  labels:
    app: web
    env: dev

spec:
  containers:
    - name: nginx
      image: nginx:1.14.2
```

### Line-by-line explanation

**1. apiVersion: v1**

Tells Kubernetes which API version to use for this resource.

**2. kind: Pod**

Defines the object type we want to create.

**3. metadata**

Contains information describing the Pod.

**4. name: frontend**

Defines the Pod's name. It must be unique within its namespace.

**5. labels**

Defines the labels attached to the Pod.

**6. app: web**

The application category is web.

**7. env: dev**

The environment is development.

**8. spec**

Defines the desired state of the Pod.

**9. containers**

Lists the containers that should run inside the Pod.

**10. image**

Defines the container image used to create the container.

Note: The video uses Nginx image `1.14.2`. It is an old example; for new projects, select a currently supported and deliberately pinned image version.

### Apply the manifest

```bash
kubectl apply -f pod.yaml
```

Check Pods:

```bash
kubectl get pods
```

Display labels:

```bash
kubectl get pods --show-labels
```

Get detailed information:

```bash
kubectl describe pod frontend
```

The `Labels` section will show:

```text
app=web
env=dev
```

---

## 5. What Are Selectors?

A selector is a query that matches Kubernetes objects using their labels.

Example:

```bash
kubectl get pods -l app=web
```

This command selects Pods having:

```yaml
app: web
```

Another example:

```bash
kubectl get pods -l env=dev
```

This selects Pods having:

```yaml
env: dev
```

Without a selector:

```bash
kubectl get pods
```

Kubernetes lists all Pods in the current namespace.

With a selector, it lists only matching Pods.

---

## 6. Practical: Three Pods with Different Labels

The video creates three Pods to understand how selectors work.

### Pod 1 – Web application in Development

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-1
  labels:
    app: web
    env: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.14.2
```

### Pod 2 – Web application in Production

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-2
  labels:
    app: web
    env: prod
spec:
  containers:
    - name: nginx
      image: nginx:1.14.2
```

### Pod 3 – API application in Production

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-3
  labels:
    app: api
    env: prod
spec:
  containers:
    - name: nginx
      image: nginx:1.14.2
```

### Label distribution

| Pod | app | env |
|---|---|---|
| pod-1 | web | dev |
| pod-2 | web | prod |
| pod-3 | api | prod |

Apply all manifests from the current directory:

```bash
kubectl apply -f .
```

Display all Pods with labels:

```bash
kubectl get pods --show-labels
```

### Selector examples

**A. Select all web applications**

```bash
kubectl get pods -l app=web
```

Expected: `pod-1`, `pod-2`

**B. Select all production applications**

```bash
kubectl get pods -l env=prod
```

Expected: `pod-2`, `pod-3`

**C. Select web applications running in production**

```bash
kubectl get pods -l 'app=web,env=prod'
```

Expected: `pod-2`

**D. Select web applications running in development**

```bash
kubectl get pods -l 'app=web,env=dev'
```

Expected: `pod-1`

Important: When multiple equality requirements are separated by commas, Kubernetes applies AND logic. All requirements must match.

---

## 7. Why Are Selectors Important?

Selectors are used by different Kubernetes resources and controllers.

Examples:

- Service
- Deployment
- ReplicaSet
- DaemonSet
- StatefulSet

### Service

A Service uses a selector to identify which Pods should receive its traffic.

### ReplicaSet

A ReplicaSet uses a selector to identify which Pods belong to it and should be maintained.

### Deployment

A Deployment manages ReplicaSets, which in turn manage Pods through selectors.

**Important concept:**

Kubernetes resources should not depend on manually remembering Pod names to find application instances. Labels provide a flexible way to group resources.

---

## 8. Service Using Labels and Selectors

Example Service manifest:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-dev-service
spec:
  selector:
    app: web
    env: dev
  ports:
    - port: 80
      targetPort: 80
```

### Line-by-line explanation

**apiVersion: v1**

Core API version for Service.

**kind: Service**

Defines a Kubernetes Service.

**metadata.name**

Name of the Service.

**spec.selector**

Defines which Pods the Service should select.

```yaml
selector:
  app: web
  env: dev
```

Both labels must match.

Therefore:

| Pod | app=web? | env=dev? | Selected? |
|---|---|---|---|
| pod-1 | Yes | Yes | Yes |
| pod-2 | Yes | No | No |
| pod-3 | No | No | No |

**ports**

Defines the Service port configuration.

- `port: 80` – Port exposed by the Service.
- `targetPort: 80` – Port on the selected Pod/container to which traffic is forwarded.

### Apply Service

```bash
kubectl apply -f service.yaml
```

List Services:

```bash
kubectl get svc
```

Describe Service:

```bash
kubectl describe svc frontend-dev-service
```

Check endpoints:

```bash
kubectl get endpoints frontend-dev-service
```

Or, on newer Kubernetes versions:

```bash
kubectl get endpointslices
```

The endpoint information helps verify which Pod IPs are selected for traffic.

---

## 9. Types of Selectors

Kubernetes supports two important selector categories.

### A. Equality-Based Selectors

These match labels using equality or inequality requirements.

**Equal to**

```bash
kubectl get pods -l env=prod
```

Selects Pods where `env` is `prod`.

**Not equal to**

```bash
kubectl get pods -l env!=prod
```

Selects Pods where `env` is not `prod`.

Note: Inequality selectors can also match objects where the label key is absent. Keep this behavior in mind.

### B. Set-Based Selectors

Set-based selectors support matching against a set of values.

**IN operator**

```bash
kubectl get pods -l 'env in (dev,qa)'
```

Selects Pods where env is either `dev` OR `qa`.

**NOTIN operator**

```bash
kubectl get pods -l 'env notin (dev,test)'
```

Selects Pods where env is neither `dev` nor `test`.

**EXISTS operator**

```bash
kubectl get pods -l 'env'
```

Selects Pods where the `env` label exists, regardless of its value.

**DOES NOT EXIST operator**

```bash
kubectl get pods -l '!env'
```

Selects Pods where the `env` label does not exist.

### Quick comparison

| Selector | Meaning |
|---|---|
| `env=dev` | env equals dev |
| `env!=prod` | env is not prod |
| `env in (dev,qa)` | env is dev or qa |
| `env notin (dev,test)` | env is neither dev nor test |
| `env` | env label exists |
| `!env` | env label does not exist |

---

## 10. End-to-End Service Selection Practical

Create two Pods:

**Pod 1 – Development**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-dev
  labels:
    app: web
    env: dev
spec:
  containers:
    - name: nginx
      image: nginx:1.31
```

**Pod 2 – Production**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: frontend-prod
  labels:
    app: web
    env: prod
spec:
  containers:
    - name: nginx
      image: nginx:1.31
```

Create a Service:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-dev-service
spec:
  selector:
    app: web
    env: dev
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f pod-1.yaml
kubectl apply -f pod-2.yaml
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get pods --show-labels
kubectl get svc
kubectl describe svc frontend-dev-service
kubectl get endpoints frontend-dev-service
```

Expected result:

The Service selects `frontend-dev` only because both labels match.

It does not select `frontend-prod` because its environment label is `prod`.

---

## 11. Best Practices for Labels and Selectors

1. Use meaningful labels: `app`, `env`, `version`, `tier`.
2. Keep label naming consistent across the team.
3. Use labels for grouping, not as unique identifiers.
4. Keep selector requirements aligned with the labels on the target Pods.
5. Avoid unnecessary changes to labels used by controllers and Services.
6. Document the team's label conventions.
7. Separate stable application identity from changing deployment information.

Example:

```yaml
labels:
  app: web
  env: prod
  version: v1
  tier: frontend
```

For larger production environments, Kubernetes also provides recommended labels such as:

```yaml
app.kubernetes.io/name: frontend
app.kubernetes.io/component: web
app.kubernetes.io/part-of: shopsphere
```

---

## 12. Important Technical Clarifications

**1. Labels do not automatically route traffic.**

A label is metadata. A Service uses a selector to find matching Pods and routes traffic to eligible endpoints.

**2. Labels are not unique.**

Many Pods can have the same labels. This is intentional because selectors are designed to group resources.

**3. Multiple selector conditions use AND logic.**

For example:

```yaml
selector:
  app: web
  env: dev
```

Both conditions must match.

**4. Service port and targetPort are different.**

`port` is the Service's port; `targetPort` is the destination port on the selected Pod.

**5. Pod vs Deployment**

The video creates standalone Pods for learning. In real applications, Deployments are generally preferred for stateless workloads because they maintain the desired number of Pod replicas and replace failed Pods.

**6. Selector matching and controller ownership are related but not identical.**

A Service selects Pods for traffic. A Deployment manages ReplicaSets, and ReplicaSets manage Pods. A matching label alone does not mean every controller owns that Pod.

---

## 13. Quick Revision

| Concept | Remember |
|---|---|
| Label | Key-value metadata attached to an object |
| Selector | Finds resources matching label requirements |
| `metadata.labels` | Where labels are defined |
| `spec.selector` | Where selectors are defined in resources such as Services |
| `kubectl get pods --show-labels` | Displays Pod labels |
| `kubectl get pods -l app=web` | Filters Pods by label |
| Equality selector | Matches equality/inequality |
| Set-based selector | Matches a set of possible values |
| Service selector | Identifies Pods that receive Service traffic |

**Core takeaway:**

Labels describe Kubernetes resources. Selectors find resources using those labels. Services and controllers use this mechanism to work with the correct group of Pods.

---

## 14. Practice Checklist

- [ ] Create one Pod with two labels.
- [ ] Verify labels using `kubectl get pods --show-labels`.
- [ ] Inspect labels using `kubectl describe pod`.
- [ ] Create three Pods with different labels.
- [ ] Filter Pods using `app=web`.
- [ ] Filter Pods using `env=prod`.
- [ ] Use multiple equality requirements.
- [ ] Practice `in` and `notin`.
- [ ] Create a Service with a selector.
- [ ] Verify selected endpoints.
- [ ] Intentionally mismatch a label and observe the result.

**Next learning objective:** Understand how Deployments and ReplicaSets use selectors to identify and manage Pods.
