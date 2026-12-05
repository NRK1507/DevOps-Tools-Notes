# Assessment: Production Scenarios and Interview Practice

<details>
<summary><strong>1. A rollout is complete but customers still receive timeouts. How do you investigate?</strong></summary>

Confirm the scope and trace the request path: DNS, load balancer, Ingress/Gateway, Service selector and port, EndpointSlices/readiness, Pod listener, dependencies, and network policy. Compare logs and latency/error metrics. A successful Deployment rollout only confirms controller progress, not end-to-end reachability.
</details>

<details>
<summary><strong>2. Scaling replicas does not clear Pending Pods. What is your next step?</strong></summary>

Read Pod Events and inspect requests, quota, node allocatable capacity, taints, affinity, topology spread, and PVCs. Identify whether compute, policy, or storage blocks scheduling before changing configuration.
</details>

<details>
<summary><strong>3. What is your safe response to a suspected leaked Secret?</strong></summary>

Contain access, rotate/revoke at the source, update dependents, investigate audit/log exposure, reduce overly broad permissions, and verify the old credential no longer works. Deleting the Kubernetes object alone is insufficient.
</details>

<details>
<summary><strong>4. Name the main controls you would review before a node pool upgrade.</strong></summary>

Supported version path, API/add-on compatibility, backups, node capacity, PDBs, topology spread, storage, staged rollout, monitoring, and recovery criteria.
</details>

<details>
<summary><strong>5. A GitOps controller reverted your emergency hotfix. What should you do?</strong></summary>

Follow the incident override process, make the intended durable change in the repository, review and reconcile it, then confirm the live state matches Git and service health. Avoid repeatedly applying manual patches that keep fighting reconciliation.
</details>

<details>
<summary><strong>6. How do you explain why `Running` does not mean “healthy”?</strong></summary>

It describes the Pod phase, not whether the application is ready to receive traffic, meeting latency/error SLOs, or able to reach its dependencies. Check readiness, endpoints, metrics, and end-to-end requests.
</details>
