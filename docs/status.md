# Project Status

**Cluster power: OFF** for electrical maintenance. Expected back: **Sunday, 27 December 2026** (estimate).

The table shows the last recorded state, up to 23 December 2026. Nothing has been rechecked since the shutdown. After power returns, work through the [power-on checklist](operations/power-on.md) and update this page.

| Area | State before shutdown | Evidence |
|---|---|---|
| Switch and VLANs | In service | VLANs 10, 100 and 999 restored and saved |
| `mgmt01`, `login01-02`, `node01-04` | In service | Full Ansible run, 0 failed tasks, 17 Dec |
| Slurm | In service | Jobs ran on compute nodes, 16 and 22 Dec |
| `gpu01` | In service | GPU job completed, 22 Dec |
| NFS and quotas | In service | `verify.yml` passed on all seven PCs, 8 Dec |
| FreeIPA | In service | End-to-end account test passed, 9 Dec |
| Job portal v5 | In service on both login nodes | Failover test passed, 22 Dec |
| Netdata | In service on all seven PCs | All six child nodes confirmed, 15 Dec |
| Backup | In service | Both backup tools ran cleanly after fixes, 17 Dec |
| Environment modules | In service | GCC, Open MPI, GROMACS, Miniforge, PyTorch and TensorFlow listed, 23 Dec |

## Open items
| Item | State |
|---|---|
| Job portal v5.1 (GPU jobs, notebooks, job arrays) | Delivered; installation not confirmed |
| Open MPI across several nodes | Installed; multi-node test not done |
| Slurm quality-of-service limits | Not done |
| First sign-in of new FreeIPA users | One new account got no home folder on 22 Dec; fix not recorded |
| AEGIS connection | Turned off on port 443 on 21 Dec; new address not recorded |
| CPU benchmarks | Run on 9 Dec; figures not yet added to this repository |
| Full rebuild of `mgmt01` from backup | Not rehearsed |
| `node05`–`node07` | Designed, not installed |

Known weaknesses are listed in [Scope, limits and roadmap](scope-and-roadmap.md).
