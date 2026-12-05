# Docker for DevOps & Platform Engineers

A practical learning path from Docker fundamentals to production security and incident response. Each level has its own topic file and assessment so you can learn and check understanding in manageable steps.

## Learning Path

| # | Level | Topic | Assessment | Focus |
| --- | --- | --- | --- | --- |
| 01 | Basic | [Topic](01-basic/topic.md) | [Assessment](01-basic/assessment.md) | Docker model, CLI, images, registries, containers |
| 02 | Intermediate | [Topic](02-intermediate/topic.md) | [Assessment](02-intermediate/assessment.md) | Runtime configuration, builds, networking, volumes, Compose |
| 03 | Advanced | [Topic](03-advanced/topic.md) | [Assessment](03-advanced/assessment.md) | Hardening, production operations, cleanup, troubleshooting |

## How to Use This Guide

1. Follow levels 01–03 in order; complete each assessment before moving on.
2. **Important** notes in the topic files highlight commands and decisions frequently used in DevOps and Platform Engineering.
3. Practice in a disposable environment. Before changing a remote workload, verify the Docker context and target host.
4. Review the target before removing containers, images, or volumes. Keep credentials out of Dockerfiles, images, and committed configuration.
5. Docker behavior depends on Engine, Compose, builder, OS, and runtime configuration. Check the installed version and team policy.

The assessments focus on practical command use and operations scenarios. For the repository's broader interview Q&A, see [Docker Q&A](../Question%20%26%20Answers/4.Docker_QnA.md).

## Learning Outcomes

You should be able to operate Docker from the CLI, build and deliver predictable images, troubleshoot container startup and connectivity, manage persistent data, secure runtime configuration, and handle common production incidents.

## Official References

- [Docker Engine overview](https://docs.docker.com/engine/)
- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [Dockerfile build best practices](https://docs.docker.com/build/building/best-practices/)
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Compose quickstart](https://docs.docker.com/compose/gettingstarted/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
