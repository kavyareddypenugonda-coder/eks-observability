# 📊 Observability Stack on Amazon EKS

> Full observability platform on Amazon EKS using Prometheus, Grafana, and PagerDuty. Includes custom dashboards, SLO tracking, and anomaly detection with predictive alerting.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-EKS-326CE5?style=flat&logo=kubernetes)](https://kubernetes.io)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat&logo=prometheus)](https://prometheus.io)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat&logo=grafana)](https://grafana.com)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📌 Overview

Production observability stack deployed at General Motors, monitoring **200+ microservices across Amazon EKS**. Reduced Mean Time to Detect (MTTD) from **38 minutes to under 6 minutes**.

## ✨ Features

- ✅ Prometheus metrics collection with custom recording rules
- ✅ Grafana dashboards for infrastructure, application, and business KPIs
- ✅ PagerDuty integration with intelligent alert routing
- ✅ SLO/SLI tracking with error budget burn rate alerts
- ✅ CloudWatch metrics federation into Prometheus
- ✅ Distributed tracing with AWS X-Ray
- ✅ Log aggregation via FluentBit → CloudWatch

## 📁 Project Structure

```
eks-observability/
├── helm/
│   ├── prometheus/
│   │   ├── values.yaml            # Prometheus config
│   │   └── rules/
│   │       ├── eks-alerts.yaml    # EKS-specific alert rules
│   │       ├── slo-alerts.yaml    # SLO burn rate rules
│   │       └── cost-alerts.yaml   # Cost anomaly rules
│   ├── grafana/
│   │   ├── values.yaml
│   │   └── dashboards/
│   │       ├── eks-cluster.json
│   │       ├── application-slo.json
│   │       └── cost-overview.json
│   └── fluentbit/
│       └── values.yaml
├── terraform/
│   ├── eks-addons.tf              # CloudWatch Container Insights
│   └── pagerduty.tf               # PagerDuty service config
├── scripts/
│   ├── deploy.sh
│   └── validate-dashboards.py
└── README.md
```

## 🚀 Quick Start

```bash
git clone https://github.com/kavyareddypenugonda/eks-observability.git
cd eks-observability

# Add Helm repos
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Deploy Prometheus Stack
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f helm/prometheus/values.yaml

# Deploy Grafana
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f helm/grafana/values.yaml

# Deploy FluentBit for log shipping
helm upgrade --install fluent-bit grafana/fluent-bit \
  --namespace monitoring \
  -f helm/fluentbit/values.yaml
```

## 📊 Impact

| Metric | Before | After |
|--------|--------|-------|
| Mean Time to Detect (MTTD) | 38 minutes | Under 6 minutes |
| Alert noise (false positives) | ~60% | Under 5% |
| Dashboard coverage | 0% | 100% of services |
| Incident escalation time | 45 min avg | 8 min avg |

## 🔧 Technologies

`Prometheus` `Grafana` `AlertManager` `PagerDuty` `FluentBit` `CloudWatch` `AWS X-Ray` `Helm` `EKS`

---

*Built by [Lakshmi Penugonda](https://kavyareddypenugonda.github.io) — Cloud Platform Engineer*
