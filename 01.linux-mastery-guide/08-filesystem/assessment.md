# Assessment: Filesystems, Mounts, and Storage

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: Which commands show block devices, mounted filesystem capacity, mount hierarchy, and filesystem identifiers?</strong></summary>

```bash
lsblk -f
df -hT
findmnt
blkid
```

`blkid` may require elevated access. Check the device and filesystem identity before making storage changes.
</details>

<details>
<summary><strong>2. Intermediate: Why can <code>df</code> and <code>du</code> report different usage?</strong></summary>

`df` reports allocated filesystem blocks; `du` totals reachable files. Deleted files held open by processes, reserved blocks, and filesystem metadata can create differences. Check `lsof +L1` for deleted open files.
</details>

<details>
<summary><strong>3. Scenario: A disk has free space but applications still fail to create files. What should you inspect?</strong></summary>

```bash
df -hT
df -i
```

The filesystem may have exhausted inodes even though data blocks remain available. Investigate directories with many small files and follow application retention policy.
</details>

<details>
<summary><strong>4. Basic: Mount a filesystem at <code>/mnt/data</code>, verify it, then unmount it.</strong></summary>

```bash
sudo mount /dev/sdb1 /mnt/data
findmnt /mnt/data
sudo umount /mnt/data
```

Confirm the device identity and mount point first. If unmount reports the filesystem is busy, find the process using it rather than forcing an unmount on a live service.
</details>

<details>
<summary><strong>5. Intermediate: What should you use in <code>/etc/fstab</code> for a stable device reference, and how do you validate changes?</strong></summary>

Use a filesystem UUID (obtain with `blkid` or `lsblk -f`) rather than relying on device names such as `/dev/sdb1`, which may change. Validate with `sudo findmnt --verify --verbose` before rebooting. Consider `nofail` or automount options for optional/network storage as appropriate.
</details>

<details>
<summary><strong>6. Scenario: You are asked to format a production block device. What must be confirmed before running a filesystem creation tool?</strong></summary>

Confirm the exact device identity, intended data loss, backups, mount state, maintenance approval, and recovery plan. `mkfs.ext4` destroys existing filesystem data on the target. Do not run it based only on a guessed device name.
</details>

<details>
<summary><strong>7. Intermediate: What are <code>fsck</code> and <code>swapon --show</code> used for, and what is a key safety constraint for fsck?</strong></summary>

`fsck` checks or repairs a filesystem and generally should be run on an unmounted filesystem. `swapon --show` lists active swap areas. Repair operations can alter data, so verify backups and the target device first.
</details>

<details>
<summary><strong>8. Scenario: A process is writing to a filesystem you need to unmount. How do you investigate?</strong></summary>

Check processes with open files (`lsof` if installed), current working directories, and service ownership. Stop or quiesce the owning workload through its service manager or application procedure, confirm users no longer depend on the mount, then unmount. Avoid `umount -f` as a shortcut for a busy production filesystem.
</details>
