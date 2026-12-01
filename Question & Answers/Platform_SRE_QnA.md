# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Platform & SRE


## Basic Level

<details>
<summary>1. What is platform engineering, and how is it different from DevOps?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>


## Intermediate Level

<details>
<summary>1. 1. How would you build a postmortem process that improves velocity without creating fear?</summary>

→ 2. You’re asked to roll out service-level chaos testing across payments infra.

</details>

<details>
<summary>2. 3. What does “reliability” mean when the cost of one incident equals $5M in transactions?</summary>

→ 💡 TL;DR If you’ve never: 1. Correlated latency with API gateway retries under partial failover 2. Debugged sidecar-induced Redis disconnects 3. Run zero-downtime rollouts with long-lived TCP streams

</details>

<details>
<summary>3. → No postmortem? You probably weren’t in the war room.?</summary>

→ If you’re reading this thinking, “I should know this…”, that’s your signal.

</details>

<details>
<summary>4. • How do you prevent repeated incidents in a platform team?</summary>

→ ⸻

</details>

<details>
<summary>5. How would you measure platform adoption?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>

<details>
<summary>6. How would you convince developers to adopt a new platform?</summary>

→ E. Observability and reliability

</details>

<details>
<summary>7. How do you conduct a post-incident review?</summary>

→ ===========================================================================================================

</details>

<details>
<summary>8. How did you troubleshoot it, communicate during the incident, and prevent it from happening again?</summary>

→ In one production incident, whenever we deployed new pods, they remained in the Pending state. When I checked the pod events using kubectl describe pod, I found a FailedScheduling error due to insufficient memory. During investigation, I found that some existing pods did not have proper CPU and memory requests configured. This resulted in resource overcommitment on the nodes. I configured appropriate resource requests and limits for those pods. After that, Kubernetes was able to schedule the new pods successfully, and the deployment issue was resolved without scaling up the node pool." Important: Use the Insufficient memory error only if that was actually the event you observed. Missing limits alone do not cause this scheduling error; insufficient requests versus available node resources is the relevant scheduling issue.

</details>


## Advanced Level

<details>
<summary>1. • How do you reduce MTTR in production systems?</summary>

→ Reduce MTTR with clear ownership, actionable alerts, runbooks, safe rollback, and frequent incident practice. Example: an alert links directly to the dashboard and the service rollback command.

</details>

<details>
<summary>2. 1️⃣9️⃣ How would you investigate and resolve a production reliability issue?</summary>

→ First, I would check monitoring dashboards and alerts to identify the issue. Then I would check application logs, CPU, memory, and network usage to find the root cause. If needed, I would roll back the recent deployment to restore service. After resolving the issue, I would monitor the application and implement preventive measures. Interview tip: Identify the issue → Find the root cause → Restore service → Prevent it from happening again.

</details>

