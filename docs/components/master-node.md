# Master Node

Central coordination point of the cluster.

| Responsibility | Detail |
|---|---|
| Slurm controller | Runs `slurmctld`: scheduling and allocation |
| Munge | Runs `munged` for Slurm authentication |
| NFS server | Exports `/cluster/home` and `/cluster/shared` |
| Network | HPC (VLAN 10), management (VLAN 20), student (VLAN 100) interfaces |
| Firewall | firewalld custom zones |
| Package mirror | Apache HTTP on port 8080 |
| Administration | User management, backups, quotas, status reporting |
| Remote admin | Tailscale |

Users enter the cluster through the Master via the approved SSH path.
