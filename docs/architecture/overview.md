# Architecture Overview

```
          EXISTING AZLEA SWITCH (192.168.2.1)
                      |  Port 1 - uplink
              +------------------+
              |  D-LINK DGS-1250 |
              |  VLAN 10  HPC    |
              |  VLAN 20  MGMT   |
              |  VLAN 100 STUDENT|
              |  VLAN 999 PARKING|
              +--------+---------+
                       | Port 2 - trunk
                 +-----------+
                 |  MASTER   |  AlmaLinux 10
                 |  Slurm / Munge / NFS / firewalld / mirror
                 +-----+-----+
                       | VLAN 10
        +------+------+------+------+------+
      worker01 ... worker06   (10.10.0.11 - .16)

   VLAN 20: Management laptop 10.10.20.3
```

The diagram is the logical design. Actual cabling follows the final port-assignment table.

## Three infrastructure layers
1. **Management**: the Master node coordinates everything.
2. **Compute**: six workers execute jobs.
3. **Network**: the D-Link switch extends the existing network and provides VLAN separation; the existing Azlea switch remains the unmodified upstream device.

## Service placement
| Service | Host |
|---|---|
| `slurmctld` | Master |
| `slurmd` | Workers |
| `munged` | Master + Workers |
| NFS server | Master |
| NFS clients | Workers |
| firewalld | Master + Workers |
| Package mirror (Apache, :8080) | Master |
| Tailscale (remote admin) | Master |
