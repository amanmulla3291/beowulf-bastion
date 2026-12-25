# Network and VLAN Design

One D-Link DGS-1250-52X (`sw-project`) carries two separate networks. The main campus switch upstream was not changed.

| VLAN | Name | Subnet | Purpose |
|---|---|---|---|
| 10 | HPC | 10.10.10.0/24 | All cluster traffic. No gateway and no Internet |
| 100 | STUDENT | 192.168.2.0/23 | Campus access and Internet, gateway 192.168.2.1 |
| 999 | PARKING | none | Unused ports, shut down |

## Switch ports
| Port | Connected to | Mode |
|---|---|---|
| 1 | `mgmt01` | Hybrid: VLAN 10 untagged, VLAN 100 tagged |
| 2 | `login01` | Hybrid, same as port 1 |
| 3 | `login02` | Hybrid, same as port 1 |
| 4–7 | `node01`–`node04` | Access, VLAN 10 |
| 8–10 | Reserved for `node05`–`node07` | Access, VLAN 10 |
| One further port | `gpu01` | Access, VLAN 10 |
| 48 | Uplink to the campus switch | Access, VLAN 100 |
| Others | Unused | VLAN 999, shut down |

The uplink carries only VLAN 100, so VLAN 10 cannot leave the switch.

## Addresses
| Machine | VLAN 10 (`eno1`) | VLAN 100 (`eno1.100`) |
|---|---|---|
| `mgmt01` | 10.10.10.1 | 192.168.2.30 |
| `login01` | 10.10.10.5 | Static address |
| `login02` | 10.10.10.6 | Static address |
| `node01`–`node04` | 10.10.10.11–.14 | None |
| `gpu01` | 10.10.10.21 | None |
| `sw-project` | 10.10.10.254 | None |

The job portal uses a virtual address, **192.168.2.40**. It sits on one login node at a time.

## Why one cable is enough
A tagged frame carries its VLAN number, so `mgmt01` and the login nodes reach both networks through one cable. The second network appears in Linux as the interface `eno1.100`.

## Names and time
FreeIPA on `mgmt01` answers DNS for `bastion.lan`. Compute nodes can resolve cluster names only. `mgmt01` is also the time source for every node.

## Isolation test
On 22 December 2026 a ping from `node01` to the campus gateway, sent through `mgmt01`, was refused with "Packet filtered".
