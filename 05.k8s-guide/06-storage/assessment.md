# Assessment: Storage

<details>
<summary><strong>1. What is the difference between a PVC and a PV?</strong></summary>

A PVC is a namespaced request for storage from an application. A PV represents provisioned storage available to the cluster. A claim binds to a suitable volume, often through dynamic provisioning.
</details>

<details>
<summary><strong>2. When is `emptyDir` appropriate, and when is it unsafe?</strong></summary>

It is appropriate for scratch data shared during one Pod's lifetime. It is unsafe for data that must survive Pod replacement because it is deleted when the Pod is removed.
</details>

<details>
<summary><strong>3. A PVC remains Pending. Name four things to inspect.</strong></summary>

The PVC Events, requested StorageClass, available capacity and access modes, PV topology/zone, CSI controller health, and provider quotas are useful checks.
</details>

<details>
<summary><strong>4. Why inspect reclaim policy before deleting a PVC?</strong></summary>

The policy may delete backing storage or retain it after claim release. Understand what will happen and confirm data retention and backups before deletion.
</details>

<details>
<summary><strong>5. Is a storage snapshot a complete database backup strategy?</strong></summary>

Not necessarily. It may not be application-consistent or off-cluster. Use a database-aware, tested backup and restore process with suitable retention.
</details>
