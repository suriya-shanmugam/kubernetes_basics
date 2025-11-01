
## **1. Cluster Info & Context**

| Command                          | Purpose                                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------------------- |
| `kubectl cluster-info`           | Shows cluster master and service endpoints. Useful to verify cluster access.                 |
| `kubectl config get-contexts`    | Lists available contexts (clusters + user combos). Helps if you work with multiple clusters. |
| `kubectl config current-context` | Shows which cluster/context you are currently using.                                         |

---

## **2. Viewing Resources**

| Command                                         | Purpose                                                                    |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| `kubectl get nodes`                             | Lists all nodes in the cluster and their status.                           |
| `kubectl get pods`                              | Lists all pods in the current namespace (default if not specified).        |
| `kubectl get pods -o wide`                      | Shows more details like node, IP, and container images.                    |
| `kubectl get services`                          | Lists services in the cluster.                                             |
| `kubectl get deployments`                       | Lists all deployments.                                                     |
| `kubectl describe pod <pod-name>`               | Gives detailed info about a specific pod (events, container info, status). |
| `kubectl describe deployment <deployment-name>` | Detailed info about a deployment.                                          |

---

## **3. Creating/Updating Resources**

| Command                                               | Purpose                                                    |
| ----------------------------------------------------- | ---------------------------------------------------------- |
| `kubectl apply -f <file>.yaml`                        | Create or update resources from a YAML file (declarative). |
| `kubectl create -f <file>.yaml`                       | Creates resources from YAML (fails if they already exist). |
| `kubectl delete -f <file>.yaml`                       | Deletes resources defined in a YAML file.                  |
| `kubectl scale deployment <name> --replicas=<number>` | Change the number of replicas for a deployment.            |

---

## **4. Logs & Debugging**

| Command                                    | Purpose                                                                  |
| ------------------------------------------ | ------------------------------------------------------------------------ |
| `kubectl logs <pod-name>`                  | Shows logs from a pod’s container (default first container if multiple). |
| `kubectl logs -f <pod-name>`               | Follow logs in real-time (like `tail -f`).                               |
| `kubectl exec -it <pod-name> -- /bin/bash` | Open an interactive shell inside a pod. Very useful for debugging.       |
| `kubectl top pod`                          | Shows resource usage (CPU, memory) per pod (requires metrics server).    |
| `kubectl describe pod <pod-name>`          | Shows detailed events and status, helpful for debugging pod failures.    |

---

## **5. Namespaces**

| Command                                                        | Purpose                                       |
| -------------------------------------------------------------- | --------------------------------------------- |
| `kubectl get namespaces`                                       | Lists all namespaces.                         |
| `kubectl get pods -n <namespace>`                              | Lists pods in a specific namespace.           |
| `kubectl config set-context --current --namespace=<namespace>` | Sets a default namespace for future commands. |

---

## **6. Miscellaneous Useful Commands**

| Command                                                   | Purpose                                                                     |
| --------------------------------------------------------- | --------------------------------------------------------------------------- |
| `kubectl apply -k <directory>`                            | Apply resources from a kustomize directory.                                 |
| `kubectl explain <resource>`                              | Shows documentation about any resource, e.g., `kubectl explain deployment`. |
| `kubectl port-forward <pod-name> <local-port>:<pod-port>` | Forward local port to a pod port (useful for testing).                      |
| `kubectl get all`                                         | Shows all resources (pods, services, deployments) in the current namespace. |

----
