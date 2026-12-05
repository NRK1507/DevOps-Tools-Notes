# Assessment: kubectl and Declarative Manifests

<details>
<summary><strong>1. Which fields are required on a basic manifest, and what is `spec` for?</strong></summary>

Common top-level fields are `apiVersion`, `kind`, `metadata`, and `spec`. `spec` describes desired configuration; the server returns observed status separately.
</details>

<details>
<summary><strong>2. What command sequence reviews a manifest and follows the deployment?</strong></summary>

```bash
kubectl apply --dry-run=server -f deployment.yaml
kubectl diff -f deployment.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deployment/<name> -n <namespace>
```

Check context and namespace before applying.
</details>

<details>
<summary><strong>3. Does `containerPort: 8080` expose a Pod to external clients?</strong></summary>

No. It is descriptive metadata in the Pod spec. A Service, Ingress, Gateway, or other network integration is needed for reachability.
</details>

<details>
<summary><strong>4. A `kubectl set image` hotfix works, then reverts. Why?</strong></summary>

The source manifest or GitOps reconciler still declares the old image and restores it. Update the source of truth and let the normal delivery workflow reconcile it.
</details>

<details>
<summary><strong>5. How does client-side dry run differ from server-side dry run?</strong></summary>

Client dry run performs local checks. Server dry run asks the API server to validate the request without persisting it, so it can include server schema and admission behavior.
</details>
