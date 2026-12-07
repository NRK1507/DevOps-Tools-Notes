# Assessment: Intermediate Helm

Answer without looking at the topic, then expand the suggested answers.

<details>
<summary><strong>1. Why namespace helper names such as web.fullname?</strong></summary>

Named templates are shared across the parent chart and subcharts. Prefixing a helper with the chart name reduces accidental name collisions.
</details>

<details>
<summary><strong>2. What problem does required solve?</strong></summary>

It makes rendering fail with a clear message when a necessary value has not been provided. This avoids generating an incomplete resource or a confusing downstream Kubernetes error.
</details>

<details>
<summary><strong>3. What is the role of Chart.lock?</strong></summary>

It records resolved dependency versions. `helm dependency build` uses the lock file to retrieve those exact dependencies for a repeatable build; `helm dependency update` resolves declarations and refreshes the lock.
</details>

<details>
<summary><strong>4. What should happen to chart version when templates or defaults change?</strong></summary>

Increment the chart's `version` so the changed package has a distinct identity. `appVersion` describes the application and can change independently.
</details>

<details>
<summary><strong>5. Does a successful helm template prove the resources will run?</strong></summary>

No. It shows the rendered YAML, but the API server may reject it, the scheduler may not place Pods, images may fail to pull, or the application may be unhealthy. Validate against supported cluster versions and check runtime health.
</details>

<details>
<summary><strong>6. Why should CI prefer a complete values file?</strong></summary>

A complete, version-controlled file makes the intended configuration reviewable and repeatable. Depending on old release values can hide configuration drift and make a deployment depend on release history.
</details>

<details>
<summary><strong>7. What should you inspect before publishing a chart archive?</strong></summary>

Check its metadata, templates, rendered output, dependencies, version, and included files. Confirm it does not include credentials or environment-specific generated data.
</details>
