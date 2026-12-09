# Core Concepts of Kubernetes Architecture

## 1. Kubernetes Cluster and Nodes

**Cluster:** Cluster multiple machines ka group hota hai jo Kubernetes applications ko run aur manage karta hai.

Kubernetes Cluster ke do main parts hote hain:

- **Master Node (Control Plane):** Kubernetes ka brain, jo cluster ko manage karta hai.
- **Worker Node (Data Plane):** Jahan application ke Pods aur Containers run hote hain.

Ek cluster mein multiple worker nodes ho sakte hain.

---

## 2. Kubernetes API Server

API Server Kubernetes ka **front door** hota hai.

- Client ki requests receive karta hai.
- Requests ko validate karta hai.
- Authentication aur permissions check karta hai.
- Requests ko Kubernetes ke doosre components tak pahunchata hai.
- Cluster ke andar communication API Server ke through hota hai.

Example commands:

```bash
kubectl get pods
kubectl get nodes
