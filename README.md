# gitops

Everything that runs on my homelab's Kubernetes cluster (single-node k3s on a
cloud VPS), deployed by ArgoCD from this repository. A commit is the only way
anything changes in the cluster.

> This is a published snapshot of a repository that runs on my self-hosted
> GitLab, which is why `repoURL` points to a private, VPN-only address and
> the pipeline is GitLab CI. The secrets in `secrets/` are dummy values (see
> below). More about the lab: [homelab](https://github.com/MatejK97/homelab)

## How it deploys

The app-of-apps pattern: `bootstrap/root.yaml` is the only thing ever applied
by hand. It points ArgoCD at `apps/`, where every file is itself an ArgoCD
Application. Adding a workload is adding a file.

- **Automated sync, self-heal and prune:** merged changes roll out within
  minutes, manual changes in the cluster are reverted, and anything removed
  from Git is removed from the cluster.
- **Helm charts with values in Git:** charts come from their upstream
  repositories at pinned versions, and their values come from `values/` in
  this repository (ArgoCD multi-source), so configuration is reviewed in
  merge requests and chart upgrades arrive as Renovate MRs.

## Layout

```
bootstrap/root.yaml   the one Application applied by hand
apps/                 one ArgoCD Application per component
workloads/            plain manifests for my own workloads
values/               Helm values for upstream charts
secrets/              SOPS-encrypted secrets, decrypted in the cluster
```

| Application | What it is |
|---|---|
| `monitoring` | kube-prometheus-stack: Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics |
| `loki`, `alloy` | Logs: Loki in single-binary mode, and Alloy shipping pod, Docker and systemd journal logs |
| `blackbox-exporter` | Probes every service through its real HTTPS URL |
| `cadvisor` | Container metrics for the Docker services running next to k3s |
| `scrape-targets` | `ScrapeConfig`s for targets outside the cluster (Traefik, a Windows host over WireGuard) |
| `alert-rules` | Custom `PrometheusRule`s: service down, container missing, backups, host pressure |
| `homarr`, `n8n` | Applications; n8n runs with a read-only root filesystem and no capabilities |
| `sops-secrets-operator`, `secrets` | Decrypts the files in `secrets/` into Kubernetes Secrets |

## Secrets

Secrets are committed encrypted with [SOPS](https://github.com/getsops/sops)
and an age key. `.sops.yaml` encrypts only the `data`/`stringData` values, so
names and structure stay readable in diffs and reviews. sops-secrets-operator
holds the private key and turns each `SopsSecret` into a normal Secret.

**In this public copy, the secrets are dummy values encrypted with a throwaway
key that no longer exists.** The structure is real; the values can't be
decrypted by anyone, including me.

## CI

Merge requests and `main` run `yamllint`, `kubeconform` in strict mode (with
the CRD schema catalog for ArgoCD and other custom resources), gitleaks and a
Trivy misconfiguration scan. Accepted Trivy findings are listed with a reason
in `.trivyignore.yaml`. Merging requires a passing pipeline. ArgoCD does the
deploying, so the pipeline never touches the cluster.

## Rebuilding the cluster

Two secrets can't live in this repo and are created by hand, in this order:

1. **age key** (decrypts everything under `secrets/`), from the password manager:
   `kubectl create namespace sops`
   `kubectl -n sops create secret generic sops-age-key-file --from-file=key=keys.txt`
2. **ArgoCD repository credentials** (a GitLab deploy token with `read_repository`):
   created as an ArgoCD repository secret in the `argocd` namespace.

Then install ArgoCD and apply `bootstrap/root.yaml`. ArgoCD deploys every
app, the operator decrypts `secrets/`, and the workloads start.
