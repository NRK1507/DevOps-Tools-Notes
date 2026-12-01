# Assessment: File Management and Permissions

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: Which commands create a file and nested directories? Give an example.</strong></summary>

```bash
touch app.log
mkdir -p /opt/app/releases/2026
```

`mkdir -p` creates missing parent directories without failing if they already exist.
</details>

<details>
<summary><strong>2. Basic: How do you inspect the end of a growing log, and why use <code>tail -F</code>?</strong></summary>

```bash
tail -F /var/log/app/app.log
```

`-F` follows by filename and can resume following when a log is rotated and recreated. `less`, `head`, `tail`, `file`, `stat`, and `wc` provide other useful inspection views.
</details>

<details>
<summary><strong>3. Intermediate: Find yesterday's log files under <code>/var/log</code> and files over 500 MB under <code>/opt/app</code>.</strong></summary>

```bash
find /var/log -type f -name '*.log' -mtime 1
find /opt/app -type f -size +500M -print
```

`find` can filter by type, name, age, size, and many other attributes. Confirm the match list before deleting or changing files.
</details>

<details>
<summary><strong>4. Intermediate: A filesystem reports full. Which commands distinguish byte capacity from inode exhaustion and help find large directories?</strong></summary>

```bash
df -hT
df -i
du -sh /var/log/* 2>/dev/null | sort -h | tail
```

`df -hT` reports space and filesystem type; `df -i` reports inode use; `du` estimates directory usage. If the readings disagree, a deleted file held open by a process may still consume space (`lsof +L1`).
</details>

<details>
<summary><strong>5. Basic: What permissions does <code>chmod 640 app.conf</code> set? Why is <code>chmod 777</code> a poor production fix?</strong></summary>

`640` gives the owner read/write, the group read, and others no permissions. `777` grants every user read/write/execute access and can expose or modify sensitive files; diagnose ownership and required access instead.
</details>

<details>
<summary><strong>6. Intermediate: Explain file versus directory execute permission, and recommend access modes for a private key and a team-shared directory.</strong></summary>

On a file, `x` permits execution; on a directory, `x` permits traversal. A private key commonly uses `chmod 600 key.pem` or `chmod 400 key.pem`. A shared team directory may use `chmod 2770 /srv/team`: setgid makes new entries inherit the directory group. Choose modes based on actual users and application needs.
</details>

<details>
<summary><strong>7. Scenario: A deployment process can read a file but cannot traverse its parent directory. How do you inspect each path component?</strong></summary>

```bash
namei -l /opt/app/config.yml
```

Check ownership and execute (`x`) permission on each parent directory, then the file's permissions and any ACLs. Do not apply recursive permission changes without understanding the application access model.
</details>

<details>
<summary><strong>8. Scenario: Back up a config directory, archive it, inspect the archive, and extract it into a staging directory.</strong></summary>

```bash
cp -a /etc/app /etc/app.bak
tar -czf app-backup.tar.gz /etc/app
tar -tzf app-backup.tar.gz
mkdir -p /tmp/restore
tar -xzf app-backup.tar.gz -C /tmp/restore
```

Inspect archives before extracting untrusted content. Use `rsync` carefully: `--delete` removes destination files absent from the source.
</details>

<details>
<summary><strong>9. Basic: In Vim, how do you enter text, save and quit, or quit without saving?</strong></summary>

Press `i` to insert, `Esc` to leave insert mode, `:wq` to save and quit, and `:q!` to quit without saving.
</details>
