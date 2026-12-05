# Linux Basics

Linux is an open-source operating system used on servers, cloud instances, containers, and CI/CD runners. The kernel manages hardware and processes; a shell (commonly Bash) interprets commands.

## Filesystem landmarks

| Path | Purpose |
| --- | --- |
| `/` | Filesystem root |
| `/etc` | System and service configuration |
| `/home` | Regular users' home directories |
| `/root` | Root user's home directory |
| `/var/log` | Common location for logs |
| `/var/lib` | Persistent application and package state |
| `/tmp` | Temporary files; may be cleared automatically |
| `/usr/bin`, `/usr/sbin` | Commonly installed programs |
| `/proc`, `/sys` | Kernel and device information (virtual filesystems) |

## Getting around

**Important:** These commands are used constantly in SSH sessions, incident response, and automation.

| Command | What it does | Example |
| --- | --- | --- |
| `pwd` | Print the current directory | `pwd` |
| `ls -lah` | List files, including hidden files, with readable sizes | `ls -lah /var/log` |
| `cd` | Change directory; `cd -` returns to the previous one | `cd /etc/systemd` |
| `whoami`, `id` | Show effective user and UID/groups | `id deploy` |
| `hostname`, `hostnamectl` | Show host identity and OS metadata | `hostnamectl` |
| `date`, `timedatectl` | Check time and time synchronization | `timedatectl status` |
| `uname -a` | Show kernel and architecture | `uname -a` |
| `cat /etc/os-release` | Identify distribution and version | `cat /etc/os-release` |
| `man`, `command --help` | Read local command documentation | `man journalctl` |

`~` means the current user's home directory. Use absolute paths for predictable scripts; use `.` for the current directory and `..` for its parent. Quote paths containing spaces: `cd "/opt/My App"`.

## Shell essentials

```bash
echo "$HOME"                 # print a variable
command -v curl              # locate a command in PATH
history | tail -20           # review recent commands
```

Use `Ctrl+C` to interrupt a foreground command and `Ctrl+R` to search Bash history. In scripts, prefer explicit paths and quote variable expansions (`"$file"`) to avoid word splitting and glob expansion.

## Exit status and pipelines

Every command returns an exit status: `0` usually means success, non-zero means failure. `$?` holds the last command's status. `&&` runs the next command only on success; `||` runs it on failure. A pipe (`|`) sends one command's output to another.

```bash
mkdir -p /tmp/demo && cd /tmp/demo
grep -i "error" app.log | tail -20
```

For reliable Bash pipelines, use `set -o pipefail` in scripts so a failure in an earlier pipeline command is not hidden by the last command's status. Avoid running commands copied from untrusted sources, especially with `sudo`.

## Redirection

```bash
command > output.txt       # replace file with standard output
command >> output.txt      # append standard output
command 2> error.txt       # send errors to a file
command > all.txt 2>&1     # capture output and errors
command | tee run.log      # display and save output
```

`sudo` runs an approved command with elevated privileges. Use it only for the command that needs it; do not make routine work run as root.
