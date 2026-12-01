# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# DevOps General


## Basic Level

<details>
<summary>1. What is etcd and why is it critical?</summary>



? etcd is Kubernetes? consistent, distributed key-value store for cluster state. The API server reads and writes it; back it up regularly and restrict access because losing or exposing it affects the whole cluster.

</details>

<details>
<summary>2. What are common CI stages and their purpose?</summary>



? Common CI stages are checkout, dependency installation, build, unit tests, static analysis, and security scans. Publish a versioned artifact only after required checks pass.

</details>

<details>
<summary>3. What are health checks and why do they matter in scaling?</summary>

→ A health check tells a load balancer or orchestrator whether an instance can receive traffic. Use readiness to gate traffic and liveness to restart a stuck process. Example: remove an app from service when /ready returns failure.

</details>

<details>
<summary>4. What are values.yaml and how do you override them?</summary>

→ values.yaml contains a chart default configuration. Override it with a file or --set at install or upgrade time. Example: helm upgrade shop ./chart -f values-prod.yaml sets production replicas without changing the chart.

</details>

<details>
<summary>5. What is Auto Scaling and how do you configure scaling policies?</summary>

→ Scale out when a measured signal stays above a target and scale in gradually with a cooldown. Set minimum and maximum capacity and use health checks. Example: add an instance when average CPU stays above 70% for five minutes.

</details>

<details>
<summary>6. What is a golden path?</summary>

→ A golden path is a supported, repeatable way to build and run a service with approved defaults for CI/CD, security, and observability. Example: a service template creates a repo, pipeline, deployment, and dashboards.

</details>

<details>
<summary>7. What are traces, metrics and logs?</summary>

→ Metrics show numeric trends, logs record individual events, and traces follow one request across services. Use a trace ID to connect all three. Example: a latency metric alerts, the trace finds a slow database call, and logs show its error.

</details>

<details>
<summary>8. What are your immediate actions and long-term preventive measures?</summary>

→ First, I would identify the affected container image and check the vulnerability severity. If it's critical, I would work with the security team to patch or replace the vulnerable image and deploy the fixed version to AKS. I would also verify the application is healthy after deployment. For prevention, I would integrate container vulnerability scanning into GitHub Actions so vulnerable images are detected before reaching production. Immediate actions Identify affected images and running containers. Check vulnerability severity and impact. Build a patched image using an updated base image.

</details>


## Intermediate Level

<details>
<summary>1. 🔹 What is configuration drift?</summary>

→ Configuration drift happens when cloud resources are changed manually and no longer match what’s defined in IaC, leading to inconsistencies.

</details>

<details>
<summary>2. 🔹 How do you handle migrations or upgrades from older to newer versions (including databases)?</summary>

→ Back up first, test the exact path in staging, deploy with a safe strategy, run idempotent migrations, monitor, and keep an easy rollback path.

</details>

<details>
<summary>3. 🔹 My application is running and consuming a lot of space. How would you reallocate resources to free up space for this app?</summary>

→ First identify whether the limit is disk, memory, CPU, or container storage; use df/du for disk and top/free for memory. Clean safe temporary or unused files, then right-size storage or limits. Example: prune unused container images after checking they are not used by running workloads.

</details>

<details>
<summary>4. ✅ How do you control idle resource costs in multi-subscription environments?</summary>

→ 🚀 Kubernetes &amp; Containers

</details>

<details>
<summary>5. 5. How can you make a complex layout responsive without using media queries (e.g., using Flexbox or Grid techniques)?</summary>

→ Use CSS Grid with minmax and auto-fit, or Flexbox with wrapping, so items adapt to available width. Example: grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)) creates responsive cards without a media query.

</details>

<details>
<summary>6. 7. What is the difference between call, apply, and bind? Give examples of each.?</summary>

→ call invokes a function now with separate arguments; apply invokes it with an argument array; bind returns a new function with this fixed. Example: fn.call(user, 1, 2) and fn.apply(user, [1, 2]) both invoke fn immediately.

</details>

<details>
<summary>7. 8. How would you debounce and throttle a function manually without libraries?</summary>

→ Debounce waits until calls stop for a chosen delay; throttle allows at most one call in each interval. Example: debounce search input by 300 ms, but throttle scroll handling to once every 100 ms.

</details>

<details>
<summary>8. 9. What is a WeakMap and when would you prefer it over a normal Map?</summary>

→ A WeakMap stores values keyed by objects without keeping those objects alive, so entries can be garbage-collected. It is not enumerable. Example: use it to attach private metadata to DOM nodes without preventing their cleanup.

</details>

<details>
<summary>9. 11. Difference between controlled and uncontrolled components. Which one is better for large forms and why?</summary>

