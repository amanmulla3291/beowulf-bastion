# Decision Log

| # | Date (2026) | Decision | Reason |
|---|---|---|---|
| 1 | Nov | A separate project switch; the campus switch is not changed | Cluster work cannot disturb the campus |
| 2 | 28 Nov | One management node, two login nodes, separate compute nodes | Users never touch the machine that holds everything |
| 3 | Nov | VLANs over one cable instead of a second network card | Same separation, no extra hardware |
| 4 | Nov | Compute nodes have no gateway | No path to or from the Internet |
| 5 | Nov | PXE and Kickstart for compute nodes | Identical installs, no USB sticks |
| 6 | Nov | AlmaLinux 10, `x86_64_v2` build | The i7-3770 has no AVX2 |
| 7 | 30 Nov | Ansible for configuration | Repeatable, and changes only what differs |
| 8 | Dec | FreeIPA instead of copying account files | One account, one place to disable it |
| 9 | Dec | Netdata instead of Prometheus and Grafana | Useful charts for seven PCs with one package |
| 10 | – | NFS instead of Lustre or BeeGFS | There is one storage server |
| 11 | 15 Dec | Keep the worn disks, use those nodes last | Finish before the deadline; `mgmt01` is backed up nightly |
| 12 | 15 Dec | Add BorgBackup to two other PCs | The first backup shared a disk with the original |
| 13 | 15 Dec | Stay at four compute nodes | Team decision; the design keeps room for `node05`–`node07` |
| 14 | 18 Dec | Reboot nodes through Slurm | Root SSH can stay off |
| 15 | 21 Dec | Rewrite the portal in FastAPI, running jobs as the user | Sessions survive refresh; users cannot read each other's files |
| 16 | 22 Dec | GPU laptops join as nodes in their own partition | GPU jobs use the same scheduler, accounts and storage |
| 17 | – | Automation scripts stay private | To be disclosed later |

## Replaced from the early plan
The first version of this repository described manual USB installs, six workers, a management VLAN (20), a custom Slurm 23.11.4 build and file-copied accounts. None of these describe the cluster as built.
