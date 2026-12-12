# KIND Kubernetes Installation Guide

Ye README Ubuntu par Docker, KIND aur kubectl install karne ke step-by-step instructions provide karti hai. Iske baad hum ek local Kubernetes cluster create aur verify karenge, jismein ek control-plane node aur do worker nodes honge.

## Requirements

- Ubuntu-based Linux distribution
- Docker, KIND aur kubectl download karne ke liye Internet access
- System par sudo privileges

## Overview

Is guide mein hum seekhenge ki kaise:

- Ubuntu packages ko update karna hai.
- Docker install aur start karna hai.
- KIND aur kubectl install karna hai.
- Local KIND cluster create karna hai.
- Verify karna hai ki cluster properly run ho raha hai.
- Zaroorat padne par cluster delete karna hai.

## Install Script

Tum `install.sh` script run karke Docker, KIND aur kubectl installation steps automate kar sakte ho. Iske baad local Kubernetes cluster create kar sakte ho.

## Installation Steps

### 1. Ubuntu Update Karna

Sabse pehle package lists update karenge aur available updates install karenge, taaki system mein latest security aur stability fixes available hon.

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Docker Install Karna

Ubuntu repositories se Docker install karenge. KIND Docker ka use karke Kubernetes nodes ko containers ke roop mein run karta hai.

```bash
sudo apt install docker.io -y
```

### 3. Docker Service Enable Karna

Docker ko enable karenge, taaki system restart hone ke baad Docker service automatically start ho jaye.

```bash
sudo systemctl enable docker
```

### 4. Docker Start Karna

Abhi Docker service start karenge, taaki KIND aur container-related operations perform kiye ja sakein.

```bash
sudo systemctl start docker
```

### 5. Docker Verify Karna

Confirm karenge ki Docker successfully install hua hai aur Docker daemon running hai.

```bash
docker --version
docker ps
```

### 6. KIND Install Karna

x86_64 architecture ke liye KIND binary download karenge. Uske baad binary ko executable permission denge aur system PATH directory mein move karenge, taaki ise kisi bhi location se execute kar sakein.

```bash
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### 7. KIND Verify Karna

Check karenge ki KIND successfully install hua hai aur command line se accessible hai.

```bash
kind version
```

### 8. kubectl Install Karna

Latest stable kubectl client download karenge. Uske baad executable permission denge aur ise system PATH directory mein move karenge.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

### 9. kubectl Verify Karna

Confirm karenge ki kubectl client successfully install hua hai aur apna version display kar raha hai.

```bash
kubectl version --client
```

### 10. Kubernetes Cluster Create Karna

Ab ek KIND configuration file create karenge, jismein ek control-plane node aur do worker nodes define honge.

Ye topology local development aur testing ke liye commonly use hoti hai.

**kind-config.yaml create karo:**

```bash
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF
```

Ab configuration file ka use karke Kubernetes cluster create karenge.

```bash
kind create cluster --name dev-cluster --config kind-config.yaml
```

### 11. Kubernetes Cluster Verify Karna

Confirm karenge ki KIND cluster successfully create hua hai aur Kubernetes ke sabhi nodes ready hain.

Available KIND clusters check karo:

```bash
kind get clusters
```

Kubernetes nodes check karo:

```bash
kubectl get nodes
```

Expected topology:

- 1 Control-plane node
- 2 Worker nodes

### 12. Cluster Delete Karna

Jab cluster ki zaroorat na ho, tab use delete karke system resources free kar sakte ho.

```bash
kind delete cluster --name dev-cluster
```

---

## 🔐 Ports & Services Documentation

### KIND Cluster Ports

KIND Docker containers ke andar Kubernetes nodes run karta hai. Isliye kuch important ports ko samajhna zaroori hai.

| Protocol | Port(s) | Purpose |
|---|---|---|
| TCP | 6443 | Kubernetes API Server (`kubectl` communication) |
| TCP | 10250 | Kubelet API |
| TCP | 30000-32767 | NodePort Services |
| TCP | 8080 | kubectl proxy (agar use kiya jaye) |

### Network Access

- KIND clusters primarily local development ke liye hote hain aur Docker-based nodes ke through run karte hain.
- Services ko `localhost:<port>` ya `127.0.0.1:<port>` ke through access kiya ja sakta hai, agar required port mapping ya forwarding configured ho.
- NodePort Services ke liye 30000-32767 port range use hoti hai.
- Local development ke liye generally external firewall ya security group configuration ki zaroorat nahi hoti.

### Services Access Karna

**1. Services ki details check karna:**

```bash
kubectl get svc
```

**2. NodePort Service access karna:**

```bash
curl http://localhost:30000
```

Yahan `30000` ek example NodePort hai.

**3. Port Forwarding use karna:**

```bash
kubectl port-forward svc/<service-name> 8080:80
```

Is command se local machine ke port `8080` ko Kubernetes Service ke port `80` se forward kiya jayega.

---

## 📝 Additional Notes

### 1. Local Docker Images Use Karna

KIND cluster automatically tumhare local Docker image cache ko access nahi kar pata.

Agar tumne apni local machine par Docker image build ki hai aur use KIND cluster mein use karna chahte ho, toh image ko manually cluster mein load karna padega.

```bash
kind load docker-image <image>:<tag>
```

Example:

```bash
kind load docker-image my-app:v1
```

### 2. Apni Local Machine Se Applications Access Karna

KIND ke Kubernetes nodes Docker containers ke roop mein run karte hain.

Isliye NodePort Service ka port automatically tumhari host machine par accessible nahi hota.

Quick testing ke liye `kubectl port-forward` use kar sakte ho.

Permanent access ke liye KIND configuration file mein `extraPortMappings` configure kar sakte ho.

---

## 📖 Official Documentation

Kubernetes aur KIND ke baare mein aur detail mein seekhne ke liye official documentation refer karo:

- [Install KIND](https://kubernetes.io/docs/tasks/tools/#kind)
- [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)
- [Port Forwarding ke through Applications Access Karna](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