→ A controlled input gets its value from component state; an uncontrolled input keeps its value in the DOM and is read through a ref. Controlled fields make validation predictable; uncontrolled fields can reduce rerenders in very large forms.

</details>

<details>
<summary>10. 12. Explain custom hooks — when would you create one? Provide an example for data fetching with error handling.?</summary>

→ Create a custom hook when multiple components need the same stateful behavior. A data-fetching hook should expose data, loading, and error state and handle cleanup. Example: useUsers() returns {data, loading, error}.

</details>

<details>
<summary>11. 1. Tell me about a situation where you had to deal with conflicting priorities or multiple deadlines. How did you manage your tasks?</summary>

→ Use a short STAR example: state the competing deadlines, explain how you ranked work by customer and production impact, communicate trade-offs, and report the result. Example: handle an outage first, agree a revised delivery date with stakeholders, then complete the release safely.

</details>

<details>
<summary>12. 2. Describe a time when you disagreed with your team or manager about a technical approach. How did you resolve it?</summary>

→ Describe the disagreement, compare options with evidence, and explain how you reached a decision with the team. Example: propose a small load test to compare two approaches, then document the chosen design and risks.

</details>

<details>
<summary>13. 4. Have you ever mentored or onboarded a new developer? What approach did you take to help them ramp up?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>

<details>
<summary>14. 5. In your opinion, what defines a good front-end engineer beyond just writing code?</summary>

→ Here’s how I’d structure my learning roadmap 👇

</details>

<details>
<summary>15. What’s the difference between IaaS, PaaS, and SaaS?</summary>

→ IaaS provides virtualized compute and networking that you manage; PaaS manages the runtime platform; SaaS provides the finished application. Example: a VM is IaaS, App Service is PaaS, and Microsoft 365 is SaaS.

</details>

<details>
<summary>16. How do NAT Gateways and Internet Gateways work together?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>17. What happens when you type a domain name into your browser?</summary>

→ Explain how DNS propagation works across regions.

</details>

<details>
<summary>18. What’s the difference between ENTRYPOINT and CMD?</summary>

→ ENTRYPOINT sets the container executable; CMD supplies its default command or arguments. Runtime arguments can replace CMD. Example: ENTRYPOINT ["python"] and CMD ["app.py"] runs python app.py.

</details>

<details>
<summary>19. How can you ensure idempotency in CI jobs?</summary>

→ Explain how caching improves build performance.

</details>

<details>
<summary>20. Why is testing automation important for infrastructure code?</summary>

→ 🔐 Networking, Security &amp; Monitoring

</details>

<details>
<summary>21. What’s mutual TLS (mTLS)?</summary>

→ Mutual TLS uses certificates so both client and server prove their identity, then encrypt traffic. It is useful for service-to-service authentication. Example: an API accepts requests only from a workload presenting a trusted client certificate.

</details>

<details>
<summary>22. Node is in NotReady state — steps to investigate?</summary>

→ Run kubectl describe node and inspect node conditions, events, kubelet status, disk and memory pressure, and network connectivity. Check cloud instance health too. Example: a full node disk can cause kubelet to report NotReady.

</details>

<details>
<summary>23. Your application is not accessible through service — what will you check?</summary>

→ Check that Service selectors match pod labels, endpoints exist, ports and targetPorts agree, and pods are Ready. Then test DNS, NetworkPolicy, and ingress or load-balancer routing. Example: kubectl get endpoints shows whether the Service has backend pods.

</details>

<details>
<summary>24. Persistent Volume not attaching — what’s your troubleshooting approach?</summary>

→ Check PVC and PV status, storage class, events, access mode, zone compatibility, and CSI driver logs. Confirm another pod has not mounted a single-attach volume. Example: a zonal disk cannot attach to a node in another zone.

</details>

<details>
<summary>25. How do you perform rolling updates and rollbacks safely?</summary>

→ Set a rolling strategy with readiness probes, maxUnavailable, and maxSurge; watch rollout status and keep the previous ReplicaSet for rollback. Example: kubectl rollout undo deployment/web restores the prior revision.

</details>

<details>
<summary>26. How do you implement Auto Scaling with proper health checks?</summary>

→ A health check tells a load balancer or orchestrator whether an instance can receive traffic. Use readiness to gate traffic and liveness to restart a stuck process. Example: remove an app from service when /ready returns failure.

</details>

<details>
<summary>27. How do you create alerts for high CPU or memory usage?</summary>

→ 🔹 General &amp; Daily Responsibilities

</details>

<details>
<summary>28. 1️⃣ What are your daily responsibilities as a DevOps engineer?</summary>

→ Describe the real work: maintain CI/CD and infrastructure, review changes, monitor services, respond to incidents, automate toil, and coordinate with developers and security. Example: review a deployment plan in the morning and improve a noisy alert after an incident.

