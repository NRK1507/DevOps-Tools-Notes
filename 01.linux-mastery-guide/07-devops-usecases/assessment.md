# Assessment: Practical DevOps Troubleshooting

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Scenario: A service is down after a deployment. What initial evidence do you collect?</strong></summary>

```bash
systemctl status app.service
journalctl -u app.service --since '-30 min' --no-pager
systemctl cat app.service
ps -ef | grep '[a]pp'
ss -lntp
```

Check exit state, recent logs, unit configuration, process existence, and port binding. Record the time and recent change; compare configuration with a known-good release.
</details>

<details>
<summary><strong>2. Scenario: A host reports “no space left on device.” Give a diagnostic sequence and name two different capacity limits.</strong></summary>

```bash
df -hT
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo lsof +L1
```

The host can run out of data blocks or inodes. Also check deleted-but-open files. Use supported retention or cleanup procedures; never remove active database files blindly.
</details>

<details>
<summary><strong>3. Scenario: A host is slow. How would you compare CPU, memory, run queue, and top CPU consumers?</strong></summary>

```bash
uptime
top
free -h
vmstat 1 5
ps -eo pid,user,%cpu,%mem,etime,cmd --sort=-%cpu | head -15
```

Correlate with application logs, request rate, and deployment time. Do not assume high load means CPU saturation; inspect run queue and I/O wait.
</details>

<details>
<summary><strong>4. Scenario: A client cannot reach an internal service by name. How do you distinguish DNS, route, port, and application problems?</strong></summary>

```bash
getent hosts service.internal
ip route get 10.0.2.15
curl -v --connect-timeout 3 http://service.internal:8080/health
ss -lntp
```

Test each layer separately: resolution, selected route, TCP connection, then HTTP response. Compare client-side and server-side checks and confirm network policy.
</details>

<details>
<summary><strong>5. Intermediate: Why should you capture evidence before restarting a stuck process?</strong></summary>

A restart may erase transient state, process-level evidence, and the exact failure context. Capture service status/logs, process details, resource usage, open files, and sockets first when safe and practical. Then use the service manager or documented recovery method.
</details>

<details>
<summary><strong>6. Intermediate: What safeguards belong in a deployment script that accepts a release name?</strong></summary>

Quote variables, validate required arguments and paths, use absolute paths, and fail on unexpected errors (`set -euo pipefail` in Bash, with careful pipeline handling). Test deployment and rollback outside production. Check that supplied paths cannot escape the intended release root.
</details>

<details>
<summary><strong>7. Scenario: Explain this release-switch pattern and one risk to validate before production use.</strong></summary>

```bash
ln -sfn "$release_dir" /opt/app/current.new
mv -Tf /opt/app/current.new /opt/app/current
```

It prepares a symlink to the release then renames it over the current pointer, reducing the window with a partially updated pointer on filesystems where rename is atomic. Validate GNU `mv` support, paths, filesystem behavior, application compatibility, and rollback before use.
</details>

<details>
<summary><strong>8. Intermediate: What is a good incident troubleshooting loop after the first checks?</strong></summary>

Record symptom, host, service, time, and recent changes; gather read-only evidence; form one testable hypothesis; run a targeted check; make the smallest reversible change; verify service health and error rates; document evidence and outcome.
</details>
