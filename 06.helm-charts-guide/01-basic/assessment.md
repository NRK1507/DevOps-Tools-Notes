# Assessment: Helm Basics

Answer the questions first, then open each answer to compare your reasoning.

<details>
<summary><strong>1. What is the difference between a chart and a release?</strong></summary>

A chart is the package containing templates, defaults, and metadata. A release is an installed, named instance of that chart in a namespace. One chart can have multiple releases with different values.
</details>

<details>
<summary><strong>2. What belongs in Chart.yaml and values.yaml?</strong></summary>

`Chart.yaml` describes the chart, including its name and chart version. `values.yaml` provides default settings that templates use and users can override. Do not confuse chart `version` with the application's `appVersion`.
</details>

<details>
<summary><strong>3. How do you review what a chart will create before installing it?</strong></summary>

Run `helm lint ./chart` to check the chart and `helm template release ./chart -n namespace -f values.yaml` to render the manifests locally. Review the objects, images, permissions, storage, and configuration before changing the cluster.
</details>

<details>
<summary><strong>4. Which value wins: an earlier values file, a later values file, or --set?</strong></summary>

Later `-f` values files override earlier ones, and command-line overrides such as `--set` take precedence over the files. Use `--set-string` when Helm's inferred type would be wrong.
</details>

<details>
<summary><strong>5. How do you confirm the target cluster before an install?</strong></summary>

Use `kubectl config current-context`, check the namespace, and verify the Helm client with `helm version`. The active kubeconfig context determines the cluster unless explicitly overridden.
</details>

<details>
<summary><strong>6. Why should production chart versions be pinned?</strong></summary>

Pinning makes the deploy repeatable: the same chart package is selected when the pipeline runs again. An unpinned chart can change independently and produce different Kubernetes resources.
</details>
