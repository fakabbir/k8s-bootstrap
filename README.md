# Argo CD bootstrap: deployer → dev + orbstack

One command installs Argo CD on the **deployer** cluster and connects it to the
development and production clusters, so every deployment to those two happens
through Git.

```
                 ┌────────────────────────────────┐
   git push ───► │ github.com/fakabbir/           │
                 │ k8s-bootstrap  (this repo)      │
                 └───────────────┬────────────────┘
                                 │ cloned over HTTPS by repo-server
                                 ▼
   kind-deployer  ══ Argo CD ══  server, repo-server, application-controller,
   (control plane)               applicationset-controller
              │
              ├──► dev-cluster     (kubectl context kind-dev)   development
              └──► orbstack-prod   (kubectl context orbstack)   production
```

| Role | kubectl context | Argo CD cluster name | Project |
|---|---|---|---|
| Runs Argo CD | `kind-deployer` | `https://kubernetes.default.svc` (in-cluster) | `argocd-system` |
| Development | `kind-dev` | `dev-cluster` | `dev` |
| Production | `orbstack` | `orbstack-prod` | `prod` |

Only `build.sh` touches the clusters directly, and only for the two things Argo CD
cannot bootstrap itself: installing itself, and registering cluster credentials.
Everything below `argocd/applications/` is reconciled from GitHub by the
`argocd-root` app-of-apps, so projects and ApplicationSets follow Git from then on.

## Prerequisites

- `kubectl`, `helm`, `jq`, `git`, `base64`; bash 3.2+ (the macOS default works).
- The three contexts above present and answering. `kind-deployer` needs its own
  pod CIDR — see [clusters/kind/deployer.yaml](clusters/kind/deployer.yaml).
- This folder pushed to `github.com/fakabbir/k8s-bootstrap` on `main`, **public**,
  or private with a credentials Secret added as described in
  [Troubleshooting](#troubleshooting).
- The deployer cluster able to pull Argo CD's images (~250 MB on a brand new kind
  node; the first run spends most of its time doing this).

No argocd CLI, no helm plugin, and no kubeconfig copying.

## Quick start

```bash
cd k8s-bootstrap
git init -b main && git remote add origin git@github.com:fakabbir/k8s-bootstrap.git
git add -A && git commit -m "Argo CD bootstrap" && git push -u origin main

./build.sh
```

Re-runnable and idempotent: `helm upgrade --install`, `kubectl apply`, and
existing service account tokens are reused instead of rotated.

When it finishes you should see exactly this (addresses vary with your cluster):

```
==> Result
  Clusters known to Argo CD
    dev-cluster  https://192.168.107.3:6443
    orbstack-prod  https://192.168.139.2:26443

  Applications (name / project / destination / sync / health)
    argocd-root     argocd-system   <none>          Synced   Healthy
    dev-demo-app    dev             dev-cluster     Synced   Healthy
    prod-demo-app   prod            orbstack-prod   Synced   Healthy
```

and the workloads are really there:

```bash
kubectl --context kind-dev  -n demo get deploy demo-app   # 1/1, DEPLOY_ENV=development
kubectl --context orbstack  -n demo get deploy demo-app   # 2/2, DEPLOY_ENV=production
```

### Open the UI

```bash
kubectl --context kind-deployer -n argocd port-forward svc/argocd-server 8080:80
```

http://localhost:8080 — username `admin`, password printed by `build.sh`, or:

```bash
kubectl --context kind-deployer -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

## What build.sh does

1. **Preflight** — binaries, all three contexts, and `GIT_REPO`'s branch visible.
   Fails here rather than half-installing.
2. **Install** — pinned `argo-cd` chart over OCI with `argocd/install/values.yaml`,
   then waits per component so a slow first-run image pull is visible rather than
   a silent helm timeout.
3. **Probe pod** — a throwaway `curl` pod on the deployer cluster, which is the only
   honest way to test what Argo CD can reach: from inside the cluster, not from the
   laptop.
4. **Register each member cluster** — applies `argocd/clusters/manager-rbac.yaml`
   into it, reads the long-lived `argocd-manager` token, probes candidate API
   addresses from inside the deployer cluster with that token and CA, then applies
   a cluster Secret for the address that authenticates. Rendered Secrets land in
   `.work/clusters/`, which is gitignored because they hold tokens.
5. **GitOps layer** — applies `AppProject argocd-system` and the `argocd-root`
   Application, then waits for argocd-root and for the Applications the
   ApplicationSets generate, printing each one's status plus Argo CD's own error
   text while it waits. When that error is a DNS lookup timeout, the two causes
   this repository actually ran into are explained on the spot.
6. **Report** — clusters, Applications, UI credentials.

Flags: `--skip-install`, `--skip-clusters`, `--skip-root`, `--help`.
Knobs: [`config/bootstrap.env`](config/bootstrap.env).

## Folder map

```
build.sh                          bootstrap entry point
config/bootstrap.env              contexts, cluster names, chart version, timeouts
scripts/lib.sh                    logging and the poll helper build.sh sources
clusters/kind/deployer.yaml       kind config; why this cluster needs its own pod CIDR
argocd/install/values.yaml        Helm values for the Argo CD control plane
argocd/bootstrap/                 applied once by build.sh
  project-argocd-system.yaml      project allowed to manage Argo CD's own config
  root-app.yaml                   app-of-apps pointing at argocd/applications
