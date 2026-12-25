# Management Node (`mgmt01`)

`mgmt01` holds everything unique in the cluster. The other nodes can be reinstalled from it.

| Responsibility | Detail |
|---|---|
| Scheduling | `slurmctld`, `slurmdbd`, MariaDB 10.11 |
| Identity | FreeIPA server for realm `BASTION.LAN`, with DNS |
| Storage | NFS exports of `/home`, `/srv/projects` and `/opt/apps` |
| Packages | Local AlmaLinux mirror |
| Time and logs | chrony time source, rsyslog receiver |
| Monitoring | Netdata parent, AEGIS gateway |
| Remote access | Tailscale |
| Installation | PXE server, running only during an install window |

Users do not sign in here. They use the [login nodes](login-nodes.md).

## Disk layout
| Mount point | Size |
|---|---|
| `/` | 40 GiB |
| `/home` | 140 GiB |
| `/srv/projects` | 100 GiB |
| `/srv/mirror` | 60 GiB |
| `/backup` | 30 GiB |
| `/opt/apps` | 20 GiB |
| `/var/lib/mysql` | 10 GiB |

Main volumes only. They are LVM volumes, so a full `/home` cannot stop the database or the operating system.

## Main risk
`mgmt01` is a single point of failure, and its one disk has bad sectors (see [Monitoring](monitoring.md#disk-health)). It is [copied to two other PCs every night](../operations/backup-recovery.md).
