# Process Management

A process is a running program with a PID, owner, resource usage, and state. Inspect first, then send the least disruptive signal that solves the problem.

## Inspect processes

```bash
ps aux                         # snapshot of processes
ps -eo pid,ppid,user,%cpu,%mem,stat,etime,cmd --sort=-%cpu | head
pgrep -af 'nginx|worker'        # find matching process names and command lines
pstree -ap                      # process parent/child tree (if installed)
top                             # interactive CPU and memory view
free -h                         # RAM and swap summary
```

`top` keys: `P` sorts by CPU, `M` by memory, and `q` exits. `htop` is a friendlier optional tool. A high load average is not a CPU percentage; compare it with CPU count (`nproc`) and inspect I/O wait and runnable tasks.

## Signals and control

```bash
kill -TERM 1234                 # request graceful shutdown
kill -HUP 1234                  # signal-specific reload behavior, if supported
kill -KILL 1234                 # force termination; cannot be handled or cleaned up
jobs -l                         # current shell's background jobs
command &                       # run a command in the background
```

`kill` sends a signal; `kill -9` should be a last resort because the process cannot clean up. Verify the PID and owner before signaling. For systemd-managed services, prefer `systemctl restart service` over killing a child process.

## Resource and file handles

```bash
ulimit -a                       # current shell resource limits
lsof -p 1234                    # files/sockets opened by a process (if installed)
lsof +L1                        # deleted files still held open (if installed)
```

Deleted log files can continue consuming disk space while a process holds them open. Identify the process and use its supported log reopen/restart procedure instead of killing it blindly.
