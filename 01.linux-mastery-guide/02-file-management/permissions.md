# File Management and Permissions

Use these commands to inspect deployment artifacts, manage configuration, and set safe ownership and access on servers.

## Create, copy, move, remove

| Command | Syntax / example | Notes |
| --- | --- | --- |
| `touch` | `touch deploy.log` | Create an empty file or update its timestamp |
| `mkdir` | `mkdir -p /opt/app/releases/2026` | `-p` creates parent directories as needed |
| `cp` | `cp -a config/ config.bak/` | `-a` preserves metadata and copies directories |
| `mv` | `mv app.conf app.conf.old` | Rename or move files |
| `rm` | `rm -- old.log` | Permanent removal; check the path first |
| `rm -r` | `rm -r old-release/` | Recursively removes a directory; use carefully |

Prefer `install -d -m 0755 /opt/app` when creating a directory with explicit permissions. In automation, quote paths and use `--` before untrusted filenames. Never use broad patterns with privileged `rm` without first listing what will match.

## Read and inspect files

```bash
cat /etc/os-release             # print a small file
less /var/log/syslog            # page through a large file; q exits
head -n 20 app.log               # first lines
tail -n 50 app.log               # last lines
tail -F /var/log/app/app.log     # follow across log rotation
file artifact.tar                # identify file type
stat /etc/ssh/sshd_config        # metadata and timestamps
wc -l access.log                 # count lines
```

`grep -nEi 'error|failed|timeout' app.log` searches case-insensitively and includes line numbers. For recursive searches, `grep -RIn 'listen' /etc/app/` is useful; add `--include='*.conf'` to limit file types.

## Find files and disk usage

```bash
find /var/log -type f -name '*.log' -mtime -1
find /opt/app -type f -size +500M -print
du -sh /var/log/* 2>/dev/null | sort -h | tail
df -hT                         # filesystem capacity and type
df -i                          # inode capacity
```

`find` searches by properties; `du` estimates directory usage; `df` reports mounted filesystem capacity. When a disk looks full, check both bytes (`df -h`) and inodes (`df -i`), then locate large paths with `du`.

## Permissions

Each filesystem object has an owner, group, and permissions for owner/group/others. `r` means read, `w` write, and `x` execute (or traverse a directory).

```text
-rwxr-x--- 1 deploy app 1200 script.sh
```

The first character is the type (`-` file, `d` directory, `l` symlink); the next nine are permission bits. Numeric bits are `r=4`, `w=2`, `x=1`.

```bash
chmod 640 app.conf             # owner rw, group r, others none
chmod 750 deploy.sh            # owner rwx, group rx, others none
chmod u+x deploy.sh            # symbolic change
chown deploy:app app.conf      # change owner and group (usually sudo)
chgrp app app.log              # change group
```

**Important:** `chmod 600 private.key` restricts a private key to its owner; `chmod 400 key.pem` is common for SSH keys. Use `chmod 644` for readable, non-secret files and `755` for executable directories or public scripts only when appropriate. Avoid `chmod 777` as a permissions fix.

### Directory permissions and defaults

On a directory, `x` allows traversal, `r` allows listing names, and `w` allows creating/removing entries (normally together with `x`). `umask` removes permissions from newly created files and directories: `umask 027` commonly gives files `640` and directories `750`.

```bash
umask
chmod -R o-rwx /opt/app/secrets  # remove other-user access recursively
```

Recursive permission changes can break applications; inspect ownership and access requirements before applying them. For shared team directories, set the setgid bit (`chmod 2770 /srv/team`) so new entries inherit the directory's group.

## Links and archives

```bash
ln -s /etc/app/current.conf /opt/app/config  # symbolic link
tar -czf backup.tar.gz /etc/app               # create gzip archive
tar -tzf backup.tar.gz                        # list archive contents
tar -xzf backup.tar.gz -C /tmp/restore        # extract to a directory
```

Check archive contents before extracting an untrusted archive. `rsync -aH --delete source/ host:/srv/app/` efficiently synchronizes trees; `--delete` removes destination files absent from the source, so confirm both paths before use.

## Vim quick reference

`vim file.conf`: press `i` to insert, `Esc` to leave insert mode, `:w` to save, `:q` to quit, and `:wq` to save and quit. `:q!` exits without saving. For production configuration, make a backup and validate the service configuration before restarting it.
