# Intermediate Helm: Templates and Chart Quality

At this level, you will change a starter chart into a reusable package. The main idea is to keep Kubernetes resource structure in templates and expose only intentional configuration through values.

## 1. Build a chart with a clear values interface

Start with a generated skeleton, then remove sample resources you do not need:

```bash
helm create web
find web -maxdepth 2 -type f
```

Give every configurable field a documented default in `values.yaml`. Use meaningful names, quote strings that could be interpreted as numbers, and keep related values grouped. Do not expose every manifest field as a value without a user need; too many toggles make charts difficult to support.

Example defaults:

```yaml
replicaCount: 2
image:
  repository: nginx
  tag: "1.27.5"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
```

Access values in a template with `.Values`, and quote values that must be YAML strings:

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
imagePullPolicy: {{ .Values.image.pullPolicy }}
```

## 2. Use template context and helpers

Helm templates use Go template syntax. Common built-in objects include `.Values`, `.Release.Name`, `.Release.Namespace`, `.Chart.Name`, and `.Chart.Version`. A helper template lets multiple resource templates share naming or labels.

Define helpers in `templates/_helpers.tpl`:

```gotemplate
{{- define "web.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" -}}
{{- end -}}

{{- define "web.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name | quote }}
app.kubernetes.io/instance: {{ .Release.Name | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service | quote }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | quote }}
{{- end -}}
```

Use a helper in a resource template:

```yaml
metadata:
  name: {{ include "web.fullname" . }}
  labels:
    {{- include "web.labels" . | nindent 4 }}
```

Prefix helper names with the chart name because helper names are visible across a chart and its subcharts. `include` is commonly used instead of `template` because it can be piped to functions such as `nindent`.

## 3. Write safe conditionals and loops

Conditionals are useful for optional resources such as an Ingress. Keep indentation predictable because the rendered result must still be valid YAML.

```gotemplate
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "web.fullname" . }}
spec:
  ingressClassName: {{ .Values.ingress.className | quote }}
{{- end }}
```

Use `required` when a value has no safe default and the chart should fail clearly if the user omits it:

```gotemplate
image: {{ required "image.repository is required" .Values.image.repository | quote }}
```

Use `with` or `range` for nested configuration or lists. Use `toYaml` with `nindent` for structured blocks such as resource requests. Always render and inspect output after template changes; successful template evaluation alone does not guarantee Kubernetes accepts the resource.

## 4. Understand values merging and upgrades

Explicitly set values with multiple files, in order:

```bash
helm template web ./web -f values.yaml -f values-staging.yaml -f values-team.yaml
```

In an upgrade, be deliberate about whether to use the chart's new defaults or keep old release values. Helm 3 and Helm 4 behavior and flags can differ; inspect `helm upgrade --help` for the installed version. Prefer passing a complete, version-controlled values file in automation so a deployment does not depend on unrecorded values from a prior release.

```bash
helm upgrade web ./web -n web -f values-prod.yaml
helm get values web -n web --all
```

`helm get values --all` is useful for review, but do not blindly check the entire output into source control; it may include sensitive settings supplied incorrectly in the past.

## 5. Manage chart dependencies

Declare dependencies in the parent `Chart.yaml` and commit the generated lock file for repeatable builds.

```yaml
dependencies:
  - name: redis
    version: "20.6.2"
    repository: "https://charts.example.com/platform"
    condition: redis.enabled
```

```bash
helm dependency list ./web
helm dependency update ./web
helm dependency build ./web
```

`dependency update` resolves the declared versions and refreshes `Chart.lock`. `dependency build` uses the lock file to reproduce the resolved dependencies. Use `update` intentionally when changing dependencies; use `build` in CI to keep the build reproducible.

## 6. Test, package, and review artifacts

```bash
helm lint ./web --values values-prod.yaml
helm template web ./web -n web -f values-prod.yaml --debug > rendered.yaml
helm package ./web --destination ./dist
helm show chart ./dist/web-0.1.0.tgz
```

For charts with hooks annotated as test hooks, run `helm test web -n web` after deployment. This runs Kubernetes resources defined as Helm tests; it is not a substitute for integration tests, monitoring, or end-to-end checks.

Before publishing, review the package contents and rendered YAML. A chart package should not contain local credentials, generated files, or environment-only secrets. Update chart `version` whenever you change the package. Use CI to lint, render representative values, and test supported Kubernetes versions.

## Intermediate practice

1. Add an optional Ingress controlled by `ingress.enabled` and render both enabled and disabled cases.
2. Add a helper for standard labels, then use it in a Deployment and Service.
3. Add one pinned dependency and compare `helm dependency update` with `helm dependency build`.
4. Package the chart, inspect the archive, and explain how CI would identify the exact package to promote.
