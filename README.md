# eck-gitops-infra

## Local Kubernetes GitOps Sandbox (ECK + ArgoCD + Terraform)

A local GitOps sandbox that runs Elasticsearch on a single-node **Minikube** cluster, using **Terraform**, **ArgoCD**, and **Elastic Cloud on Kubernetes (ECK)**.

It shows a common platform pattern: Terraform installs the platform tools once (push-based), and from then on ArgoCD keeps what runs in the cluster in sync with Git (pull-based).

---

## 🏗️ Architecture Design

**Bootstrap: one-off, push-based**

```mermaid
flowchart TB
    dev(["Developer"])
    tf["Terraform<br/><code>terraform-bootstrap/main.tf</code>"]

    subgraph mk["Minikube cluster"]
        subgraph ns_argo["namespace: argocd"]
            argocd["ArgoCD"]
            app["Application<br/><i>elasticstack-platform</i>"]
        end
        subgraph ns_elastic["namespace: elastic-system"]
            eck["ECK operator"]
        end
    end

    dev -- "① terraform apply" --> tf
    tf -- "helm install" --> argocd
    tf -- "helm install" --> eck
    dev -- "② kubectl apply<br/>root-application.yaml" --> app
```

**Steady state: two continuous reconciliation loops**

```mermaid
flowchart TB
    dev(["Developer"])
    git[("GitHub repo<br/><code>apps/elasticsearch/cluster.yaml</code>")]

    subgraph loop1["Loop 1 · ArgoCD: Git → resource"]
        argocd["ArgoCD"]
        es["Elasticsearch resource<br/><i>internal-search</i>"]
    end

    subgraph loop2["Loop 2 · ECK: resource → workloads"]
        eck["ECK operator"]
        res["StatefulSet · Pod<br/>Services · Secrets · PVC"]
    end

    dev -- "git push" --> git
    git -- "pulled every ~3 min" --> argocd
    argocd == "applies & self-heals" ==> es
    es -- "watched by" --> eck
    eck == "creates & self-heals" ==> res

    style loop1 stroke:#e8590c,stroke-width:2px
    style loop2 stroke:#1971c2,stroke-width:2px
```

**How to read the diagrams**

* **Bootstrap** runs once. Terraform pushes ArgoCD and the ECK operator into the cluster with Helm, then you register the root Application with `kubectl apply`. After that, you never run Terraform or `kubectl apply` again for day-to-day changes.
* **Steady state** runs continuously, and every change goes through Git. Thick arrows are reconciliation: the controller compares live state with desired state and corrects any difference.
* **Loop 1 (orange): ArgoCD** keeps the `Elasticsearch` resource in line with Git. It polls the repository about every 3 minutes (there are no webhooks on a local cluster), so a `git push` can take a few minutes to show up.
* **Loop 2 (blue): the ECK operator** keeps the StatefulSet, Pod, Services, Secrets and volume in line with the `Elasticsearch` resource. ArgoCD doesn't manage these objects; ECK does.
* The *Drift Detection* section below has one exercise for each loop.

### 1. Bootstrap with Terraform

Terraform connects to Minikube through your local kubeconfig (the `minikube` context) and installs two components from their official Helm charts:

* **ArgoCD**, in the `argocd` namespace
* **The ECK operator**, in the `elastic-system` namespace

That's all Terraform does. It doesn't deploy Elasticsearch; ArgoCD and ECK take over from here.

### 2. Continuous Delivery with ArgoCD and ECK

The root Application (`root-application.yaml`) tells ArgoCD which repository and folder to watch: `apps/elasticsearch` in your fork. ArgoCD applies whatever it finds there to the cluster, which here is a single `Elasticsearch` resource.

The ECK operator watches for `Elasticsearch` resources and turns each one into a running cluster: a StatefulSet, its Pod, Services, Secrets and a data volume.

To change the cluster, for example to upgrade the Elasticsearch version, edit `apps/elasticsearch/cluster.yaml` and push. ArgoCD applies the change and ECK rolls it out. Manual `kubectl` changes get undone: ArgoCD restores the `Elasticsearch` resource, and ECK restores the objects it created.

