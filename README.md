# Argo CD applications for my Kind lab

I use this repository to manage four Applications on `gitops-lab`. Start with the [Kind bootstrap instructions](https://github.com/unairada/kind#start-the-cluster) if the cluster does not exist yet.

The [root Application](https://github.com/unairada/kind/blob/main/bootstrap/root-app.yaml) watches [apps/](apps/) recursively at `HEAD`. Each child Application lives in `argocd-system` and reads its own sources on `main`.

## What each Application installs

| Application | Destination namespace | Resources |
| --- | --- | --- |
| [argocd](apps/argocd/application.yaml) | `argocd-system` | Argo CD manages its own [installation](https://github.com/unairada/kind/tree/main/bootstrap/argocd) and [HTTPRoute](https://github.com/unairada/kind/tree/main/bootstrap/argocd/httproute). |
| [cert-manager](apps/cert-manager/application.yaml) | `cert-manager` | [cert-manager](app-manifests/cert-manager/) creates the lab certificate authority and the `kind-lab-ca` ClusterIssuer that signs certificates. |
| [envoy-gateway](apps/envoy-gateway/application.yaml) | `gateway-system` | [Envoy Gateway](app-manifests/envoy-gateway/) installs the Gateway API and Envoy resource types, the controller, the shared Gateway and the HTTP redirect. It requests the wildcard certificate. |
| [prometheus-stack](apps/prometheus-stack/application.yaml) | `monitoring` | [kube-prometheus-stack](app-manifests/prometheus-stack/) installs Prometheus Operator, Prometheus, Alertmanager, Grafana, kube-state-metrics and node-exporter. The chart creates three HTTPRoutes. |

Argo CD uses two sources in the Kind repository so bootstrap and later syncs share one chart version. The second source adds the route once the Gateway API is available. The Applications have no explicit sync order. On a fresh cluster, check for missing resource types if a sync fails.

## Where to make changes

- Edit the Application in [apps/](apps/) to change its source, destination or sync policy. Keep supporting manifests outside this directory because the root reads every YAML file under it.
- Edit the chart version in the application's `kustomization.yaml`. Put chart overrides in `chart-values/values.yaml` and extra resources in `k8s-manifests/` under [app-manifests/](app-manifests/).
- Edit [Argo CD values](https://github.com/unairada/kind/blob/main/bootstrap/argocd/chart-values/values.yaml) in the Kind repository. The bootstrap script and the running Application both use that file.

Preview the rendered resources before you push. For example, run this command at the repository root.

```sh
kustomize build --enable-helm app-manifests/envoy-gateway | grep '^kind:' | sort | uniq -c
```

Kustomize can download charts into a local `charts/` directory. Check `git status` before staging files.

The root and all four children sync automatically. Self-healing can undo live edits. Pruning can delete tracked resources when you remove them from Git. The [Argo CD](apps/argocd/application.yaml) and [cert-manager](apps/cert-manager/application.yaml) Applications have deletion finalizers. Removing either Application can also delete its managed resources.

## Check the shared Gateway

The [HTTPS listener](app-manifests/envoy-gateway/k8s-manifests/gateway.yaml) accepts routes from namespaces with the label `kind.localhost/https: "true"`. The [monitoring Application](apps/prometheus-stack/application.yaml) sets that label when it manages the namespace. The [Argo CD Namespace](https://github.com/unairada/kind/blob/main/bootstrap/argocd/k8s-resources/namespace.yaml) declares it directly.

```sh
kubectl --context kind-gitops-lab -n argocd-system get applications
kubectl --context kind-gitops-lab get clusterissuer kind-lab-ca
kubectl --context kind-gitops-lab -n gateway-system get gateway eg
kubectl --context kind-gitops-lab -n gateway-system get certificate kind-wildcard
kubectl --context kind-gitops-lab get ns argocd-system monitoring --show-labels
kubectl --context kind-gitops-lab get httproute -A
```

Check that the issuer and certificate are ready. If a hostname fails, describe its HTTPRoute and look for `Accepted=True` and `ResolvedRefs=True` under the parent Gateway.

| UI | URL |
| --- | --- |
| Argo CD | https://argocd.kind.localhost |
| Prometheus | https://prometheus.kind.localhost |
| Alertmanager | https://alertmanager.kind.localhost |
| Grafana | https://grafana.kind.localhost |

The [HTTPS checks](https://github.com/unairada/kind#test-https) use the lab CA to verify each hostname. Envoy terminates TLS and forwards HTTP to Argo CD. I keep these endpoints on the local lab network.
