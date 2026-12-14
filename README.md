# perf-lab-gitops — what runs in the cluster

Desired state of the perf-lab kind cluster. **Argo CD** runs inside the cluster, checks this repo
every minute and makes the cluster match it (automated sync, prune, selfHeal).

Source code and image builds live in
**[perf-lab-app](https://github.com/farah-frija/perf-lab-app)**. Its CI updates the image tags here.

| Folder | Content |
|---|---|
| `k8s/app/` | order-api and pricing-engine: Deployments, Services, scenario env vars |
| `k8s/beyla/` | Beyla eBPF DaemonSet, RBAC, config, ServiceMonitor |
| `k8s/monitoring/` | kube-prometheus-stack Helm values (Prometheus scrape 5s, Grafana) |
| `grafana/` | `perf-lab-red.json`: the RED dashboard (6 panels), loaded through a ConfigMap |
| `argocd/` | `root.yaml` (applied once) and `apps/`: one Argo CD Application per folder, sync waves 0 → 1 → 2 |
| `bootstrap/` | one-time setup: kind cluster config, Argo CD install values |

## Starting from zero (3 commands)

```bash
kind create cluster --config bootstrap/kind-config.yaml
helm install argocd argo/argo-cd -n argocd --create-namespace -f bootstrap/argocd-values.yaml
kubectl apply -f argocd/root.yaml
```

Argo CD then installs monitoring (wave 0), Beyla and the dashboard (wave 1), and the services (wave 2).

## Changing something

- **A scenario** (e.g. `ERROR_RATE`, CPU limit): edit `k8s/app/*.yaml`, open a PR, merge.
- **The dashboard**: edit `grafana/perf-lab-red.json`, open a PR, merge.
- **Never** `kubectl edit` in the cluster: Argo CD puts Git's version back.
