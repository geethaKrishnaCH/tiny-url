# KIND Cluster Configuration

This guide explains how to use a KIND (Kubernetes IN Docker) config file to create a local Kubernetes cluster.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed
- [Kind](https://kind.sigs.k8s.io/) installed

## Sample KIND Config

Create a file named `kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

## Creating the Cluster

Run the following command:

```sh
kind create cluster --name my-cluster --config kind-config.yaml
```

## Verifying the Cluster

Check the nodes:

```sh
kubectl get nodes
```

## Cleanup

To delete the cluster:

```sh
kind delete cluster --name my-cluster
```

## References

- [KIND Documentation](https://kind.sigs.k8s.io/docs/user/quick-start/)