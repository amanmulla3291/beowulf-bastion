# Backup and Recovery

Everything unique is on `mgmt01`, so that is the machine that gets backed up. Compute nodes can be reinstalled.

| Time | Tool | Destination | Use |
|---|---|---|---|
| About 02:30 | restic | `/backup`, a volume on `mgmt01`'s own disk | Quick recovery of a deleted file |
| About 03:30 | BorgBackup, encrypted | Two Ubuntu PCs on the student network | Survives the loss of `mgmt01` |

Both are systemd timers: `bastion-backup` and `bastion-borg`.

## What Borg saves
- FreeIPA data and dumps of the MariaDB databases
- `/etc`, `/home`, `/opt/apps` and `/srv/projects`

The first full backup, on 15 December, stored 7.85 GB as 5.39 GB.

## Tested
| Test | Result |
|---|---|
| List an archive and extract a file, 15 Dec | Passed |
| Two manual Borg runs to both PCs after the IPv6 fix, 17 Dec | Passed, no warnings |
| restic snapshot and repository check, 17 Dec | Passed |
| Full rebuild of `mgmt01` | **Not rehearsed**, so no recovery time is claimed |

## Checking the backups
```bash
systemctl list-timers 'bastion-*'
journalctl -u bastion-backup -u bastion-borg --since yesterday
```

## Known gaps
- The two backup PCs get their addresses by DHCP. If an address changes, the backup fails.
- The Borg keys and passphrase must be kept somewhere other than `mgmt01`.

## Switch configuration
The switch has lost its configuration more than once. The saved copy is restored by pasting it at the console. That copy is kept outside this repository.
