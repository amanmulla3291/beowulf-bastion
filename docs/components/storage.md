# Shared Storage (NFS) & Quotas

## Layout
Uses the Master's existing `/home` logical volume (150 GB; about 99 GB free at planning time). No free LVM extents exist for a new LV, so directories and bind mounts are used.

```
/home/cluster-data/
  ├── home/    -> bind-mounted at /cluster/home
  └── shared/  -> bind-mounted at /cluster/shared
```

## Exports
| Path | Option |
|---|---|
| `/cluster/home` | `no_root_squash` (restrict to trusted HPC network) |
| `/cluster/shared` | `root_squash` |

## Quotas
Target 12-15 users. XFS project quotas: **soft 5 GB / hard 10 GB**. Enforcement must be validated with real test users and project mappings before being called operational.

## Data flow
User writes program in shared home, Slurm schedules it on a worker, the worker reads via NFS, output is written to the shared directory, and the user reads it from the Master without manual copying.