</details>

<details>
<summary>29. 4️⃣ How do you handle the continuous delivery (CD) aspect in your projects?</summary>

→ Automate build, tests, scans, and artifact publishing, then promote the same artifact through environments with approval or health gates. Example: deploy to staging after merge and require production approval.

</details>

<details>
<summary>30. 5️⃣ What methods do you use to check for code vulnerabilities?</summary>

→ Store secrets in a managed vault, grant access to a workload identity with least privilege, and rotate and audit access. Scan code and images before release. Example: a pipeline retrieves a Key Vault secret at run time and masks it in logs.

</details>

<details>
<summary>31. 6️⃣ Can you share an example of a complex automation script you've written?</summary>

→ Choose a real script and explain its inputs, safeguards, logging, failure handling, and result. Example: a backup script checks free space, copies changed files, verifies checksums, and alerts if a copy fails.

</details>

<details>
<summary>32. 7️⃣ How do you approach troubleshooting and debugging automation scripts?</summary>

→ 🔹 AWS &amp; Cloud Infrastructure

</details>

<details>
<summary>33. 1️⃣2️⃣ Which cloud service have you mostly used and why?</summary>

→ Name the cloud you actually used, the services, and what you operated; do not claim experience you do not have. Example: describe using EC2, S3, IAM, and CloudWatch to host and monitor a service.

</details>

<details>
<summary>34. 2️⃣2️⃣ What tools did you use in your project?</summary>

→ Group tools by purpose and state what you personally used: source control, CI/CD, IaC, containers, cloud, and monitoring. Example: GitHub Actions builds an image, Terraform provisions AWS, and Prometheus monitors it.

</details>

<details>
<summary>35. 2️⃣4️⃣ How are you using AI in your DevOps projects?</summary>

→ Use AI to draft scripts, summarize logs, or explain configuration, then review the output and run normal tests and security checks. Do not send secrets or customer data. Example: ask AI to explain a failed pipeline log, then verify the suggested fix.

</details>

<details>
<summary>36. 2️⃣5️⃣ Do you have any questions for the interviewer?</summary>

→ The interview was very technical – they asked deep, practical questions on:

</details>

<details>
<summary>37. How do you manage multiple environments (dev/qa/prod)?</summary>

→ Use the same versioned code with separate configuration and state for dev, QA, and prod. Promote one artifact forward and protect production with approvals. Example: separate Terraform state keys and values files per environment.

</details>

<details>
<summary>38. Want the real timeline? This is it.?</summary>

→ Sometimes the pod didn’t fail. The node did. Or the volume attached late. Or the CNI freaked out. Events show you what K8s saw happen, in order.

</details>

<details>
<summary>39. How would you ensure transaction consistency and prevent drift during partial regional failovers?</summary>

→ Use a single-writer or consensus design for critical data, fence the failed region, and replicate with a known lag. Verify RPO before promoting a secondary to writer. Example: block writes in the old region before enabling writes in the recovered region.

</details>

<details>
<summary>40. How do you choose test boundaries without risking actual transactions?</summary>

→ Use mocks or a sandbox for unit and integration tests, and use a dedicated test account for end-to-end flows. Never point tests at real customer data or payment endpoints. Example: use a payment provider test key and a fake card number.

</details>

<details>
<summary>41. 2. “Everything’s 200 OK, but user sign-ups dropped 80%. What’s your RCA plan?”?</summary>

→ Check the funnel by step, client and region; compare sign-up starts, validation errors, identity provider responses, and database writes. Trace a failing request and inspect recent changes. Example: a broken email verification callback can leave the API returning 200 while completions fall.

</details>

<details>
<summary>42. Q: New code is failing Quality Gate, but legacy code is fine. Why?</summary>

→ A: Quality Gates often enforce stricter rules on new code. I’d review new-code definitions and address issues introduced in recent changes.

</details>

<details>
<summary>43. What signals do you check first?</summary>

→ Start with user-facing success rate, latency, error rate, and saturation, then compare recent deployments and dependency health. Example: a rise in p95 latency with normal CPU points toward a dependency or network issue.

</details>

<details>
<summary>44. What do you NOT touch initially and why?</summary>

→ What they test: Calm under pressure, observability maturity, prioritization.

</details>

<details>
<summary>45. 👉 How is this possible? Name at least 5 real reasons and how you'd confirm each.?</summary>

→ Expected areas: Service mesh misconfig Env var / config drift Downstream dependency failures TLS / cert expiry Cache poisoning

</details>

<details>
<summary>46. 👉 How would you redesign it without increasing cost?</summary>

→ They want: Understanding of blast radius, canary, progressive delivery, not speed obsession.

</details>

<details>
<summary>47. without downtime?</summary>

