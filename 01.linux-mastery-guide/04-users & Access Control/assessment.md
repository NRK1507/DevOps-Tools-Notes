# Assessment: Users and Access Control

Try each question before expanding its answer. Questions progress from basic commands to operational scenarios.

<details>
<summary><strong>1. Basic: How do you check a user's UID, groups, account record, and a group's membership?</strong></summary>

```bash
id deploy
getent passwd deploy
getent group app
```

`getent` consults configured account sources, which may include a directory service in addition to local files.
</details>

<details>
<summary><strong>2. Basic: Create a user with a home directory and Bash shell, then set its password.</strong></summary>

```bash
sudo useradd -m -s /bin/bash deploy
sudo passwd deploy
```

Defaults vary by distribution. Use account management policy appropriate to the environment.
</details>

<details>
<summary><strong>3. Intermediate: Add a user to the <code>app</code> group without removing existing supplementary groups. Why is <code>-a</code> important?</strong></summary>

```bash
sudo usermod -aG app deploy
```

`-a` means append. Omitting it with `-G` can replace the user's supplementary group list. The user needs a new login session before the updated membership is reflected.
</details>

<details>
<summary><strong>4. Intermediate: How should an administrator add a narrow sudo rule and validate it?</strong></summary>

Use `sudo visudo -f /etc/sudoers.d/team` to edit and validate the file. Grant only required commands and users; avoid broad `NOPASSWD: ALL` access. Keep another privileged session available while validating a sudoers change.
</details>

<details>
<summary><strong>5. Basic: What do <code>sudo -l</code> and <code>sudo -u appuser command</code> do?</strong></summary>

`sudo -l` lists commands the current account may run through sudo. `sudo -u appuser command` runs a command as `appuser`, useful for checking a service user's view of a file or executable.
</details>

<details>
<summary><strong>6. Scenario: A service account reports “permission denied” for <code>/opt/app/config.yml</code>. How do you find where access is blocked?</strong></summary>

```bash
namei -l /opt/app/config.yml
id appuser
getfacl /opt/app/config.yml
```

Check execute/traverse permission on every parent directory, file ownership and mode, effective group membership, and ACLs if present. Make the smallest necessary access change.
</details>

<details>
<summary><strong>7. Scenario: Why is editing <code>/etc/passwd</code> or <code>/etc/shadow</code> directly risky, and what should be used instead?</strong></summary>

Use account tools such as `useradd`, `usermod`, `passwd`, and `userdel`; use `visudo` for sudo policy. These tools validate and coordinate account database updates. Direct edits can corrupt account data or bypass required safeguards.
</details>

<details>
<summary><strong>8. Intermediate: What is the consequence of <code>sudo userdel -r olduser</code>?</strong></summary>

It deletes the account and requests removal of its home directory. This is destructive; verify ownership, running processes, retained data, and organizational offboarding requirements before using it.
</details>
