# Architecture Overview

```mermaid
flowchart TB
    S["Student network<br/>192.168.2.0/23"]
    R["Remote access<br/>Tailscale VPN"]
    subgraph L["Login nodes, shared address 192.168.2.40"]
        L1["login01<br/>10.10.10.5"]
        L2["login02<br/>10.10.10.6"]
    end
    subgraph H["VLAN 10: 10.10.10.0/24, no Internet gateway"]
        M["mgmt01, 10.10.10.1<br/>Slurm, FreeIPA, DNS, NFS,<br/>MariaDB, Netdata, mirror"]
        C["node01 to node04<br/>10.10.10.11 to .14<br/>partition: compute"]
        G["gpu01, 10.10.10.21<br/>RTX 5050<br/>partition: gpu"]
    end
    S -->|SSH, HTTPS| L
    R -->|VPN| M
    L -->|jobs, accounts, files| M
    M -->|jobs, shared folders| C
    M -->|jobs, shared folders| G
```

`mgmt01`, `login01` and `login02` are on both networks. Compute nodes have no address on the student network.

## Machines
| Machine | Cluster address | Role |
|---|---|---|
| `mgmt01` | 10.10.10.1 | Scheduler, accounts, DNS, storage, databases, mirror, monitoring |
| `login01` | 10.10.10.5 | SSH and job portal |
| `login02` | 10.10.10.6 | SSH and job portal |
| `node01`–`node04` | 10.10.10.11–.14 | CPU jobs |
| `gpu01` | 10.10.10.21 | GPU jobs |
| `sw-project` | 10.10.10.254 | D-Link DGS-1250-52X |

The design allows seven compute nodes. Addresses .15 to .17 and switch ports 8 to 10 are reserved for the other three.

## Service placement
| Service | Host |
|---|---|
| `slurmctld`, `slurmdbd`, MariaDB | `mgmt01` |
| `slurmd` | `node01`–`node04`, `gpu01` |
| `munged` | Every node |
| FreeIPA server and DNS | `mgmt01` |
| SSSD (FreeIPA client) | Every node |
| NFS server | `mgmt01` |
| NFS clients | Login, compute and GPU nodes |
| Time (chrony) and central logs (rsyslog) | `mgmt01` serves all seven PCs |
| AlmaLinux package mirror | `mgmt01` |
| Job portal, HAProxy, keepalived | `login01`, `login02` |
| Netdata parent | `mgmt01` |
| Netdata children | `login01-02`, `node01-04` |
| Tailscale, AEGIS gateway | `mgmt01` |

## What survives a failure
| What fails | What happens |
|---|---|
| Portal program on one login node | HAProxy sends requests to the other |
| HAProxy or a whole login node | keepalived moves 192.168.2.40 to the other; users stay signed in |
| One compute node | Slurm places new jobs elsewhere; a job on that node may need a re-run |
| `mgmt01` | Nothing takes over. Sign-in, storage and scheduling stop |