argocd/applications/              reconciled from GitHub by argocd-root
  project-dev.yaml  project-prod.yaml
  applicationset-dev.yaml  applicationset-prod.yaml
argocd/clusters/
  manager-rbac.yaml               SA + cluster-admin binding + token Secret, applied
                                  into every member cluster
  cluster-secret.example.yaml     shape of the generated cluster record
apps/base/all.yaml                sample workload: Namespace, Deployment, Service
apps/base/kustomization.yaml
apps/overlays/{dev,prod}/demo-app/  one directory = one Application on that cluster
.work/                            generated cluster Secrets; gitignored
```

## How the member clusters are reached

Copying a kubeconfig does not work here, which is why `build.sh` discovers the
address instead of trusting one. A pod inside `kind-deployer` cannot use either
local cluster's kubeconfig URL:

- kind publishes its API as `127.0.0.1:<random-port>` on the laptop, and `127.0.0.1`
  inside a pod is the pod itself.
- OrbStack publishes production as `127.0.0.1:26443`; on its machine IP `192.168.139.2`
  nothing listens on `6443` at all (connection refused), only on the forwarded `26443`.

The addresses that work from inside the deployer cluster are the node IPs on the
shared docker bridge:

```
dev-cluster     https://192.168.107.3:6443      node IP, API on its normal port
orbstack-prod   https://192.168.139.2:26443     machine IP, forwarded port from kubeconfig
```

`candidate_urls()` derives both shapes — node IP with port 6443, then node IP with
whatever port the kubeconfig uses — and `probe_url()` tries them from the probe pod
with the real CA and token, classifying the result as Verified, Insecure,
AuthRejected or Unreachable. Certificate verification is preferred; a cluster is
only registered with `tlsClientConfig.insecure` when its certificate genuinely has
no SAN matching the address, and build.sh warns loudly when it does.

Both IPs change when a kind cluster is recreated, which is exactly why the
AppProjects and ApplicationSets reference clusters by **name** (`dev-cluster`,
`orbstack-prod`) and never by URL. Re-running `build.sh` re-points the names.

## Day 2

**Ship a new workload to development**

```bash
mkdir -p apps/overlays/dev/api
# kustomization.yaml with `resources: [../../../base]` plus whatever patches you want
git add apps/overlays/dev/api && git commit -m "Add api to dev" && git push
```

The `dev-workloads` ApplicationSet discovers the directory and creates the
`dev-api` Application — about 2.5 minutes on the default poll cycle, measured. No
Argo CD manifest changes. Any directory under `apps/overlays/prod/` does the same
on production.

**Promote to production** — merge the change into `apps/overlays/prod/<app>/` and
push. Both ApplicationSets track `main`, so promotion is a Git operation. For a
real PR gate, point the dev ApplicationSet at a `develop` branch and leave prod on
`main`.

**Delete an app** — remove its directory and push; the ApplicationSet deletes the
Application and Argo CD prunes its resources (verified both directions with a
temporary app).

**Check state without the UI**

```bash
kubectl --context kind-deployer -n argocd get applications,appprojects,applicationsets
kubectl --context kind-deployer -n argocd get secret -l argocd.argoproj.io/secret-type=cluster
```

**Change the Argo CD install** — edit `argocd/install/values.yaml`, then
`./build.sh --skip-clusters --skip-root`.

**Add a third cluster** — append a line to `MANAGED_CLUSTERS` in
`config/bootstrap.env`, add an AppProject and ApplicationSet under
`argocd/applications/`, re-run `./build.sh`. Nothing about its IP needs to be known
in advance.

## Troubleshooting

**Every Application is stuck at status `Unknown`, or `argocd-repo-server`
CrashLoops, with `lookup argocd-repo-server on <dns-ip>:53: i/o timeout`**
In-cluster DNS on the deployer cluster is not answering, so Argo CD cannot reach
its own repo-server. `build.sh` prints this guidance the moment it sees that error
text, and two causes were found on this machine:

1. **NetworkPolicy** (the one that actually bit). The `argo-cd` chart defaults
   `global.networkPolicy.create` to `true`, creating ingress-only policies that
   allow just the metrics port. kindnet then drops the DNS *responses* returning
   to those pods — it treats a reply as unsolicited ingress instead of
   conntrack-established traffic — so every name, internal and external, times out
   while unrelated namespaces resolve instantly. `values.yaml` sets it to `false`.
   To re-enable it, allow ingress from `kube-system` on port 53 as well.
   Diagnose: `kubectl --context kind-deployer get networkpolicy -A`, delete them,
   and DNS should recover within seconds.
2. **Overlapping pod CIDRs.** Every kind cluster joins the same `kind` docker
   bridge and defaults to pod CIDR `10.244.0.0/16`, so two clusters can hand the
   same IP to different pods. `clusters/kind/deployer.yaml` puts this cluster on
   `10.245.0.0/16` with service subnet `10.97.0.0/16`. Keep the docker bridge
   *shared*: Argo CD reaches member clusters through their node IPs, which only
   works while everything is on one bridge.

Debugging note, because it wastes time: **which client you test with changes the
answer.** The musl resolver in `curlimages/curl` fails on cluster-local names here
even while Argo CD's Go resolver answers them in single-digit milliseconds, so a
curl-based DNS preflight produced false alarms. Trust Argo CD's own error text, or
probe with a Go client.

**`Argo CD could not reach <ctx> on any candidate address`**
Every probe came back Unreachable. Re-read [How the member clusters are
reached](#how-the-member-clusters-are-reached), confirm the cluster is running and
its API is reachable from a *pod*, then pin a working address as the 4th field of
`MANAGED_CLUSTERS`. A firewall or VPN blocking the docker bridge is the usual cause.

**`answers but rejected the argocd-manager token`**
Address fine, RBAC not. Re-apply `argocd/clusters/manager-rbac.yaml` in that
cluster; if the token predates the ServiceAccount, delete `argocd-manager-token`
from its `argocd` namespace and re-run `./build.sh --skip-install --skip-root`.

**An Application stays `OutOfSync` with no diff you can see**
Argo CD compares against what the API server *persisted*. Fields equal to their
default are not stored, so declaring them in Git leaves a permanent diff —
`orphanizeResources: false` did exactly that here. Check with
`kubectl --context kind-deployer -n argocd get application <name> -o json | jq '.status.resources'`.

**`unknown field "spec.namespaceResourceWhitelist[0].resources"` or
`backoff.factor ... must be of type integer`**
Argo CD 3.5 schemas differ from older tutorials: project whitelists take one
`{group, kind}` per entry (globs like `kind: '*'` allowed), and
`syncPolicy.retry.backoff.factor` is an integer, not a string.

**Helm fails with `context deadline exceeded` during the very first install**
The cluster is still pulling Argo CD's images. `build.sh` waits per component with
`INSTALL_TIMEOUT` (900s) instead, so raise that if your connection is slower.

**The repo is private**
The manifests use the anonymous HTTPS URL. Keep it and add a credentials Secret
instead — Argo CD matches it by URL:

```bash
kubectl --context kind-deployer -n argocd create secret generic repo-k8s-bootstrap \
  --from-literal=type=git \
  --from-literal=url=https://github.com/fakabbir/k8s-bootstrap.git \
  --from-literal=username=x-access-token --from-literal=password=<PAT> \
  --label argocd.argoproj.io/secret-type=repository