→ Use a rolling or blue-green change with health checks and a tested rollback, and keep old and new versions compatible during the transition. Example: add a new database column before deploying code that uses it.

</details>

<details>
<summary>48. Bonus: How do you explain this to non-DevOps leadership?</summary>

→ 5. Database Is the Bottleneck — But You Can’t Touch It

</details>

<details>
<summary>49. 👉 As DevOps, what levers can you still pull to improve performance?</summary>

→ Check latency by dependency, right-size bottlenecks, cache safe repeated reads, and remove avoidable network hops. Validate with load tests and user-facing latency. Example: add a cache for repeated product lookups after measuring database load.

</details>

<details>
<summary>50. 👉 Which metrics prove your solution actually worked?</summary>

→ Think: Connection pooling, query timeouts, request shaping, cache TTLs, read replicas, circuit breakers.

</details>

<details>
<summary>51. 👉 Why might auto-failover NOT trigger?</summary>

→ Failover may not trigger if health probes are too shallow, thresholds are not met, or the control plane cannot reach the target. Check probe results, routing policy, and provider events. Example: test a failed application health endpoint, not just a live VM.

</details>

<details>
<summary>52. 👉 What signals should actually decide failover (not just health checks)?</summary>

→ Advanced: SLO-based routing, synthetic checks, business KPIs.

</details>

<details>
<summary>53. 👉 Is the problem “solved”?</summary>

→ Call it solved only after user impact is gone, service indicators return to normal, and the root cause is understood. Track follow-up risks with owners. Example: keep monitoring after rollback because queued work may still be delayed.

</details>

<details>
<summary>54. 👉 What long-term risks still exist?</summary>

→ Call it solved only after user impact is gone, service indicators return to normal, and the root cause is understood. Track follow-up risks with owners. Example: keep monitoring after rollback because queued work may still be delayed.

</details>

<details>
<summary>55. 👉 What systemic changes would you implement?</summary>

→ They test: Security mindset beyond rotation.

</details>

<details>
<summary>56. 👉 Why can autoscaling degrade performance?</summary>

→ Scale out when a measured signal stays above a target and scale in gradually with a cooldown. Set minimum and maximum capacity and use health checks. Example: add an instance when average CPU stays above 70% for five minutes.

</details>

<details>
<summary>57. 👉 How do you fix scaling logic itself?</summary>

→ Expected: Cold starts, DB limits, queue depth mismatch, CPU ≠ business metric.

</details>

<details>
<summary>58. How do you handle image cleanup to prevent disk space issues?</summary>

→ Remove dangling and unreferenced images with a retention policy, but keep versions used for rollback. Check disk use before and after. Example: keep the last five release tags and prune only older unused layers.

</details>



<details>
<summary>59. 3. What is the difference between a NAT Instance and a NAT Gateway?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>60. 5. What are the different Routing Policies available in Route 53?</summary>

→ 6. Explain the request flow from a Load Balancer to an EC2 web server.

</details>

<details>
<summary>61. 1. Can you introduce yourself?</summary>

→ Give a short, truthful summary of your role, years and focus, key tools, and one measurable outcome. Example: explain how you automated releases and reduced deployment time; adapt the details to your real experience.

</details>

<details>
<summary>62. 8. How does a Rolling Update work?</summary>

→ Set a rolling strategy with readiness probes, maxUnavailable, and maxSurge; watch rollout status and keep the previous ReplicaSet for rollback. Example: kubectl rollout undo deployment/web restores the prior revision.

</details>

<details>
<summary>63. 7. Why are you looking to move on from your current organization?</summary>

→ Here are 10 DevOps questions that interviewers often ask to test real experience:

</details>

<details>
<summary>64. 4+ Years DevOps Experience? These Are the Interview Questions You Should Be Ready For?</summary>

→ Many engineers spend weeks preparing for DevOps interviews but still feel unprepared when the real questions come. After talking with several hiring managers and engineers who recently cracked DevOps roles, I noticed a pattern. Most interviews focus less on tool definitions and more on how you think when production systems break. Here are some common DevOps interview questions for 4+ years experience that you should practice 👇 1️⃣ Linux Troubleshooting Interviewer may ask:

</details>

<details>
<summary>65. • A server CPU suddenly goes to 100%. How will you investigate?</summary>

→ Use top or ps to find the process, then check its logs and resource use before stopping it. Example: ps aux --sort=-%mem | head lists processes using the most memory.

</details>

<details>
<summary>66. • How do you check which process is consuming memory?</summary>

→ Use top or htop for a live view, or ps sorted by memory or CPU to find the process. Check its logs and trend before restarting it. Example: ps aux --sort=-%mem | head lists the largest memory users.

</details>

<details>
<summary>67. • Difference between soft link and hard link?</summary>

→ 2️⃣ Networking Basics

