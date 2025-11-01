##  1. Kubernetes Logging Layers

In a Kubernetes cluster, logs come from **three main layers**:

| Layer                        | What It Covers                           | Examples                                                    |
| ---------------------------- | ---------------------------------------- | ----------------------------------------------------------- |
| **Cluster / Infrastructure** | Node OS, kubelet, network, etc.          | `kubelet`, `containerd`, `kube-proxy`, `systemd`, `CNI`     |
| **Control Plane**            | Kubernetes API and management components | `kube-apiserver`, `etcd`, `controller-manager`, `scheduler` |
| **Application (Workloads)**  | Pods and containers                      | App logs from your deployments, jobs, daemons               |

Each has different log sources and collection strategies.

---

##  2. Logs to Collect (by Category)

### 🔹 **A. Application Logs**

**Purpose:** Debugging app-level issues, performance, business events.

Collect:

* `stdout` and `stderr` from all pods.
* Application-generated logs (e.g. frameworks writing to `/var/log` or mounted volume).
* HTTP access logs, error logs (Nginx, Apache, etc.).
* Custom structured logs (JSON preferred).

How:

* Kubernetes writes container logs to:

  ```
  /var/log/containers/<pod>_<namespace>_<container>-<container_id>.log
  ```
* A log agent (like **Fluent Bit**, **Filebeat**, or **Promtail**) reads those.

---

### 🔹 **B. Node & System Logs**

**Purpose:** Diagnose node-level and OS problems.

Collect:

* `/var/log/syslog` or `/var/log/messages` (system-wide events).
* `/var/log/dmesg` (kernel logs).
* `/var/log/journal/` (if systemd journald is used).
* Network or disk error logs.

These are critical for investigating node crashes, network failures, etc.

---

### 🔹 **C. Kubelet & Container Runtime Logs**

**Purpose:** Understand container lifecycle and runtime issues.

Collect:

* `/var/log/kubelet.log` → pod scheduling, health check failures.
* `/var/log/containerd.log` or `/var/log/docker.log` → container start/stop, image pulls.
* `/var/log/kube-proxy.log` → networking and service routing.

---

### 🔹 **D. Control Plane Logs**

**Purpose:** Kubernetes API and controller troubleshooting.

If you manage the control plane (e.g. self-hosted cluster):

* `/var/log/kube-apiserver.log`
* `/var/log/kube-controller-manager.log`
* `/var/log/kube-scheduler.log`
* `/var/log/etcd.log`

If using managed Kubernetes (like GKE/EKS/AKS), these are usually sent automatically to the provider’s logging system:

* GCP → Cloud Logging
* AWS → CloudWatch
* Azure → Monitor Logs

---

### 🔹 **E. Network & Ingress Logs**

**Purpose:** Debug routing, traffic, and security issues.

Collect:

* **Ingress controller logs** (e.g. NGINX, Traefik, Envoy):

  * Access logs, error logs.
* **Service mesh logs** (if using Istio, Linkerd, etc.):

  * Sidecar proxy logs (Envoy access, telemetry).
* **CNI plugin logs** (Calico, Cilium, Flannel):

  * Network policy enforcement, IP assignment, routing.

---

### 🔹 **F. Audit Logs**

**Purpose:** Security and compliance — track “who did what.”

Collect:

* **Kubernetes API audit logs** (every request to API server).
* **RBAC authorization logs**.
* Cloud provider IAM or control plane audit logs.

Typical uses:

* Detect unauthorized access.
* Track admin actions (e.g., `kubectl delete pod`).

---

### 🔹 **G. Application-Specific Custom Logs**

**Purpose:** Deep observability for business or domain logic.

Examples:

* Payment processing logs.
* Request correlation (trace IDs).
* Job processing outcomes.

These should include metadata like:

* `namespace`, `pod`, `container`, `request_id`, `user_id`.

---

##  3. Centralized Log Collection Flow

Typical flow in Kubernetes:

```
[Application Containers] 
      │
      ▼
[stdout / /var/log/containers]
      │
      ▼
[Fluent Bit / Filebeat / Promtail (DaemonSet)]
      │
      ▼
[Log Aggregator: Elasticsearch / Loki / CloudWatch / Stackdriver]
      │
      ▼
[Visualization: Kibana / Grafana / Cloud Console]
```

---

##  4. Recommended Minimal Log Collection Set

For most production clusters, collect at least:

| Source                 | Component              | Importance |
| ---------------------- | ---------------------- | ---------- |
| Pod logs               | Application containers | ⭐⭐⭐⭐       |
| Kubelet logs           | Node agent             | ⭐⭐⭐        |
| Container runtime logs | containerd / CRI       | ⭐⭐⭐        |
| Node system logs       | syslog, journald       | ⭐⭐⭐        |
| Ingress logs           | Nginx, Envoy           | ⭐⭐         |
| Audit logs             | API server             | ⭐⭐⭐⭐       |

Optional but valuable:

* Controller-manager, scheduler, etcd (if self-managed cluster).
* CNI plugin logs (for network debugging).

---

##  5. Example: Fluent Bit Configuration Targets

You can configure Fluent Bit DaemonSet with inputs and outputs like:

```ini
[INPUT]
    Name tail
    Path /var/log/containers/*.log
    Parser docker
    Tag kube.*

[INPUT]
    Name systemd
    Systemd_Filter _SYSTEMD_UNIT=kubelet.service
    Tag systemd.kubelet

[OUTPUT]
    Name loki
    Match kube.*
    Host loki.svc.cluster.local
    Port 3100
    Labels {job="kubernetes", cluster="prod"}
```

