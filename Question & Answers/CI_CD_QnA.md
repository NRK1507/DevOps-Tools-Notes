# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# CI/CD


## Basic Level

<details>
<summary>1. What is an artifact and how is it used between pipelines?</summary>



? An artifact is a versioned output of a build, such as a package or container image. Store it in an artifact registry and promote the same immutable artifact through test and production instead of rebuilding it.

</details>




## Intermediate Level

<details>
<summary>1. 🔹 Have you used pipeline templates in your projects?</summary>

→ Yes, I use YAML pipeline templates heavily. They help standardize our build and deployment steps across all services. For example, I keep build, test, security scans, Terraform validation, and AKS deployment logic in separate templates, and each environment’s pipeline simply imports them. This eliminates duplication, improves maintainability, and ensures governance and security steps are consistent everywhere. Example (Azure DevOps) Parent pipeline (azure-pipelines.yml): stages: - stage: Build

</details>

<details>
<summary>2. ✅ How do you create dynamic environments (preview environments) on every PR using pipelines?</summary>

→ Create a short-lived environment per pull request using a unique name, deploy the PR artifact, and destroy it when the PR closes. Example: preview-pr-42.example.com points to the PR namespace.

</details>

<details>
<summary>3. ✅ How would you monitor pipeline success rate and MTTR (Mean Time to Recovery) trends?</summary>

→ ✅ Tech Round

</details>

<details>
<summary>4. How would you implement blue-green or canary deployments?</summary>

→ Blue-green switches traffic between two full environments; canary sends a small share to the new version; rolling replaces instances gradually. Choose based on risk and capacity. Example: send 5% to a canary, compare errors, then increase traffic.

</details>

<details>
<summary>5. How do you handle pipeline failures or rollbacks?</summary>

→ Keep immutable artifacts and the last known good version, deploy with health gates, and automatically stop or roll back when errors rise. Use backward-compatible database changes. Example: switch the service back to image v1 if readiness fails after v2.

</details>

<details>
<summary>6. A Deployment is stuck in "progressing" state — how do you troubleshoot?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>7. Why choose Declarative Pipeline over Scripted Pipeline?</summary>

→ Declarative pipelines describe stages and conditions in a standard structure, so they are easier to validate and review. Scripted pipelines offer more flexibility but can become harder to maintain. Example: use declarative stages for build, test, scan, and deploy.

</details>

<details>
<summary>8. 3️⃣ Can you describe the CI/CD workflow in your project?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>9. 6️⃣ Which CI/CD tool are you most comfortable with and why?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>10. 🔟 How do you identify errors or pipeline failures?</summary>

→ Open the failed run and find the first failing step, then inspect its logs, inputs, credentials, and recent dependency changes. Reproduce safely and rerun only after fixing the cause. Example: expired registry credentials often fail at image push.

</details>

<details>
<summary>11. 1️⃣1️⃣ What steps do you follow before deployment?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>12. 1️⃣9️⃣ What are the different deployment stages you follow?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>13. 2️⃣3️⃣ What is Gradle in Java-based deployments?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>14. Explain pipeline as code?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>15. What stages you use in CI/CD?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>16. How do you trigger pipeline automatically?</summary>

→ Configure an event such as a push, pull request, schedule, or manual dispatch, and use branch/path filters to avoid unnecessary runs. Example: run tests on pull requests and deploy after a protected main-branch merge.

</details>

<details>
<summary>17. Explain pod, deployment, service?</summary>

→ Trace traffic from client to Service to ready pod endpoints. Check labels, ports, DNS, routes, policies, and CNI logs. Example: kubectl get endpoints shows whether the Service has healthy backends.

</details>

<details>
<summary>18. Q: Your pipeline passes, but SonarQube shows the Quality Gate as failed. Why?</summary>

→ A: The build can succeed while code quality checks fail. I’d review Quality Gate conditions like coverage, bugs, or code smells that block promotion.

</details>

<details>
<summary>19. Q: SonarQube analysis works locally but fails in CI. What’s going on?</summary>

→ A: CI may be missing authentication tokens, project keys, or proper branch configuration. I’d verify scanner settings and environment variables.

