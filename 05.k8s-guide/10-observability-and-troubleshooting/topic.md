# Observability and Troubleshooting

A useful incident workflow gathers evidence from Kubernetes objects and from the application before taking action. Status, Events, logs, and metrics answer different questions. Use a narrow namespace and time window first, then expand if the cause is outside the workload.

## A repeatable triage sequence

1. Confirm context, namespace, affected service, and incident start time.
2. Check workload and Pod status, placement, and restarts.
3. Read recent Events and `describe` output for scheduling, mount, probe, and image errors.
4. Read current and previous container logs.
5. Check Service endpoints, DNS, routes, and policy if traffic is failing.
6. Compare resource usage, requests/limits, node conditions, and recent deployments.
7. Make the smallest safe change, observe recovery, and record the evidence.

```bash
kubectl config current-context
kubectl get deploy,rs,pods -n payments -o wide
kubectl get events -n payments --sort-by=.lastTimestamp
kubectl describe pod <pod> -n payments
kubectl logs <pod> -c <container> -n payments --since=30m
kubectl logs <pod> -c <container> -n payments --previous
kubectl top pods -n payments
```

Events are short-lived and may be aggregated. Centralize Events and logs for investigations that need longer retention. `kubectl top` depends on the metrics pipeline and is not a historical graph.

## Common symptoms

| Symptom | First checks |
| --- | --- |
| `Pending` | Pod Events, requests, quota, affinity/taints, PVC, node allocatable |
| `ImagePullBackOff` | Image name/tag/digest, registry reachability, pull secret, rate limit |
| `CrashLoopBackOff` | Previous logs, exit code, config, probes, memory limit |
| `OOMKilled` | Memory limit, working set trend, leaks, node pressure |
| `Running` but unavailable | Readiness, Service selector, EndpointSlices, port, DNS, NetworkPolicy |
| Node `NotReady` | Node conditions, kubelet/runtime, disk/memory pressure, CNI, provider health |

These are symptoms, not diagnoses. Avoid restarting a failing workload before collecting logs and Events if evidence matters or restart could worsen the issue.

## Debugging tools

```bash
kubectl get endpointslices -n payments
kubectl exec -it <pod> -c <container> -n payments -- sh
kubectl port-forward svc/api 8080:80 -n payments
kubectl debug pod/<pod> -it --image=busybox -n payments
kubectl debug node/<node> -it --image=busybox
```

`exec` and `port-forward` are useful for authorized short-lived diagnostics. `kubectl debug` features and permissions depend on cluster version and policy. A debug container may share Pod namespaces but not the same filesystem; node debugging can grant broad host access. Use approved images and clean up temporary resources.

## Monitoring and alerting

Metrics tools such as Prometheus can track request rate, errors, latency, saturation, restarts, resource pressure, and control-plane signals. Grafana visualizes metrics but is not itself a metrics store. Logs, metrics, and traces should carry consistent service, namespace, workload, and version labels. Alert on user impact and actionable symptoms rather than every restart or transient Event.

**Less frequent reference:** `kubectl get --raw` can query API endpoints directly; it is useful for platform debugging but less portable and should not replace the documented API or dashboards.
