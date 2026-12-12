# Kubernetes Cluster Setup on AWS EC2 (1 Master + N Workers)

Ye guide tumhe AWS EC2 instances par `kubeadm` ka use karke Kubernetes cluster create karna sikhayegi.

Ye setup mainly in purposes ke liye optimized hai:

- Learning
- Demos
- DevOps Projects

---

# 🧱 Architecture

Is cluster architecture mein:

- 1 Master Node (Control Plane)
- Multiple Worker Nodes

Master node cluster ko manage karega aur worker nodes par application workloads run honge.

---

# ☁️ AWS EC2 Configuration

## ✅ Master Node

Master node ke liye recommended configuration:

- Instance Type: `t3.small`
- RAM: 2GB
- CPU: 2 vCPU
- Storage: **30 GB (gp3)**
- OS: Ubuntu 22.04

---

## ✅ Worker Nodes

Har worker node ke liye recommended configuration:

- Instance Type: `t3.micro`
- RAM: 1GB
- CPU: 2 vCPU
- Storage: **20 GB (gp3)**
- OS: Ubuntu 22.04

---

## 🔐 Security Group (IMPORTANT)

Kubernetes cluster ke different nodes ke beech communication ke liye AWS Security Group mein required inbound rules configure karna bahut important hai.

### Inbound Rules (All Security Group Rules)

#### Master Node (Control Plane)

| Protocol | Port(s) | Source | Purpose |
|----------|---------|--------|---------|
| TCP | 22 | 0.0.0.0/0 | SSH access |
| TCP | 6443 | Worker nodes | Kubernetes API server |
| TCP | 2379-2380 | Master nodes | etcd (control plane) |
| TCP | 10250 | Master & Worker nodes | Kubelet API |
| TCP | 10251 | Master nodes | kube-scheduler |
| TCP | 10252 | Master nodes | kube-controller-manager |

#### Worker Nodes

| Protocol | Port(s) | Source | Purpose |
|----------|---------|--------|---------|
| TCP | 22 | 0.0.0.0/0 | SSH access |
| TCP | 10250 | Master node | Kubelet API |
| TCP | 30000-32767 | 0.0.0.0/0 | NodePort Services |

#### Optional (For Internal Communication)

| Protocol | Port(s) | Source | Purpose |
|----------|---------|--------|---------|
| ICMP | All | 0.0.0.0/0 | Ping/diagnostics |
| TCP | 10255 | Master & Worker nodes | Kubelet read-only API |

👉 **Worker-to-Master Communication ke liye Important Port:** `6443`

👉 **Lab Environments ke liye:** Same Security Group ke members ke beech all traffic allow kar sakte ho (intra-SG communication).

👉 **AWS Security Group Inbound Rules ka Example:**

```text
- Type: All TCP, Source: Security Group ID (self-reference)
- Type: SSH, Port 22, Source: 0.0.0.0/0
- Type: Custom TCP, Port 6443, Source: Security Group ID (for kubeadm join)
- Type: Custom TCP, Port 30000-32767, Source: 0.0.0.0/0 (for NodePort access)
```

---

# ⚙️ MASTER SETUP

## Step 1: Git Repository Clone Karo

Sabse pehle Git repository clone karo aur Kubernetes installation directory mein jao.

```bash
git clone https://github.com/theshubhamgour/kubernetes-tutorial
cd kubernetes-tutorial
cd 1-install-kubernetes
```

---

## Prerequisite: Docker aur Runtime Dependencies Install Karo

Master ya worker node ki setup script run karne se pehle har node par `docker-install.sh` run karna hai.

Ye script Docker install karti hai aur container runtime ko configure karti hai.

```bash
chmod +x docker-install.sh
./docker-install.sh
```

**Important:** Ye step har master aur worker node par perform karna hai.

---

## Step 2: Master Setup Script Run Karo

Master node par setup script ko executable permission do aur script run karo.

```bash
chmod +x k8s-master-clean.sh
./master-node-setup.sh
```

---

## 🧠 Ye Script Kya-Kya Karti Hai?

Master setup script following tasks perform karti hai:

- Hostname ko `master` set karti hai.
- Swap disable karti hai.
- Kernel networking configure karti hai.
- containerd install karti hai.
- `SystemdCgroup` enable karti hai.
- kubeadm, kubelet aur kubectl install karti hai.
- Kubernetes cluster initialize karti hai.
- kubectl configure karti hai.
- Calico network install karti hai.

---

## 📌 Output

Cluster initialization complete hone ke baad tumhe ek `kubeadm join` command milegi.

Example:

