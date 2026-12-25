# Login Nodes (`login01`, `login02`)

These are the only machines users connect to. Both offer the same services, so either can fail.

| Service | Detail |
|---|---|
| SSH | FreeIPA sign-in; home folder comes from NFS |
| Slurm client | `sbatch`, `srun`, `squeue`, `sacct` |
| Job portal | FastAPI service on port 8501, reached through HAProxy |
| HAProxy | HTTPS on port 443, shares requests between both portals |
| keepalived | Holds the virtual address 192.168.2.40 on one node at a time |

Main volumes: `/` 40 GiB, `/tmp` 20 GiB, `/scratch` 150 GiB. The local scratch space is for building code.

Both were installed by hand from a USB stick, as was `mgmt01`.
