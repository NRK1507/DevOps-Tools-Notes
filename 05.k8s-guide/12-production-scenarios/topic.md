# Production Scenarios and Interview Practice

Senior DevOps and Platform interviews often test how you investigate uncertainty, protect availability, and communicate risk. A strong answer states the target, gathers evidence, identifies the likely failure layer, proposes a reversible action, and explains how to verify recovery.

## Scenario 1: New release has no traffic

1. Confirm context, namespace, deployment revision, and change time.
2. Run `kubectl rollout status deployment/<name> -n <namespace>` and inspect Deployment/ReplicaSet/Pod Events.
3. Check image, readiness, Service selector, EndpointSlices, Ingress/Gateway route, DNS, TLS, and load balancer health.
4. Compare logs and metrics with the previous version.
5. Roll back only if the previous revision is safe and compatible; fix the source manifest or chart and verify user traffic.

```bash
kubectl rollout history deployment/api -n payments
kubectl rollout undo deployment/api -n payments
kubectl get endpointslices -n payments
```

## Scenario 2: Pods remain Pending after scale-up

Inspect Pod Events, requests, quotas, node allocatable capacity, taints, affinity, topology, and PVC binding. Determine whether the limiting factor is cluster capacity or a scheduling/storage constraint. Scale the appropriate node pool or adjust validated workload configuration; verify the autoscaler and cloud quota before promising new capacity.

## Scenario 3: Node is NotReady

Check Node conditions and timestamps, then inspect workload impact and replica placement. For self-managed nodes, review kubelet and runtime logs through the approved host access path; for managed nodes, check provider health and node-group events. Cordon/drain only after assessing capacity and disruption. Replace or repair the node using the platform runbook.

## Scenario 4: Secret leaked or access is too broad

Restrict exposure, rotate the credential at its source, update dependent workloads, and investigate audit and CI logs. Reduce RBAC, confirm the new credential works, and ensure the old value is revoked. Deleting a Secret alone does not erase all copies from Git history, logs, backups, or a running process.

## Interview answer framework

For “Pods are up but users see timeouts,” trace client → DNS → external load balancer → Ingress/Gateway → Service → ready EndpointSlice → Pod listener/dependencies. Separate DNS errors, connection refusal, and timeout. Use metrics and logs to narrow the layer, then verify each hop after the fix.

For “How do you safely upgrade a cluster?”, cover supported version path, compatibility and API deprecations, backup/restore, capacity and PDB review, staging rehearsal, control plane/node sequence, monitoring, rollback or recovery criteria, and stakeholder communication.

## Production change checklist

- Target context, namespace, owner, and change window are known.
- Desired state and image/chart versions are reviewed and repeatable.
- Readiness, replicas, resources, disruption budget, and dependencies are considered.
- Secrets and access follow policy; no credential values appear in output.
- Success and rollback signals are defined before the change.
- Post-change status, Events, service health, and monitoring are checked.

These steps are not a substitute for organization-specific incident, security, and change-control processes; they provide a practical reasoning structure for common Kubernetes operations.
