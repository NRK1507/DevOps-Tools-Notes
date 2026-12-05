# Assessment: System and Process Management

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: On Ubuntu, what is the difference between <code>apt update</code> and <code>apt install nginx</code>?</strong></summary>

`apt update` refreshes repository metadata; it does not upgrade installed software. `apt install nginx` installs the package and dependencies. On RHEL-family hosts, `dnf` is commonly used instead.
</details>

<details>
<summary><strong>2. Intermediate: How would you find the installed package owning a binary on Debian/Ubuntu, and find which package provides a path on a DNF system?</strong></summary>

```bash
dpkg -S /usr/sbin/nginx
dnf provides /usr/sbin/nginx
```

Use `cat /etc/os-release` to identify the distribution. Package names and repositories differ by release.
</details>

<details>
<summary><strong>3. Basic: Compare <code>ps</code>, <code>pgrep</code>, and <code>top</code>.</strong></summary>

`ps` gives a process snapshot; `pgrep -af pattern` searches process names and command lines; `top` provides an interactive live view. `pstree` helps inspect parent/child relationships.
</details>

<details>
<summary><strong>4. Intermediate: A process is stuck. What signals should you try, and why is SIGKILL a last resort?</strong></summary>

First verify the PID and try `kill -TERM PID` to request graceful shutdown. Use `kill -KILL PID` only as a last resort because the process cannot catch the signal or clean up. For a systemd service, prefer the appropriate `systemctl` action.
</details>

<details>
<summary><strong>5. Basic: How do you check memory and swap, current load, and number of available processing units?</strong></summary>

```bash
free -h
uptime
nproc
```

In `free`, the `available` value is generally more useful than treating all cached RAM as unavailable. Load average is not a CPU percentage; interpret it with CPU count and other signals.
</details>

<details>
<summary><strong>6. Intermediate: How can you inspect CPU, run queue, memory, swap, and I/O behavior over intervals?</strong></summary>

```bash
vmstat 1 5
iostat -xz 1 3
```

`iostat` may require the `sysstat` package. The first `vmstat` row may represent averages since boot; use later interval rows to judge current behavior. High I/O wait suggests waiting on storage, not CPU execution.
</details>

<details>
<summary><strong>7. Scenario: <code>df</code> reports a full filesystem, but <code>du</code> cannot account for the space. What would you check?</strong></summary>

```bash
sudo lsof +L1
```

A deleted file can continue consuming blocks while a process keeps it open. Identify the owning process and use its supported log-reopen or restart procedure. Do not kill processes blindly.
</details>

<details>
<summary><strong>8. Scenario: A host has high load and latency. Give a first-pass evidence-gathering sequence before restarting anything.</strong></summary>

```bash
uptime
top
free -h
vmstat 1 5
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head
dmesg -T | tail -50
```

Correlate resource signals with service logs and recent changes. A restart can erase useful evidence and may not address the underlying bottleneck.
</details>
