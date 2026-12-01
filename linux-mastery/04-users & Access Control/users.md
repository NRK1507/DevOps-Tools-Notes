# Users and Access Control

Use individual accounts and groups to grant only the access an operator or service needs. Most account administration requires `sudo`.

## Identity and account commands

```bash
whoami                          # effective username
id deploy                       # UID, primary and supplementary groups
getent passwd deploy            # account record, including directory source
getent group app                 # group membership
sudo useradd -m -s /bin/bash deploy
sudo passwd deploy
sudo usermod -aG app deploy      # append group membership; -a is essential
sudo groupadd app
sudo userdel -r olduser          # delete account and home; destructive
```

`useradd` options and defaults vary by distribution. After changing group membership, the user must start a new login session for it to take effect. Check `/etc/passwd`, `/etc/shadow`, and `/etc/group` for concepts, but use account tools instead of editing these files directly.

## Sudo and least privilege

```bash
sudo -l                         # show commands current user may run
sudo -u appuser command         # run a command as another account
sudo visudo                     # safely edit sudoers and validate syntax
```

Grant narrow, documented sudo rules through `/etc/sudoers.d/` using `visudo -f /etc/sudoers.d/team`. Avoid broad `NOPASSWD: ALL` rules. Keep a second privileged session open while testing a sudoers change.

## Troubleshooting access

```bash
namei -l /opt/app/config.yml    # permissions on every path component
groups deploy
```

Access may fail because a parent directory lacks execute permission, a file has the wrong group, or an ACL adds/removes permissions. Where ACL tools are installed, inspect with `getfacl path` and modify carefully with `setfacl`.
