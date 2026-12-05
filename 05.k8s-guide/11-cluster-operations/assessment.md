# Assessment: Cluster Operations and Reliability

<details>
<summary><strong>1. What is the difference between cordon and drain?</strong></summary>

Cordon marks a node unschedulable for new Pods. Drain evicts eligible existing workload Pods so controllers can recreate them elsewhere, subject to disruption and storage constraints.
</details>

<details>
<summary><strong>2. Does a PodDisruptionBudget stop a node failure?</strong></summary>

No. It constrains voluntary disruptions through the eviction path. It does not prevent involuntary node or application failures.
</details>

<details>
<summary><strong>3. What should you check before draining a production node?</strong></summary>

Available capacity, PodDisruptionBudgets, replica health, local/attached storage, singleton and unmanaged Pods, DaemonSets, and the platform's maintenance process.
</details>

<details>
<summary><strong>4. Does an etcd backup protect persistent volumes?</strong></summary>

No. It protects Kubernetes API state for a self-managed cluster. Application data needs a separate backup and tested restore strategy.
</details>

<details>
<summary><strong>5. Why must upgrades follow a version-specific path?</strong></summary>

Supported version skew, API removals, and component compatibility change across releases and distributions. Use the provider or upstream procedure for the exact current and target versions.
</details>
