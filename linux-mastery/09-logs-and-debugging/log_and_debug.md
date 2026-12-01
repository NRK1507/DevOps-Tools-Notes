# Logs and Debugging

Start with the affected service, a narrow time window, and the exact error. Preserve timestamps and context; redact secrets before sharing log excerpts.

## Common log locations and journal

Logs may be in `/var/log/` or the systemd journal. Paths vary by distribution and application.

```bash
journalctl -u api.service --since '2026-12-01 10:00' --until '2026-12-01 10:30'
journalctl -u api.service -f
journalctl -k -p warning
tail -F /var/log/nginx/error.log
```

For incident queries, use the event's timezone and check clock synchronization with `timedatectl`. Journald's boot selector (`journalctl -b -1`) can inspect the previous boot when persistent journal data is available.

## Search, filter, and summarize

```bash
grep -nEi 'error|failed|timeout' app.log | tail -100
grep -F 'connection refused' app.log
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head
cut -d' ' -f1 access.log | sort | uniq -c | sort -nr | head
```

`grep -F` treats the search string literally. `awk`, `cut`, `sort`, and `uniq` are useful for quick summaries; confirm the log format before relying on a field position. Structured JSON logs are better queried with a JSON-aware tool such as `jq` when available.

## Rotation and collection

`logrotate` rotates and compresses files according to configuration, commonly in `/etc/logrotate.conf` and `/etc/logrotate.d/`. Inspect service-specific rules before forcing a rotation. Applications should support reopening log files or write to journald/stdout where the platform collects them.

```bash
logrotate -d /etc/logrotate.conf  # debug/dry-run configuration
```

Avoid `logrotate -f` on production without understanding the configured post-rotate actions. Ensure retention, permissions, and central log collection meet operational requirements.

## Debugging workflow

1. Record symptom, host, service, time range, and recent deployment/configuration changes.
2. Check service state and recent logs; correlate with host resource and network checks.
3. Form one hypothesis and run a targeted, read-only check.
4. Make the smallest reversible change, then verify health and error rate.
5. Preserve relevant evidence and document the outcome.

For a process that is stuck, inspect `ps`, `top`, open files, sockets, and logs before signaling or restarting it. For intermittent issues, compare successful and failed requests and use consistent timestamps across hosts.
