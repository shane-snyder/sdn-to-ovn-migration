# SDN → OVN migration (ACM Observability dashboard)

This repository ships a **custom Grafana dashboard** for **Red Hat Advanced Cluster Management (ACM) multicluster observability**. You deploy it on the **hub cluster** so operations teams can **track and monitor fleet-wide progress** as managed clusters move from **OpenShift SDN** to **OVNKubernetes**, including live migration signals from the cluster network operator where metrics are available.

The dashboard queries **Thanos** (or the hub Prometheus endpoint Grafana uses) so you see **all imported clusters** that forward metrics, not a single cluster’s local console.

---

## What the dashboard shows

At a glance you get:

- **Fleet summary:** total clusters reporting `cluster_version`, **Clusters on SDN / Clusters on OVN** stats tied to the same logic as the cluster-list tables (including the **`cluster_version`** join), **OVN wins** on the SDN side (**`max by (cluster)(up{job="ovnkube-node"}) > 0`** excludes a cluster from SDN counts), and **% fleet on OVN** (OVN-up clusters over `cluster_version` fleet size).
- **Cluster lists:** OVN lists clusters with **`ovnkube-node`** up; SDN lists **SDN-only** clusters (same OVN-up exclusion), each with **OpenShift version** joined from **`cluster_version{type="cluster"}`**.
- **Migration-oriented panels:** time series and tables for **`openshift_network_operator_live_migration_*`** metrics when the spoke exports them (**blocked** by cluster/reason; **NetworkTypeMigrationInProgress** for live migrations in progress).

Exact wall-clock “when did migration finish” is **not** in these gauges alone; the dashboard includes a short note on using **`Network.config.openshift.io`** conditions or logs for authoritative transition times.

### Screenshots

**Fleet summary and cluster lists** — stat tiles (totals, SDN vs OVN, % on OVN), optional migration-completed table, and the OVN/SDN cluster tables with OpenShift version.

![Fleet summary: stats and OVN/SDN cluster list tables](img/Screenshot%202026-04-29%20at%2010.56.28%E2%80%AFAM.png)

**Live migrations in progress** — `NetworkTypeMigrationInProgress` over time (one series per cluster) and the companion table of clusters currently in that state.

![Live migrations: time series and per-cluster table](img/Live_Migrations_in_progress.png)

**Migration gauge (detail)** — the same in-progress signal as a single time series panel over a selected range.

![NetworkTypeMigrationInProgress time series](img/Screenshot%202026-04-29%20at%202.03.20%E2%80%AFPM.png)

---

## Repository layout

| Path | Purpose |
|------|---------|
| [`img/`](img/) | Screenshots referenced from this README. |
| [`acm-observability/sdn-ovn-migration-dashboard-configmap.yaml`](acm-observability/sdn-ovn-migration-dashboard-configmap.yaml) | Grafana dashboard packaged as a `ConfigMap` (label `grafana-custom-dashboard: "true"`). Apply this file directly to the hub (there is **no** `kustomization.yaml` in this repository). |
| [`acm-observability/sdn-ovn-metrics-add-list.yaml`](acm-observability/sdn-ovn-metrics-add-list.yaml) | Reference list of **metric base names** for the hub allowlist (`metrics:` key); mirror them into **`names:`** in live **`metrics_list.yaml`** (see Deploy). |

---

## Prerequisites

- **ACM multicluster observability** is installed on the hub (`MultiClusterObservability`), with namespace **`open-cluster-management-observability`** present.
- **Managed clusters** are imported and **metrics collection** for observability is enabled so spokes forward series to the hub.
- You use **`oc`** against the **hub** with permission to update `ConfigMap` objects in **`open-cluster-management-observability`**.

---

## Deploy

### 1. Add metrics to the hub allowlist (manual)

Forwarding from spokes to Thanos is filtered by allowlists on the hub. Cluster-network-operator metrics used by this dashboard must appear under **`names`** in **`observability-metrics-custom-allowlist`**.

