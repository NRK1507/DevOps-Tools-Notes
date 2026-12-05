# Foundations and Cluster Access

Kubernetes runs containerized workloads by continuously comparing the desired state you declare with the state it observes. You submit objects to the API server. Controllers work to make them true; the scheduler selects nodes for Pods; kubelets ask the container runtime to run containers.

## Core building blocks

| Component or object | Simple description | Operational clue |
| --- | --- | --- |
| Control plane | API server, scheduler, controllers, and cluster data store | If API access fails, check endpoint, identity, and control-plane health |
| Node | Machine registered to run Pods | `NotReady` often points to kubelet, runtime, disk, or network issues |
| Pod | Smallest deployable unit; one or more cooperating containers | Usually inspect its controller before replacing it |
| Controller | Reconciles actual state to a desired replica count or lifecycle | Deleting a managed Pod usually causes a replacement |
| Service | Stable virtual address and DNS name for a changing set of Pods | Check selectors and ready endpoints when traffic fails |
| Namespace | Names a scope for many resources | Namespaces help organize and govern workloads; they are not a hard security boundary by themselves |

The API server is the front door. `etcd` stores cluster state. The scheduler assigns unscheduled Pods to eligible nodes. Controllers such as the Deployment controller create or replace objects as needed. On each node, kubelet and the container runtime run the assigned workload. Cluster networking and storage are normally supplied by CNI and CSI plugins.

## Install and connect safely

`kubectl` is the client. A kubeconfig usually contains cluster endpoint, user credentials, and contexts. A context selects a cluster, a user, and sometimes a default namespace.

```bash
kubectl version --client
kubectl config get-contexts
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
```

**Important:** `kubectl config use-context` changes where later commands are sent. Check context before mutating commands, especially when switching between staging and production.

```bash
kubectl config use-context staging
kubectl config set-context --current --namespace=payments
kubectl config view --minify
```

`--minify` limits output to the current context. Avoid printing or sharing unredacted kubeconfig files because they can contain usable credentials.

## Namespaces and discovery

```bash
kubectl get namespaces
kubectl get pods -n payments
kubectl get pods -A
kubectl api-resources
kubectl explain deployment.spec.strategy
```

Use `-n <namespace>` to target one namespace and `-A` to inspect all namespaces. `kubectl explain` reads schema documentation from the API server and is useful when a field or API version is unclear.

**Less frequent reference:** `kubectl get componentstatuses` is deprecated/removed in modern clusters; do not use it as a general health check. Check actual Nodes, system Pods, Events, and provider-specific control-plane health instead.

## Practical use

For an incident, first identify the cluster, namespace, workload, and time window. Then inspect status, recent Events, and logs before changing anything:

```bash
kubectl config current-context
kubectl get pods -n payments -o wide
kubectl get events -n payments --sort-by=.lastTimestamp
kubectl describe deployment api -n payments
```

An object being `Running` is not proof that users can reach it or that the application is healthy. Follow the request path and review readiness, endpoints, logs, and metrics in later modules.
