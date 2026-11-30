# kubernetes-observability

[![validate](https://github.com/Atemkeng23/kubernetes-observability/actions/workflows/validate.yml/badge.svg)](https://github.com/Atemkeng23/kubernetes-observability/actions/workflows/validate.yml)

Monitoring stack for Kubernetes built on Prometheus, Grafana and Alertmanager (kube-prometheus-stack). A FastAPI service exposes custom metrics. The repository ships a RED dashboard, alert rules and SLO recording rules, all defined as code and validated in CI.

![task-api RED dashboard](docs/img/task-api-red-dashboard.png)

## What this project demonstrates

- Instrumenting an application with Prometheus metrics (counters, gauges, histograms) while keeping label cardinality bounded.
- Service discovery with the Prometheus Operator (`ServiceMonitor`).
- A RED (Rate, Errors, Duration) dashboard provisioned from a `ConfigMap`.
- Symptom-based alerting with `PrometheusRule`, tested by triggering real failures.
- SLIs, SLOs, error budgets and burn rate, computed with recording rules.
- CI validation of manifests, alert rules and dashboard JSON.

## Architecture

```mermaid
flowchart LR
  subgraph demo["namespace: demo"]
    A["task-api pods (/metrics)"]
    SM[ServiceMonitor]
  end
  subgraph monitoring["namespace: monitoring"]
    P[Prometheus]
    AM[Alertmanager]
    G[Grafana]
    R[PrometheusRule]
    D[Dashboard ConfigMap]
  end
  P -->|scrapes every 15s| A
  SM -.->|configures targets| P
  R -.->|rules loaded by| P
  P -->|firing alerts| AM
  G -->|PromQL queries| P
  D -.->|sidecar import| G
```

## Repository layout

| Path | Content |
| --- | --- |
| `monitoring/values.yaml` | Helm values for kube-prometheus-stack |
| `apps/task-api/` | Namespace, Deployment, Service and ServiceMonitor of the demo API |
| `dashboards/` | Grafana dashboard stored as a labelled ConfigMap |
| `alerts/` | Alert rules and SLO recording rules (`PrometheusRule`) |
| `.github/workflows/validate.yml` | CI: kubeconform, promtool, JSON check |
| `.github/dependabot.yml` | Weekly updates of the GitHub Actions |

The API itself lives in [task-api-docker](https://github.com/Atemkeng23/task-api-docker). The cluster runs the image `ghcr.io/atemkeng23/task-api:0853770`, the first one exposing `/metrics`, pinned to a commit tag and never `latest`.

## Quick start

Prerequisites: Docker, [kind](https://kind.sigs.k8s.io/), kubectl, Helm.

```bash
kind create cluster --name observability

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --version 94.2.2 -f monitoring/values.yaml --wait --timeout 10m

kubectl apply -f apps/task-api/
kubectl apply -f dashboards/
kubectl apply -f alerts/
```

In PowerShell, put the `helm upgrade` command on one line. A backtick followed by an empty line ends the command early, and Helm then installs the chart without `--version` and `-f`.

Access the UIs with port-forwards, each in its own terminal:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
kubectl port-forward -n monitoring svc/kube-prometheus-stack-alertmanager 9093:9093
```

The Grafana admin password is stored in the `kube-prometheus-stack-grafana` secret. The dashboard is at `http://127.0.0.1:3000/d/task-api-red/task-api-red`.

## Metrics exposed by the API

| Metric | Type | Labels |
| --- | --- | --- |
| `http_requests_total` | counter | `method`, `route`, `status` |
| `http_request_duration_seconds` | histogram | `method`, `route` |
| `tasks_created_total` | counter | none |
| `tasks_current` | gauge | none |

Labels use the route template (`/tasks/{task_id}`), never raw paths or IDs. Unknown URLs are grouped as `unmatched`. This keeps the number of time series bounded.

## Alerts

| Alert | Condition | Severity |
| --- | --- | --- |
| `TaskApiNoTargets` | no target up for 1 min | critical |
| `TaskApiInstanceDown` | a target down for 2 min | warning |
| `TaskApiHighErrorRate` | 5xx ratio above 5% for 2 min | critical |
| `TaskApiHighLatency` | p95 latency above 500 ms for 5 min | warning |

Each alert was tested by causing the failure it describes, then observing the pending, firing and Alertmanager states:

- **Total outage**: with the deployment scaled to zero, `TaskApiNoTargets` went pending after about 45 s and firing after about 95 s, and it reached Alertmanager. It cleared about 45 s after the 2 replicas came back.
- **Error rate**: with the rule temporarily switched to 4xx and a stream of 404s, `TaskApiHighErrorRate` went pending after about 75 s and firing after about 3 min, with the annotation "Server error ratio is 83.81%". The real rule (5xx) was restored afterwards.

## SLOs

| SLI | Objective | Window |
| --- | --- | --- |
| Requests without a 5xx response | 99.5% | 30 days |
| Requests served in 500 ms or less | 95% | 30 days |

A 99.5% objective leaves an error budget of 0.5%, about 3 h 36 min per 30 days. The `HighErrorRate` threshold of 5% corresponds to a burn rate of 10: the budget would be exhausted in 3 days. The ratios are precomputed by recording rules in `alerts/task-api-slo.yaml`.

The 5xx ratio uses `or vector(0)` on its numerator. As long as the API has never returned a 5xx, the series `status=~"5.."` doesn't exist, and `sum()` of nothing is empty, not 0. The denominator has no fallback, so with no traffic at all the ratio stays empty (0/0): no measurement is not the same as 0% errors.

## CI

`.github/workflows/validate.yml` runs on every pull request and every push to `main`, with read-only permissions:

1. **kubeconform** `-strict` validates every manifest, CRDs included (`ServiceMonitor`, `PrometheusRule`) through the datreeio catalog. `-strict` rejects unknown fields, which catches typos in field names.
2. **promtool** `check rules` validates the `spec` of each `PrometheusRule`.
3. **jq** checks that the dashboard JSON is well formed.

The CI was proven to fail: a commit with an unclosed parenthesis in a rule turned the pipeline red with the exact error from promtool, and its revert turned it green again. `actions/checkout` is pinned to its commit SHA, and the `validate` check is required by the `protect-main` ruleset, so a broken rule, manifest or dashboard can't reach `main`.

## Design decisions

- Dashboards and rules are Kubernetes resources picked up automatically (sidecar and Operator selectors), so everything is reviewed through pull requests.
- Alerts target symptoms users feel (errors, latency, availability), not internal causes such as CPU usage.
- Only 5xx responses count as errors for alerting: 4xx responses are caused by clients.
- The demo API runs in its own `demo` namespace, so it never touches the Helm release of the previous project.

## Limitations

- Local kind cluster: no persistent storage and a 2-day retention, so the 30-day SLO window can't be measured here. A production setup would use long-term storage (Thanos or Mimir) or a longer retention.
- Alertmanager has no receiver configured. Notifications need a secret (Slack webhook, SMTP), which must come from a secret manager and never from Git.
- Alerts use a single window. Production systems usually combine several windows for burn-rate alerting.
- On Docker Desktop with WSL2, the built-in `AlertmanagerClusterCrashlooping` alert can fire although Alertmanager never restarted: the VM clock drift makes `process_start_time_seconds` change between scrapes. It is a false positive of the local setup.

## License

[MIT](LICENSE)
