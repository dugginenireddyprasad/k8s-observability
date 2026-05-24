# 📊 Kubernetes Observability Stack

> **Full-stack observability for Kubernetes** — Prometheus metrics, Grafana dashboards, Loki log aggregation, and Alertmanager routing. Deployed via Helm, configured as code.

[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)](https://grafana.com)
[![Loki](https://img.shields.io/badge/Loki-F5A623?style=flat-square&logo=grafana&logoColor=white)](https://grafana.com/oss/loki)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 🎯 Problem Statement

Running Kubernetes without observability is flying blind. When a production incident happens, engineers waste critical minutes answering basic questions: Which pod is failing? When did it start? What do the logs say?

This project implements the **four golden signals** (latency, traffic, errors, saturation) across an entire Kubernetes cluster using open-source tools — giving engineers instant answers during incidents.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                        │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                   Metrics Pipeline                    │  │
│  │                                                       │  │
│  │  [App Pods] ──► [ServiceMonitor] ──► [Prometheus]    │  │
│  │  [Nodes]   ──► [node-exporter]  ──► [Prometheus]    │  │
│  │  [K8s API] ──► [kube-state-metrics] ► [Prometheus]  │  │
│  │                                          │            │  │
│  │                                          ▼            │  │
│  │                                    [Grafana] ◄──────  │  │
│  │                                          │    Dashboards│ │
│  │                                    [Alertmanager]     │  │
│  │                                          │            │  │
│  └──────────────────────────────────────────┼────────────┘  │
│                                             │               │
│  ┌──────────────────────────────────────────┼────────────┐  │
│  │                    Logs Pipeline         │            │  │
│  │                                          │            │  │
│  │  [All Pods] ──► [Promtail] ──► [Loki] ──► [Grafana]  │  │
│  │                                                       │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │   Slack Alerts    │
                    └───────────────────┘
```

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Metrics | Prometheus | Scrape and store time-series metrics |
| Visualization | Grafana | Dashboards and alerting UI |
| Log aggregation | Loki + Promtail | Collect and query pod logs |
| Alerting | Alertmanager | Route alerts to Slack/PagerDuty |
| Node metrics | node-exporter | CPU, memory, disk per node |
| K8s metrics | kube-state-metrics | Pod, deployment, PVC health |
| Deployment | Helm | Reproducible, versioned installs |

---

## 📁 Project Structure

```
k8s-observability/
├── prometheus/
│   ├── rules/                  # Custom alerting rules
│   │   ├── pod-alerts.yaml
│   │   ├── node-alerts.yaml
│   │   └── slo-alerts.yaml
│   └── servicemonitors/        # What to scrape
│       └── app-monitor.yaml
├── grafana/
│   ├── dashboards/             # Dashboard JSON exports
│   │   └── cluster-overview.json
│   └── provisioning/           # Auto-load dashboards and datasources
│       ├── dashboards.yaml
│       └── datasources.yaml
├── loki/
│   └── values.yaml             # Loki + Promtail Helm values
├── alertmanager/
│   └── config.yaml             # Alert routing and receivers
└── docs/
    └── runbook.md
```

---

## 🚀 Getting Started

### Prerequisites
```bash
helm >= 3.14
kubectl >= 1.29
# Kubernetes cluster running (local kind/minikube or EKS)
```

### 1. Add Helm repos
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 2. Install Prometheus stack
```bash
helm upgrade --install prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --values prometheus/values.yaml
```

### 3. Install Loki stack
```bash
helm upgrade --install loki \
  grafana/loki-stack \
  --namespace monitoring \
  --values loki/values.yaml
```

### 4. Access Grafana
```bash
kubectl port-forward svc/prometheus-stack-grafana 3000:80 -n monitoring
# Open http://localhost:3000
# Username: admin
# Password: kubectl get secret prometheus-stack-grafana -n monitoring \
#           -o jsonpath="{.data.admin-password}" | base64 --decode
```

---

## 📊 Dashboards Included

| Dashboard | What it shows |
|---|---|
| Cluster Overview | Node CPU, memory, pod count, PVC usage |
| Namespace Resources | Per-namespace CPU/memory consumption |
| Golden Signals | Latency, traffic, errors, saturation per service |
| Node Exporter | Detailed per-node system metrics |
| Loki Logs | Correlated logs and metrics in one view |

---

## 🚨 Alert Rules

### Pod Health
- `PodCrashLooping` — pod restarted > 0 times in 15 minutes
- `PodNotReady` — pod not ready for > 10 minutes
- `PodOOMKilled` — pod killed due to memory limit

### Node Health
- `NodeHighCPU` — node CPU > 85% for 10 minutes
- `NodeMemoryPressure` — node memory > 90% for 5 minutes
- `NodeDiskRunningFull` — disk < 15% free

### SLO Alerts
- `ErrorRateTooHigh` — error rate > 1% over 5 minutes
- `LatencyTooHigh` — p99 latency > 500ms over 5 minutes

---

## 💡 Key Design Decisions

**Why kube-prometheus-stack over installing components separately?**
The stack bundles Prometheus, Grafana, Alertmanager, node-exporter, and kube-state-metrics with pre-wired configuration. Installing separately means manually wiring service discovery, RBAC, and scrape configs — hours of work the stack does automatically.

**Why Loki over Elasticsearch?**
Loki indexes only labels (namespace, pod, container) — not full log text. This makes it 10x cheaper to run and queries are still fast enough for operational use. Elasticsearch makes sense for full-text search at enterprise scale; Loki is right for Kubernetes log aggregation.

**Why recording rules for dashboards?**
Complex PromQL queries (like p99 latency across all services) are expensive to compute on every dashboard load. Recording rules pre-compute these every minute and store the result — dashboards load in milliseconds instead of seconds.

**Why Alertmanager over Grafana alerts?**
Alertmanager has grouping, inhibition, and silencing built in. If 50 pods fail at once, Alertmanager sends one grouped alert — not 50 individual pages. Grafana alerts lack this sophistication.

---

## 📚 What I Learned

1. **`ServiceMonitor` label selectors must match exactly** — if the `release` label on the ServiceMonitor doesn't match the Prometheus operator's selector, scraping silently fails. Always check `kubectl get servicemonitor -o yaml` first.

2. **Loki `max_look_back_period` must match retention** — setting retention without adjusting the look-back period causes queries to return empty results for old logs even when data exists.

3. **Alertmanager `group_wait` vs `group_interval`** — `group_wait` is how long to wait before sending the first alert (collecting related alerts). `group_interval` is how long to wait before sending updates. Tuning these prevents alert fatigue.

4. **Prometheus `recording rules` naming convention** — `level:metric:operations` (e.g. `namespace:container_cpu_usage:sum`) makes rules self-documenting and queryable by pattern.

---

## 🗺️ Roadmap

- [ ] Add Tempo for distributed tracing (complete observability triad)
- [ ] Implement SLO dashboards with error budget burn rate alerts
- [ ] Add Falco for runtime security observability
- [ ] PagerDuty integration for on-call escalation

---

## 📄 License

MIT
