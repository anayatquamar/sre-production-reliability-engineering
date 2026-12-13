# SRE & Production Reliability Engineering

[![Prometheus](https://img.shields.io/badge/Prometheus-SLO%2FSLI-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Tracing-10B981?style=for-the-badge)](https://opentelemetry.io/)

Enterprise **SLO/SLI/Error Budget** framework, **SLA management**, **Prometheus / Grafana / Alertmanager**, **OpenTelemetry** distributed tracing, **P0/P1/P2** incident response runbooks, postmortem templates, and capacity planning.

## SRE Reliability Flow

```mermaid
flowchart LR
    APP["Production Workloads (OTel)"] --> PROM["Prometheus + Grafana"]
    PROM -->|Error Budget Burn| ALT["Alertmanager (P0/P1/P2)"]
    ALT --> RB["Incident Runbooks & Postmortems"]
```