</details>

<details>
<summary>20. Q: SonarCloud shows low code coverage even though tests ran. Why?</summary>

→ A: Coverage reports might not be generated or correctly linked. I’d ensure the coverage report path is configured and matches the test framework output.

</details>

<details>
<summary>21. Q: SonarQube reports many false-positive issues. How do you handle it?</summary>

→ A: I’d review and mark them as false positives or adjust rule severity and profiles to reduce noise without hiding real issues.

</details>

<details>
<summary>22. Q: SonarCloud isn’t showing PR decoration. What could be wrong?</summary>

→ A: The SCM integration may be missing permissions or webhook setup. I’d check repository access and PR analysis configuration.

</details>

<details>
<summary>23. Q: SonarQube is not analyzing a specific module in a multi-module project. Why?</summary>

→ A: The module may be excluded or misconfigured in the scanner settings. I’d verify module paths and project structure configuration.

</details>

<details>
<summary>24. Q: The Quality Gate status is “skipped” for a pipeline run. Why does this happen?</summary>

→ A: The analysis might not be linked to the correct branch or PR. I’d check scanner parameters and ensure the pipeline is triggering the analysis properly.

</details>

<details>
<summary>25. 👉 This looks “fast” on paper. Why is this a bad pipeline design?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>26. How do you reuse workflows across repositories?</summary>

→ Put common jobs in a versioned reusable workflow or template with clear inputs and outputs. Pin trusted versions and allow team-specific parameters. Example: one shared build workflow accepts the runtime and test command.

</details>

<details>
<summary>27. How to manage large workflow files efficiently?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>28. What’s the difference between public and private workflow repositories?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>29. How to implement workflow concurrency?</summary>

→ Use a concurrency group keyed by branch or environment and cancel superseded runs where safe. This prevents overlapping deployments. Example: allow only one production deploy at a time.

</details>

<details>
<summary>30. How do you handle failed workflows?</summary>

→ Every round gave me an opportunity to deep-dive into Kubernetes, Docker, Terraform, and GitHub Actions, along with real-world DevOps problem-solving — exactly the kind of challenges I enjoy tackling every day! 💪

</details>

<details>
<summary>31. 7) If your CI/CD pipeline starts taking longer than expected to execute, how would you investigate and resolve the issue?</summary>

→ Measure stage durations first, then cache dependencies, parallelize independent tests, and avoid rebuilding the same artifact. Keep required security checks. Example: run unit and lint jobs in parallel and reuse the built image.

</details>

<details>
<summary>32. 8) Can you walk me through the different stages of your CI/CD pipeline and explain their purpose?</summary>

→ Typical stages are checkout, build, tests, security checks, artifact publishing, and deployment with health verification. Example: publish one tested image, then promote that same tag to staging and production.

</details>

<details>
<summary>33. 1️⃣ How would you design a CI/CD pipeline for 50+ microservices with zero downtime deployment?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>34. 6️⃣ Blue-Green vs Canary vs Rolling deployment — when do you use each?</summary>

→ Blue-green switches traffic between two full environments; canary sends a small share to the new version; rolling replaces instances gradually. Choose based on risk and capacity. Example: send 5% to a canary, compare errors, then increase traffic.

</details>

<details>
<summary>35. 1️⃣1️⃣ How do you handle database schema changes in CI/CD?</summary>

→ Use backward-compatible expand-and-contract migrations: add the new schema, deploy code that supports both forms, migrate data, then remove the old schema later. Example: add a nullable column before deploying code that writes it.

</details>

<details>
<summary>36. 7. What is Blue/Green deployment?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>37. 9. How does a Canary Deployment work?</summary>

→ Blue-green switches traffic between two full environments; canary sends a small share to the new version; rolling replaces instances gradually. Choose based on risk and capacity. Example: send 5% to a canary, compare errors, then increase traffic.

</details>

<details>
<summary>38. 7. How do you debug a failed CI/CD pipeline in GitLab? What are the first things you check?**?</summary>

→ Open the failed run and find the first failing step, then inspect its logs, inputs, credentials, and recent dependency changes. Reproduce safely and rerun only after fixing the cause. Example: expired registry credentials often fail at image push.

