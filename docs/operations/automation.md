# Automation (Summary Only)

The cluster is administered with Bash-based tooling kept in a private location on the Master. **The scripts are not published in this repository**; they will be disclosed later.

Capabilities covered by the private tooling (descriptive only):
- Cluster status overview
- HPC user creation with group and quota assignment
- Account synchronisation to workers (file-based, not a centralised identity service)
- Worker post-install configuration
- Pre-change snapshots and configuration backup
- Quota reporting
- Network rollback

All tooling must be validated against actual machine state before execution.
