# Acceptance Tests

A box is ticked only when the project log holds a result. All results are from December 2026, **before** the electrical maintenance. Repeat the list after power returns.

## Network
- [x] `mgmt01` to all nodes: Ansible reached all seven PCs, 17 Dec
- [x] `mgmt01` to the switch: port data read over SNMP, 18 Dec
- [x] `mgmt01` to the Internet: 18 Dec
- [x] Compute node cannot reach the campus gateway through `mgmt01`: `node01`, 22 Dec
- [ ] Compute nodes cannot reach the Internet: no separate result recorded
- [ ] Compute nodes cannot reach switch management: no result recorded

## Services
- [x] `verify.yml` on all seven PCs: 8 Dec
- [x] FreeIPA end-to-end account test: 9 Dec
- [x] Firewall zones active on `mgmt01`: 22 Dec
- [x] Netdata active on all six child nodes: 15 Dec
- [ ] Package mirror: no separate result recorded

## Slurm
- [x] All four compute nodes idle and registered: 17 Dec
- [x] Same `slurm.conf` on all seven PCs, by checksum: 17 Dec
- [x] Node weights respected: three single-node jobs went to `node01`, `node04`, `node01`, 16 Dec
- [x] GPU job in the `gpu` partition: 22 Dec
- [ ] One job across several nodes (`srun -N4 hostname`): no result recorded
- [ ] Open MPI across several nodes: not done
- [ ] Partition access limits: no result recorded

## Storage
- [x] A compute node writes job output to shared storage: portal jobs, 22 Dec
- [ ] Quota limit refuses extra data: no result recorded

## Job portal
- [x] Requests alternate between both login nodes: 22 Dec
- [x] Failover without a new sign-in: 22 Dec
- [x] Jobs run under the user's own account: 22 Dec
- [x] Administration page check: 22 Dec
- [ ] GPU job from the portal (v5.1): not confirmed

## Backup
- [x] Encrypted copy on two other PCs: 15 Dec
- [x] File restored from an archive: 15 Dec
- [ ] Full rebuild of `mgmt01`: not rehearsed

## Users
- [ ] A new user's first sign-in creates a home folder: failed on 22 Dec, fix not recorded
