# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Prometheus & Grafana


## Basic Level

<details>
<summary>1. What is observability, and how does it differ from monitoring?</summary>

→ Monitoring uses known metrics and alerts to check expected conditions. Observability combines metrics, logs, and traces so you can investigate unfamiliar problems and understand why they happened. Example: an alert shows high API latency; a trace shows that the database call is slow.

</details>

<details>
<summary>2. What are alerting rules in Prometheus or Grafana?</summary>

→ Define a PromQL condition with a duration so brief spikes do not page, then route alerts through Alertmanager to the right team. Example: alert when 5xx rate exceeds 5% for five minutes.

</details>



<details>
<summary>3. What are SLI, SLO and SLA?</summary>

→ An SLI is a measured reliability signal, an SLO is its target, and an SLA is a customer-facing commitment with consequences. Example: SLI is successful requests; SLO is 99.9% per month.

</details>


## Intermediate Level

<details>
<summary>1. ✅ How do you set up synthetic monitoring to test critical application endpoints proactively?</summary>

→ ✅ Explain how you’d implement distributed tracing for identifying latency in microservices.

</details>

<details>
<summary>2. How does Prometheus scrape metrics?</summary>

→ Prometheus discovers configured targets, periodically sends HTTP requests to their metrics endpoint, and stores the returned samples with labels. Example: a scrape job polls /metrics on each application instance every 30 seconds.

</details>

<details>
<summary>3. How would you implement centralised logging for microservices?</summary>

→ Combine metrics, logs, and traces so you can see system health and follow a request across services. Example: an alert shows elevated latency, and a trace identifies the slow database call.

</details>

<details>
<summary>4. What’s the role of tracing in distributed systems?</summary>

→ Everything you see above:

</details>

<details>
<summary>5. 2️⃣ Have you worked with monitoring and logging tools like Prometheus, Grafana, or the ELK Stack?</summary>

→ 🔹 CI/CD &amp; Automation

</details>

<details>
<summary>6. 2️⃣0️⃣ Which monitoring tools have you used?</summary>

→ Combine metrics, logs, and traces so you can see system health and follow a request across services. Example: an alert shows elevated latency, and a trace identifies the slow database call.

</details>



<details>
<summary>7. 2. Your team reports slow API response times, but CPU, memory, and request volume look stable. What non-obvious infra metrics do you check before suspecting the app layer?</summary>

→ Use top or ps to find the process, then check its logs and resource use before stopping it. Example: ps aux --sort=-%mem | head lists processes using the most memory.

</details>

<details>
<summary>8. 4. During an SRE review, your system passes SLO targets but still experiences user complaints. What hidden reliability gaps could explain this discrepancy?</summary>

→ Round 3 - Reliability Leadership &amp; Culture

</details>

<details>
<summary>9. Q: SonarQube analysis is slow on large repositories. How do you optimize it?</summary>

→ A: I’d exclude non-critical paths, tune analysis scope, and ensure adequate compute resources for the SonarQube server.

</details>

<details>
<summary>10. 8️⃣ What strategy would you use to reduce alert fatigue in monitoring systems?</summary>

→ Define a PromQL condition with a duration so brief spikes do not page, then route alerts through Alertmanager to the right team. Example: alert when 5xx rate exceeds 5% for five minutes.

</details>

<details>
<summary>11. • How do you investigate a slow API?</summary>

→ 💡 Pro Tip for DevOps Interviews Instead of only studying tools, build a simple real-world project: Example: • Create a small application • Containerize it with Docker • Build CI/CD pipeline

</details>

<details>
<summary>12. • Your monitoring didn’t detect an outage for 10 minutes. What went wrong?</summary>

→ ⸻

</details>

<details>
<summary>13. 1️⃣6️⃣ How would you monitor custom application metrics using Prometheus?</summary>

→ I would expose custom application metrics through a /metrics endpoint using a Prometheus client library. Then I would configure Prometheus to scrape that endpoint. Finally, I would use Grafana to visualize metrics like request count, response time, and error rate.

</details>

<details>
<summary>14. 1️⃣7️⃣ How do you configure Prometheus alerting rules and Alertmanager?</summary>

→ I configure alerting rules in Prometheus using PromQL. For example, if CPU usage goes above 80% for 5 minutes, Prometheus triggers an alert. Alertmanager receives the alert and sends notifications through email, Slack, or other configured channels.

</details>

<details>
<summary>15. 2️⃣0️⃣ How would you improve monitoring and alerting to reduce incident detection time?</summary>

→ I would use Prometheus and Grafana to monitor application and infrastructure metrics. I would configure alerts for CPU, memory, application errors, and response time. I would also send notifications through Alertmanager to Slack or email so the team can respond quickly. Interview tip: Use real-time monitoring, meaningful alerts, and proper notifications to detect issues early and reduce incident response time.

</details>

<details>
<summary>16. 2️⃣2️⃣ What is the difference between tracing and distributed tracing? Explain traces and spans.?</summary>

→ Tracing: Tracks a single request within an application. Distributed tracing: Tracks a request across multiple microservices. Traces and Spans: Trace: Represents the complete journey of a request. Span: Represents one individual operation within that request. Real-world example:

</details>

<details>
<summary>17. 16. How do you move a team away from noisy CPU/memory alerts toward SLI/SLO-based alerting?</summary>

→ =====================================================================================

</details>

<details>
<summary>18. 10. The project is slipping and stakeholders disagree on priorities. How do you manage scope, risks and expectations?</summary>

→ ======================================================================================

</details>

