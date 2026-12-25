# Automation (Summary Only)

Two tools build the cluster: a PXE kit installs compute nodes, and an Ansible bundle configures every PC. **The scripts are not published in this repository**; they will be disclosed later.

| Playbook | Purpose |
|---|---|
| `site.yml` | Time, logs, storage, quotas, package mirror, Munge, Slurm, firewall, backup |
| `iam.yml` | FreeIPA server, enrolment of every PC, test accounts |
| `verify.yml` | Tests the services |

## What it replaces
| Area | The same work by hand |
|---|---|
| Time and logs | Edit chrony and rsyslog on seven PCs |
| Storage | Edit exports and fstab, set limits with `xfs_quota` |
| Packages | `dnf reposync`, then a repository file on each PC |
| Scheduler | Copy one key and one `slurm.conf` to every PC |
| Accounts | `ipa-server-install`, then `ipa-client-install` on each PC |

## Evidence
On 17 December 2026 the full `site.yml` ran against all seven PCs with **0 failed tasks**. The only changes were firewall zone settings.

## Not yet in Ansible
Some firewall and routing settings for the portal and remote access were added by hand. A later `site.yml` run may remove them, so check the portal and remote access after each run.
