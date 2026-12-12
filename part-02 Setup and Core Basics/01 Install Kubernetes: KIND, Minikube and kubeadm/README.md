# Kubernetes Installation Options

Is folder mein Kubernetes install karne ke 3 different approaches diye gaye hain. Har subfolder ka apna README aur installation scripts hain.

## 1. KIND Installation (`1-kind-installation`)

- **Purpose:** KIND ka use karke local Kubernetes cluster create karna.
- **Kab use karein:** Jab tum Ubuntu par development ya learning ke liye ek lightweight local Kubernetes cluster chahte ho.
- **Is folder mein kya available hai:**
  - `Readme.md`: Installation documentation aur commands ki explanation.
  - `install.sh`: Script jisme README wali exactly same commands hain.
- **Iska use kyun karein:** KIND Kubernetes nodes ko Docker containers ke form mein run karta hai. Isliye bina VMs create kiye testing karna simple aur fast hota hai.

## 2. Minikube Installation (`2-minikube-installation`)

- **Purpose:** Minikube aur Docker driver ka use karke local Kubernetes cluster create karna.
- **Kab use karein:** Jab tum Minikube ko prefer karte ho ya ek aur common local Kubernetes option ke through cluster start karna chahte ho.
- **Is folder mein kya available hai:**
  - `Readme.md`: Docker, kubectl aur Minikube ki installation documentation.
  - `install.sh`: README par based script, jisme wahi commands use ki gayi hain.
- **Iska use kyun karein:** Minikube local development ke liye useful hai aur simple Docker-based setup ke through multi-node clusters support karta hai.

## 3. kubeadm Installation (`3-kubeadm-installation`)

- **Purpose:** kubeadm ka use karke Kubernetes cluster setup karna, jo cloud ya VM-based clusters ke liye design kiya gaya hai.
- **Kab use karein:** Jab tum AWS EC2 ya similar environments par comparatively realistic Kubernetes cluster setup karna chahte ho.
- **Is folder mein kya available hai:**
  - `README.md`: kubeadm cluster creation, AWS instance setup aur verification ki detailed guide.
  - `docker-install.sh`: Docker aur container runtime dependencies install karta hai, phir node ko kubeadm ke liye configure karta hai.
  - `master-node-setup.sh`: Control plane node ko prepare aur initialize karta hai.
  - `worker-node-setup.sh`: Worker nodes ko cluster join karne ke liye prepare karta hai.
- **Iska use kyun karein:** kubeadm tumhe production-like multi-node cluster ka experience deta hai. Ye cluster operations aur real deployments seekhne ke liye appropriate hai.
- **Important Port:** Kubernetes API server ka port `6443` master aur worker nodes ke beech accessible hona chahiye.

## Which Folder Should You Choose?

- Quick local experiments aur demos ke liye `1-kind-installation` use karo.
- Agar tum Minikube prefer karte ho ya local Docker-driven cluster ka alternative chahte ho, toh `2-minikube-installation` use karo.
- Jab tumhe VMs ya cloud instances par real cluster setup karna ho aur kubeadm workflows practice karne hon, toh `3-kubeadm-installation` use karo.

---

## 📝 Additional Notes

- **Switching Clusters:** Agar tum ek se zyada installation options try karte ho, toh har cluster ka apna Kubernetes context hota hai.

  Available contexts ki list dekhne ke liye:

  ```bash
  kubectl config get-contexts
  ```

  Kisi specific context par switch karne ke liye:

  ```bash
  kubectl config use-context <name>
  ```

- **Check Versions:** `kubectl version` command client aur server dono ki versions show karta hai.

  Kubernetes API server ke minor version se `kubectl` ek minor version ke andar supported hota hai.

  ```bash
  kubectl version
  ```

## 📖 Official Documentation

Kubernetes ke baare mein aur detail mein seekhne ke liye official documentation refer karo:

- [Install tools](https://kubernetes.io/docs/tasks/tools/)
- [Production environment and cluster setup options](https://kubernetes.io/docs/setup/production-environment/)
- [Organize cluster access with kubeconfig](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/)
