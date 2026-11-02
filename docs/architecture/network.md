# Network & VLAN Design

The D-Link DGS-1250-52X separates traffic classes into VLANs. Firewall rules and switch configuration then decide which paths are permitted.

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | HPC | 10.10.0.0/24 | Master-worker, Slurm, Munge, NFS, internal cluster operations |
| 20 | Management | 10.10.20.0/28 | Switch administration, admin laptop, controlled management access |
| 100 | Student | 192.168.2.0/24 | Existing student network; upstream via Azlea switch |
| 999 | Parking | n/a | Isolated VLAN for unused ports (ports also administratively disabled) |

## Addressing
**VLAN 10:** Master `10.10.0.1`; workers `10.10.0.11-10.10.0.16`; `gpu01` `10.10.0.101` (submission-only client); `worker07-20` reserved.

**VLAN 20:** Master `10.10.20.1`, D-Link switch `10.10.20.2`, maintenance laptop `10.10.20.3`. The Master is the management-side gateway for the switch.

**VLAN 100:** Master `192.168.2.30`, upstream gateway `192.168.2.1`.

Workers have **no default gateway** by design, isolating the compute network from direct Internet access.

## Port roles
- Port 1: uplink to Azlea switch
- Port 2: trunk to Master
- Worker ports: VLAN 10
- Management ports: VLAN 20
- Unused ports: VLAN 999 and disabled

## Intended security model
- Workers talk to the Master over the HPC network
- Admin access uses the management network
- Student connectivity stays separate
- Workers have no direct Internet access
- Unused switch ports remain disabled
