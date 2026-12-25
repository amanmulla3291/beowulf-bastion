# Local Package Mirror

Compute nodes have no Internet, so they install packages from an AlmaLinux mirror on `mgmt01`.

| | |
|---|---|
| Location | `/srv/mirror`, 60 GiB volume |
| Update | `bastion-reposync` timer, nightly at about 03:00 |
| Served over | HTTP, cluster network only |

Ansible points every node's repository file at the mirror. By hand, the same work is `dnf reposync` on `mgmt01`, a web server, and one repository file on each PC.
