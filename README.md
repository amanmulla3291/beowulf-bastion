# Beowulf Bastion

A centrally managed High-Performance Computing (HPC) cluster that turns several physical machines into one coordinated computing platform: one **Master** node, six **Worker** nodes, Slurm scheduling, Munge authentication, shared NFS storage and VLAN-segmented networking.

| | |
|---|---|
| **Category** | HPC infrastructure |
| **Architecture** | Centralised master–worker cluster |
| **OS** | AlmaLinux 10 |
| **Compute** | 1 Master + 6 Workers (worker01–06) |
| **Scheduler** | Custom Slurm 23.11.4 build |
| **Slurm auth** | Munge |
| **Shared storage** | NFS (`/cluster/home`, `/cluster/shared`) |
| **Switching** | D-Link DGS-1250-52X |
| **VLANs** | 10 (HPC), 20 (Mgmt), 100 (Student), 999 (Parking) |
| **Status** | See [Project Status](docs/status.md) |

> **Note:** Operational automation scripts are intentionally **not included** in this repository. See [docs/operations/automation.md](docs/operations/automation.md).

## Documentation map

| Area | Document |
|---|---|
| Project introduction & goals | [docs/01-introduction.md](docs/01-introduction.md) |
| Overall architecture | [docs/architecture/overview.md](docs/architecture/overview.md) |
| Network & VLAN design | [docs/architecture/network.md](docs/architecture/network.md) |
| Master node | [docs/components/master-node.md](docs/components/master-node.md) |
| Worker nodes | [docs/components/worker-nodes.md](docs/components/worker-nodes.md) |
| Slurm | [docs/components/slurm.md](docs/components/slurm.md) |
| Munge | [docs/components/munge.md](docs/components/munge.md) |
| Shared storage (NFS) & quotas | [docs/components/storage.md](docs/components/storage.md) |
| Package mirror | [docs/components/package-mirror.md](docs/components/package-mirror.md) |
| Security & firewall | [docs/architecture/security.md](docs/architecture/security.md) |
| User workflow (how to run a job) | [docs/operations/user-workflow.md](docs/operations/user-workflow.md) |
| Backup, recovery & rollback | [docs/operations/backup-recovery.md](docs/operations/backup-recovery.md) |
| Automation (summary only) | [docs/operations/automation.md](docs/operations/automation.md) |
| Implementation phases | [docs/operations/implementation-phases.md](docs/operations/implementation-phases.md) |
| Acceptance testing | [docs/testing/acceptance-tests.md](docs/testing/acceptance-tests.md) |
| Research & development tracks | [docs/research/README.md](docs/research/README.md) |
| Scope, boundaries, roadmap | [docs/scope-and-roadmap.md](docs/scope-and-roadmap.md) |
| Glossary | [docs/glossary.md](docs/glossary.md) |
| Decision log | [docs/decisions.md](docs/decisions.md) |

## Repository layout

```
beowulf-bastion/
├── README.md
├── SECURITY.md
├── CHANGELOG.md
├── docs/
│   ├── architecture/   network, security, overview
│   ├── components/     master, workers, slurm, munge, storage, mirror
│   ├── operations/     workflow, backup, automation summary, phases
│   ├── testing/        acceptance tests
│   └── research/       4 R&D tracks
├── diagrams/
└── .githooks/          optional guard against committing private files
```

## Ground rules for this repo

1. No private scripts, keys, raw switch configs or backups are committed (see `.gitignore`).
2. Documentation distinguishes **implemented**, **tested**, **designed** and **proposed** work.
3. Every significant change is recorded in [CHANGELOG.md](CHANGELOG.md); significant design choices go in [docs/decisions.md](docs/decisions.md).
