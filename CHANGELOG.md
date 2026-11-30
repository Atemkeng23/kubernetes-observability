# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- kube-prometheus-stack values for a local kind cluster.
- Demo `task-api` deployment with a `ServiceMonitor`.
- RED dashboard provisioned from a ConfigMap.
- Alert rules: no targets, instance down, high error rate, high latency.
- SLO recording rules: 5xx ratio, latency ratio, error budget burn rate.
- CI workflow validating manifests, alert rules and dashboard JSON.
- Dependabot for GitHub Actions.
- README documenting architecture, SLOs and limitations.
