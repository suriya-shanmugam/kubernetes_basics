### 1\. Kubernetes Log Types & Organization (The "What" and "Where")

A Kubernetes cluster has three main categories of logs, and they live in different places.

#### 🌎 1. Application Logs (Container Logs)

These are the logs your own applications write. 99% of your debugging will be here.

  * **Source:** Any text your application's process writes to **`stdout` (standard output) or `stderr` (standard error)**.

  * **Organization (The Magic):** You don't write to a file. The container runtime (like `containerd` or `docker`) captures these `stdout`/`stderr` streams. The `kubelet` (the agent on every node) then takes these streams and writes them to a specific place on the node's filesystem:

    `/var/log/pods/<namespace>_<pod_name>_<pod_uid>/<container_name>/0.log`

    It also creates friendlier symlinks in `/var/log/containers/` that point to these files. This is the **key takeaway**: every container's log stream becomes a plain text file on the node it's running on, neatly organized by `namespace` and `pod`.

#### 🖥️ 2. Node Service Logs

These are the logs from the services that make Kubernetes *work* on a given node.

  * **Source:** The **`kubelet`** itself and the **container runtime** (e.g., `containerd`).
  * **Organization:** On modern Linux systems, these don't write to files. They log to **`journald`** (the systemd journal). This is a binary log database on the node, which you can query with `journalctl`.

#### 🏛️ 3. Control Plane Logs

These are the "brain" of your cluster.

  * **Source:** `api-server`, `etcd`, `scheduler`, and `controller-manager`.
  * **Organization:** This depends on your setup.
      * **On Minikube:** They are just pods running in the `kube-system` namespace\! This means they are treated just like "Application Logs" and their logs are also in `/var/log/pods/...`.
      * **On a Managed Cluster (GKE, EKS):** These are hidden from you and managed by your cloud provider.
      * **On a Self-Hosted Cluster:** They are usually static pods or `journald` services running only on the master nodes.

-----

### 2\. The Agent's Process (The "How" of Filtering)

Now, let's follow the data. Our Promtail agent runs as a **`DaemonSet`**, meaning one Promtail pod is on *every node*. This pod has special permissions to mount and read the host node's log directories.

Here is its step-by-step process:

**1. Discover:** Promtail's config has a `kubernetes_sd_configs` (Service Discovery) section. This tells it to watch the Kubernetes API. It gets a list of every pod running on the *same node* it is.

**2. Attach Metadata:** For each pod it discovers, it doesn't just see the log file. It also gets all the pod's metadata from the API. It internally creates a list of "meta labels" for each log file, such as:

  * `__meta_kubernetes_namespace`
  * `__meta_kubernetes_pod_name`
  * `__meta_kubernetes_pod_label_app`
  * `__meta_kubernetes_pod_annotation_...`
  * `__path__` (the full path to the log file, e.g., `/var/log/pods/.../0.log`)

**3. Filter (Method 1): Stream Filtering with `relabel_configs`**
This is the **most important and cheapest** way to filter. It happens *before* Promtail even opens the log file.

  * **Analogy:** This is the **"Bouncer at the Club Door"**.
  * **How it works:** It runs a set of rules (`relabel_configs`) against the metadata labels from Step 2. You can write rules to `drop` or `keep` a log stream *based on those labels*.
  * **Use Case:** "I **never** want to ingest logs from any pod in the `kube-public` namespace."
  * **Example Config:**
    ```yaml
    relabel_configs:
    - source_labels: ['__meta_kubernetes_namespace']
      regex: 'kube-public|dev-test'
      action: drop
    ```
    This rule looks at the `__meta_kubernetes_namespace` label. If it matches `kube-public` or `dev-test`, Promtail `drops` it and **never even opens the file**. This is extremely efficient.

**4. Filter (Method 2): Line Filtering with `pipeline_stages`**
This happens *after* Promtail decides to `keep` a stream and starts reading the file. It processes the logs line-by-line.

  * **Analogy:** This is the **"Editor Redacting a Document"**.
  * **How it works:** It runs the *content* of each log line through a series of stages. You can parse JSON, extract new labels with regex, and, most importantly, `drop` the line.
  * **Use Case:** "I want logs from my `payment-api` pod, but it's spamming me with `/healthz` checks. I want to drop *only* those lines."
  * **Example Config:**
    ```yaml
    pipeline_stages:
    - match:
        selector: '{job="my-app/payment-api"}' # Only apply this rule to this job
        stages:
        - regex:
            expression: '.*GET /healthz.*'
        - action: drop
    ```
    This rule only looks at lines from `payment-api`. If a line's content matches the regex `.*GET /healthz.*`, it is dropped. The *rest* of the logs from that pod are kept and sent.

**5. Format & Push:**
For every line that survives the filters, Promtail attaches the final, cleaned-up labels (e.g., `namespace="loki"`, `pod="loki-0"`) and batches them into compressed "chunks." It then HTTP POSTs these chunks to the Loki Distributor (our `loki-gateway`).

### Summary: Your Filtering Toolkit

| Method | `relabel_configs` (Stream Filtering) | `pipeline_stages` (Line Filtering) |
| :--- | :--- | :--- |
| **Analogy** | The Bouncer | The Editor |
| **When?** | Before opening the log file | As each log line is read |
| **What it acts on?** | Metadata labels (namespace, pod, etc.) | The text *content* of the log line |
| **Use Case?** | "Don't log *anything* from this namespace." | "Don't log *this specific message* from this pod." |
| **Efficiency** | **Extremely High** (Saves I/O and CPU) | **Medium** (Saves storage, but still costs I/O/CPU to read and check the line) |

As an SRE, you always want to use `relabel_configs` (Method 1) first. Only use `pipeline_stages` (Method 2) for the fine-grained filtering that `relabel_configs` can't handle.

