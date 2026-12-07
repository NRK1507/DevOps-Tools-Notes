# Helm Charts for DevOps & Platform Engineers

A practical path from Helm basics to chart development and production release support. It follows the same topic and assessment pattern as the Linux and Kubernetes guides: learn a level, then check your understanding with its assessment.

## Learning Path

| # | Level | Topic | Assessment | Focus |
| --- | --- | --- | --- | --- |
| 01 | Basic | [Topic](01-basic/topic.md) | [Assessment](01-basic/assessment.md) | Helm concepts, chart layout, repositories, values, render and install |
| 02 | Intermediate | [Topic](02-intermediate/topic.md) | [Assessment](02-intermediate/assessment.md) | Go templates, reusable helpers, dependencies, chart testing and packaging |
| 03 | Advanced | [Topic](03-advanced/topic.md) | [Assessment](03-advanced/assessment.md) | Safe releases, rollback, OCI, security, CI/CD and production troubleshooting |

## How to Use This Guide

1. Work through the levels in order and complete each assessment before moving on.
2. **Important** labels highlight commands and decisions used often by DevOps and Platform Engineers.
3. Use a disposable cluster for install, upgrade, hook, and rollback practice. Check `kubectl config current-context` before changes.
4. Render and review manifests before a cluster change. Pin the chart version and keep environment values under version control; keep secrets in an approved secret manager.
5. Helm behavior and flags can differ between Helm 3 and Helm 4. Run `helm version` and `helm <command> --help` on the runner or workstation you will use.
6. A successful Helm operation means Kubernetes accepted or reconciled resources according to Helm's checks; it does not prove application-level health or reverse external side effects such as database migrations.

## Learning Outcomes

You should be able to inspect and configure third-party charts, create and validate a maintainable chart, promote pinned artifacts through environments, troubleshoot an unhealthy release, and choose a recovery path that accounts for stateful resources and external changes.

## Reference Material

The supplied `Helm-chat.pdf` was reviewed as the requested source. It is image-based and has no readable text layer in this environment, so the guide uses plain-English Helm explanations and fills out the practical chart development, security, release, and support topics using the official Helm references below.

- [Helm documentation](https://helm.sh/docs/)
- [Chart format and templates](https://helm.sh/docs/topics/charts/)
- [Chart best practices](https://helm.sh/docs/chart_best_practices/)
- [Helm command reference](https://helm.sh/docs/helm/)
- [OCI registries](https://helm.sh/docs/topics/registries/)

The Kubernetes guide already covers the broader relationship between Helm, Operators, and GitOps. See [Helm, Operators, and GitOps](../05.k8s-guide/09-helm-operators-gitops/topic.md) for that overview.
