# eck-gitops-infra

## Local Kubernetes GitOps Sandbox (ECK + ArgoCD + Terraform)

A local GitOps sandbox that runs Elasticsearch on a single-node **Minikube** cluster, using **Terraform**, **ArgoCD**, and **Elastic Cloud on Kubernetes (ECK)**.

This repository demonstrates the platform engineering pattern of separating initial infrastructure bootstrapping (Push-based IaC via Terraform) from continuous application lifecycle management (Pull-based GitOps via ArgoCD).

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
├── README.md                     # Comprehensive platform documentation
├── root-application.yaml         # ArgoCD root Application
├── terraform-bootstrap/
│   └── main.tf                   # Terraform infrastructure blueprint
└── apps/
    └── elasticsearch/
        └── cluster.yaml          # GitOps target Elasticsearch cluster manifest
```

---

## 💻 Configuration Blueprints

### 1. Terraform Infrastructure Provisioning (`terraform-bootstrap/main.tf`)

This file is maintained inside the `terraform-bootstrap/` directory of this repository.

Because ArgoCD tracks only `apps/elasticsearch`, the Terraform bootstrapping files can live in the same repository without interfering with the GitOps reconciliation loop.

```hcl
terraform {
  required_version = ">= 1.0.0"
  required_providers {
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.24"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.12"
    }
  }
}

provider "kubernetes" {
  config_path    = "~/.kube/config"
  config_context = "minikube"
}

provider "helm" {
  kubernetes {
    config_path    = "~/.kube/config"
    config_context = "minikube"
  }
}

# 1. Create dedicated namespace for Elastic workloads
resource "kubernetes_namespace" "elastic_system" {
  metadata {
    name = "elastic-system"
  }
}

# 2. Deploy the Elastic Cloud on Kubernetes (ECK) Operator
resource "helm_release" "eck_operator" {
  name       = "eck-operator"
  repository = "https://helm.elastic.co"
  chart      = "eck-operator"
  namespace  = kubernetes_namespace.elastic_system.metadata[0].name
}

# 3. Deploy ArgoCD via official Helm Chart (Standard Profile)
resource "helm_release" "argocd" {
  name             = "argocd"
  repository       = "https://argoproj.github.io/argo-helm"
  chart            = "argo-cd"
  namespace        = "argocd"
  create_namespace = true
}
```

### 2. ArgoCD Root Application Link (`root-application.yaml`)

Apply this file locally via `kubectl` to point ArgoCD at your repo.

The `resources-finalizer.argocd.argoproj.io` finalizer makes ArgoCD delete the resources it manages (the Elasticsearch cluster) when the Application itself is deleted. Without it, deleting the Application would leave Elasticsearch running.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: elasticstack-platform
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: 'https://github.com/YOUR_USERNAME/eck-gitops-infra.git' # Replace with your public GitHub URL
    targetRevision: HEAD
    path: 'apps/elasticsearch'
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: elastic-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### 3. GitOps Target Cluster Manifest (`apps/elasticsearch/cluster.yaml`)

Memory request and limit are equal for predictable scheduling; Elasticsearch sizes its JVM heap automatically from the container memory limit, so no explicit `ES_JAVA_OPTS` is needed.

```yaml
apiVersion: elasticsearch.k8s.elastic.co/v1
kind: Elasticsearch
metadata:
  name: internal-search
  namespace: elastic-system
spec:
  version: 9.0.0
  nodeSets:
  - name: master-data
    count: 1
    config:
      node.roles: ["master", "data", "ingest"]
    podTemplate:
      spec:
        containers:
        - name: elasticsearch
          resources:
            requests:
              memory: 2Gi
              cpu: "1"
            limits:
              memory: 2Gi
              cpu: "1.5"
```

---

## 📋 Prerequisites

* [Docker](https://docs.docker.com/get-docker/)
* [Minikube](https://minikube.sigs.k8s.io/docs/start/)
* [kubectl](https://kubernetes.io/docs/tasks/tools/)
* [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
* About 8 GB of host RAM (Minikube itself is given 5.5 GB)
* A GitHub account (to fork this repository)

---

## 🚀 Execution & Operational Steps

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

### Step 4: Hook Up the GitOps Automation Loop

With the operators running, register the root Application with ArgoCD:

```bash
cd ..
kubectl apply -f root-application.yaml
```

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

#### Expected output (trimmed):

```json
{
  "cluster_name" : "internal-search",
  "status" : "green",
  "timed_out" : false,
  "number_of_nodes" : 1,
  "number_of_data_nodes" : 1,
  ...
}
```

*(Note: A fresh cluster is usually `green`. If you create an index with the default of 1 replica, the cluster turns `yellow`: Elasticsearch never places a replica on the same node as its primary, and there is only one node. You can see this for yourself with `curl -k -u "elastic:$PASSWORD" -X PUT "https://localhost:9200/demo"`.)*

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

## 🛑 Teardown: Pausing vs. Full SRE Clean Up

Depending on whether you want to save your progress for later or completely purge the local sandbox environment from your machine, choose one of the following teardown patterns:

### Option A: Pausing the Environment (Preserve State)

If you want to free up your host machine's CPU and RAM right now but want to keep your Elasticsearch data indices, cluster configurations, and ArgoCD states completely intact for next time:

```bash
minikube stop
```

* **To Resume Later:** Simply execute `minikube start`. You **do not** need to re-run your Terraform or bootstrap manifests. The persistent disk states will mount automatically, and the ECK and ArgoCD control loops will self-heal back to a running green status within a couple of minutes.

### Option B: The Full SRE Tear Down (Destructive Purge)

If you are completely finished with this sandbox iteration and want to cleanly wipe out every resource, helm release, data volume, and namespace from your local machine, execute this exact structural teardown sequence:

#### 1. Sever the GitOps Link First

Delete the root Application. Thanks to its `resources-finalizer.argocd.argoproj.io` finalizer, ArgoCD first deletes the Elasticsearch cluster it manages, and ECK then removes the cluster's Pods and data volumes:

```bash
kubectl delete -f root-application.yaml
```

#### 2. Execute Terraform Infrastructure Destruction

Navigate to the bootstrap directory and let Terraform remove ArgoCD, the ECK operator, and their namespaces:

```bash
cd terraform-bootstrap/
terraform destroy -auto-approve
```

#### 3. Erase the Cluster Node State

Finally, delete the Minikube cluster to remove any remaining images and volumes:

```bash
minikube delete
```
