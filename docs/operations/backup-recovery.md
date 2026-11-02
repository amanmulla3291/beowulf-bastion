# Backup, Recovery & Rollback

Changes to network, Slurm, firewall or storage can interrupt the whole cluster, so each change phase starts with a pre-change backup.

## Pre-change capture
Network interfaces, routing tables, NetworkManager config, firewall config, Slurm config, Munge config, storage info, mounts, SELinux state, existing NAT/forwarding rules, running services.

The D-Link switch configuration is downloaded separately via its web interface.

## Rollback
A documented network rollback procedure removes the VLAN connections and restores the original configuration according to recorded assumptions.

## Practice
- Do connectivity-sensitive changes from the physical console or a separately verified remote path.
- Stage changes; validate on one worker first.
- Raw backups and switch exports are stored **outside** this repo.
