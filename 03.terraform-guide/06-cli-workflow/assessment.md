# Assessment: Plan, Apply, and Destroy Workflow

Try each question before opening its answer.

<details><summary><strong>1. Put the normal workflow commands in order.</strong></summary>

Initialize, format-check, validate, plan, inspect the plan, then apply through the approved workflow.
</details>

<details><summary><strong>2. What is the difference between plan and apply?</strong></summary>

Plan previews proposed operations. Apply executes operations in a generated or saved plan.
</details>

<details><summary><strong>3. Why treat a saved plan file as sensitive?</strong></summary>

It may contain sensitive values and detailed infrastructure information. Restrict access and retention.
</details>

<details><summary><strong>4. What can make a saved plan stale?</strong></summary>

Changes to configuration, state, or real infrastructure between planning and applying.
</details>

<details><summary><strong>5. Why is `-target` not a normal deployment strategy?</strong></summary>

It applies only part of the graph and can leave the overall configuration unreconciled. Use it for exceptional recovery only, followed by a full plan.
</details>

<details><summary><strong>6. Name key checks before an automated production apply.</strong></summary>

Verify identity/account, backend and workspace, reviewed plan, policy/security checks, approval, least-privilege credentials, and audit trail.
</details>
