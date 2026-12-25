# Beowulf Bastion

An isolated High-Performance Computing (HPC) cluster built from seven identical lab PCs, one GPU laptop and one managed switch. Compute nodes install themselves over the network, Ansible configures every PC, and users run jobs over SSH or from a browser. It is a group project at C-DAC.

> **Cluster status (26 December 2026):** powered off for electrical maintenance. It is expected back on **Sunday, 27 December 2026**. Everything below describes the last recorded running state (up to 23 December). See [Project status](docs/status.md) and the [power-on checklist](docs/operations/power-on.md).

| | |
|---|---|
| **Nodes in service** | 1 management (`mgmt01`), 2 login (`login01-02`), 4 compute (`node01-04`), 1 GPU (`gpu01`) |
| **PC hardware** | Intel i7-3770 (4 cores), 16 GB RAM, 500 GB disk |
| **GPU** | NVIDIA RTX 5050 laptop GPU, 8 GB |
| **OS** | AlmaLinux 10 (`x86_64_v2` build, because the i7-3770 has no AVX2) |
| **Scheduler** | Slurm 26.05.6 from EPEL, with accounting in MariaDB |
| **Identity** | FreeIPA: Kerberos, LDAP, access rules and DNS for `bastion.lan` |
| **Shared storage** | NFS from `mgmt01`: `/home`, `/projects`, `/opt/apps` |
| **Job portal** | FastAPI on both login nodes, behind HAProxy and keepalived |
| **Monitoring** | Netdata on all seven PCs, SMART disk checks, [AEGIS](https://github.com/amanmulla3291/AEGIS) Android app |
| **Backup** | Nightly: restic on `mgmt01`, then encrypted BorgBackup to two other PCs |
| **Switch** | D-Link DGS-1250-52X (`sw-project`) |
| **VLANs** | 10 (HPC), 100 (Student), 999 (Parking) |

## Measured results

| Check | Result | Date |
|---|---|---|
| Full Ansible run on all seven PCs | 0 failed tasks | 17 Dec 2026 |
| FreeIPA end-to-end account test | Passed | 9 Dec 2026 |
| Portal load balancing and failover | Passed | 22 Dec 2026 |
| File restore from a Borg archive | Passed | 15 Dec 2026 |
| 4000 × 4000 matrix multiply on `gpu01` | 0.956 s on its CPU, 0.018 s on its GPU | 22 Dec 2026 |

The GPU figure is one run of one operation on the same laptop. It is not a general benchmark.

## Documentation map

| Area | Document |
|---|---|
| Introduction and goals | [docs/01-introduction.md](docs/01-introduction.md) |
| **Current status** | [docs/status.md](docs/status.md) |
| Architecture | [docs/architecture/overview.md](docs/architecture/overview.md) |
| Network and VLANs | [docs/architecture/network.md](docs/architecture/network.md) |
| Security and firewall | [docs/architecture/security.md](docs/architecture/security.md) |
| Management node | [docs/components/management-node.md](docs/components/management-node.md) |
| Login nodes | [docs/components/login-nodes.md](docs/components/login-nodes.md) |
| Compute nodes | [docs/components/worker-nodes.md](docs/components/worker-nodes.md) |
| GPU node | [docs/components/gpu-node.md](docs/components/gpu-node.md) |
| Slurm | [docs/components/slurm.md](docs/components/slurm.md) |
| Munge | [docs/components/munge.md](docs/components/munge.md) |
| Identity (FreeIPA) | [docs/components/identity.md](docs/components/identity.md) |
| Storage and quotas | [docs/components/storage.md](docs/components/storage.md) |
| Package mirror | [docs/components/package-mirror.md](docs/components/package-mirror.md) |
| Job portal | [docs/components/job-portal.md](docs/components/job-portal.md) |
| Monitoring and AEGIS | [docs/components/monitoring.md](docs/components/monitoring.md) |
| Running a job | [docs/operations/user-workflow.md](docs/operations/user-workflow.md) |
| Automation (summary only) | [docs/operations/automation.md](docs/operations/automation.md) |
| Backup and recovery | [docs/operations/backup-recovery.md](docs/operations/backup-recovery.md) |
| Power-on checklist | [docs/operations/power-on.md](docs/operations/power-on.md) |
| Faults and fixes | [docs/operations/faults.md](docs/operations/faults.md) |
| Build timeline | [docs/operations/implementation-phases.md](docs/operations/implementation-phases.md) |
| Acceptance tests | [docs/testing/acceptance-tests.md](docs/testing/acceptance-tests.md) |
| Research tracks | [docs/research/README.md](docs/research/README.md) |
| Scope, limits, roadmap | [docs/scope-and-roadmap.md](docs/scope-and-roadmap.md) |
| Decision log | [docs/decisions.md](docs/decisions.md) |
| Glossary | [docs/glossary.md](docs/glossary.md) |

## Ground rules for this repo

1. No private automation, keys, raw switch configs or backups are committed (see `.gitignore` and [SECURITY.md](SECURITY.md)).
2. Documentation separates **tested**, **in service**, **delivered** and **not done** work.
3. A result is written down only with the date it was recorded.
4. Significant changes go in [CHANGELOG.md](CHANGELOG.md), and design choices in [docs/decisions.md](docs/decisions.md).
