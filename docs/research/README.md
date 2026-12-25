# Research & Development Tracks

> These are the original track briefs, with the outcome on the built cluster added to each page.

| Track | Outcome on the cluster |
|---|---|
| 1. Authentication | FreeIPA in service on every node |
| 2. Monitoring | Netdata and AEGIS in service, chosen over Prometheus and Grafana |
| 3. Slurm | Slurm 26.05.6 with accounting, node weights and a GPU partition |
| 4. Storage | NFS with quotas, and nightly backup to two other PCs |

## Original brief

A 10-day sprint with four individual technical owners. Experiments run in isolated test environments; no change to production network, identity, storage or Slurm without project-lead approval. The project lead owns overall architecture, live deployment, integration and production approval.

| # | Domain | Deliverable |
|---|---|---|
| 1 | [Authentication & Security](track-1-authentication.md) | Centralised login architecture + tested prototype |
| 2 | [Monitoring & Telemetry](track-2-monitoring.md) | HPC dashboard PoC (brief named Prometheus/Grafana) |
| 3 | [Slurm & Scheduling](track-3-slurm.md) | Scheduling analysis, tests, optimisation proposal |
| 4 | [Storage & Performance](track-4-storage.md) | Storage architecture, benchmarks, recovery procedure |

## Sprint plan
| Day | Milestone |
|---|---|
| 1 | Scope and research plan |
| 2-3 | Technical research |
| 4-5 | Architecture and design |
| 6-7 | Prototype |
| 8 | Testing and validation |
| 9 | Final documentation |
| 10 | Review and viva |

Progress updates every two days. Evaluation: research 20%, design 15%, implementation 25%, testing 20%, presentation/defence 20%.

## Common submission requirements
Deep research with credible sources; architecture diagrams; working prototype with configs; test cases and results; report (15-20 pages); final presentation. Clearly separate researched, designed, implemented, tested and proposed work.