</details>



<details>
<summary>68. • How do you debug a failing pod?</summary>

→ 7️⃣ Infrastructure as Code

</details>



<details>
<summary>69. • What metrics should you monitor for a web application?</summary>

→ Combine metrics, logs, and traces so you can see system health and follow a request across services. Example: an alert shows elevated latency, and a trace identifies the slow database call.

</details>

<details>
<summary>70. What was the hardest DevOps interview question you faced?</summary>

→ allowed (shared network namespace). 6️⃣ HPA metrics server down → scaling freezes at current replicas. 7️⃣ Delete ServiceAccount → mounted tokens become invalid but remain until Pod restart. 8️⃣ Strict anti-affinity → yes, it can cause scheduling deadlocks.

</details>

<details>
<summary>71. 5. What is the difference between count and for_each? When should each be used?</summary>

→ count is simple for a fixed number of similar resources; for_each uses stable keys and is safer when items are added or removed. Example: for_each = { api = "t3.small", worker = "t3.medium" } keeps addresses tied to names.

</details>

<details>
<summary>72. 8. When do you use modules vs workspaces?</summary>

→ Use modules to reuse resource definitions; use workspaces to keep separate state instances for the same configuration. For strongly isolated production environments, separate root configs and state can be clearer. Example: a VPC module is reused by dev and prod.

</details>

<details>
<summary>73. 19. What are remote-exec and local-exec provisioners?</summary>

→ local-exec runs on the machine running Terraform; remote-exec runs a command on the provisioned host over a connection. Prefer cloud-init or configuration management for repeatable setup. Example: local-exec can call a local script after creation.

</details>

<details>
<summary>74. 20. What is a null_resource and when would you use it?</summary>

→ 🚨 I’ve interviewed 100+ DevOps engineers. Most of them say, “I’ve done Kubernetes in production.” But when the real questions start, they freeze.

</details>

<details>
<summary>75. → And what’s the first thing you check when a service isn’t reachable by name?</summary>

→ 2. Please walk me through the controller manager’s role during a Deployment. → Not just kubectl rollout status, I want the reconciliation logic.

</details>

<details>
<summary>76. 3. What happens if a node with local storage gets autoscaled down?</summary>

→ → Hint: this is where most real prod data loss stories begin.

</details>

<details>
<summary>77. → What’s your 3-step triage?</summary>

→ First assess user impact and scope; second check recent changes and the key service indicators; third mitigate safely and verify recovery. Example: roll back the latest release if error rate rose immediately after it.

</details>

<details>
<summary>78. • Traffic increases 10x during peak hours. Which components become bottlenecks?</summary>

→ Check the load balancer, app concurrency, database connections, caches, queues, and downstream rate limits. Identify the first saturated component with load tests. Example: a fixed-size DB pool may bottleneck before app CPU.

</details>

<details>
<summary>79. • Your cluster nodes are healthy but users get 502 errors. Where do you investigate?</summary>

→ Kubernetes controllers compare actual state with the declared spec and create or replace resources to match it. Inspect status, events, and logs to troubleshoot. Example: a Deployment creates a replacement pod when one fails.

</details>

<details>
<summary>80. • How do you design systems that fail gracefully?</summary>

→ Use timeouts, bounded retries with backoff, circuit breakers, and degraded responses so one dependency does not take down the whole service. Example: show cached product data when recommendations are unavailable.

</details>

<details>
<summary>81. 15. If your team is seeing a spike in cloud costs, how would you go about figuring out why — and cutting cost without hurting performance?</summary>

→ Break spend down by service, region, account, and tags, then compare with usage and recent changes. Remove idle capacity and right-size carefully. Example: schedule dev instances to stop outside work hours.

</details>

<details>
<summary>82. 2. What is EBS (Elastic Block Store) and its use cases?</summary>

→ EBS is block storage attached to EC2, suitable for boot volumes and databases that need persistent disks. Example: attach a gp volume to a database instance and snapshot it for recovery.

</details>

<details>
<summary>83. 3. What is a Snapshot and how is it different from a backup?</summary>

→ A snapshot is a point-in-time copy of a volume or dataset; a backup strategy also defines retention, consistency, and recovery testing. Example: schedule encrypted EBS snapshots and test restoring one.

</details>

<details>
<summary>84. 4. What is an AMI (Amazon Machine Image)?</summary>

→ An AMI is a reusable EC2 machine image containing operating-system and configuration data used to launch instances. Example: bake a patched application AMI and use it in an Auto Scaling launch template.

</details>

<details>
<summary>85. 12. What is an Internet Gateway (IGW) and NAT Gateway?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>86. 16. How do you make an application Highly Available?</summary>

→ Run redundant instances across availability zones, put them behind health-checked load balancing, and remove single points of failure in the data tier. Example: keep app nodes in two zones and use a multi-AZ database.

