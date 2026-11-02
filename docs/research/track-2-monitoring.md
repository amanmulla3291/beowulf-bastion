# Track 2: Monitoring, Prometheus, Grafana & HPC Telemetry

**Problem:** How can administrators see cluster health, node utilisation, Slurm job states, storage health and failures from one place?

**Research:** Prometheus scrape model, labels, retention; Grafana dashboards and variables; Node Exporter; Slurm telemetry via exporters, accounting or REST API; job state/owner/resources; queue length, scheduling delay, durations; NFS/storage monitoring; Alertmanager design; cardinality, security, retention.

**Practical work:** deploy Prometheus and Grafana in test; Node Exporter on test nodes; viable Slurm metric method; HPC dashboard; pending/running/completed demo; at least three documented alerts.

**Outcome:** Working PoC, exported dashboards, telemetry architecture, rollout plan.
