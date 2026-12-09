# kubectl – Kubernetes Remote Control

## 1. Introduction – What is kubectl?

Jab Kubernetes cluster install aur start ho jata hai, toh next question hota hai:

- Cluster se communicate kaise karein?
- Running applications kaise dekhein?
- Application deploy kaise karein?
- Pods aur Nodes ki information kaise nikalein?
- Application troubleshoot kaise karein?

In sabhi operations ke liye hum `kubectl` use karte hain.

**kubectl** Kubernetes ka command-line tool hai, jiske through hum Kubernetes cluster ke saath interact karte hain.

Simple words mein:

`kubectl` Kubernetes ka remote control hai.

Iske through hum:

- Resources list kar sakte hain.
- Applications deploy kar sakte hain.
- Resources ki detailed information dekh sakte hain.
- Container logs check kar sakte hain.
- Container ke andar commands execute kar sakte hain.
- Applications scale kar sakte hain.
- Resources update aur delete kar sakte hain.

### kubectl ka basic communication flow

```text
Developer / DevOps Engineer
           |
           v
        kubectl
           |
           v
     Kubernetes API Server
           |
           v
    Kubernetes Cluster
           |
      -------------
      |           |
      v           v
 Control Plane  Worker Nodes
                  |
                  v
                 Pods
```

Important: `kubectl` directly har Pod se communicate nahi karta. Yeh Kubernetes API Server ke through cluster resources ko manage karta hai.

---

# 2. Start Minikube and Check Connectivity

Video mein Minikube use kiya gaya hai.

Agar Minikube cluster stop hai, toh pehle start karo:

```bash
minikube start
```

Is command ka purpose:

- Minikube cluster start karna.
- Kubernetes environment available karna.

## 2.1 Check kubectl Connectivity

Command:

```bash
kubectl cluster-info
```

Purpose:

- Kubernetes control plane ka endpoint dekhna.
- Verify karna ki kubectl cluster se communicate kar pa raha hai ya nahi.

Agar API Server ki information mil rahi hai, toh connectivity established hai.

---

# 3. kubectl get nodes

Command:

```bash
kubectl get nodes
```

Purpose:

Cluster ke andar available Nodes ki list dekhna.

Example output:

```text
NAME           STATUS   ROLES           AGE   VERSION
control-plane  Ready    control-plane   10d   v1.xx
worker-1       Ready    <none>          10d   v1.xx
worker-2       Ready    <none>          10d   v1.xx
```

### Important: STATUS Ready ka meaning

`Ready` ka matlab hai ki Node Kubernetes ke perspective se healthy hai aur normal conditions mein workloads schedule karne ke liye available hai.

Agar Node `NotReady` hai, toh uski health aur connectivity investigate karni chahiye.

---

# 4. kubectl get – List Kubernetes Resources

`kubectl get` Kubernetes mein sabse frequently used commands mein se ek hai.

Iska purpose cluster resources ki list ya summary information dekhna hai.

## 4.1 Get Pods

```bash
kubectl get pods
```

Purpose:

Current namespace ke Pods ki list dekhna.

Agar koi Pod available nahi hai:

```text
No resources found in default namespace.
```

Iska matlab current namespace mein koi matching Pod nahi mila.

## 4.2 Get Deployments

```bash
kubectl get deployments
```

Purpose:

Current namespace ke Deployments dekhna.

## 4.3 Get Services

```bash
kubectl get services
```

Short form:

```bash
kubectl get svc
```

Purpose:

Cluster ke Services ki list dekhna.

## 4.4 Get Nodes

```bash
kubectl get nodes
```

Purpose:

Cluster ke Nodes ki list dekhna.

## 4.5 Useful get commands

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get nodes
kubectl get replicasets
kubectl get namespaces
```

### Namespace ke saath resources dekhna

```bash
kubectl get pods -n kube-system
```

Yahan:

- `-n` = namespace specify karna.
- `kube-system` = target namespace.

### All namespaces ke Pods

```bash
kubectl get pods -A
```

Yahan:

- `-A` = all namespaces.

---

# 5. Create Deployment with kubectl create

Video mein Deployment create karne ke liye command-line approach use ki gayi hai.

Command:

```bash
kubectl create deployment nginx --image=nginx:latest
```

Command breakdown:

| Part | Purpose |
|---|---|
| kubectl | Kubernetes CLI |
| create | Resource create karna |
| deployment | Resource type |
| nginx | Deployment name |
| --image | Container image specify karna |
| nginx:latest | Docker image aur tag |

Is command se Kubernetes ek Deployment create karta hai.

Deployment ke through ReplicaSet aur Pod create hote hain.

Expected relationship:

```text
Deployment: nginx
      |
      v
  ReplicaSet
      |
      v
     Pod
      |
      v
  nginx Container
