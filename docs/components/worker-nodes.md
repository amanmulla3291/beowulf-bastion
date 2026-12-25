# Compute Nodes

| Node | Address | Switch port | Slurm weight | State before the shutdown |
|---|---|---|---|---|
| `node01` | 10.10.10.11 | 4 | 1 | In service |
| `node02` | 10.10.10.12 | 5 | 100 | In service; worn disk |
| `node03` | 10.10.10.13 | 6 | 100 | In service; worn disk |
| `node04` | 10.10.10.14 | 7 | 1 | In service |
| `node05`–`node07` | .15–.17 reserved | 8–10 reserved | – | Designed, not installed |

Slurm fills the lowest weight first, so the nodes with worn disks get work last.

## Hardware
Intel i7-3770 (4 cores), 16 GB RAM and a 500 GB disk. The disks in `node02` and `node03` are confirmed hard disks. The disk type of the other compute nodes has not been confirmed.

## Disk layout
Main volumes: `/` 50 GiB, `/var` 20 GiB, `/tmp` 10 GiB and `/scratch` 200 GiB. Kickstart creates seven logical volumes, the same on every node.

`/scratch` is fast local space for a running job. It is not shared and not backed up.

## Installation over the network
1. The node boots from its network card (PXE) and asks for an address.
2. `mgmt01` answers only if the MAC address is in the node list.
3. The node fetches the AlmaLinux installer.
4. Kickstart sets the name, address, disks, accounts and SELinux.
5. The node reports "finished", so it is not installed twice.

The install services run only on VLAN 10 and only during an install window. They cannot disturb the campus network.

`node03` and `node04` got no answer at first, because their MAC addresses were typed wrongly in the list. An unknown machine is never wiped.

## Adding a node
Add a line to the node list, use a VLAN 10 switch port, boot from the network, then run the playbooks.
