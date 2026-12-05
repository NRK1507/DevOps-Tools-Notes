# System Monitoring and Troubleshooting

Collect a quick baseline before changing a production host. Correlate CPU, memory, disk, and process data with application symptoms and timestamps.

## CPU and load

```bash
uptime                          # uptime and load averages
nproc                           # available processing units
top                             # live process and CPU view
vmstat 1 5                      # CPU, run queue, memory, swap, I/O (sysstat/procps)
```

In `vmstat`, the first row can describe averages since boot; interpret subsequent interval rows for current behavior. Sustained run queue and CPU saturation can slow requests. High `wa` indicates time waiting on I/O, not CPU work.

## Memory and disk

```bash
free -h                         # available memory and swap
df -hT                          # filesystem capacity
df -i                           # inode capacity
du -xhd1 /var 2>/dev/null       # largest immediate directories on this filesystem
lsblk -f                        # block devices, filesystems, mount points
```

Linux uses spare RAM for cache; the `available` field in `free` is more useful than treating all cached memory as unavailable. Distinguish a full filesystem from exhausted inodes. `du` can miss space consumed by deleted but still-open files; check `lsof +L1` when `df` and `du` disagree.

## I/O and kernel view

```bash
iostat -xz 1 3                  # device latency/utilization (sysstat package)
dmesg -T | tail -50             # recent kernel messages
```

Tools such as `iostat` may need installation (`sysstat`) and may not be present in minimal containers. Avoid assuming one metric proves a root cause; inspect application and service logs alongside host metrics.
