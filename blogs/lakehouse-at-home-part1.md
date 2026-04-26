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


### Step 3 — Install Apache Polaris 

### Step 4 — Install Trino

### Step 5 — End-to-End Test

### Tear Down