</details>

<details>
<summary>87. 8. What are some common issues you have faced while working with DevOps tools?</summary>

→ 9. Explain Prometheus architecture and its components

</details>

<details>
<summary>88. 10. If an application becomes unresponsive, how would you troubleshoot?</summary>

→ Confirm impact, check dashboards and recent changes, inspect logs and dependency health, then mitigate with a rollback or traffic shift. Verify the user path and communicate status. Example: restore the last healthy release before deeper debugging.

</details>



<details>
<summary>89. 3. So currently the hostels may application in the CSC distance. Okay. I want to make my application highly available. So how will we make it?</summary>

→ 4. from my application, my application was hosted in one of the private subnet of AWS. so the application is hosted in EC2 instance and EC2 instance is in the private subnet of the VPC. so from this, I want to access one URL. You can say Google.com. We want to access URL, but I am not able to connect it.

</details>

<details>
<summary>90. 5. You fix the net gateway and you make another necessary routes in routing table, so those two get fixed. And in SDP, what changes you will do?</summary>

→ 6. Explain architecture of Kubernetes

</details>

<details>
<summary>91. 8. What do you mean demon shit?</summary>

→ This is likely a transcription of DaemonSet. A DaemonSet runs a copy of a pod on each eligible node. It is commonly used for node-level agents. Example: run one log collector on every Kubernetes worker node.

</details>

<details>
<summary>92. 15. what do you mean by probe?</summary>

→ A probe checks container health: readiness controls whether it receives traffic, liveness restarts a stuck container, and startup allows a slow app time to initialize. Example: a /ready endpoint returns success only after dependencies are ready.

</details>

<details>
<summary>93. 16. what do you mean by taints and tolerations?</summary>

→ 17. in GitHub, you want to develop one new feature. So you have one feature branch from the main main branch, and you are properly committing the changes for your requirement. your colleagues who are working with you, they have some main changes in that branch. now you have a temporary branch and feature branch it contains many commits. now we want to complete your development and now you want to push the code to main branch. At that time, you want to push only the changes what you have performed. 18. I got to take some files which are greater than 15 GB, one file from the Linux server. could you provide a command.

</details>

<details>
<summary>94. The difference between a 10 LPA and a 35 LPA DevOps Engineer?</summary>

→ How deeply they understand 𝐊𝐮𝐛𝐞𝐫𝐧𝐞𝐭𝐞𝐬 𝐢𝐧 𝐫𝐞𝐚𝐥-𝐰𝐨𝐫𝐥𝐝 𝐬𝐜𝐞𝐧𝐚𝐫𝐢𝐨𝐬.

</details>

<details>
<summary>95. 3. Your service is not accessible externally - where do you start troubleshooting?</summary>

→ 4. Explain how you’d handle a failed rollout during a deployment.

</details>

<details>
<summary>96. 9. What’s your strategy for backup and restore in a cluster?</summary>

→ Kubernetes controllers compare actual state with the declared spec and create or replace resources to match it. Inspect status, events, and logs to troubleshoot. Example: a Deployment creates a replacement pod when one fails.

</details>

<details>
<summary>97. 10. How do you implement auto-scaling when traffic fluctuates heavily?</summary>

→ These are the 𝐬𝐚𝐦𝐞 𝐬𝐜𝐞𝐧𝐚𝐫𝐢𝐨𝐬 that help engineers move from writing manifests to 𝐝𝐞𝐬𝐢𝐠𝐧𝐢𝐧𝐠 𝐫𝐞𝐬𝐢𝐥𝐢𝐞𝐧𝐭 𝐜𝐥𝐮𝐬𝐭𝐞𝐫𝐬 - and that’s where the big offers come in.

</details>

<details>
<summary>98. 3️⃣ How would you restrict application access to only 500 users?</summary>

→ I would use Amazon Cognito or AWS IAM Identity Center to manage user access. I would create an approved group of 500 users and allow only those users to access the application. All other users would be denied access. Azure equivalent: use Azure Entra ID security groups and allow only the 500 approved users to access the application.

</details>

<details>
<summary>99. 5️⃣ What are static pods, and when are they used?</summary>

→ Static pods are managed directly by the Kubelet instead of the Kubernetes API server. They are created using YAML files stored on the worker node. They are mainly used to run critical Kubernetes components like the API server, etcd, and controller manager.

</details>

<details>
<summary>100. How do readiness, liveness and startup probes differ?</summary>

→ Liveness probe: Checks whether the application is still running properly. If it fails repeatedly, Kubernetes restarts the container. Example: Application becomes unresponsive or hangs.

</details>

<details>
<summary>101. How do you manage remote state and state locking?</summary>

