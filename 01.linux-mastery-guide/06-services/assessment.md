# Assessment: Service Management with systemd

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: How do you inspect a service's current state, activity, and boot enablement?</strong></summary>

```bash
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

These answer different questions: detailed state, currently active state, and whether it starts at boot.
</details>

<details>
<summary><strong>2. Basic: Start a service now and ensure it starts on future boots in one command.</strong></summary>

```bash
sudo systemctl enable --now nginx
```

Use `disable --now` to disable and stop it. Confirm the impact before stopping production services.
</details>

<details>
<summary><strong>3. Intermediate: When is <code>reload</code> preferable to <code>restart</code>, and what should you verify first?</strong></summary>

`reload` may apply configuration with less disruption, if supported by the service. Validate configuration using the application's own check command, then reload and verify status/logs. `restart` stops and starts the service and may interrupt traffic.
</details>

<details>
<summary><strong>4. Basic: Show the most recent 100 service log entries, follow new entries, and inspect today's entries.</strong></summary>

```bash
journalctl -u nginx -n 100
journalctl -u nginx -f
journalctl -u nginx --since today
```

Use `--no-pager` for automation-friendly output and specify timezone-aware time windows during incident analysis.
</details>

<details>
<summary><strong>5. Intermediate: A unit file was changed but systemd still seems to use its old definition. What next?</strong></summary>

```bash
sudo systemctl daemon-reload
systemctl cat nginx
systemctl show nginx -p ExecStart -p User -p FragmentPath
```

`daemon-reload` makes systemd reread unit definitions. It does not itself restart the service.
</details>

<details>
<summary><strong>6. Intermediate: Where should local unit changes go, and why avoid editing a package-owned unit directly?</strong></summary>

Use `sudo systemctl edit service` to create an override or place a local unit under `/etc/systemd/system/`. Package-owned files may be replaced during upgrades. Inspect the merged definition with `systemctl cat`.
</details>

<details>
<summary><strong>7. Scenario: A custom worker should run without root, start after network readiness, and restart on failure. What unit settings support this?</strong></summary>

Use `User=worker`, `Group=worker`, absolute `ExecStart=`, and suitable `WorkingDirectory=` in `[Service]`; add `Restart=on-failure` and `RestartSec=5`. In `[Unit]`, use `After=network-online.target` with `Wants=network-online.target` when the application requires network readiness. Then reload systemd, enable/start the unit, and inspect status and journal.
</details>

<details>
<summary><strong>8. Scenario: A service enters a restart loop after deployment. What evidence do you collect before changing its restart policy?</strong></summary>

```bash
systemctl status app.service
journalctl -u app.service --since '-15 min' --no-pager
systemctl cat app.service
systemctl --failed
```

Check the process exit reason, configuration validation, executable and permissions, user, environment, and recent deployment changes. Fix the underlying failure or roll back rather than hiding it by disabling restart behavior.
</details>
