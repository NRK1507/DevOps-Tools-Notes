# Package Management

Package managers install signed software from configured repositories and track dependencies. Commands differ by distribution; identify the OS with `cat /etc/os-release` first.

## Debian and Ubuntu (`apt`)

```bash
sudo apt update                     # refresh repository metadata
apt list --upgradable               # inspect pending upgrades
sudo apt install nginx              # install a package
sudo apt remove nginx               # remove package, retain config where supported
sudo apt purge nginx                # remove package and package-managed config
apt show nginx                      # package details
dpkg -l nginx                       # installed package status
dpkg -S /usr/sbin/nginx             # find which package owns a file
```

`apt update` refreshes metadata; it does not upgrade installed packages. Review the change window and impact before production upgrades. Use `apt-get` in scripts when its stable, non-interactive interface is preferable.

## RHEL, Rocky, AlmaLinux, Fedora (`dnf`)

```bash
sudo dnf makecache
sudo dnf install nginx
sudo dnf remove nginx
dnf info nginx
dnf list installed nginx
dnf provides /usr/sbin/nginx
```

Older enterprise systems may use `yum`; on many current systems `yum` is compatible with `dnf`. Package names and repository availability vary by release.

## Production and troubleshooting notes

- Check repository configuration and package signatures; avoid arbitrary downloaded binaries as a substitute for the package manager.
- Use `apt-cache policy package` or `dnf info package` to inspect candidate versions and repositories.
- Check package manager locks and its output if an install fails; do not delete lock files while another package operation is running.
- `which command` is common interactively; `command -v command` is more portable in shell scripts.
