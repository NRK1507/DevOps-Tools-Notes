# Linux for DevOps & Platform Engineers

A practical learning path from Linux fundamentals to production troubleshooting. Topics progress from beginner commands to the tools commonly used by DevOps and Platform Engineers in operations, automation, and incident response.

## Learning Path

| # | Topic | Folder | Focus |
| --- | --- | --- | --- |
| 01 | Basics | [Topic](01-basics/Introduction.md) · [Assessment](01-basics/assessment.md) | Shell, navigation, commands, exit codes, redirection |
| 02 | File Management | [Topic](02-file-management/permissions.md) · [Assessment](02-file-management/assessment.md) | Files, search, permissions, archives, Vim |
| 03 | System & Processes | [Packages](03-system/package-management.md) · [Processes](03-system/process-management.md) · [Monitoring](03-system/system-monitoring.md) · [Assessment](03-system/assessment.md) | Package managers, processes, host monitoring |
| 04 | Users & Access Control | [Topic](04-users%20%26%20Access%20Control/users.md) · [Assessment](04-users%20%26%20Access%20Control/assessment.md) | Accounts, groups, sudo, least privilege |
| 05 | Networking | [Topic](05-networking/networking.md) · [Assessment](05-networking/assessment.md) | IP, DNS, routes, ports, connectivity |
| 06 | Services | [Topic](06-services/service_management.md) · [Assessment](06-services/assessment.md) | systemd, journalctl, service units |
| 07 | DevOps Use Cases | [Topic](07-devops-usecases/usecases.md) · [Assessment](07-devops-usecases/assessment.md) | Production incident workflows and automation |
| 08 | Filesystem | [Topic](08-filesystem/filesystem.md) · [Assessment](08-filesystem/assessment.md) | Capacity, inodes, mounts, storage |
| 09 | Logs & Debugging | [Topic](09-logs-and-debugging/log_and_debug.md) · [Assessment](09-logs-and-debugging/assessment.md) | Journal, log search, rotation, investigation |

## How to Use This Reference

- Start with sections 01–02, then work through the sections in order.
- **Important** labels and practical examples emphasize commands used frequently in production operations.
- Check command availability and distribution differences before using examples: Linux distributions, package managers, service managers, and optional utilities vary.
- Practice in a disposable Linux VM or container. Understand the effect of commands that change permissions, accounts, services, mounts, packages, or data before running them on production hosts.
- Use local help (`man command`, `command --help`) to inspect options on the target system.

## Outcomes

After working through these sections, you should be able to inspect a Linux host, manage files and access, troubleshoot processes and network paths, operate systemd services, and investigate common production incidents with a clear sequence of checks.
