# Helm Basics

Helm is a package manager for Kubernetes. A **chart** is a package of Kubernetes templates and default settings. A **release** is one installed instance of a chart. A chart can be reused across namespaces or environments by supplying different values.

## 1. Check the client and cluster

Before installing anything, confirm which Helm binary and Kubernetes context your terminal will use.

| Command | What it does | Example |
| --- | --- | --- |
| `helm version` | Shows the installed Helm client version | `helm version` |
| `helm env` | Shows Helm's local config and cache paths | `helm env` |
| `kubectl config current-context` | Shows the active cluster context | `kubectl config current-context` |
| `kubectl get namespaces` | Lists namespaces visible in the active cluster | `kubectl get namespaces` |

**Important:** Helm commands use the Kubernetes credentials and context configured for the current user, unless flags such as `--kube-context` or `--kubeconfig` select another one. Check the context before production changes.

## 2. Understand chart files

Create a starter chart with:

```bash
helm create web
```

A typical chart looks like this:

```text
web/
├── Chart.yaml       # Chart name, chart version, app version, metadata
├── values.yaml      # Safe defaults that users can override
├── charts/          # Downloaded dependency charts
├── templates/       # Kubernetes resources with Helm placeholders
├── .helmignore      # Files excluded when packaging
└── README.md        # Optional chart usage documentation
```

`Chart.yaml` describes the chart package. `version` is the chart's version and should change when the chart changes. `appVersion` describes the application version and does not have to match the chart version. `values.yaml` contains configuration defaults. Files in `templates/` are rendered into Kubernetes YAML.

## 3. Find and inspect a chart

Classic Helm repositories provide an index of packaged charts. Add a repository, refresh its index, then search and inspect the chart before using it.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm repo list
helm search repo bitnami/nginx --versions
helm show chart bitnami/nginx --version 18.2.4
helm show values bitnami/nginx --version 18.2.4
helm show readme bitnami/nginx --version 18.2.4
```

Use a real chart version from `helm search`; the version above is only an example and may no longer be current. Review the defaults, supported Kubernetes versions, image references, RBAC, storage, hooks, and upgrade notes. Avoid installing a third-party chart just because its default values look convenient.

Download a chart to inspect its files locally:

```bash
helm pull bitnami/nginx --version 18.2.4 --untar --untardir ./vendor
```

## 4. Configure values

Chart defaults are overridden by values files and command-line settings. Use values files for repeatable environment configuration; use `--set` for small temporary overrides.

```yaml
# values-prod.yaml
replicaCount: 3
image:
  repository: registry.example.com/platform/web
  tag: "2.7.1"
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    memory: 512Mi
```

```bash
helm template web ./web -f values-prod.yaml
helm template web ./web -f values-prod.yaml --set replicaCount=4
```

When multiple `-f` files are used, later files take precedence over earlier files. Command-line settings such as `--set` override values files. Use `--set-string` when a value that looks numeric or boolean must remain a string.

Common value flags:

| Flag | Use | Example |
| --- | --- | --- |
| `-f`, `--values` | Load YAML settings | `-f values-prod.yaml` |
| `--set` | Set a simple typed value | `--set replicaCount=3` |
| `--set-string` | Force a string value | `--set-string image.tag=00123` |
| `--set-file` | Read a value from a local file | `--set-file app.config=./app.conf` |

Do not put production passwords, tokens, or private keys in `values.yaml`, shell history, or a committed `--set` argument. Use your platform's secret-management integration.

## 5. Render, validate, and install

Rendering is a low-risk way to inspect the Kubernetes objects Helm will create. It does not contact the cluster by default.

```bash
helm lint ./web
helm template web ./web --namespace web -f values-prod.yaml
helm install web ./web --namespace web --create-namespace -f values-prod.yaml
```

| Command | What it does | When to use it |
| --- | --- | --- |
| `helm lint PATH` | Checks chart structure and common mistakes | During authoring and CI |
| `helm template NAME CHART` | Renders templates locally | Review output before a change |
| `helm install NAME CHART` | Creates a new release | First deployment of a chart |

`--create-namespace` creates the namespace if needed. It is useful for a new environment but should be consistent with your namespace ownership and policy.

## 6. Inspect and operate a release

```bash
helm list -n web
helm status web -n web
helm get values web -n web
helm get values web -n web --all
helm get manifest web -n web
helm history web -n web
```

`helm get values` shows values explicitly supplied to the release. `--all` includes computed defaults. `helm get manifest` shows the resources stored for the release. Use `kubectl` to inspect live objects and events because admission controllers and Kubernetes controllers can affect live state.

Upgrade a release with a chart directory or a pinned chart version:

```bash
helm upgrade web ./web --namespace web -f values-prod.yaml
helm upgrade --install web ./web --namespace web --create-namespace -f values-prod.yaml
```

`upgrade --install` is convenient in deployment pipelines because it installs when the release does not exist and upgrades it otherwise. Pin third-party charts with `--version`; avoid relying on whichever chart is newest when a pipeline runs.

## Basic practice

1. Create a chart named `web` with `helm create`.
2. Set a replica count and resource requests in a values file.
3. Run `helm lint`, render the chart, and find the Deployment image and replica count in the output.
4. Install it in a disposable namespace, inspect its status and values, then upgrade one setting.
5. Explain which Helm and Kubernetes context you used before making a change.
