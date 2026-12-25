# Monitoring

| Layer | What it shows | Same information by hand |
|---|---|---|
| Netdata | CPU, memory, disk and network on seven PCs | `top`, `free`, `iostat`, `ss` |
| SMART | Disk wear and bad sectors | `smartctl -a` |
| Slurm | Node state, and why a node is out of service | `sinfo -R` |
| Switch | Port status and traffic, read-only SNMP | `show interfaces status` |
| AEGIS | Nodes, queue and switch on a phone | Several SSH sessions |

## Netdata
Six child nodes (`login01-02`, `node01-04`) stream to a parent on `mgmt01`, port 19999. It was tried on `mgmt01` and `node01` on 10 December, then added to the rest. Compute nodes have no Internet, so it was installed from an offline package.

## Disk health
SMART readings from 17 December 2026:

| Disk | Reallocated sectors | Pending sectors | Reported uncorrectable |
|---|---|---|---|
| `node02` | 8,600 | 0 | – |
| `node03` | 536 | 8 | 1,828 |
| `mgmt01` | 35 | 36 | 11,701 |

`node02` reported 2 uncorrectable errors on 11 December. The reallocated and pending counts did not change between 11 and 17 December on any of the three disks.

*Reallocated* means the disk replaced a bad sector with a spare. *Pending* means a sector it could not read and has not yet replaced.

**What we did with this:** Slurm now uses `node02` and `node03` last, and `mgmt01` is copied to two other PCs every night. On 15 December the team decided to finish the project on the current disks.

## AEGIS
[AEGIS](https://github.com/amanmulla3291/AEGIS) is the project's own Android app. It talks over the Tailscale VPN to a small service on `mgmt01`, which reads Netdata, Slurm and the switch.

- Shows nodes, queue, job history, switch ports and alerts
- Can drain, resume, reboot and wake nodes, after a fingerprint or screen lock
- Reboots go through Slurm, so root SSH stays off
- Checks for alerts every 15 minutes

Its address on port 443 was turned off on 21 December, because it stopped FreeIPA's web server from starting. A new address is not recorded.

## Limits
- `mgmt01` watches itself, so nothing outside reports its failure.
- `gpu01` is not in Netdata.
- There are no email or SMS alerts.