---

## 📁 Repository Structure

```text
.
├── README.md                     # This file
├── LICENSE
├── root-application.yaml         # ArgoCD root Application (applied once with kubectl)
├── terraform-bootstrap/
│   └── main.tf                   # Installs ArgoCD and the ECK operator
└── apps/
    └── elasticsearch/
        └── cluster.yaml          # The Elasticsearch cluster (watched by ArgoCD)
```

---

## 💻 Configuration Files

Each file is short, so open it for the full contents. Here's what each one does and the lines worth noticing.

### 1. [`terraform-bootstrap/main.tf`](terraform-bootstrap/main.tf): the bootstrap

* Configures the `kubernetes` and `helm` providers to use the `minikube` context from `~/.kube/config`.
* Creates the `elastic-system` namespace and installs the `eck-operator` Helm chart into it.
* Installs the `argo-cd` Helm chart into the `argocd` namespace (`create_namespace = true`).
* Pins both chart versions (`eck-operator` 3.4.1, `argo-cd` 9.7.0), so every install gets the versions this sandbox was tested with. Upgrading the operator or ArgoCD is a deliberate change to these numbers.

Because ArgoCD tracks only `apps/elasticsearch`, the Terraform files can live in the same repository without ArgoCD trying to apply them.

### 2. [`root-application.yaml`](root-application.yaml): what ArgoCD watches

```yaml
# excerpt
metadata:
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  source:
    repoURL: 'https://github.com/YOUR_USERNAME/eck-gitops-infra.git'
    targetRevision: HEAD
    path: 'apps/elasticsearch'
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

* `repoURL`, `targetRevision` and `path`: watch the `apps/elasticsearch` folder on the default branch of your fork.
* `automated`: apply changes from Git without a manual sync.
* `selfHeal: true`: revert changes made directly in the cluster.
* `prune: true`: delete resources from the cluster when they're removed from Git.
* The finalizer: when the Application is deleted, delete the resources it manages too (used in Teardown below) [[1]](#references) [[4]](#references).
* ArgoCD doesn't track this file from Git: it only watches `apps/elasticsearch`. If you change `root-application.yaml`, run `kubectl apply -f root-application.yaml` again.

### 3. [`apps/elasticsearch/cluster.yaml`](apps/elasticsearch/cluster.yaml): the Elasticsearch cluster

```yaml
# excerpt
spec:
  version: 9.6.0
  nodeSets:
  - name: master-data
    count: 1
    config:
      node.roles: ["master", "data", "ingest"]
```

* `version`: change it and push to upgrade Elasticsearch through Git.
* `count: 1` with all three roles: a single node does everything, which is enough for a sandbox.
* Memory request and limit are both `2Gi`, for predictable scheduling. Elasticsearch sizes its JVM heap automatically from the container's memory limit, so the file doesn't set `ES_JAVA_OPTS`.

---

## 📋 Prerequisites

* [Docker](https://docs.docker.com/get-docker/)
* [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/), within one minor version of the cluster's Kubernetes version (or use `minikube kubectl --`)
* [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
* About 8 GB of host RAM (Minikube itself is given 5.5 GB)
* A GitHub account (to fork this repository)

### Tested With

Last tested in December 2026 with:

| Component | Version |
|---|---|
| Host OS | Debian 12 |
| Docker | 29.10.2 |
| Minikube | 1.38.1 (Docker driver) |
| Kubernetes | 1.35.1 |
| Terraform | 1.16.1 |
| Terraform providers | `hashicorp/helm` 2.17.0, `hashicorp/kubernetes` 2.38.0 |
| Argo CD | 3.4.4 (Helm chart `argo-cd` 9.7.0) |
| ECK operator | 3.4.1 (Helm chart `eck-operator` 3.4.1) |
| Elasticsearch | 9.6.0 |

The Helm charts, Terraform providers and Elasticsearch version are pinned in `main.tf`, `.terraform.lock.hcl` and `cluster.yaml`, so you get these exact versions. Docker, Minikube, Kubernetes and Terraform come from your machine; newer versions will most likely work too.

---

## 🚀 Getting Started

### Step 0: Fork This Repository

ArgoCD pulls the desired state from Git, so you need a copy of this repository that you can push to. Fork it on GitHub, clone your fork, and set `repoURL` in `root-application.yaml` to your fork's URL:

```yaml
    repoURL: 'https://github.com/YOUR_USERNAME/eck-gitops-infra.git'
