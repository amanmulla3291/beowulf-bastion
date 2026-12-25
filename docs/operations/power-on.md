# Power-on Checklist

For the return from electrical maintenance, expected **Sunday, 27 December 2026**. Several past faults appeared only after a restart, so work in this order.

## Order
1. Switch
2. `mgmt01`, until its checks pass
3. `login01` and `login02`
4. `node01` to `node04`
5. `gpu01`

## Switch
- [ ] `show vlan` lists 10, 100 and 999. If not, restore the saved configuration before starting anything else.

## `mgmt01`
- [ ] `ip -br a`: `eno1` has 10.10.10.1 and `eno1.100` has 192.168.2.30
- [ ] `sudo firewall-cmd --get-active-zones`: `eno1` in `hpc`, `eno1.100` in `student`, `tailscale0` in `internal`
- [ ] `cat /proc/sys/net/ipv6/conf/lo/disable_ipv6` prints 0; otherwise the FreeIPA backup fails
- [ ] `tailscale serve status` shows nothing on port 443
- [ ] `sudo ipactl status`: every service RUNNING
- [ ] `systemctl is-active munge mariadb slurmdbd slurmctld nfs-server chronyd netdata`
- [ ] `sudo journalctl -k -b` has no new disk errors

## Login nodes
- [ ] `df -h /home /projects /opt/apps`
- [ ] `systemctl is-active beowulf-portal haproxy keepalived`
- [ ] 192.168.2.40 is on exactly one login node
- [ ] `sacct` answers. "No route to host" means the firewall rule for port 6819 on `mgmt01` is missing
- [ ] `https://192.168.2.40/` opens from the student network

## Compute and GPU nodes
- [ ] `sinfo`: `node01` to `node04` idle
- [ ] `sinfo -R` shows no reasons. If a clock is off, run `sudo chronyc makestep` on that node, then `sudo scontrol update nodename=NODE state=resume`
- [ ] `gpu01`: cable in, start the GPU node app, Slurm shows it idle
- [ ] `ansible-playbook verify.yml` passes

## The next morning
- [ ] Both nightly backups ran without a warning

When everything passes, update [Project status](../status.md) and the status note in the README.