```

Verify karo:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

---

# 6. kubectl describe – Detailed Resource Information

`kubectl get` summary deta hai.

Lekin jab detailed information chahiye, tab `kubectl describe` use karte hain.

Example:

```bash
kubectl describe pod <pod-name>
```

Purpose:

Selected Pod ki detailed information dekhna.

Ismein important information milti hai:

- Pod Name
- Namespace
- Node Name
- Pod IP
- Container Image
- Container Status
- Labels
- Conditions
- Events

## 6.1 Events – Most Important Section

Troubleshooting ke time Events section bahut useful hota hai.

Example issues:

- Image pull failure
- Scheduling failure
- Container creation failure
- Failed mounts
- Probe failures

Example command:

```bash
kubectl describe pod nginx-pod
```

Agar Pod start nahi ho raha, toh sabse pehle describe output mein Events section check karo.

### Get vs Describe

| Command | Purpose |
|---|---|
| kubectl get | Summary information |
| kubectl describe | Detailed information |

---

# 7. kubectl logs – Container Logs

Agar application ke andar kya ho raha hai, yeh dekhna hai toh `kubectl logs` use karte hain.

Command:

```bash
kubectl logs <pod-name>
```

Purpose:

Pod ke container logs dekhna.

Example:

```bash
kubectl logs nginx-pod
```

Logs mein application ke output aur errors dekh sakte hain.

Use cases:

- Application crash investigation
- Startup errors
- Database connection errors
- Runtime exceptions
- Application debugging

### Follow live logs

```bash
kubectl logs -f <pod-name>
```

Yahan:

- `-f` = follow logs continuously.

### Specific container ke logs

Agar Pod mein multiple containers hain:

```bash
kubectl logs <pod-name> -c <container-name>
```

### Previous crashed container ke logs

```bash
kubectl logs <pod-name> --previous
```

Yeh tab useful hai jab container restart ho chuka ho aur previous instance ke logs dekhne hon.

---

# 8. kubectl exec – Enter Inside a Pod

Docker mein hum `docker exec` use karke container ke andar commands execute karte hain.

Kubernetes mein similar functionality `kubectl exec` provide karta hai.

Command:

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

Command breakdown:

| Part | Purpose |
|---|---|
| kubectl exec | Container ke andar command execute karna |
| -i | Interactive input open rakhna |
| -t | Terminal allocate karna |
| pod-name | Target Pod |
| -- | kubectl options aur container command ko separate karna |
| /bin/bash | Container ke andar Bash shell |

Example:

```bash
kubectl exec -it nginx-pod -- /bin/bash
```

Ab hum container ke andar commands execute kar sakte hain.

```bash
ls
hostname
pwd
```

Shell se bahar aane ke liye:

```bash
exit
```

### Important: Bash available nahi hai toh?

Kuch lightweight images mein Bash installed nahi hota.

Aise case mein:

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

### Multiple Containers

Agar Pod mein multiple containers hain:

```bash
kubectl exec -it <pod-name> -c <container-name> -- /bin/sh
```

---

# 9. kubectl edit – Live Resource Update

`kubectl edit` kisi existing Kubernetes resource ko directly edit karne ke liye use hota hai.

Video mein Deployment replicas ko update karne ka example diya gaya hai.

Command:

```bash
kubectl edit deployment nginx
```

Isse Deployment ka YAML editor mein open hota hai.

Example:

```yaml
spec:
  replicas: 1
```

Agar replicas 1 se 5 kar dein:

```yaml
spec:
  replicas: 5
```

File save karne ke baad Kubernetes desired replica count update karega.

Verify:

```bash
kubectl get deployments
kubectl get pods
```

Ab 5 Pods desired count ke according create hone chahiye.

Agar replicas ko 2 kar dein, toh Kubernetes extra Pods terminate karke desired count maintain karega.

### Important: Production mein kubectl edit avoid kyun karte hain?

Production environments mein mostly manifest-based approach prefer ki jaati hai.

Reasons:

- Configuration Git mein maintain hoti hai.
- Changes review kiye ja sakte hain.
- Version history maintain hoti hai.
- Team ke sabhi members same configuration dekh sakte hain.
- Changes repeatable aur auditable hote hain.

`kubectl edit` useful hai, lekin production workflow mein carefully use karna chahiye.

---

# 10. Kubernetes Manifest

Kubernetes Manifest ek YAML ya JSON configuration file hoti hai jo Kubernetes resources ki desired configuration define karti hai.

Example:

`deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: my-nginx

