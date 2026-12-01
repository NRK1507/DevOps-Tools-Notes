# Practical DevOps Troubleshooting

These command sequences are starting points. Capture timestamps and evidence before changing a production host; follow service ownership and incident procedures.

## Service is down or deployment did not start

```bash
systemctl status app.service
journalctl -u app.service --since '-30 min' --no-pager
systemctl cat app.service
ps -ef | grep '[a]pp'
ss -lntp
```

Check exit status, recent logs, executable path, environment, user, permissions, and port binding. Compare the new release configuration with the last working version. Roll back using the deployment system when possible instead of making ad hoc edits.

## Disk or inode exhaustion

```bash
df -hT
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo lsof +L1
```

Identify the filesystem and largest path before cleanup. A deleted file held open by a process still consumes blocks. Do not delete active database files or logs blindly; use retention policy, log rotation, or supported application cleanup.

## High CPU, memory pressure, or slow host

```bash
uptime
top
free -h
vmstat 1 5
ps -eo pid,user,%cpu,%mem,etime,cmd --sort=-%cpu | head -15
```

Correlate resource usage with request rate, deployment time, and service logs. Check for OOM events with `journalctl -k -p warning` or `dmesg -T`; avoid restarting a process before capturing useful evidence.

## Connectivity failure

```bash
getent hosts service.internal
ip route get 10.0.2.15
curl -v --connect-timeout 3 http://service.internal:8080/health
ss -lntp
```

Separate name resolution, route, TCP connection, TLS, and application status. Compare from the client and server sides; confirm the intended source address and firewall policy.

## Safe command patterns for automation

```bash
#!/usr/bin/env bash
set -euo pipefail
release_dir="/opt/app/releases/${1:?usage: deploy.sh RELEASE}"
test -d "$release_dir"
ln -sfn "$release_dir" /opt/app/current.new
mv -Tf /opt/app/current.new /opt/app/current
```

Quote variables, validate inputs, use absolute paths, and make scripts fail on unexpected errors. Test deployment and rollback behavior outside production. Atomic symlink swaps can reduce the window in which a release path is inconsistent, but application compatibility and filesystem semantics still matter.
