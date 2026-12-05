# kubectl and Declarative Manifests

A Kubernetes manifest is a YAML description of an API object. Declarative workflows keep the desired state in source control and let Kubernetes reconcile it. `kubectl` is also the main production-support tool for reading state, validating changes, and following rollouts.

## Command shape and discovery

```text
kubectl <verb> <resource> [name] [flags]
```

Examples: `kubectl get pods`, `kubectl describe deployment api -n payments`, `kubectl logs deploy/api -n payments`.

```bash
kubectl get deploy,rs,pods -n payments
kubectl get pods -o wide -n payments
kubectl get deployment api -o yaml -n payments
kubectl explain service.spec.ports
kubectl help get
```

Use short names like `po`, `deploy`, `svc`, and `ns` only when they make commands clearer. `-o wide` adds useful placement and address fields. `-o yaml` shows the live object, including server-populated fields; do not copy all of it blindly into source manifests.

## Write and review manifests

A basic object has `apiVersion`, `kind`, `metadata`, and `spec`. Labels connect controllers and Services to Pods. Selectors must match the labels in the Pod template.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
```

`containerPort` documents the listening port; it does not publish the application outside the cluster. A Service handles stable in-cluster access.

## Validate, diff, apply

```bash
kubectl apply --dry-run=client -f deployment.yaml
kubectl diff -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl get deployment web -n demo
kubectl rollout status deployment/web -n demo
```

`--dry-run=client` checks locally and may not catch server admission or schema rules. Where appropriate, `--dry-run=server` sends a non-persisting request to the API server and checks current server-side validation and admission behavior.

**Important:** Review `kubectl diff` and the target context before applying. `kubectl apply` is repeatable for declarative objects, but an apply can still cause a disruptive rollout or configuration change.

## Select and inspect

```bash
kubectl get pods -l app=web -n demo
kubectl get pods --field-selector=status.phase=Pending -A
kubectl describe pod <pod> -n demo
kubectl get events -n demo --sort-by=.lastTimestamp
```

Label selectors filter by user-defined labels. Field selectors filter a limited set of server-supported object fields. `describe` is useful for conditions and Events; inspect the owning controller when a Pod is managed.

## Patch and imperative commands

```bash
kubectl scale deployment/web --replicas=3 -n demo
kubectl set image deployment/web web=nginx:1.27 -n demo
kubectl patch deployment/web -n demo --type=merge -p '{"spec":{"replicas":3}}'
```

These commands are useful for a short incident mitigation, but direct changes can drift from Git or a GitOps controller and may be overwritten. Record the change in the source configuration promptly.

**Less frequent reference:** `kubectl replace --force` deletes and recreates an object and can interrupt traffic or lose attached state. `kubectl edit` is convenient during investigation, but unreviewed live edits are hard to reproduce.
