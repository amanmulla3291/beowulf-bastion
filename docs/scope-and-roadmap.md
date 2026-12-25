# Scope, Limits and Roadmap

## In scope and in service
| Component | Position |
|---|---|
| AlmaLinux 10 on seven PCs | In service |
| Three VLANs on one project switch | In service |
| PXE and Kickstart installs | Used for `node01`–`node04` |
| Ansible configuration | In service (scripts private) |
| Slurm 26.05.6 with accounting | In service |
| FreeIPA | In service |
| NFS with XFS quotas | In service |
| Job portal v5, two nodes | In service |
| Netdata, SMART and AEGIS | In service; AEGIS address to be confirmed |
| restic and BorgBackup | In service |
| GPU partition with `gpu01` | In service |

"In service" means before the electrical maintenance shutdown recorded on 25 December.

## Known limits
| Limit | What it means | Next step |
|---|---|---|
| One management node | If `mgmt01` stops, sign-in, storage and scheduling stop | Second management node with replicas |
| Worn disks | `node02`, `node03` and `mgmt01` have bad sectors | Replace `mgmt01`'s disk first |
| One switch and one uplink | Either one can stop access | Keep the saved configuration at hand |
| Settings outside Ansible | A playbook run could remove some portal and remote access rules | Move them into Ansible |
| One network link per node | Jobs, storage and logs share it | Measure under load first |
| Recovery not rehearsed | No recovery time can be promised | Rebuild `mgmt01` from backup as a test |

This is a working lab cluster, not a production service.

## Roadmap
1. Bring the cluster back and pass the [power-on checklist](operations/power-on.md)
2. Confirm portal v5.1 on both login nodes
3. Run and publish the Open MPI test across several nodes
4. Publish the CPU benchmark figures from 9 December
5. Add quality-of-service limits in Slurm
6. Replace the worn disks, starting with `mgmt01`
7. Add a second management node
8. Add `node05`–`node07` and `gpu02`
