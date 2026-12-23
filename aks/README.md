# AKS dashboard

`k8s-cluster.json` is the **Kubernetes / Compute Resources / Cluster** dashboard for Azure Monitor managed service for Prometheus, ready to import into your own Grafana.

Watch: https://youtu.be/PU7DdbPsvKI

Import it: Dashboards → New → Import → upload `k8s-cluster.json`, then pick your **Azure Monitor Managed Service for Prometheus** data source in the dropdown at the top.

## What changed from Microsoft's copy

Source: [`otelcollector/deploy/dashboard/k8s/Kubernetes_ComputeResources_Cluster.json`](https://github.com/Azure/prometheus-collector/blob/3e0603658f3aba734fd850d0f54baaeb492692ff/otelcollector/deploy/dashboard/k8s/Kubernetes_ComputeResources_Cluster.json) in Azure/prometheus-collector.

One line: the data source variable's type is changed from `prometheus` to `grafana-azureprometheus-datasource`. Without that, the dropdown lists only core Prometheus data sources, and the Azure plugin's data source isn't one of them.

## Needs

- Managed Prometheus turned on for the cluster with the default recording rules. Turning it on in the cluster's Monitor Settings creates them.
- Some panels use the recording rules, so they stay empty for the first few minutes after you turn it on.

## Troubleshooting

Run the `kubectl` commands against the AKS cluster, using the credentials from `az aks get-credentials -g <resource-group> -n <cluster>`.

### The Azure data source isn't in the dashboard's dropdown

- The plugin isn't installed. `docker compose exec grafana grafana cli plugins ls` should list `grafana-azureprometheus-datasource`. If it doesn't, add `GF_PLUGINS_PREINSTALL=grafana-azureprometheus-datasource` to `.env`, then run `docker compose up -d`.
- Or you imported Microsoft's original JSON, not `k8s-cluster.json` from this folder.

### Many panels say No data

Check which scrape jobs are reaching the workspace. In Grafana's Explore, on the Azure data source, run:

```promql
count by (job) (up)
```

You should see `cadvisor`, `kubelet`, `node` and `kube-state-metrics`. Without `kube-state-metrics`, every panel about requests, limits, pods or workloads is empty, and so is CPU Usage, because it joins on `kube_pod_info`.

Then check the agent pods:

```bash
kubectl get pods -n kube-system | grep ama-metrics
```

You should see `ama-metrics` (two pods), `ama-metrics-node`, `ama-metrics-ksm` and `ama-metrics-operator-targets`, all Running. The `ama-metrics-ksm` pod is the one that provides `kube-state-metrics`.

### Agent pods are Pending: the node is out of memory

```bash
kubectl get pods -A --field-selector=status.phase=Pending
kubectl describe node | grep -A6 "Allocated resources"
```

If memory requests are near 100%, the pods that don't fit stay Pending. `kubectl describe pod` on one of them shows `Insufficient memory`. On a one-node cluster with a small VM (4 GiB), the usual cause is Container insights (`ama-logs` pods), which reserves about 860 MiB. This video doesn't need it, so turn it off:

```bash
az aks disable-addons -a monitoring -g <resource-group> -n <cluster>
```

Or use a bigger node size, or add a second node. `az aks command invoke` fails for the same reason (`Unschedulable ... Insufficient memory`), so use `kubectl` with `get-credentials` instead.

### No `ama-metrics` pods at all

If the cluster shows Prometheus metrics as enabled but no `ama-metrics` pods exist, turn the add-on off and on again. Data stops arriving until it's back on.

```bash
az aks update -g <resource-group> -n <cluster> --disable-azure-monitor-metrics
az aks update -g <resource-group> -n <cluster> --enable-azure-monitor-metrics \
  --azure-monitor-workspace-resource-id <workspace resource ID>
```

Get the workspace resource ID from the workspace's **Properties** page, or with `az resource list --resource-type Microsoft.Monitor/accounts --query "[].id" -o tsv`.

In Git Bash on Windows, run `export MSYS_NO_PATHCONV=1` first. Otherwise Git Bash rewrites the `/subscriptions/...` ID into a Windows path, and `az` says the ID is not in the correct format.

The `kube-state-metrics` job shows up a few minutes after the pods are Running.

### Duplicate recording rule groups

Re-enabling from the CLI after turning it on in the portal leaves two sets of rule groups in the cluster's resource group. The portal's names are `KubernetesRecordingRulesRuleGroup - <cluster>`; the CLI's are `KubernetesRecordingRulesRuleGroup-<cluster>`. Both copies write the same series. Delete one set, for example the portal's Node, Kubernetes and Windows groups, in the portal's resource group view. Keep the UX groups if only one copy of them exists.

### Two panels stay empty after the rest have data

CPU Quota and Requests by Namespace use the `namespace_workload_pod:kube_pod_owner:relabel` recording rule. It needs `kube-state-metrics` data first, then a rule evaluation, so it can take a few minutes longer.

## License

The dashboard is from [Azure/prometheus-collector](https://github.com/Azure/prometheus-collector), MIT License, Copyright (c) Microsoft Corporation. The license text is in [LICENSE](LICENSE).
