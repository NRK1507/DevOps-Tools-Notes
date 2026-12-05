# Service Management with systemd

`systemd` is the init and service manager on many distributions. A unit describes a service, socket, timer, mount, or other managed resource.

## Inspect and control services

```bash
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx       # asks service to reload config if supported
sudo systemctl enable --now nginx # enable at boot and start now
sudo systemctl disable --now nginx
```

Check `status` and logs after a change. `reload` is usually less disruptive than `restart`, but only works when the service supports it. Validate configuration with the application's own check command before reloading.

## Journald

```bash
journalctl -u nginx              # service logs
journalctl -u nginx -n 100        # latest 100 entries
journalctl -u nginx -f            # follow new entries
journalctl -u nginx --since today
journalctl -b -p warning          # warnings and higher since boot
journalctl --list-boots
```

Use `-o short-iso` for clear timestamps. Access to some system logs may require `sudo`. Journald retention and persistence depend on host configuration.

## Unit files and failed services

Common unit paths include `/etc/systemd/system/` (local overrides) and `/usr/lib/systemd/system/` or `/lib/systemd/system/` (package units). Do not edit package-owned unit files directly; create an override with `sudo systemctl edit service`.

```bash
systemctl cat nginx              # show unit and drop-ins
systemctl show nginx -p ExecStart -p User -p FragmentPath
systemctl --failed
sudo systemctl daemon-reload      # after editing unit definitions
```

## Minimal custom service example

Create `/etc/systemd/system/example-worker.service`:

```ini
[Unit]
Description=Example worker
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=worker
Group=worker
WorkingDirectory=/opt/example
ExecStart=/opt/example/bin/worker --config /etc/example/worker.yml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Use absolute executable paths, a dedicated unprivileged account, and explicit writable paths. Then run `sudo systemctl daemon-reload`, `sudo systemctl enable --now example-worker`, and inspect `systemctl status` plus `journalctl -u example-worker`. Confirm the process handles termination signals and does not restart-loop on permanent configuration errors.
