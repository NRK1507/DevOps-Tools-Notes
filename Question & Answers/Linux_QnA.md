# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Linux


## Intermediate Level

<details>
<summary>1. 🔹 What is the difference between user space and kernel space?</summary>

→ User space runs applications with limited permissions Runs applications (e.g., browsers, APIs, Docker, scripts). Restricted, cannot directly interact with hardware. If it crashes, only the app fails. Kernel space runs the OS core with full hardware access. Runs the OS core (process management, memory, drivers).

</details>

<details>
<summary>2. 🔹 In Linux, if you have a text file and want to remove all lines containing a particular keyword, what command would you use?</summary>

→ Use grep -v to print lines that do not contain the keyword, or sed -i to edit the file in place. Example: grep -v "ERROR" app.log &gt; filtered.log.

</details>

<details>
<summary>3. 9) How do you identify processes that are consuming high CPU or memory on a Linux system?</summary>

→ Use top or ps to find the process, then check its logs and resource use before stopping it. Example: ps aux --sort=-%mem | head lists processes using the most memory.

</details>

<details>
<summary>4. 14. If you install Nginx, which configuration file do you modify?</summary>

→ On many Linux distributions the main Nginx config is /etc/nginx/nginx.conf, with site files included from a conf.d or sites-enabled directory. Check the distribution and run nginx -t before reload.

</details>

<details>
<summary>5. 19. What are some Linux commands you use daily?</summary>

→ 20. Explain different use cases of the grep command. 21. Explain multiple options of the ls command.

</details>

<details>
<summary>6. 15. A Linux server has a high load average with low CPU usage—how do you debug iowait or memory pressure?</summary>

→ Check CPU, runnable tasks, disk wait, memory, and swapping with uptime, vmstat, iostat, and free. A high load with low CPU often means blocked I/O. Example: iostat -xz can show a saturated disk.

</details>

