# Layer 6 – Kubernetes (Redis + Spring Boot + TLS, no Vault)

This layer moves the system from Docker Compose to **Kubernetes**, while **intentionally removing Vault again**.

The purpose is not simplification, but **isolation of concerns**:

> Before introducing Vault Agent and Kubernetes auth, we must clearly understand how **TLS, storage, networking, identity, and startup ordering** work *natively* in Kubernetes.

Layer 6 establishes a **correct Kubernetes baseline**.

---

## Goals of Layer 6

By the end of this layer, you should clearly understand:

* How Kubernetes handles **service discovery** using Services and DNS
* How TLS works **across namespaces**
* How to provide configuration and certificates using **ConfigMaps and Secrets**
* Why **initContainers** are the correct replacement for Docker entrypoint scripts
* Why Redis **must** be accessed through a Service
* How hostname verification (SANs) behaves in real clusters

---

## What Layer 6 Does NOT Include

The following are **explicitly excluded** in this layer:

* Vault
* Vault Agent
* AppRole
* PKI automation
* Certificate rotation

These return in **Layer 7**, once Kubernetes mechanics are fully understood.

---

# Creating a Kubernetes Cluster using kind

This document explains how to create a **local Kubernetes cluster using kind (Kubernetes IN Docker)**.

The goal of this setup is to:

* Run Kubernetes locally for learning and development
* Match real Kubernetes behavior (Pods, Services, DNS)
* Keep the cluster disposable and reproducible

This cluster will be used as the foundation for later layers involving Redis, Spring Boot, Vault, and security.

---

## What is kind?

**kind** stands for **Kubernetes IN Docker**.

It runs:

* Kubernetes control plane
* Worker nodes
* Networking

inside Docker containers.

This makes it:

* Fast to start
* Easy to reset
* Ideal for local experimentation

kind is **not** intended for production.

---

## Prerequisites

Before proceeding, ensure the following are installed:

* Docker (running)
* kubectl
* kind

Verify versions:

```bash
docker --version
kubectl version --client
kind version
```
---

## Creating a Basic kind Cluster

Create a cluster with default settings:

```bash
kind create cluster --config kind/kind-config.yaml
```
---

## Deleting the Cluster

To delete the cluster completely:

```bash
kind delete cluster --name secure-redis
```

This removes:

* All nodes
* All workloads
* All cluster state

Your Docker host is left clean.

---


## Namespace Layout

We deliberately separate responsibilities using namespaces.

| Namespace      | Purpose                  |
| -------------- | ------------------------ |
| `vault-system` | Vault (introduced later) |
| `redis-system` | Redis datastore          |
| `app-system`   | Spring Boot application  |

Namespaces are created **declaratively** using manifests.

---

## High-Level Architecture

```
app-system
  └── Spring Boot Pod
       ├── initContainer (truststore generation)
       └── main container (app)

redis-system
  └── Redis Pod (TLS enabled)
       └── redis.conf + certs

vault-system
  └── (empty in Layer 6)
```

All communication happens **inside the cluster** using Kubernetes Services.

---

## Redis Configuration

### Redis TLS Configuration

Redis is configured using a **config file**, not command-line arguments.

This is provided via a `ConfigMap`:

* `redis.conf`
* TLS enabled
* Plain TCP disabled

Certificates are provided via a **Secret** mounted as files.

```sh
kubectl create secret generic redis-certs -n redis-system --from-file=redis/certs/root/ca.crt --from-file=redis/certs/redis/redis.key --from-file=redis/certs/redis/redis.crt
```

Redis never talks to Vault and never generates certificates.

---

## Redis Service (Critical)

Redis **must** be exposed via a Service.

Why?

* Pod IPs are ephemeral
* DNS resolution requires Services
* Cross-namespace access requires Services

The application connects to Redis using:

```
redis.redis-system.svc.cluster.local
```
TLS is **end-to-end**. The Service does not terminate or inspect traffic.

---

## Certificate Subject Alternative Names (SANs)

Redis certificates **must include the exact DNS name used by the client**.

For Redis accessed via Service, the certificate should include at least:

```
DNS:redis
DNS:redis.redis-system
DNS:redis.redis-system.svc
DNS:redis.redis-system.svc.cluster.local
```

Java performs **strict hostname verification** and ignores the Common Name (CN).

If SANs do not match exactly, the connection will fail.

---

## Spring Boot Truststore Generation

Instead of Docker entrypoint scripts, Kubernetes uses an **initContainer**.

### Init Container Responsibilities

* Read `ca.crt` from a Secret
* Generate a JKS truststore using `keytool`
* Write it to a shared `emptyDir` volume

```sh
kubectl create secret generic redis-ca -n app-system --from-file=redis/certs/root/ca.crt
```

### Main Container Responsibilities

* Consume the truststore
* Start the JVM
* Connect to Redis using TLS

This guarantees:

* Correct startup ordering
* No race conditions
* Clean separation of responsibilities

---

## Volumes Used

| Volume       | Type      | Purpose              |
| ------------ | --------- | -------------------- |
| Redis certs  | Secret    | TLS material         |
| Redis config | ConfigMap | redis.conf           |
| App CA cert  | Secret    | Trust anchor         |
| Truststore   | emptyDir  | Generated at runtime |

---

## Why Init Containers Matter

Init containers:

* Always run before the app container
* Block startup until complete
* Fail the Pod if something is wrong

They are the **correct Kubernetes-native replacement** for:

* Docker entrypoint scripts
* Sleep loops
* Startup hacks

---

## Network Policy (Optional in Layer 6)

Kind clusters use `kindnet`, which does **not enforce NetworkPolicy**.

NetworkPolicies may exist but will not be enforced unless a real CNI (Calico/Cilium) is installed.

Network isolation becomes relevant in **Layer 7+**.

---

## What You Should Validate in This Layer

You should explicitly confirm:

* Redis starts with TLS enabled
* Redis is reachable via Service DNS
* Application truststore is generated before startup
* Application connects to Redis successfully
* TLS hostname verification works

---

## Why Vault Is Removed in This Layer

Vault introduces:

* Identity
* Auth
* Policy
* Agent sidecars

Without understanding Kubernetes fundamentals first, failures become impossible to reason about.

Layer 6 ensures:

> When Vault returns in Layer 7, **every failure will be attributable to Vault—not Kubernetes mechanics**.

---

## What Comes Next

**Layer 7 – Vault Agent with Kubernetes Auth** will:

* Replace Secrets with Vault Agent
* Remove AppRole entirely
* Use ServiceAccount identity
* Inject certificates dynamically
* Enable safe rotation

---

## Summary

Layer 6 establishes a **clean, correct Kubernetes baseline**:

* Namespaces
* Services
* TLS
* Init containers
* Declarative config

This layer is foundational. Do not rush it.

**Layer 6 is complete.**
