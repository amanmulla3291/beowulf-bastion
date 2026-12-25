# Slurm Workload Manager

Version **26.05.6**, from the EPEL repository.

| Part | Runs on | Port | Job |
|---|---|---|---|
| `slurmctld` | `mgmt01` | 6817 | Holds the queue and chooses nodes |
| `slurmdbd` | `mgmt01` | 6819 | Writes job history to MariaDB |
| `slurmd` | `node01-04`, `gpu01` | 6818 | Starts and watches jobs |

## Partitions
| Partition | Nodes | Use |
|---|---|---|
| `compute` (default) | `node01`–`node04` | CPU jobs |
| `gpu` | `gpu01` | GPU jobs, one at a time |

## Main settings
| Setting | Value | Reason |
|---|---|---|
| Resource selection | `select/cons_tres` | Jobs share a node by core, memory and GPU |
| Node weight | 100 on `node02` and `node03`, otherwise 1 | Worn disks are used last |
| Accounting | An association is required | Every job belongs to a known user and account |
| `ReturnToService` | 2 | A node returns by itself after a restart |
| Reboot | `RebootProgram` | Nodes restart through Slurm, so root SSH stays off |

The same `slurm.conf` is on every node. Checksums matched on all seven PCs on 17 December.

## Example job
```bash
#!/bin/bash
#SBATCH --job-name=hello
#SBATCH --partition=compute
#SBATCH --cpus-per-task=2
#SBATCH --mem=1G
#SBATCH --time=00:05:00
srun hostname
```

## Common commands
| Command | Purpose |
|---|---|
| `sbatch job.sh` | Submit a job |
| `sinfo` | Partitions and node states |
| `sinfo -R` | Why a node is out of service |
| `squeue` | Waiting and running jobs |
| `sacct` | Finished jobs and what they used |
| `scancel JOBID` | Cancel a job |

## Software modules
Software in `/opt/apps` is loaded with `module load`. GCC, Open MPI, GROMACS, Miniforge, PyTorch and TensorFlow are available. Use `module avail` for the exact names.