</details>

<details>
<summary>39. • How would you design a CI/CD pipeline for a microservice application?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>40. • What steps exist in a typical CI/CD pipeline?</summary>

→ 5️⃣ Docker

</details>

<details>
<summary>41. 8. for application you choosen statful set the reason was? we can use simple deployment replicaset, whats the neccessity to use sets over there?</summary>

→ 9. suppose i ask you to deploy new version of image right now, what are the changes expected to be done before the deployment using helm 10. you are using helm iin which stage what code you used for this, at the time of build what its contribution there 11.when you rollback the current version what is happening behind the scencce 12. while rollback new replicatset created also will rollback 13.if you have two many lines in docker file how it will effect on my docker image 14. what is copy on right layer

</details>

<details>
<summary>42. • A deployment introduced a memory leak. Which signals expose it early?</summary>

→ ⸻

</details>

<details>
<summary>43. 2. What is CI/CD and why is it important?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>44. 2️⃣3️⃣ How do you use AI tools to improve DevOps and SRE workflows?</summary>

→ I use AI tools like GitHub Copilot and ChatGPT to generate pipeline scripts, troubleshoot errors, review configurations, and automate repetitive tasks. AI can also help analyze logs, identify possible root causes, and improve incident resolution time. I always validate AI-generated changes before applying them to production.” Real-world example: Use AI to analyze AKS pod logs and suggest possible causes of CrashLoopBackOff. Interview tip: AI helps improve automation, troubleshooting, and productivity, but production changes still require human validation.

</details>

<details>
<summary>45. How would you implement rollback in a CI/CD pipeline?</summary>

→ D. Platform engineering and developer experience This section is particularly important for your senior-level role.

</details>

<details>
<summary>46. How would you build a self-service deployment platform?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>47. 11. How would you bring a 35-minute CI/CD pipeline down using caching and parallel stages?</summary>

→ Measure stage durations first, then cache dependencies, parallelize independent tests, and avoid rebuilding the same artifact. Keep required security checks. Example: run unit and lint jobs in parallel and reuse the built image.

</details>

<details>
<summary>48. 13. How do you handle database schema rollbacks if a blue/green or canary deployment fails?</summary>

→ Blue-green switches traffic between two full environments; canary sends a small share to the new version; rolling replaces instances gradually. Choose based on risk and capacity. Example: send 5% to a canary, compare errors, then increase traffic.

</details>

<details>
<summary>49. 6. What is a webhook, and how is it used in CI/CD?</summary>

→ 7. Explain your CI/CD pipeline stages and how you ensure quality checks. 8 .Explain the folder structure of shared pipeline libraries and their integration with pipeline files. ☸️ 𝗞𝘂𝗯𝗲𝗿𝗻𝗲𝘁𝗲𝘀 &amp; 𝗧𝗲𝗿𝗿𝗮𝗳𝗼𝗿𝗺

</details>


## Advanced Level

<details>
<summary>1. How do you prevent bad configs from reaching production in a CI/CD pipeline?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>2. How would you ensure zero-downtime deployment during a critical update?</summary>

→ Define the pipeline as code, protect secrets, validate changes before deployment, and use approvals and health checks for production. Example: run tests and image scanning on each pull request.

</details>

<details>
<summary>3. 9. How do you design a rollback strategy for a failed production deployment?</summary>

→ Keep immutable artifacts and the last known good version, deploy with health gates, and automatically stop or roll back when errors rise. Use backward-compatible database changes. Example: switch the service back to image v1 if readiness fails after v2.

</details>

<details>
<summary>4. How do you perform zero-downtime deployments?</summary>

→ In AKS, I use Kubernetes Rolling Updates to deploy new application versions without interrupting existing traffic. I maintain multiple pod replicas and configure readiness and liveness probes. During deployment, Kubernetes gradually creates new pods and terminates old pods only after the new pods become ready. I also configure Pod Disruption Budgets to maintain minimum availability and monitor the deployment using Azure Monitor. If the new version causes issues, I roll back to the previous stable version." Important commands kubectl get pods

</details>

