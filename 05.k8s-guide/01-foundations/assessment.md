# Assessment: Foundations and Cluster Access

Answer each question before opening the response.

<details>
<summary><strong>1. What does the API server do, and what does etcd store?</strong></summary>

The API server validates and serves Kubernetes API requests. `etcd` stores the cluster's persistent API state. Controllers and other components use the API rather than directly editing application state in etcd.
</details>

<details>
<summary><strong>2. You are about to change replicas. What should you check first?</strong></summary>

Run `kubectl config current-context`, then verify the namespace and target object. For example: `kubectl get deployment api -n payments`. Confirm that the selected cluster is the intended environment.
</details>

<details>
<summary><strong>3. How can you inspect resources across namespaces and within one namespace?</strong></summary>

Use `kubectl get pods -A` for all namespaces and `kubectl get pods -n payments` for one namespace.
</details>

<details>
<summary><strong>4. A Pod you deleted reappears. Why?</strong></summary>

A controller such as a Deployment or StatefulSet is reconciling its desired replica count. Inspect the owning controller instead of repeatedly deleting the Pod.
</details>

<details>
<summary><strong>5. Is a namespace a complete tenant security boundary?</strong></summary>

No. Namespaces scope names and are useful for policy and quotas, but need RBAC, network policy, pod security, and other controls to provide stronger isolation.
</details>