spec:
  replicas: 2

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

Is manifest mein hum define kar rahe hain:

- Resource type = Deployment
- Deployment name = my-nginx
- Desired replicas = 2
- Pod label = app: nginx
- Container image = nginx:latest
- Container port = 80

Kubernetes is configuration ke according desired state maintain karne ki koshish karega.

---

# 11. kubectl apply – Apply Manifest Configuration

`kubectl apply` manifest file ke through resources create ya update karne ke liye use hota hai.

Command:

```bash
kubectl apply -f deployment.yaml
```

Command breakdown:

| Part | Purpose |
|---|---|
| kubectl | Kubernetes CLI |
| apply | Configuration apply karna |
| -f | File path specify karna |
| deployment.yaml | Manifest file |

Agar resource exist nahi karta, toh create ho sakta hai.

Agar resource already exist karta hai, toh desired configuration ke according update ho sakta hai.

Verify:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods
```

## 11.1 Manifest Update Workflow

Maan lo current manifest mein:

```yaml
spec:
  replicas: 2
```

Ab replicas ko 1 karna hai.

Manifest update karo:

```yaml
spec:
  replicas: 1
```

Uske baad:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

Ab desired replica count 1 ho jayega.

### Important: apply vs edit

| kubectl edit | kubectl apply |
|---|---|
| Live resource edit karta hai | Manifest ke through configuration apply karta hai |
| Direct cluster changes | File-based changes |
| Git workflow maintain karna difficult ho sakta hai | Git workflow ke liye suitable |
| Quick troubleshooting ke liye useful | Repeatable deployment workflow ke liye preferred |

---

# 12. kubectl delete – Delete Resources

Kubernetes resources delete karne ke liye `kubectl delete` use hota hai.

## 12.1 Delete by Resource Name

Command:

```bash
kubectl delete deployment nginx
```

Purpose:

`nginx` naam ka Deployment delete karna.

Deployment delete hone par uske through managed ReplicaSet aur Pods bhi normally delete ho jaate hain.

Verify:

```bash
kubectl get deployments
kubectl get pods
```

## 12.2 Delete Using Manifest File

Command:

```bash
kubectl delete -f deployment.yaml
```

Purpose:

Manifest file mein defined resources ko delete karna.

Yeh tab useful hai jab resources manifest ke through create kiye gaye hon.

**Important:** `kubectl delete -f` file ke andar defined resources ko identify karke delete karta hai. File delete nahi karta.

---

# 13. Day-to-Day Kubernetes Troubleshooting Workflow

Video ka sabse important practical takeaway yahi hai.

Maan lo production mein application issue report hua.

Hum step-by-step investigation karenge.

## Step 1: Check Pods

```bash
kubectl get pods
```

Check karo:

- Pod Running hai?
- Pod Pending hai?
- Pod CrashLoopBackOff mein hai?
- Pod ImagePullBackOff mein hai?

## Step 2: Get Pod Details

```bash
kubectl describe pod <pod-name>
```

Check karo:

- Pod kis Node par run ho raha hai?
- Container image kya hai?
- Events mein kya error hai?
- Scheduling ya volume issue toh nahi?

## Step 3: Check Application Logs

```bash
kubectl logs <pod-name>
```

Check karo:

- Application startup successful hua?
- Database connection error hai?
- Runtime exception aa raha hai?

## Step 4: Enter Inside Container

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

Check karo:

- Environment variables
- Files
- Application configuration
- Network connectivity (available tools ke according)

## Step 5: Check Deployment

```bash
kubectl get deployments
```

Check karo:

- Desired replicas
- Ready replicas
- Available replicas

## Step 6: Apply Configuration Changes

```bash
kubectl apply -f deployment.yaml
```

Agar manifest mein changes kiye hain, toh unhe cluster par apply karo.

## Step 7: Verify Again

```bash
kubectl get pods
kubectl get deployments
```

Confirm karo ki application desired state mein aa gayi hai.

---

# 14. Most Important kubectl Commands – Quick Reference

| Command | Purpose |
|---|---|
| `minikube start` | Minikube start karna |
| `kubectl cluster-info` | Cluster connectivity check |
| `kubectl get nodes` | Nodes list karna |
| `kubectl get pods` | Pods list karna |
| `kubectl get deployments` | Deployments list karna |
| `kubectl get svc` | Services list karna |
| `kubectl get pods -A` | All namespaces ke Pods |
| `kubectl describe pod NAME` | Pod details |
| `kubectl logs NAME` | Container logs |
| `kubectl logs -f NAME` | Live logs |
| `kubectl logs NAME --previous` | Previous container logs |
| `kubectl exec -it NAME -- /bin/sh` | Container shell |
| `kubectl create deployment` | Deployment create karna |
| `kubectl edit deployment NAME` | Deployment edit karna |
| `kubectl apply -f FILE` | Manifest apply karna |
| `kubectl delete deployment NAME` | Deployment delete karna |
| `kubectl delete -f FILE` | Manifest-defined resources delete karna |

---

# 15. Important Command Flags

| Flag | Meaning |
|---|---|
| `-f` | File path |
| `-n` | Namespace |
| `-A` | All namespaces |
| `-o` | Output format |
| `-w` | Watch changes |
| `-l` | Label selector |
| `-i` | Interactive input |
| `-t` | Allocate terminal |
| `-c` | Container name |
| `--previous` | Previous container instance logs |

Examples:

```bash
kubectl get pods -o wide
```

Pods ke additional details, jaise Node aur IP, dekhne ke liye.

```bash
kubectl get pods -w
```

Pod changes continuously watch karne ke liye.

```bash
kubectl get pods -n production
```

Production namespace ke Pods dekhne ke liye.

```bash
kubectl get pods -l app=nginx
```

Label selector ke basis par Pods filter karne ke liye.

---

# 16. Interview Questions & Answers

### Q1. What is kubectl?

kubectl is a command-line tool used to communicate with and manage Kubernetes clusters through the Kubernetes API Server.

### Q2. How do you check Kubernetes cluster connectivity?

```bash
kubectl cluster-info
```

### Q3. How do you list all Pods?

```bash
kubectl get pods
```

### Q4. How do you get detailed information about a Pod?

```bash
kubectl describe pod <pod-name>
```

### Q5. How do you troubleshoot a failing Pod?

I would first use `kubectl get pods` to identify its status, then `kubectl describe pod` to inspect events and conditions, followed by `kubectl logs` to investigate application-level errors.

### Q6. How do you access a container inside a Pod?

```bash
kubectl exec -it <pod-name> -- /bin/sh
```

### Q7. How do you check application logs?

```bash
kubectl logs <pod-name>
```

### Q8. How do you create a Deployment using kubectl?

```bash
kubectl create deployment nginx --image=nginx:latest
```

### Q9. What is a Kubernetes Manifest?

A Kubernetes Manifest is a YAML or JSON file that defines the desired configuration of Kubernetes resources.

### Q10. What is the difference between kubectl apply and kubectl create?

`kubectl create` is commonly used for imperative resource creation. `kubectl apply` is used to create or update resources based on declarative configuration.

### Q11. Why is kubectl apply preferred in production?

It supports version-controlled, repeatable and reviewable configuration management through manifest files and Git workflows.

### Q12. How do you delete a Deployment?

```bash
kubectl delete deployment <deployment-name>
```

### Q13. How do you delete resources using a manifest?

```bash
kubectl delete -f deployment.yaml
```

---

# 17. Learning Progress Tracker

- [ ] kubectl Introduction
- [ ] Minikube Start
- [ ] kubectl cluster-info
- [ ] kubectl get nodes
- [ ] kubectl get pods
- [ ] kubectl get deployments
- [ ] kubectl get services
- [ ] kubectl create deployment
- [ ] kubectl describe
- [ ] kubectl logs
- [ ] kubectl exec
- [ ] kubectl edit
- [ ] Kubernetes Manifest
- [ ] kubectl apply
- [ ] kubectl delete
- [ ] Troubleshooting Workflow

---

# 18. Final Takeaways

1. kubectl Kubernetes cluster ko manage karne ka CLI tool hai.
2. kubectl Kubernetes API Server ke through communicate karta hai.
3. `get` resources ki summary deta hai.
4. `describe` detailed information aur Events deta hai.
5. `logs` application ke logs dikhata hai.
6. `exec` container ke andar commands execute karta hai.
7. `edit` live resource configuration modify karta hai.
8. `apply` manifest ke through desired configuration apply karta hai.
9. `delete` resources remove karta hai.
10. Production mein manifest-based Git workflow prefer kiya jata hai.

**Next Topic:** Kubernetes YAML Manifest – Practical Deployment from Scratch.
