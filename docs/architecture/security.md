# Security and Firewall

Protection comes in layers: the switch separates the networks, host firewalls limit what crosses them, FreeIPA decides who may enter, and Slurm runs each job as its owner.

## Firewall zones on `mgmt01`
| Zone | Interface | Policy |
|---|---|---|
| `hpc` | `eno1` | Cluster services for VLAN 10 |
| `student` (default) | `eno1.100` | New connections from the student side are dropped |
| `internal` | `tailscale0` | Remote administration and access to the portal |

Login nodes accept only SSH and web traffic from the student network. The switch accepts SSH only from `mgmt01`.

IP forwarding is on at `mgmt01` for one purpose: remote VPN users reach the portal through it. The firewall policy allows VPN to student network only, so compute nodes gain no path out.

## Identity and access
- One FreeIPA account per person. Disabling it applies on every node.
- Host-based access rules (HBAC) decide who may use which service on which machine.
- `PermitRootLogin no` on every node.
- An encrypted emergency file exists for the FreeIPA administrator account.

## Job portal
- Jobs run as the signed-in user, not as a service account.
- One root-owned helper switches to that user. It refuses root and system accounts, symbolic links, and folders outside that user's area.
- The browser holds a random token in a cookie that scripts cannot read. The database stores only its SHA-256 hash.
- Five failed sign-ins lock a user name for five minutes. Twenty from one address lock that address.
- The database port is open only to the two login nodes.

## Trust limits
- Munge and NFS trust the machines that take part. Administrator access on any node is therefore equal to access to the cluster.
- This applies to `gpu01`, whose owner is its administrator. Only laptops with trusted owners may join, and the Munge key is replaced when a laptop leaves for good.
