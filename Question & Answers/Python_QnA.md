# DevOps Tools Q&A

Answers are hidden by default - click a question to reveal the answer.

---

# Python


## Intermediate Level

<details>
<summary>1. 14. Could you write a small Python script that backs up all files older than 30 days from a folder?</summary>

→ Use pathlib to find files, compare modification times with a 30-day cutoff, and copy matches to a backup location. Log failures and test on sample data first. Example: copy files older than the cutoff while preserving their relative paths.

</details>

