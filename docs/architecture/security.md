# Security & Firewall Architecture

Security rests on network segmentation, firewall policy and restricted administrative access.

## Master firewall (firewalld)
Custom zones `hpc`, `mgmt`, `student`, `worker`, bound to the relevant VLAN interfaces.
- **hpc:** SSH, NFS, Slurm
- **mgmt:** controlled SSH and HTTPS, plus the local mirror
- **student:** restricted

## Worker firewall
- SSH administration accepted from the Master
- Rules for Slurm daemon, NFS, rpcbind and mountd
- Unnecessary services disabled
- No default gateway

## Isolation requirements (verified in acceptance tests)
Master and workers reach each other; workers cannot reach the Internet, the Student network or switch management.

## NFS trust model
| Export | Option | Implication |
|---|---|---|
| `/cluster/home` | `no_root_squash` | Client root maps to root on the export. Powerful; restrict to the trusted HPC network. |
| `/cluster/shared` | `root_squash` | Client root mapped to an unprivileged identity; safer default. |

## Munge key handling
The key is distributed via SCP, **not** NFS, because of the differing root-access policies above.

## Known limitations of the current baseline
- User accounts are synchronised by file copy, not a centralised identity service.
- Prometheus/Grafana, FreeIPA and ZBCTL are **not** part of the completed baseline (see research tracks).
