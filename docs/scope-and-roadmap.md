# Scope, Boundaries & Roadmap

| Component | Position |
|---|---|
| AlmaLinux 10 | Deployed OS |
| Master + 6 workers | Initial architecture |
| D-Link DGS-1250-52X | VLAN/network extension |
| Slurm 23.11.4 | Workload management |
| Munge | Slurm authentication |
| NFS + XFS project quotas | Shared storage and limits |
| Apache HTTP | Local mirror |
| firewalld | Host firewall |
| Tailscale | Master remote admin |
| Bash scripts | Operations (private) |
| gpu01 | Submission-only WSL2 client |
| worker07-20 | Reserved |

**Not baseline features:** Prometheus/Grafana, FreeIPA, ZBCTL. They must not be presented as operational without a separately approved implementation and validation plan.

## Roadmap (from the R&D tracks)
1. Centralised authentication (FreeIPA/LDAP/Kerberos, MFA, RBAC)
2. Monitoring and telemetry (Prometheus, Grafana, Slurm metrics, alerting)
3. Slurm scheduling optimisation (fair-share, QoS, accounting, cgroups)
4. Storage and performance (NFSv4 tuning, benchmarks, backup, BeeGFS/Lustre comparison)
5. GPU compute integration and worker07-20 expansion
