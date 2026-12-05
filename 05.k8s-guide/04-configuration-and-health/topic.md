# Application Configuration and Health

Keep application configuration separate from container images so the same image can move through environments. Kubernetes provides ConfigMaps for non-sensitive configuration and Secrets for sensitive values. Both are namespaced API objects and need access controls; a Secret is not encrypted merely because its name says “Secret.”

## ConfigMaps and Secrets

```bash
kubectl create configmap app-settings --from-literal=LOG_LEVEL=info -n demo
kubectl create secret generic db-auth --from-literal=username=app -n demo
kubectl get configmap,secret -n demo
```

Avoid literal passwords in commands: they can remain in shell history and process metadata. In real use, source secret values from an approved secret manager or protected pipeline and restrict who can read them. Do not commit base64-encoded Secret data as if it were encrypted.

Mount configuration as environment variables or files. Environment-variable changes generally require a container restart to take effect; mounted ConfigMap files can update eventually, but the application must reread them. Prefer explicit versioned rollout triggers for predictable configuration changes.

```yaml
envFrom:
  - configMapRef:
      name: app-settings
```

For a secret, reference only the needed key or mount it as a file. Limit the RBAC permission to read Secrets and avoid exposing their values in command output or tickets.

## Probes and startup behavior

| Probe | Question it answers | Failure effect |
| --- | --- | --- |
| Startup | Has a slow-starting process finished initializing? | Delays liveness and readiness checks until startup succeeds |
| Readiness | Should this Pod receive new traffic now? | Removes it from ready Service endpoints while it fails |
| Liveness | Is the process stuck and should kubelet restart it? | Repeated failures restart the container |

```yaml
startupProbe:
  httpGet: { path: /health/startup, port: http }
  failureThreshold: 30
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /health/ready, port: http }
  periodSeconds: 5
livenessProbe:
  httpGet: { path: /health/live, port: http }
  periodSeconds: 10
```

Set timeouts, thresholds, and endpoints to match real startup and recovery behavior. A liveness check should not fail just because a dependent service is briefly unavailable; that can cause a restart storm. Readiness should represent ability to serve the request.

**Important:** A failing readiness probe stops traffic to the Pod but does not restart it. A failing liveness or startup probe can restart it.

## Init and sidecar containers

Init containers run to completion before application containers start. Use them for bounded setup or prerequisite checks; avoid fragile designs that duplicate orchestration logic. Sidecars run alongside the application to provide supporting functions such as proxying or log shipping. Keep their resource needs and lifecycle behavior in mind.

## Inspect a configuration or health failure

```bash
kubectl describe pod <pod> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl logs <pod> -c <container> -n <namespace> --previous
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[*].lastState}' -n <namespace>
```

Check Events for missing keys, mount errors, and probe failures. Use `kubectl rollout restart deployment/<name>` only when a restart is the intended remedy; first determine which configuration source changed and whether the restart is safe.
