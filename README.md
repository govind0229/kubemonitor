
<p align="center">
  <img src="assets/logo.png" width="128" alt="KubeMonitor logo">
</p>
<h1 align="center">KubeMonitor</h1>
<p align="center">
  <em>Fast, read-only desktop app for watching Kubernetes clusters</em>
</p>
<p align="center">
  <a href="https://github.com/govind0229/kubemonitor-releases/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/govind0229/kubemonitor-releases"></a>
  <a href="https://github.com/govind0229/kubemonitor-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/govind0229/kubemonitor-releases/total"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-blue">
  <img alt="Built with Rust" src="https://img.shields.io/badge/built%20with-Rust-orange">
</p>

Prebuilt binaries for **KubeMonitor** — a fast, read-only desktop app for watching Kubernetes clusters. Native egui interface written in Rust; talks to the API directly — no kubectl needed. It only ever makes list, watch, get and log requests: nothing is written to a cluster.

This repository hosts release artifacts only. Source code lives in a separate repository.

## Download

Grab the latest asset for your platform from [Releases](https://github.com/govind0229/kubemonitor-releases/releases):

| Platform | Asset | Notes |
|----------|-------|-------|
| macOS (Apple Silicon) | `KubeMonitor-macos-arm64.zip` | `.app` bundle, macOS 11+ |
| macOS (Apple Silicon) | `kube-monitor-macos-arm64` | CLI binary only |
| Linux | `kube-monitor-linux-x86_64` | single binary, planned |
| Windows | `kube-monitor-windows-x86_64.exe` | single binary, planned |

## Install

### Homebrew (macOS, Linux)

Once the tap is live:

```sh
brew tap govind0229/tap
brew install --cask kubemonitor   # GUI app → /Applications
brew install kube-monitor         # or: CLI binary only
```

### macOS

1. Unzip `KubeMonitor-macos.zip` and drag `KubeMonitor.app` to `/Applications`.
2. The app is **unsigned**, so Gatekeeper blocks the first launch. Either right-click the app and choose **Open**, or run:

```sh
xattr -dr com.apple.quarantine /Applications/KubeMonitor.app
```

### Linux

```sh
chmod +x kube-monitor-linux-x86_64
./kube-monitor-linux-x86_64
```

A working desktop session (X11 or Wayland) is required.

### Windows

Run `kube-monitor-windows-x86_64.exe`. The binary is unsigned, so SmartScreen may warn — click **More info → Run anyway**.

## Requirements

- A kubeconfig with at least one context (`~/.kube/config`, or `%USERPROFILE%\.kube\config` on Windows)
- Optional: metrics-server in the cluster for CPU/memory columns and the Resources view
- Optional: AWS CLI on PATH for `aws eks get-token` / SSO contexts

## Features

- **Dashboard** — one health card per cluster: pod phases, problem pods, unhealthy deployments, Warning events, container restarts, node status with live usage
- **Resources** — cluster capacity: CPU/memory in use vs requested vs allocatable, pod capacity
- **Every resource kind** — pods, deployments, statefulsets, daemonsets, jobs, cronjobs, services, ingresses, configmaps, secrets, volumes, RBAC, nodes, events, CRDs — plus every custom resource grouped by API group
- **Live** — watches keep a slimmed copy in memory; view refreshes every 2 s
- **Object pages** — overview, full YAML with search, events, related pods, side-by-side YAML diff
- **Logs** — merged live log stream across pods with level detection, search/filter, histogram, export to txt/json/csv
- **Many clusters at once** — pick kubeconfig contexts, alias/colour/tag them, save context sets as workspaces, AWS SSO sign-in for EKS

## Usage

Launch with no arguments to open the window, or use flags:

```sh
kube-monitor                              # open the window
kube-monitor --context prod,test          # preselect contexts ("all" = every context)
kube-monitor --picker                     # start on the context dialog
kube-monitor --view pods                  # open on a resource view
kube-monitor --filter crash               # row filter for the first view
kube-monitor --open kube-system/coredns   # open an object's detail page
kube-monitor --tab yaml --logs            # detail tab, plus its log viewer
kube-monitor --screenshot out.ppm         # save the first loaded frame and exit
```

Headless JSON output for scripts — prints and exits without a window:

```sh
kube-monitor --json                       # overview of all contexts
kube-monitor --json prod                  # overview of one context
kube-monitor --json all pods              # one resource table
kube-monitor --json all capacity          # capacity summary
kube-monitor --json all crds              # custom resource kinds
```

### Shortcuts

| Key | Action |
|-----|--------|
| Cmd+O / Ctrl+O | context dialog |
| Cmd+T / Ctrl+T, Cmd+W / Ctrl+W | new / close tab |
| Cmd+[ / Cmd+] (Ctrl on Linux/Windows) | back / forward |
| F1–F12 | favourite views |

## Safety

KubeMonitor is strictly **read-only** — it performs only list, watch, get and log API calls. Credentials come from your local kubeconfig; nothing is sent anywhere except your cluster's API server.

## Releasing (maintainers)

Tag and publish from this repository:

```sh
git tag vX.Y.Z
git push origin vX.Y.Z
gh release create vX.Y.Z \
  KubeMonitor-macos-arm64.zip \
  kube-monitor-macos-arm64 \
  kube-monitor-linux-x86_64 \
  kube-monitor-windows-x86_64.exe \
  --generate-notes
```

Keep asset names matching the Download table above. Bump `CFBundleShortVersionString`/`CFBundleVersion` in the bundling script and `version` in `Cargo.toml` to match the tag.

## License

TBD
