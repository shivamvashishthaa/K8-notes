# Minikube Installation Guide

Ye README batata hai ki Ubuntu par Docker, kubectl aur Minikube ko kaise install karna hai. Iske baad Docker driver ka use karke local Minikube cluster start karenge.

## Requirements

- Ubuntu-based Linux distribution
- Internet access
- sudo privileges

## Overview

Is guide mein hum ye sab cover karenge:

- System ko update karna.
- Docker install karna.
- Docker ko enable aur start karna.
- Current user ko Docker group mein add karna.
- kubectl install karna.
- Minikube install karna.
- Multi-node Minikube cluster start karna.
- Cluster ko verify karna.

## Install Script

Tum `install.sh` run karke Docker installation, group configuration aur Minikube setup ko automate kar sakte ho.

## Installation Steps

### 1. Update System

Sabse pehle package lists update karenge aur available system upgrades install karenge.

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Docker

Ubuntu ke package repositories se Docker install karenge.

```bash
sudo apt install -y docker.io
```

### 3. Enable and Start Docker

Docker ko system boot hone par automatically start karne ke liye enable karenge. Saath hi Docker service ko abhi immediately start karenge.

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

### 4. Add User to Docker Group

Current user ko Docker group mein add karenge aur group membership ko refresh karenge.

```bash
sudo usermod -aG docker $USER
newgrp docker
```

### 5. Verify Docker

Check karenge ki Docker successfully install hua hai aur Docker daemon running hai ya nahi.

```bash
docker --version
docker ps
```

### 6. Install kubectl

kubectl binary download karenge, usko executable permission denge aur `/usr/local/bin/` directory mein install karenge.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo install kubectl /usr/local/bin/
```

kubectl installation verify karne ke liye:

```bash
kubectl version --client
```

### 7. Install Minikube

Latest Minikube binary download karenge aur usko install karenge.

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### 8. Verify Minikube

Confirm karenge ki Minikube correctly install hua hai ya nahi.

```bash
minikube version
```

### 9. Start Minikube (Docker Driver)

Docker driver ka use karke 3 nodes wala Minikube cluster start karenge.

```bash
minikube start --driver=docker --nodes=3
```

### 10. Verify Cluster

Kubernetes cluster aur control plane ki status verify karenge.

```bash
kubectl get nodes
kubectl cluster-info
```

---

## 🔐 Ports & Services Documentation

### Minikube Cluster Ports

Minikube locally Docker containers ke andar run karta hai. Neeche kuch important ports diye gaye hain jo Minikube cluster ke saath relevant hain.

| Protocol | Port(s) | Purpose |
|----------|---------|---------|
| TCP | 6443 | Kubernetes API server (kubectl) |
| TCP | 10250 | Kubelet API |
| TCP | 30000-32767 | NodePort Services |
| TCP | 8080 | kubectl proxy (agar use kiya jaye) |
| TCP | 8443 | Minikube dashboard (optional) |

### Network Access

- Minikube clusters **local only** hote hain aur localhost se accessible hote hain.
- Services ko `localhost:<port>` ya `127.0.0.1:<port>` ke through access kiya ja sakta hai.
- NodePort services ke liye port range 30000-32767 hoti hai.
- Local development ke liye kisi firewall/security group configuration ki zarurat nahi hoti.

### Accessing Services

```bash
# Service ki details check karo
kubectl get svc

# NodePort service ko access karo
curl http://localhost:30000  # Example NodePort

# Direct access ke liye port-forward use karo
kubectl port-forward svc/<service-name> 8080:80

# Minikube dashboard open karo (optional)
minikube dashboard
```

---

## 📝 Additional Notes

- **Using Local Images:** Agar tumhari Docker image locally available hai, toh us image ko Minikube cluster ke andar load karne ke liye ye command use karo:

  ```bash
  minikube image load <image>:<tag>
  ```

- **Add-ons:** `minikube addons list` command optional features ki list show karti hai, jaise `ingress` aur `metrics-server`. Aage ke modules mein hum inmein se kuch add-ons ka use karenge.

  ```bash
  minikube addons list
  ```

- **Multiple Clusters:** Alag-alag demos ko separate rakhne ke liye Minikube profiles use kar sakte ho.

  Naya profile create karke cluster start karne ke liye:

  ```bash
  minikube start -p demo
  ```

  Kisi specific profile ka cluster delete karne ke liye:

  ```bash
  minikube delete -p demo
  ```

## 📖 Official Documentation

Kubernetes aur Minikube ke baare mein aur detail mein seekhne ke liye official documentation refer karo:

- [Install tools: Minikube](https://kubernetes.io/docs/tasks/tools/#minikube)
- [Hello Minikube tutorial](https://kubernetes.io/docs/tutorials/hello-minikube/)
- [Use port forwarding to access applications](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