→ Store state in a secured remote backend and enable locking so only one apply changes it at a time. Turn on versioning and limit access. Example: an S3 backend uses a lock table to prevent concurrent applies.

</details>

<details>
<summary>102. How do you implement plan and apply stages with manual approval?</summary>

→ Run fmt, validate, and plan on the proposed change; publish the plan for review; require an authorized approval before applying that saved plan. Example: production apply requires a second reviewer.

</details>

<details>
<summary>103. How do you identify developer friction?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>

<details>
<summary>104. What metrics would you use to measure developer productivity?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>

<details>
<summary>105. How do you balance standardization with developer flexibility?</summary>

→ Measure developer friction and delivery outcomes, then provide self-service tools with secure defaults and clear ownership. Example: a template provisions a service repo and a tested deployment pipeline.

</details>

<details>
<summary>106. How do you design alerting to avoid alert fatigue?</summary>

→ Define a PromQL condition with a duration so brief spikes do not page, then route alerts through Alertmanager to the right team. Example: alert when 5xx rate exceeds 5% for five minutes.

</details>

<details>
<summary>107. How would you recover with minimal customer impact?</summary>

→ First, I would identify which services are running on different versions. I would check pod health and deployment status in AKS. Then I would roll back the affected services to the previous stable versions to maintain compatibility and restore service. After recovery, I would verify all services are running on the correct versions and check application health using Azure Monitor and Application Insights. Step-by-step recovery Identify: Check which services have failed or are running different versions. Check health: Review pod status, logs, and deployment events. Rollback: Roll back affected deployments to the previous stable versions. Verify: Ensure all services are compatible and healthy.

</details>

<details>
<summary>108. What would you investigate next?</summary>

→ First, I would check the pod events using kubectl describe pod. Since there are no application errors in the logs, I would investigate OOMKilled events, CPU and memory limits, and liveness probe failures. I would also check whether the container is exiting because of an incorrect command or configuration. I would use Azure Monitor to check resource usage and identify the root cause. Step-by-step troubleshooting Pod events: Check restart reasons and events. Memory: Check whether the container is getting OOMKilled. Probes: Check liveness and readiness probe configuration. Resources: Check CPU and memory requests and limits.

</details>

<details>
<summary>109. What would be your next steps?</summary>

→ First, I would not rely only on infrastructure dashboards. I would use Application Insights to check actual user response times, failed requests, and dependency performance. Then I would investigate database queries, API calls, and network latency. I would also check individual AKS pods for resource issues. Based on the findings, I would identify the bottleneck and fix it. Step-by-step troubleshooting Application Insights: Check actual request duration and failed requests. Dependencies: Check database response time and external API calls. AKS: Check individual pod CPU, memory, and restarts. Network: Check DNS resolution, service connectivity, and latency.

</details>

<details>
<summary>110. Where would you start?</summary>

→ First, I would use Azure Cost Management to identify expensive and underutilized resources. Then I would right-size AKS node pools, use autoscaling to match demand, remove unused resources, and optimize storage costs. I would monitor CPU, memory, and application performance after each change to ensure availability is not affected. Where I would start Cost analysis: Identify high-cost Azure resources using Azure Cost Management. AKS: Right-size node pools and enable Cluster Autoscaler. Scaling: Use Horizontal Pod Autoscaler (HPA) to scale pods based on demand. Storage: Remove unused disks and optimize storage.

</details>

<details>
<summary>111. 9. How do you secure privileged access across subscriptions using RBAC, PIM and Conditional Access?</summary>

→ Use RBAC for least privilege, PIM for time-limited just-in-time role activation, and Conditional Access for identity and device requirements. Audit activation. Example: an operator activates Contributor for one hour with MFA.

</details>

<details>
<summary>112. 22. How do you establish secure database connectivity?</summary>

→ Keep the database private, allow inbound access only from the application security group, require TLS, and use managed identity or a secret manager for credentials. Example: permit app-subnet TCP 5432 to PostgreSQL.

</details>

<details>
<summary>113. 25. Do you have any questions for us?</summary>

→ Ask about the team goals, on-call expectations, platform roadmap, and how success is measured. Example: ?What reliability or delivery problem would you like this role to improve first??

</details>


## Advanced Level

<details>
<summary>1. 3. How do you handle pressure situations — like production bugs or urgent client requirements?</summary>

→ Give a specific example: state the impact, explain how you set priorities and communicated, describe the mitigation, and share the outcome. Example: during an outage, stabilize service first and defer lower-risk work with stakeholder agreement.

</details>

<details>
<summary>2. 1️⃣7️⃣ How do you handle a production failure or outage?</summary>

→ Confirm impact, check dashboards and recent changes, inspect logs and dependency health, then mitigate with a rollback or traffic shift. Verify the user path and communicate status. Example: restore the last healthy release before deeper debugging.

