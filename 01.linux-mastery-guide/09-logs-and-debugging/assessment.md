# Assessment: Logs and Debugging

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: Show the last 100 entries for a service and follow new log entries.</strong></summary>

```bash
journalctl -u api.service -n 100
journalctl -u api.service -f
```

Some logs require `sudo`. Journald retention and persistence depend on system configuration.
</details>

<details>
<summary><strong>2. Intermediate: Query a service's logs for a 30-minute incident window and explain why timezone matters.</strong></summary>

```bash
journalctl -u api.service --since '2026-12-01 10:00' --until '2026-12-01 10:30'
timedatectl
```

Use the incident's timezone and verify clock synchronization so events from different hosts can be correlated correctly. For scripting, `--no-pager` is useful.
</details>

<details>
<summary><strong>3. Basic: Search a log case-insensitively for errors, failures, or timeouts and show the latest 100 matching lines.</strong></summary>

```bash
grep -nEi 'error|failed|timeout' app.log | tail -100
```

`-n` prints line numbers, `-E` enables alternation, and `-i` ignores case. Use `grep -F` when searching for a literal phrase.
</details>

<details>
<summary><strong>4. Intermediate: How can you summarize the most frequent first field in an access log? What assumption must you validate?</strong></summary>

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head
```

This assumes the first whitespace-separated field is the value of interest, such as a client IP. Validate the log format first; structured logs should be parsed with a format-aware tool such as `jq` for JSON.
</details>

<details>
<summary><strong>5. Scenario: An application log stopped growing after rotation. What do you inspect and what should the application support?</strong></summary>

Inspect the service's logrotate rules and whether the process still holds an old file open (`lsof +L1`). Applications should support reopening logs on the documented signal or write to journald/stdout so the platform can collect them. Follow the service-specific procedure.
</details>

<details>
<summary><strong>6. Intermediate: What does <code>logrotate -d</code> do, and why not force rotation casually?</strong></summary>

`logrotate -d /etc/logrotate.conf` runs in debug mode to inspect configuration behavior without performing normal rotations. Forcing rotation can invoke post-rotate actions, interrupt logging, or affect retention. Understand service-specific rules before using `-f`.
</details>

<details>
<summary><strong>7. Scenario: A log excerpt may contain credentials or tokens. What should you do before sharing it?</strong></summary>

Redact secrets while preserving relevant timestamps, error context, and correlation identifiers. Limit the excerpt to the needed time range and use approved secure channels. Avoid copying full logs when a targeted query is sufficient.
</details>

<details>
<summary><strong>8. Scenario: Outline a disciplined debugging workflow for an intermittent production error.</strong></summary>

Record host, service, symptom, time range, timezone, and recent changes. Correlate successful and failed requests across service and host logs. Check service state, resources, and network layers; form a testable hypothesis and run a targeted read-only check. Make a minimal reversible change, verify health/error rates, then document evidence and outcome.
</details>
