## Introduction

Modern datalake and associated components can be overwelming for a beginner. It is constantly evolving and mainly dominated by enterprise tech companies which make it difficult for someone to try it on their own. There are many big players in the market and everyone claims to have a perfect single solution (ofcourse their own product!) to solve all the problems. Eventhough it make sense to use these solutions on enterprise level most of the case, I believe to  understand the concepts and basics we should separate the solutions from products.

Good thing is that open source version of components provided by enterprise companies are available in most of the cases. If this is not the case, an alternative open source solution might be available. With some effort we can setup these components on our local machine and figure out how they suppose to work together to solve the complex organisational data problems. This helps to understand the concept behind them without getting lost in the over complicated tech jagorons of out of the box solutions. This setup also help us to speed up our local development experice at some level.

This blog article explain the architecture, components, tech stack and concepts behind a datalake that you can setup in your laptop with minimal effort. You can find the original blog post published in the Apache Polaris blogs [here](https://polaris.apache.org/blog/2026/04/04/build-a-local-open-data-lakehouse-with-k3d-apache-ozone-apache-polaris-and-trino/). The reference article is a clean, minimal how-to. My article should answer a different question: "Why does this architecture exist, and what problem does each piece solve?". I also try to explain the kubernetes based setup a bit more in detail.

This is the first part of of my ongoing blog series "Open Data Lakehouse on a Laptop". In the upcoming blogs I will introduce more concepts and components and alternative options available.

## Architecture and concepts

┌─────────┐  1. catalog ops            ┌────────────────┐
│  Trino  │ ────────────────────────▶  │ Apache Polaris │
│ (Query) │ ◀────────────────────────  │   (Catalog)    │
└────┬────┘  2. metadata location      └───────┬────────┘
     │                                         │ 3. write metadata
     │ 4. read/write data files (S3 API)       │    JSON to Ozone
     ▼                                         ▼
┌────────────────────────────────────────────────────────┐
│                 Apache Ozone (S3 Gateway)              │
│                    (Object Storage)                    │
└────────────────────────────────────────────────────────┘

### Object storage
This is the storage where your data actually stored. In the real world scenario, this will be a cloud storage like S3 (AWS) or Azure Blob Storage (Azure)...etc. We will use Apache Ozone, an open source S3-compatible distributed object store. Apache Ozone can expose an interface compatible with the Amazon S3 API. Hence later in the implementaion we can use AWS CLI to interact with Ozone endpoint.

### Open table formats
Open table formats like Apache Iceberg provide a metadata layer over data lakes, enabling SQL-like ACID transactions, schema evolution, and time travel. It defines the JSON metadata files that Polaris manages and Trino reads. They enable the query engine to treat the data stored object storage as tables instead of files.

### Catalog
Catalog tracks where the files are and what schema they have. Without a catalog, every query engine has to discover schema itself. Here we will use Apache Polaris which is a REST catalog for Iceberg, providing centralized governance, security, and metadata management for Iceberg tables across various compute engines.

### Query engine
A query engine lets you run SQL queries across data stored in many different places—without moving the data. Here we will use Trino which is a distributed query engine supports Iceberg and Polaris

## Technical setup
In an enterprise setup, most of the components describes in the section before might have already provided by a vendor as a product. But we would like to set it up locally to explore and customize them. We use following tools to setup and operate the lakehouse locally.

### Docker Engine
Docker Engine runs applications in containers, so each component has its own isolated environment. In this project, it is the base layer that lets you run the whole lakehouse stack locally without a cloud account.

### k3d
k3d creates a lightweight Kubernetes cluster on top of Docker. It gives you a real Kubernetes environment on your laptop, so networking, namespaces, and service discovery behave close to production.

### kubectl
kubectl is the command-line tool for controlling Kubernetes. You use it to check pods, apply manifests, inspect logs, and run commands inside containers.

### Helm
Helm is the package manager for Kubernetes. Instead of writing and managing many YAML files manually, you install Ozone, Polaris, and Trino with reusable Helm charts and customize them through values files.

### curl + jq
curl sends HTTP requests, and jq reads and filters JSON responses. In this setup, they are useful for calling Polaris APIs and handling token and configuration responses in a clean way.

### AWS CLI
AWS CLI is used here as an S3 API client against Ozone. It helps you create buckets, list objects, and verify that your object storage layer is working before testing queries in Trino.

## Setup

### Prerequisites
Before starting, make sure you have the following installed:

- Docker Engine (e.g., via Docker Desktop or Colima) — k3d runs Kubernetes inside Docker
- k3d ≥ v5.x — `brew install k3d` / k3d.io
- kubectl — `brew install kubectl`
- Helm ≥ v3.x — `brew install helm`
- curl + jq — for Polaris REST API calls
- AWS CLI - `brew install awscli` — for verifying Ozone S3 connectivity

### Step 1 — Create a k3d Cluster
Create a k3d cluster:

```bash
k3d cluster create lakehouse \
  --servers 1 \
  --agents 2 \
  -p "8080:80@loadbalancer"
```
This command creates a local Kubernetes cluster named lakehouse using k3d (Kubernetes running inside Docker). It starts:

1. one server node (the control plane),
2. two agent nodes (worker nodes, where workloads run),
3. and a port mapping from your laptop port 8080 to the cluster load balancer port 80.

So after this, apps exposed through Kubernetes Ingress can be reached from your browser via localhost-style URLs on port 8080.

### Step 2 — Install Apache Ozone

#### Add the Helm repo and install

```bash
helm repo add ozone https://apache.github.io/ozone-helm-charts/
helm repo update
```

Minimal `ozone-values.yaml` file:

```yaml
scm:
  replicaCount: 1

om:
  replicaCount: 1

datanode:
  replicaCount: 3

s3g:
  replicaCount: 1

tls:
  enabled: false
```

Now install Ozone using Helm with the minimal values file:

```bash
helm install ozone ozone/ozone \
  --namespace ozone \
  --create-namespace \
  --values ozone-values.yaml \
  --wait --timeout 5m
```

This command installs Ozone into the `ozone` namespace using our minimal local config and waits until the pods are ready. This brings up Ozone’s core services plus the S3 Gateway, which Polaris and Trino use later.

#### Create a bucket via the S3 API
Make sure the port-forward is running in a separate terminal:
```bash
kubectl port-forward -n ozone svc/ozone-s3g-rest 9878:9878
```

We access the Ozone S3 Gateway locally through port-forwarding and reuse the same placeholder credentials (`testuser` / `testpassword`) for Ozone, Polaris, and Trino.

Create the bucket:
```bash
AWS_ACCESS_KEY_ID=testuser AWS_SECRET_ACCESS_KEY=testpassword \
  aws s3 mb s3://warehouse --endpoint-url http://localhost:9878
```

Verify it was created:
```bash
AWS_ACCESS_KEY_ID=testuser AWS_SECRET_ACCESS_KEY=testpassword \
  aws s3 ls --endpoint-url http://localhost:9878
```

Because we’re running Ozone without security (ozone.security.enabled=false), the S3 Gateway accepts any access key and secret key. There is no credential validation.

We’ll use these placeholder values consistently in both Polaris and Trino:
```bash
OZONE_ACCESS_KEY=testuser
OZONE_SECRET_KEY=testpassword
```

### Step 3 — Install Apache Polaris 

#### Add the Helm repo and install
```bash
helm repo add polaris https://downloads.apache.org/polaris/helm-chart
helm repo update
```

Minimal `polaris-values.yaml` file:
```yaml
persistence:
  type: in-memory

extraEnv:
  - name: POLARIS_BOOTSTRAP_CREDENTIALS
    value: "POLARIS,root,polaris-secret"
  - name: AWS_ACCESS_KEY_ID
    valueFrom:
      secretKeyRef:
        name: polaris-ozone-secret
        key: access-key
  - name: AWS_SECRET_ACCESS_KEY
    valueFrom:
      secretKeyRef:
        name: polaris-ozone-secret
        key: secret-key
  - name: AWS_REGION
    value: "us-east-1"
```

`POLARIS_BOOTSTRAP_CREDENTIALS` creates the initial Polaris root principal so we can authenticate and call the management APIs. The `AWS_*` values are the same placeholder Ozone credentials we used for the bucket, and Polaris uses them to write Iceberg metadata to Ozone.

Create the secret before installing Polaris:
```bash
kubectl create namespace polaris --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic polaris-ozone-secret \
  --namespace polaris \
  --from-literal=access-key=testuser \
  --from-literal=secret-key=testpassword
```

We create the secret first because Polaris reads these Ozone credentials from the Kubernetes secret during startup.
```bash
helm upgrade --install polaris polaris/polaris \
  --namespace polaris \
  --create-namespace \
  --values polaris-values.yaml \
  --version 1.3.0-incubating \
  --wait --timeout 3m
```

Verify:
```bash
kubectl get pods -n polaris
```

Apply an Ingress so Polaris is reachable at http://polaris.127.0.0.1.nip.io:8080:

The Ingress sends requests for `polaris.127.0.0.1.nip.io` to the Polaris service inside the cluster, and `nip.io` points that name to `127.0.0.1` automatically.

```yaml
# polaris-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: polaris
  namespace: polaris
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  rules:
    - host: polaris.127.0.0.1.nip.io
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: polaris
                port:
                  number: 8181
```

```bash
kubectl apply -f polaris-ingress.yaml
```

Verify it’s up:
```bash
curl http://polaris.127.0.0.1.nip.io:8080/api/catalog/v1/config
```

### Step 4 — Install Trino

### Step 5 — End-to-End Test

### Tear Down