</details>

<details>
<summary>3. What was the last production issue you faced and how did you resolve it?</summary>

→ Use a real incident from your experience and explain the impact, investigation, fix, and prevention. Example structure: ?A release increased API errors; I checked dashboards and logs, rolled back the release, then added a smoke test.? Replace this with an incident you actually handled.

</details>

<details>
<summary>4. 9️⃣ How do you implement GitOps in production?</summary>

→ GitHub Actions starts from workflow events such as push, pull_request, schedule, or workflow_dispatch. Define event filters in the on block. Example: run tests for every pull request targeting main.

</details>

<details>
<summary>5. 1️⃣2️⃣ How would you migrate a monolithic app to microservices?</summary>

→ Start by identifying domain boundaries and extract one low-risk capability behind an API; add observability and automated tests before moving more. Avoid a full rewrite. Example: move notifications to a separate service while the core app remains unchanged.

</details>

<details>
<summary>6. 1️⃣4️⃣ How do you design disaster recovery with defined RTO &amp; RPO?</summary>

→ RTO is the maximum acceptable recovery time; RPO is the maximum acceptable data loss. Choose replication and backup based on those targets, then test failover. Example: a 15-minute RPO needs replication or backups no more than 15 minutes behind.

</details>

<details>
<summary>7. 1️⃣5️⃣ Production server CPU is 100% at 2 AM – what is your first action?</summary>

→ Round 1: Kubernetes &amp; Networking Foundation

</details>

<details>
<summary>8. • How do you prevent broken code from reaching production?</summary>

→ Require pull-request review, automated tests, linting and policy checks, then use protected environments and approvals for production. Example: reject a Terraform plan that exposes a public database.

</details>

<details>
<summary>9. 16. You changed the backend from local to S3. How do you migrate the existing state to the new backend?</summary>

→ Use IAM roles instead of stored keys, private subnets for workloads, security groups with narrow rules, and monitoring for health and cost. Example: EC2 accesses S3 through its instance role and an S3 endpoint.

</details>

<details>
<summary>10. 17. Explain a 3-Tier Architecture. How would you set it up for a banking application?</summary>

→ Separate presentation, application, and data tiers into controlled network zones. Put a load balancer in front of web nodes, keep app and database tiers private, and encrypt and audit data. Example: the web tier can call the API tier, but only the API tier can reach the database.

</details>

<details>
<summary>11. But can you debug why it’s crashing at 2 AM when the production traffic spikes?</summary>

→ That’s what companies actually pay for.

</details>

<details>
<summary>12. 5. How would you optimize resource requests and limits in a production cluster?</summary>

→ Kubernetes controllers compare actual state with the declared spec and create or replace resources to match it. Inspect status, events, and logs to troubleshoot. Example: a Deployment creates a replacement pod when one fails.

</details>

<details>
<summary>13. How do you prevent accidental production infrastructure changes?</summary>

→ Require pull-request review, automated tests, linting and policy checks, then use protected environments and approvals for production. Example: reject a Terraform plan that exposes a public database.

</details>

<details>
<summary>14. How would you investigate intermittent production failures?</summary>

→ Confirm impact, check dashboards and recent changes, inspect logs and dependency health, then mitigate with a rollback or traffic shift. Verify the user path and communicate status. Example: restore the last healthy release before deeper debugging.

</details>

<details>
<summary>15. How would you isolate the root cause?</summary>

→ First, I would check the GitHub Actions logs to identify which stage is failing. Since there are no pipeline changes, I would check external dependencies such as GitHub-hosted runners, Azure service connections, expired credentials, and third-party actions. I would also check Azure resource availability and permissions. Once I identify the issue, I would fix it, rerun the pipeline, and verify the deployment to AKS.” Step-by-step troubleshooting GitHub Actions: Check workflow logs and identify the failing job or step. Runner: Check whether the GitHub-hosted runner or self-hosted runner has issues. Authentication: Check expired secrets, service principals, and Azure permissions.

</details>

<details>
<summary>16. How would you approach the migration without disrupting production?</summary>

→ First, I would understand the existing Azure infrastructure and document all resources. Then I would write Terraform configurations and import the existing resources into Terraform state instead of recreating them. I would run terraform plan to verify that Terraform doesn't propose unwanted changes. Once everything looks correct, I would manage future infrastructure changes through Terraform and CI/CD pipelines. Step-by-step approach Assessment: Identify existing Azure resources and dependencies. Terraform code: Create reusable Terraform modules. Import: Import existing resources into Terraform state. State management: Store state securely in Azure Blob Storage.

</details>

<details>
<summary>17. 19. If a bug appears in production, how do you resolve it?</summary>

→ ☁️ 𝗔𝗪𝗦

</details>