```

Commit and push that change before continuing.

### Step 1: Raise `vm.max_map_count`

Elasticsearch uses memory-mapped files extensively and requires `vm.max_map_count` to be at least `262144`. On Linux with the Docker driver, Minikube shares the host kernel, so set it on the host:

```bash
sudo sysctl -w vm.max_map_count=262144
```

On macOS or Windows, Minikube runs inside a VM, so set it inside the Minikube node instead (after Step 2):

```bash
minikube ssh -- sudo sysctl -w vm.max_map_count=262144
```

Either way, the setting does not persist across reboots.

### Step 2: Start Minikube

Launch the local cluster with enough CPU and memory for ArgoCD, ECK and one Elasticsearch node:

```bash
minikube start --cpus=3 --memory=5632 --driver=docker
```

### Step 3: Run the Infrastructure Bootstrap

Navigate into the bootstrap directory, initialize the providers, and apply the configuration:

```bash
cd terraform-bootstrap/
terraform init
terraform apply -auto-approve
```

### Step 4: Register the Root Application

With the operators running, register the root Application with ArgoCD:

```bash
cd ..
kubectl apply -f root-application.yaml
```

You may see this warning:

```text
Warning: metadata.finalizers: "resources-finalizer.argocd.argoproj.io": prefer a domain-qualified finalizer name including a path (/) to avoid accidental conflicts with other finalizer writers
```

It's harmless. Since Kubernetes 1.29, the API server warns about finalizer names that contain dots but no `/`, but it still accepts them [[2]](#references) [[3]](#references). The name itself is the standard one from Argo CD's documentation [[1]](#references).

### Step 5: Open the ArgoCD UI

Fetch the generated ArgoCD admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Port-forward the ArgoCD UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` in your browser, log in as `admin`, and watch the `elasticstack-platform` Application sync.

---

## 📊 Verification: Checking Cluster & Node Health

Once the cluster has reconciled, you can check the health of the Elasticsearch node through the Kubernetes custom resource or through the Elasticsearch HTTP API.

### Method 1: The Fast Kubernetes Check

The ECK Operator reports the cluster's health in the `Elasticsearch` resource's status. View it with:

```bash
kubectl get elasticsearch -n elastic-system
```

* **Expected Output:** The `HEALTH` column should read `green` (or `yellow`, see the note below), with `NODES` at `1`.

### Method 2: Querying the Elasticsearch HTTP API

For more detail, query the `/_cluster/health` API directly from your host terminal.

#### 1. Port-forward Elasticsearch

Expose the cluster's HTTPS service on your local host (keep this running):

```bash
kubectl port-forward svc/internal-search-es-http -n elastic-system 9200:9200
```

#### 2. Get the `elastic` User's Password

In a separate terminal window, read the password ECK generated for the `elastic` user:

```bash
PASSWORD=$(kubectl get secret internal-search-es-elastic-user -n elastic-system -o jsonpath="{.data.elastic}" | base64 -d)
```

#### 3. Query Cluster Health

Run a `curl` request against the forwarded port. The `-k` flag tells curl to skip verification of the operator's self-signed TLS certificate:

```bash
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/health?pretty"
```

#### Expected Output

A fresh cluster is usually `green`. The output below is from the tested setup after creating one index, `demo`, so the cluster is `yellow`:

```json
{
  "cluster_name": "internal-search",
  "status": "yellow",
  "timed_out": false,
  "number_of_nodes": 1,
  "number_of_data_nodes": 1,
  "active_primary_shards": 6,
  "active_shards": 6,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 1,
  "unassigned_primary_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 85.71428571428571
}
```

