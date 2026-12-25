# Faults and Fixes

All of these happened while building and running the cluster, in November and December 2026.

| Symptom | Cause | Fix |
|---|---|---|
| Portal unreachable; the campus gateway answered on the cluster network | The switch had lost its VLAN settings, so both networks were joined | Restored the saved switch configuration |
| Slurm configuration broken after a playbook run | A template edit removed line breaks and joined all node lines | Restored the backup, corrected the template, compared checksums on all PCs |
| FreeIPA backup timed out after 90 seconds | IPv6 was off on `mgmt01`'s loopback address, and the backup tool uses `localhost` | Turned IPv6 on for loopback, permanently |
| restic backup failed every night | The service had no `HOME`, so it had no cache folder | Added the setting to the systemd service |
| FreeIPA down after a reboot | Tailscale Serve had taken port 443 first | Turned Tailscale Serve off on port 443 |
| `node01` drained by its health check | Its clock was 0.058 s slow | Stepped the clock and resumed the node |
| `node03` and `node04` did not install | MAC addresses typed wrongly in the node list | Corrected the list |
| GPU laptop lost contact with `mgmt01` | A Tailscale route was preferred over the cable | Turn off accepted routes in Tailscale on the laptop; the GPU node app now checks for this |

**Still open:** the setting that turned IPv6 off on `mgmt01` was never found. A permanent override is in place, and the [power-on checklist](power-on.md) checks it after every restart.
