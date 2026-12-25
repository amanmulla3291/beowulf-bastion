# Shared Storage and Quotas

`mgmt01` shares three folders over NFS, to 10.10.10.0/24 only. A program saved on a login node is already there when the job starts.

| Folder on the nodes | Folder on `mgmt01` | Size | Use |
|---|---|---|---|
| `/home` | `/home` | 140 GiB | Personal files, with a limit per user |
| `/projects` | `/srv/projects` | 100 GiB | Shared work and portal jobs, with a limit per project |
| `/opt/apps` | `/opt/apps` | 20 GiB | Software, loaded with `module load` |

Each compute node also has `/scratch`: 200 GiB of local space, not shared and not backed up.

## Mount options
Nodes mount with `rw,hard,nosuid`. With `hard`, a program waits if `mgmt01` stops answering and continues when it returns, instead of writing damaged files.

## Quotas
The volumes use XFS. User quotas are on for `/home` and project quotas for `/srv/projects`, so one user cannot fill the disk for everyone. To see the current limits on `mgmt01`:

```bash
sudo xfs_quota -x -c 'report -h' /home
sudo xfs_quota -x -c 'report -p -h' /srv/projects
```

## Why NFS
Lustre and BeeGFS spread data over several storage servers. This cluster has one. NFS fits that size and is simple to recover. The cost is that `mgmt01` is both the bottleneck and a single point of failure.
