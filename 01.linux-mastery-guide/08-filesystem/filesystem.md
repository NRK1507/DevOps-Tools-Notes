# Filesystems, Mounts, and Storage

Linux presents storage under one directory tree. A mount attaches a filesystem to a directory; container and cloud hosts may also use network or ephemeral storage.

## Inspect storage

```bash
lsblk -f                        # devices, filesystem types, UUIDs, mount points
blkid                           # filesystem identifiers (often needs sudo)
df -hT                          # mounted filesystem capacity and type
df -i                           # inode usage
findmnt                         # mount tree and options
du -xhd1 /var 2>/dev/null       # usage within one filesystem
```

Check both capacity and inodes. `du` counts reachable files while `df` reflects allocated filesystem blocks, so deleted open files, reserved blocks, and filesystem metadata can explain differences.

## Mount and unmount

```bash
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
sudo umount /mnt/data
```

Ensure the mount point exists and the device/filesystem is correct. `umount` fails when a process is using the filesystem; identify the working directory or open file rather than forcing an unmount on a live production service.

Persistent mounts are usually configured in `/etc/fstab` by UUID, not unstable device names. Before rebooting after an fstab change, validate syntax with `sudo findmnt --verify --verbose`. For optional network storage, consider `nofail` and appropriate systemd automount/network options based on the service requirement.

## Inodes and file handles

An inode stores file metadata; a filesystem can run out of inodes even when bytes remain. Find directories with many small files using `find` and directory-level inspection. `lsof` can identify processes keeping deleted files open. Do not resize, format, or repair a production filesystem without confirming backups, device identity, and an approved maintenance plan.

## Less common reference commands

- `mkfs.ext4` creates a filesystem and destroys existing data on the target device.
- `fsck` checks/repairs filesystems and generally requires an unmounted filesystem.
- `swapon --show` displays swap; `mkswap` initializes a swap area.
- `sync` requests buffered writes be flushed; it is not a substitute for application-consistent backup.