```bash
kubeadm join <MASTER-IP>:6443 --token ... --discovery-token-ca-cert-hash sha256:...
```

Is command ko save karke rakho. Worker nodes ko master ke saath join karne ke liye isi command ki zarurat padegi.

---

# 🧱 WORKER SETUP

Ab worker nodes ko Kubernetes cluster mein join karenge.

## Step 1: Worker Node par Repository Clone Karo

Har worker node par Git repository clone karo aur installation directory mein jao.

```bash
git clone https://github.com/theshubhamgour/kubernetes-tutorial
cd kubernetes-tutorial
cd 1-install-kubernetes
```

---

## Step 2: Worker Setup Script Run Karo

Scripts ko executable permission do aur worker setup script run karo.

```bash
chmod +x *.sh
./worker-node-setup.sh
```

---

## Step 3: Worker ko Cluster Join Karwao

Master node se mila hua `kubeadm join` command worker node par execute karo.

```bash
sudo kubeadm join <MASTER-IP>:6443 \
--token <TOKEN> \
--discovery-token-ca-cert-hash sha256:<HASH> \
--v=5
```

Yahan:

- `<MASTER-IP>`: Master node ka private IP address.
- `<TOKEN>`: Master node se mila join token.
- `<HASH>`: CA certificate ka discovery hash.
- `--v=5`: Command execution ke detailed logs show karta hai.

Ye command worker node ko existing Kubernetes cluster ke saath register karti hai.

Agar multiple worker nodes hain, toh har worker node par ye process repeat karo.

---

# 🔍 VERIFY CLUSTER

Master node par jaakar check karo ki saare nodes cluster mein successfully register hue hain ya nahi.

```bash
kubectl get nodes
```

---

## ✅ Expected Output

```text
master            Ready
worker-172-31-x   Ready
worker-172-31-x   Ready
```

Agar saare nodes ka status `Ready` hai, toh iska matlab nodes successfully cluster join kar chuke hain aur Kubernetes unhe workloads run karne ke liye ready consider kar raha hai.

---

# 📦 VERIFY PODS

Cluster ke saare namespaces ke pods check karne ke liye:

```bash
kubectl get pods -A
```

Saare required system pods successfully start hone chahiye aur unka status `Running` hona chahiye.

---

# 🧠 COMMAND EXPLANATION

## 1. kubeadm init

Kubernetes control plane ko initialize karta hai.

Is command ke through master node par Kubernetes cluster setup hota hai.

## 2. kubeadm join

Worker node ko existing Kubernetes cluster ke saath join karta hai.

## 3. kubectl get nodes

Cluster ke andar available saare nodes ki information show karta hai.

## 4. kubectl get pods -A

Cluster ke saare namespaces mein running pods ki information show karta hai.

---

# ⚠️ IMPORTANT NOTES

- Kubernetes setup se pehle hamesha swap disable karo.
- Saare nodes same VPC mein hone chahiye.
- Internet access enabled hona chahiye.
- Setup complete hone ke baad 1–2 minutes wait karo, taaki Kubernetes components properly initialize ho sakein.

---

# 🎯 FINAL RESULT

Setup successfully complete hone ke baad tumhare paas ye cluster hoga:

- 1 Master Node
- N Worker Nodes
- Fully working Kubernetes cluster

Ab tum is cluster par applications deploy kar sakte ho aur Kubernetes ke different concepts practically implement kar sakte ho.

---

## 📝 Additional Notes

### 1. Lost or Expired Join Command

Agar tumhara join command lost ho gaya hai ya token expire ho gaya hai, toh tension lene ki zarurat nahi hai.

Default configuration mein join token 24 hours ke baad expire ho jata hai.

Master/control plane node par fresh join command generate karne ke liye:

```bash
kubeadm token create --print-join-command
```

Ye tumhe ek naya `kubeadm join` command generate karke dega.

### 2. Nodes `NotReady` Status Mein Atak Gaye Hain

Agar nodes `NotReady` status show kar rahe hain, toh iska ek common reason ye ho sakta hai ki CNI network plugin abhi properly running nahi hai.

Check karne ke liye:

```bash
kubectl get pods -n kube-system
```

Node ki detailed information aur events check karne ke liye:

```bash
kubectl describe node <node>
```

### 3. Kubernetes Upgrades

Kubernetes upgrade karte waqt minor versions skip mat karo.

Official kubeadm upgrade process follow karo aur ek baar mein sirf ek minor version upgrade karo.

## 📖 Official Documentation

Kubernetes ke baare mein aur detail mein seekhne ke liye official documentation refer karo:

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
