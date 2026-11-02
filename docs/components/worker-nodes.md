# Worker Nodes

| Node | Hostname | HPC IP |
|---|---|---|
| 1 | worker01 | 10.10.0.11 |
| 2 | worker02 | 10.10.0.12 |
| 3 | worker03 | 10.10.0.13 |
| 4 | worker04 | 10.10.0.14 |
| 5 | worker05 | 10.10.0.15 |
| 6 | worker06 | 10.10.0.16 |

The initial Slurm configuration assumes **8 CPUs and 15,000 MB RAM per worker**. These are configuration values and must be checked against actual hardware before production use.

## Installation
Manual USB install of AlmaLinux 10; PXE is not part of the initial deployment. Validate on the first worker before replicating.

## Each worker receives
Unique hostname, static HPC IP, required packages, Munge config, Slurm binaries/config, NFS client config, firewall restrictions.

## Responsibilities
Communicate with the Master, authenticate via Munge, receive job instructions, allocate local CPU/memory, run workloads, access shared data over NFS, report status. Workers are not administrative servers.

## Future
`worker07-20` are reserved. `gpu01` (10.10.0.101) is a Windows WSL2 submission-only client; the `gpu-compute` partition is DOWN for future use.
