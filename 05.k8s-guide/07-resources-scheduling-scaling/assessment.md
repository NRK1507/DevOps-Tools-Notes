# Assessment: Resources, Scheduling, and Scaling

<details>
<summary><strong>1. What is the difference between a CPU request and CPU limit?</strong></summary>

The request is used by the scheduler for placement and resource accounting. The limit is an execution ceiling enforced by the runtime/kernel, commonly through CPU throttling.
</details>

<details>
<summary><strong>2. A Pod is Pending even though cluster CPU looks available. What else can block it?</strong></summary>

Memory requests, namespace quota, taints, required affinity, topology constraints, PVC binding, node selectors, or insufficient allocatable capacity may prevent placement.
</details>

<details>
<summary><strong>3. What does a toleration do? Does it force a Pod onto the tainted node?</strong></summary>

It allows the Pod to be scheduled onto a node with a matching taint. It does not attract the Pod; use node selector or affinity to express placement preference or requirement.
</details>

<details>
<summary><strong>4. What does an HPA scale, and what prerequisites should you check?</strong></summary>

It changes replica count based on configured metrics. Check metrics availability, resource requests for utilization metrics, min/max settings, quotas, workload readiness, and downstream capacity.
</details>

<details>
<summary><strong>5. What usually causes a container to be OOMKilled?</strong></summary>

Its memory use exceeded the enforced memory limit, or the node ran out of memory. Check container last state, limits, usage trends, and node pressure before raising a limit.
</details>
