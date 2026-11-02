# Decision Log

| # | Decision | Rationale |
|---|---|---|
| 1 | Manual USB worker installs, no PXE | Simpler initial deployment |
| 2 | Bind mounts under `/home` instead of a new LV | No free LVM extents |
| 3 | Munge key distributed by SCP, not NFS | Differing NFS root-access policies |
| 4 | Workers have no default gateway | Isolate compute network from the Internet |
| 5 | `no_root_squash` on home, `root_squash` on shared | Per the build plan; home export restricted to HPC network |
| 6 | Scripts kept private | To be disclosed later |
