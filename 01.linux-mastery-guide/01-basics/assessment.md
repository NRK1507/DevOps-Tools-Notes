# Assessment: Linux Basics

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: How do you identify the current directory, user, host, distribution, and kernel?</strong></summary>

Use `pwd`, `whoami` or `id`, `hostnamectl`, `cat /etc/os-release`, and `uname -a`. These checks quickly establish where you are and what system you are troubleshooting.
</details>

<details>
<summary><strong>2. Basic: What do <code>/etc</code>, <code>/var/log</code>, <code>/home</code>, and <code>/tmp</code> usually contain?</strong></summary>

`/etc` contains system configuration, `/var/log` commonly holds logs, `/home` contains regular users' home directories, and `/tmp` is for temporary data that may be removed automatically. Do not treat `/tmp` as durable storage.
</details>

<details>
<summary><strong>3. Basic: Show hidden files in the current directory with readable sizes. Then move to the previous directory.</strong></summary>

```bash
ls -lah
cd -
```

Hidden names begin with a dot. `cd -` returns to the previous working directory.
</details>

<details>
<summary><strong>4. Intermediate: Explain the difference between an absolute path and a relative path. Why quote a path with spaces?</strong></summary>

An absolute path starts from `/`, such as `/opt/app/config.yml`; a relative path is interpreted from the current directory, such as `config.yml` or `../config.yml`. Quote a path like `"/opt/My App"` so the shell passes it as one argument rather than splitting it at spaces.
</details>

<details>
<summary><strong>5. Intermediate: How do <code>&amp;&amp;</code>, <code>||</code>, pipes, and exit status help in automation?</strong></summary>

Commands usually return status `0` for success and non-zero for failure. `first && second` runs the second command only if the first succeeds; `first || second` runs it if the first fails. A pipe sends stdout from one command to another. In Bash scripts, `set -o pipefail` makes a pipeline fail if an earlier command fails.

```bash
mkdir -p /tmp/release && cd /tmp/release
grep -i error app.log | tail -20
```
</details>

<details>
<summary><strong>6. Intermediate: Save normal output, errors, and both streams to files. How can output be both displayed and saved?</strong></summary>

```bash
command > output.txt
command 2> errors.txt
command > all.txt 2>&1
command | tee run.log
```

`>` replaces a file, `>>` appends, and `2>` redirects standard error. `tee` displays standard input and writes it to a file.
</details>

<details>
<summary><strong>7. Scenario: You are on an unfamiliar production host. What read-only checks would you gather before changing anything?</strong></summary>

```bash
hostnamectl
cat /etc/os-release
uname -a
whoami
id
uptime
df -hT
```

These establish host identity, OS/kernel, permissions context, current load, and filesystem capacity. Add service-specific checks based on the incident and record the time and host.
</details>

<details>
<summary><strong>8. Scenario: A script prints a pipeline result but returns success even though the first command failed. What Bash setting helps, and what does it change?</strong></summary>

Add `set -o pipefail` (often alongside `set -euo pipefail`) near the start of a Bash script. Without it, the pipeline status normally reflects only the last command, which can hide a failure earlier in the pipeline.
</details>
