# Changelog

## 2026-12-26
- Replaced the sample documentation with the cluster as built: `mgmt01`, `login01-02`, `node01-04` and `gpu01`.
- Corrected addresses, VLANs, Slurm version, storage layout and service placement.
- Added pages for login nodes, GPU node, identity, job portal, monitoring, faults and power-on.
- Renamed `master-node.md` to `management-node.md`.
- Recorded dated test results. Tests without a recorded result are left open.
- Recorded the electrical maintenance shutdown, with the cluster expected back on 27 December 2026.
- `.gitignore` and the pre-commit hook now also block the Ansible bundle and the PXE node list and settings.

## Initial version
- Sample documentation set created from an early build plan.
