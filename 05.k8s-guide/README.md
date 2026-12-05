# Kubernetes for DevOps & Platform Engineers

A practical learning path from Kubernetes fundamentals to production support, security, and cluster operations. The guide uses the supplied Kubernetes PDFs as a topic reference and adds operational practices needed to work safely with real clusters.

## Learning Path

| # | Topic | Reference | Assessment | Focus |
| --- | --- | --- | --- | --- |
| 01 | Foundations and Cluster Access | [Topic](01-foundations/topic.md) | [Assessment](01-foundations/assessment.md) | Cluster model, control plane, contexts, namespaces |
| 02 | kubectl and Declarative Manifests | [Topic](02-kubectl-and-manifests/topic.md) | [Assessment](02-kubectl-and-manifests/assessment.md) | Inspect, author, validate, and apply YAML safely |
| 03 | Pods and Workload Controllers | [Topic](03-workloads/topic.md) | [Assessment](03-workloads/assessment.md) | Pods, Deployments, StatefulSets, DaemonSets, Jobs |
| 04 | Application Configuration and Health | [Topic](04-configuration-and-health/topic.md) | [Assessment](04-configuration-and-health/assessment.md) | ConfigMaps, Secrets, probes, init and sidecar containers |
| 05 | Services and Networking | [Topic](05-services-and-networking/topic.md) | [Assessment](05-services-and-networking/assessment.md) | DNS, Services, Ingress, CNI, NetworkPolicy |
| 06 | Storage | [Topic](06-storage/topic.md) | [Assessment](06-storage/assessment.md) | Volumes, PV/PVC, StorageClass, CSI, stateful data |
| 07 | Resources, Scheduling, and Scaling | [Topic](07-resources-scheduling-scaling/topic.md) | [Assessment](07-resources-scheduling-scaling/assessment.md) | Requests, limits, placement, HPA, capacity |
| 08 | Security and Access Control | [Topic](08-security-and-access/topic.md) | [Assessment](08-security-and-access/assessment.md) | RBAC, ServiceAccounts, Pod security, secrets, policies |
| 09 | Helm, Operators, and GitOps | [Topic](09-helm-operators-gitops/topic.md) | [Assessment](09-helm-operators-gitops/assessment.md) | Release management, CRDs, reconciliation, drift |
| 10 | Observability and Troubleshooting | [Topic](10-observability-and-troubleshooting/topic.md) | [Assessment](10-observability-and-troubleshooting/assessment.md) | Events, logs, metrics, debugging workflows |
| 11 | Cluster Operations and Reliability | [Topic](11-cluster-operations/topic.md) | [Assessment](11-cluster-operations/assessment.md) | Node maintenance, upgrades, HA, backup, disruption |
| 12 | Production Scenarios and Interview Practice | [Topic](12-production-scenarios/topic.md) | [Assessment](12-production-scenarios/assessment.md) | Incident reasoning and end-to-end runbooks |

## How to Use This Guide

1. Follow modules 01–12 in order. Complete each assessment before moving ahead.
2. **Important** labels highlight commands or decisions used often by DevOps and Platform Engineers.
3. Start in a disposable cluster such as kind or Minikube. Confirm the current context and namespace before every change.
4. Prefer version-controlled manifests and `kubectl apply` for repeatable changes. Review the diff and rollout before closing a change.
5. Kubernetes behavior depends on cluster version, distribution, CNI, CSI, admission policy, and cloud integration. Check the target cluster and provider documentation before using version-specific or privileged procedures.
6. Do not paste real credentials into command history, manifests, tickets, or chat. Kubernetes Secrets need access control and encryption at rest to protect sensitive values.

## Learning Outcomes

You should be able to deploy and operate common workloads, trace traffic from an Ingress or load balancer to a Pod, diagnose scheduling and application failures, use access controls safely, manage releases, and plan routine cluster maintenance with clear rollback and recovery steps.

## Reference Material

The supplied `K8s_handbook.pdf`, `K8s_full_tutorial.pdf`, and `K8s.pdf` informed the learning sequence. Some installation examples in tutorials are tied to old Kubernetes and cloud versions; use current distribution instructions for real clusters.

- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl command reference](https://kubernetes.io/docs/reference/kubectl/)
- [Kubernetes tasks](https://kubernetes.io/docs/tasks/)
- [Kubernetes security checklist](https://kubernetes.io/docs/concepts/security/security-checklist/)
