# Changelog

All notable changes to KubeMonitor are documented here. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning follows [SemVer](https://semver.org/).

## [0.1.0] - 2026-12-05

Initial public release.

### Added

- **Dashboard** — one health card per cluster: pod phases, problem pods (CrashLoopBackOff, Pending, high restarts), unhealthy deployments, recent Warning events, container restarts, per-namespace health, and node status with live usage
- **Resources view** — cluster capacity: CPU and memory in use vs requested vs allocatable, pod capacity, pods flagged as near limit / over request / mostly unused request
- **Full resource coverage** — tables for pods, deployments, statefulsets, daemonsets, replicasets, jobs, cronjobs, autoscalers, services, ingresses, network policies, configmaps, secrets, volume claims, volumes, storage classes, service accounts, roles and bindings, cluster roles and bindings, nodes, namespaces, events and CRDs — plus every custom resource grouped by API group
- **Live watches** — each kind watched in memory; views refresh every 2 s and switching is instant
- **Object pages** — overview, full YAML with search, events and related pods; deleted objects stay readable from their last copy; side-by-side YAML diff for two objects
- **Log viewer** — merged live log stream across pods/workloads/Services with level detection, search/filter/exclude, histogram, time ranges, export to txt/json/csv
- **Multi-cluster** — pick any set of kubeconfig contexts; alias, colour and tag each; save context sets as workspaces; AWS SSO sign-in for EKS exec auth
- **Tables** — filter (`word`, `a|b`, `!exclude`, `wild*card`, `/regex/`), sortable columns, namespace picker, multi-row selection, copy as CSV
- **Tabs** — browser-style tabs with back/forward history; favourite views bound to F1–F12
- **CLI** — `--context`, `--picker`, `--view`, `--filter`, `--open`, `--tab`, `--logs`, `--screenshot` flags
- **Headless JSON mode** — `--json` prints cluster overview, resource tables, capacity or CRDs and exits without opening a window

### Platforms

- macOS 11+ (Apple Silicon): `KubeMonitor.app` bundle + `kube-monitor` binary
- Linux and Windows binaries planned for a future release

### Notes

- Strictly read-only: only list, watch, get and log API calls — nothing is written to a cluster
- Unsigned builds: see README install section for Gatekeeper/SmartScreen steps
- Optional metrics-server enables CPU/memory columns; optional AWS CLI enables EKS SSO contexts