```

Never commit it. For SSH, generate a dedicated key, add the public half as a
repository deploy key with read access, and store `sshPrivateKey` the same way.

## Security notes

- **`argocd-manager` is bound to `cluster-admin`** in both member clusters, which is
  what lets Argo CD create Namespaces and manage app namespaces. Narrow it by
  binding a custom ClusterRole — `argocd/clusters/manager-rbac.yaml` is the only
  place to change.
- **Tokens never enter Git.** They exist in `.work/clusters/` (`chmod 600`,
  gitignored) and in the deployer cluster's Secrets. Delete `.work` when done.
- **Tokens do not expire** (static service account token Secret), which is why
  re-running is cheap. Rotate by deleting `argocd-manager-token` in the member
  cluster and re-running `build.sh`.
- **The UI is ClusterIP-only** behind `port-forward`, with `server.insecure=true` so
  the forwarded endpoint is plain HTTP on a laptop network. Put TLS and real SSO
  (re-enable `dex`) in front of it anywhere else.
- **`argocd-root` syncs with `prune` and `selfHeal`.** Deleting a file under
  `argocd/applications/` and pushing deletes that project or ApplicationSet — and
  with an ApplicationSet, everything it generated. Manual edits to those resources
  in the cluster get reverted.

## Teardown

```bash
helm uninstall argocd --kube-context kind-deployer -n argocd
for c in kind-dev orbstack; do kubectl --context $c delete -f argocd/clusters/manager-rbac.yaml; done
kubectl --context kind-dev  -n demo delete ns demo
kubectl --context orbstack  -n demo delete ns demo
rm -rf .work
```

Remove Argo CD from the deployer cluster before deleting the member clusters'
RBAC, or leave the namespaces: an Application whose destination vanishes just
reports unhealthy, but a member cluster whose `argocd-manager` token is gone while
its Applications still exist will fail to prune.