Why `yellow`: the `demo` index has 1 primary shard and, by default, 1 replica. Elasticsearch never places a replica on the same node as its primary, and there is only one node, so the replica stays unassigned. All primaries are active (`"unassigned_primary_shards": 0`); only that one replica is unassigned (`"unassigned_shards": 1`), so the data is fully available. On a single-node sandbox, this is expected.

To see it yourself, create the index, check health, then delete it to go back to `green`:

```bash
curl -k -u "elastic:$PASSWORD" -X PUT "https://localhost:9200/demo"
curl -k -u "elastic:$PASSWORD" "https://localhost:9200/_cluster/health?pretty"
curl -k -u "elastic:$PASSWORD" -X DELETE "https://localhost:9200/demo"
```

---

## 🛡️ Drift Detection: Two Reconciliation Loops

This setup has two independent control loops, and each one heals a different layer:

* **ArgoCD** keeps the cluster in line with Git: it owns the `Elasticsearch` resource declared in `apps/elasticsearch/cluster.yaml`.
* **The ECK operator** keeps the cluster in line with that `Elasticsearch` resource: it owns the Pods, Services, Secrets and StatefulSets it creates from it.

### Exercise A: ArgoCD Restores What Git Declares

In one terminal, watch the `Elasticsearch` resource:

```bash
kubectl get elasticsearch -n elastic-system -w
```

In another, delete it:

```bash
kubectl delete elasticsearch internal-search -n elastic-system
```

ArgoCD sees that the live state no longer matches Git and, because `selfHeal: true` is set, recreates the resource. ECK then builds a new Elasticsearch node from it. In the ArgoCD UI, the Application briefly shows `OutOfSync` before returning to `Synced`.

*(This also deletes the node's data volume, which is fine for a sandbox.)*

### Exercise B: ECK Restores What the Resource Implies

Watch the Services:

```bash
kubectl get svc -n elastic-system -w
```

Delete the HTTP Service:

```bash
kubectl delete service internal-search-es-http -n elastic-system
```

ArgoCD does not manage this Service, so it is not involved. The ECK operator notices the Service is missing and recreates it within seconds.

---

## 🛑 Teardown

You can pause the sandbox and pick up where you left off, or delete everything.

### Option A: Pause (Keeps Your Data)

Stop Minikube to free up CPU and memory. Your Elasticsearch data and ArgoCD state are kept:

```bash
minikube stop
```

To resume, run `minikube start`. You don't need to run Terraform or `kubectl apply` again: the data volume is still there, and ArgoCD and ECK bring everything back to a healthy state within a few minutes.

### Option B: Delete Everything

This removes all resources, Helm releases, data volumes and namespaces. Run the steps in this order: ArgoCD has to be running to process the Application's finalizer, and the ECK operator has to be running to remove the data volume. If Terraform removed them first, the Application and its namespaces could get stuck while deleting.

#### 1. Delete the Root Application

Thanks to its `resources-finalizer.argocd.argoproj.io` finalizer, ArgoCD deletes the Elasticsearch cluster it manages, and Kubernetes and ECK then remove its Pods and data volume:

```bash
kubectl delete -f root-application.yaml
```

#### 2. Remove ArgoCD and the ECK Operator

From the bootstrap directory, let Terraform remove ArgoCD, the ECK operator and their namespaces:

```bash
cd terraform-bootstrap/
terraform destroy -auto-approve
```

#### 3. Delete the Minikube Cluster

Delete the Minikube cluster and anything left in it:

```bash
minikube delete
```

---

<a id="references"></a>
## 📚 References

1. Argo CD documentation, [App Deletion](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/): the `resources-finalizer.argocd.argoproj.io` finalizer and cascading deletion.
2. Kubernetes pull request [#119508, "validate crd finalizer name"](https://github.com/kubernetes/kubernetes/pull/119508) (v1.29): introduced the finalizer-name warning. A maintainer confirms in the discussion: *"this is only a warning, nothing previously accepted is being rejected"*.
3. Kubernetes issue [#127287](https://github.com/kubernetes/kubernetes/issues/127287): describes when the warning is triggered (a finalizer name with dots but no `/`) and led to the current wording.
4. Kubernetes documentation, [Finalizers](https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/): what finalizers are and how they control deletion.
