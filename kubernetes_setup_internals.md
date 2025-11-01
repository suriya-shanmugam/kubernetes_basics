
##  PHASE 1: System Preparation (Before Kubernetes Starts)

### 🧰 Components Installed

On every node (control-plane and worker), the following are installed:

* **kubelet** → Node agent (systemd service)
* **kubeadm** → Cluster bootstrap tool (if using kubeadm)
* **kubectl** → CLI for control plane access
* **Container runtime** → `containerd`, `CRI-O`, etc.
* **kube-proxy image** (pulled later by control plane)

> 🧠 Note: The kubelet and container runtime are **not** pods yet — they are OS-level services.

---

##  PHASE 2: Control Plane Initialization (`kubeadm init`)

Run on the **control-plane node**.

1. **Container runtime** starts first
   → Provides the container environment (images, namespaces, etc.)

2. **kubelet service starts (systemd)**

   * It begins running in "standalone" mode (not yet connected to API server).
   * It watches `/etc/kubernetes/manifests` — but that folder is initially empty.

3. **kubeadm init** is executed

   * Generates certificates and keys.
   * Writes static pod manifests into `/etc/kubernetes/manifests/`.

   Those static pods are:

   * `kube-apiserver.yaml`
   * `kube-controller-manager.yaml`
   * `kube-scheduler.yaml`
   * `etcd.yaml`

4. **kubelet detects these manifests**

   * Because kubelet always monitors `/etc/kubernetes/manifests`, it starts these as **static pods** immediately using the container runtime.

5. **Static Pods Launch Order**

   * 🗄️ **etcd** → starts first (the database)
   * 🔑 **kube-apiserver** → starts next, connects to etcd
   * ⚙️ **kube-controller-manager** and **kube-scheduler** → start after API server is up

6. Once these are running:

   * The control plane is *now functional*.
   * Kubelet on this node registers itself via the API server (cluster join completed automatically for control-plane node).

---

##  PHASE 3: Control Plane Add-ons Start

Once the control plane is up, Kubernetes schedules **core add-on pods**, usually in `kube-system` namespace:

| Component          | Role                                       | How It Runs                          |
| ------------------ | ------------------------------------------ | ------------------------------------ |
| **kube-proxy**     | Implements Services and cluster networking | As a DaemonSet (pod on each node)    |
| **CoreDNS**        | Handles DNS resolution inside the cluster  | As a Deployment (usually 2 replicas) |
| **metrics-server** | (Optional) Collects metrics for HPA        | As a Deployment                      |

> These pods are created by the control plane itself and scheduled like any user workload.

At this point:

* Control plane pods (static) are running.
* Core add-ons (dynamic pods) are scheduled.

---

##  PHASE 4: Worker Node Join (`kubeadm join`)

When you add a worker node:

1. **Container runtime** starts (systemd).
2. **kubelet service** starts (systemd).

   * It runs in a waiting state until it can connect to the API server.
3. Run `kubeadm join <control-plane-endpoint> --token ...`

   * This command configures kubelet and node certificates.
   * Node registers itself to the API server.
4. API server acknowledges node → Controller Manager marks it `Ready`.
5. The **kube-proxy DaemonSet** automatically schedules on the node.
6. (If network CNI installed) a **CNI pod** (e.g., `calico-node`, `flannel`) is also scheduled.
7. The node is now ready to run user workloads (Pods).

---

##  PHASE 5: Cluster Steady State

Now you have:

* Control Plane (on master node(s)):

  * **etcd**, **kube-apiserver**, **kube-controller-manager**, **kube-scheduler** (as static pods managed by kubelet)
* Every Node (control plane + worker):

  * **kubelet** (system process)
  * **container runtime** (system process)
  * **kube-proxy** (pod)
  * **CNI plugin pods** (network agent pods)

When you deploy an application (e.g., Deployment or StatefulSet):

* API server accepts the PodSpec.
* Scheduler decides a node.
* Kubelet on that node creates the pod using the container runtime.
* kube-proxy and CNI update routing.

---

##  Life Cycle Summary (Order of Events)

| Phase | Component               | How it starts   | Description               |
| ----- | ----------------------- | --------------- | ------------------------- |
| 1     | Container runtime       | systemd         | Foundation for containers |
| 2     | Kubelet                 | systemd         | Node agent                |
| 3     | etcd                    | Static pod      | Cluster database          |
| 4     | kube-apiserver          | Static pod      | Control plane API         |
| 5     | kube-controller-manager | Static pod      | Cluster controllers       |
| 6     | kube-scheduler          | Static pod      | Schedules pods            |
| 7     | CNI plugin              | Pod (DaemonSet) | Cluster networking        |
| 8     | kube-proxy              | Pod (DaemonSet) | Service routing           |
| 9     | CoreDNS                 | Deployment      | Cluster DNS               |
| 10    | User workloads          | Pods            | Actual apps               |

---

## Visualization

```
Node (Control Plane)
 ├─ systemd:
 │   ├─ containerd
 │   └─ kubelet
 │
 ├─ Static Pods (managed by kubelet):
 │   ├─ etcd
 │   ├─ kube-apiserver
 │   ├─ kube-controller-manager
 │   └─ kube-scheduler
 │
 ├─ Dynamic Pods:
 │   ├─ kube-proxy (DaemonSet)
 │   ├─ CNI plugin (DaemonSet)
 │   ├─ CoreDNS (Deployment)
 │   └─ User pods
 │
 └─ API server ↔ etcd ↔ Controller manager ↔ Scheduler
```

---

 **Summary:**

> Kubernetes boots bottom-up:
> `systemd → container runtime → kubelet → static pods (control plane) → dynamic pods (networking, proxy, DNS) → user workloads.`
> Kubelet is the central node agent coordinating all these layers.


