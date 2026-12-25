# Build Timeline

All dates are 2026.

| Date | Milestone |
|---|---|
| 16 Nov | Project starts with two switches and a hardware list |
| 28 Nov | Design settled: one management node, two login nodes, up to seven compute nodes |
| 29 Nov | `mgmt01` installed |
| 30 Nov | Switch configured with VLANs 10, 100 and 999; `node01`–`node04` installed over the network |
| 1 Dec | `login01` and `login02` installed |
| 8 Dec | `site.yml` run; `verify.yml` passes on all seven PCs |
| 9 Dec | FreeIPA deployed and tested; CPU benchmarks run |
| 10 Dec | Netdata tried on `mgmt01` and `node01` |
| 15 Dec | Netdata on all seven PCs; first off-machine backup and file restore |
| 17 Dec | Full `site.yml` run with 0 failed tasks; backup faults fixed; job portal v4 installed |
| 18 Dec | AEGIS app connected to live cluster data |
| 22 Dec | Job portal v5 live on both login nodes; `gpu01` runs its first job |
| 23 Dec | Environment modules available |
| 25 Dec | Cluster recorded as down for electrical maintenance |
| 27 Dec | Expected power-on (estimate) |
