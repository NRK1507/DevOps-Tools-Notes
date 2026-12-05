# Assessment: Pods and Workload Controllers

<details>
<summary><strong>1. Which controller should run a stateless HTTP API with three interchangeable replicas?</strong></summary>

A Deployment. It manages ReplicaSets and supports rolling updates and rollbacks.
</details>

<details>
<summary><strong>2. When is a StatefulSet more suitable than a Deployment?</strong></summary>

When replicas need stable identities, ordered behavior, or a separate persistent volume per replica, such as a clustered database. It does not make the application itself highly available automatically.
</details>

<details>
<summary><strong>3. A Pod from a Deployment is deleted and returns. What should you change to reduce replica count?</strong></summary>

Change the Deployment's `spec.replicas` or run `kubectl scale deployment/<name> --replicas=<count>`. Deleting an individual managed Pod only triggers replacement.
</details>

<details>
<summary><strong>4. What do `kubectl logs --previous` and `kubectl rollout undo` help inspect or change?</strong></summary>

`--previous` retrieves output from the last terminated container instance. `rollout undo` reverts a Deployment template to a prior revision, but does not undo external side effects.
</details>

<details>
<summary><strong>5. Which workload runs one copy on each eligible node, and where is it commonly used?</strong></summary>

A DaemonSet. Examples include node-level logging, security, monitoring, and networking agents.
</details>