**Metric names to include** (also listed under **`metrics:`** in [`acm-observability/sdn-ovn-metrics-add-list.yaml`](acm-observability/sdn-ovn-metrics-add-list.yaml); copy into the hub allowlist as **`names:`** entries):

- `openshift_network_operator_live_migration_blocked`
- `openshift_network_operator_live_migration_condition`

**Where they live:** ConfigMap **`observability-metrics-custom-allowlist`**, namespace **`open-cluster-management-observability`**, data key **`metrics_list.yaml`**. That file must be YAML with at least:

```yaml
names:
  - openshift_network_operator_live_migration_blocked
  - openshift_network_operator_live_migration_condition
collect_rules: []
```

If your hub already has a large custom allowlist, **append** those names to the existing **`names`** array and keep any existing **`collect_rules`** blocks unchanged.

**Typical workflow:**

1. Inspect the current allowlist (logged into the **hub**):

   ```bash
   oc get configmap observability-metrics-custom-allowlist \
     -n open-cluster-management-observability \
     -o jsonpath='{.data.metrics_list\.yaml}'
   ```

2. If the ConfigMap **does not exist**, create it with the YAML structure above (merge with your organization’s standard if you have one). If it **exists**, edit **`metrics_list.yaml`** so **`names`** includes the entries above without removing unrelated metric names.

3. Apply the updated ConfigMap (use **`oc apply -f`**, **`oc replace`**, or **`oc edit configmap observability-metrics-custom-allowlist`** as your process requires).

4. Wait for the multicluster observability operator to reconcile; allow a few minutes for new series to appear in Grafana. Restart observability components only if metrics still do not show after a reasonable delay.

If this ConfigMap is owned by **GitOps** (Argo CD, Flux), update the **source of truth** repository instead of editing the live object by hand, using the same **`names`** / **`collect_rules`** shape.

**MachineConfigPool:** Pool reconciliation during rollout is **not** graphed on this dashboard (MCO metric names differ by OpenShift version). Use **`oc get machineconfigpool -o wide`** on the migrating cluster if you need pool progress outside Grafana.

### 2. Install the Grafana dashboard

Apply the dashboard `ConfigMap` from the repository root (logged into the **hub**):

```bash
oc apply -f acm-observability/sdn-ovn-migration-dashboard-configmap.yaml
```

In ACM’s Grafana UI, open folder **SDN-OVN-migration** and dashboard **SDN → OVN migration (fleet)**.

---

## Why panels can show “No data”

- **`cluster_version`:** The dashboard variables and many panels depend on **`cluster_version{type="cluster"}`** (with the **`cluster`** label on forwarded metrics). It is typically part of the default ACM allowlist; if fleet totals are empty, fix forwarding or labels first.
- **`openshift_network_operator_*`:** These series exist only when the **cluster-network-operator** on each spoke exports them (OpenShift version, migration activity, and feature availability). They must also be listed under **`names`** in **`observability-metrics-custom-allowlist`** as above.
- **SDN vs OVN job labels:** Tables assume scrape configs expose **`job="sdn"`** or **`job="ovnkube-node"`**. SDN counts and the SDN cluster list exclude clusters where **`max by (cluster)(up{job="ovnkube-node"}) > 0`**. If job names differ, adjust the dashboard PromQL or scrape configuration.
- **Duplicate `cluster_version` / join errors (upgrade or CVO replicas):** Thanos can temporarily expose **two** `cluster_version` time series for the same logical cluster: **(1)** different **`version` labels** during an upgrade, **(2)** the same version from **two cluster-version-operator pods** (different `instance` / `pod` after restarts). The SDN/OVN list queries use **`max by (cluster, version, type) (cluster_version{...})`** to merge replica scrapes, then **`topk(1, timestamp(...)) by (cluster)`** when only one row per cluster is needed. That needs a current PromQL engine (e.g. Prometheus **3.x** / recent Thanos).

---

## Support

This content is a reference dashboard; adapt queries and allowlists to match your platform version and metric taxonomy.
