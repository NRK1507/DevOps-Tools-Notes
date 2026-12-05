# Assessment: Observability and Troubleshooting

<details>
<summary><strong>1. A Pod is in CrashLoopBackOff. What is a useful first set of commands?</strong></summary>

```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -c <container> -n <namespace> --previous
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Then correlate the restart with config, probes, resource limits, and recent changes.
</details>

<details>
<summary><strong>2. An application Pod is Running but the Service has no ready backends. What do you inspect?</strong></summary>

Readiness conditions, Service selector and Pod labels, EndpointSlices, target port, namespace, and any recent probe failure.
</details>

<details>
<summary><strong>3. Why is `kubectl top` not enough to analyze a month-long memory leak?</strong></summary>

It is a point-in-time view. Use retained historical metrics and correlate them with deployments, traffic, and container restarts.
</details>

<details>
<summary><strong>4. What evidence should you collect before restarting a crashing container?</strong></summary>

Previous logs, exit code and last state, Events, probe status, recent rollout/config changes, and resource usage. A restart may erase useful transient evidence.
</details>

<details>
<summary><strong>5. What can explain `ImagePullBackOff`?</strong></summary>

A wrong image reference, missing tag/digest, registry connectivity or authorization failure, invalid imagePullSecret, or registry rate limiting.
</details>
