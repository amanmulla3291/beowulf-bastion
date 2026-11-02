# Slurm Workload Manager

Version: custom Slurm **23.11.4** build.

## Components
- **slurmctld** (Master): receives jobs, manages the queue, allocates resources, tracks node state
- **slurmd** (Workers): starts jobs, manages local execution, reports to the controller

Slurm weighs CPU, memory, node availability, partition configuration, policies, priority and requested time. Jobs without available resources stay pending.

## Partitions
| Partition | Nodes | Purpose |
|---|---|---|
| `compute` (default) | worker01-06 | General workloads |
| `master-dev` | master | Restricted development/testing for specified admin/dev groups |
| `gpu-compute` | none | Reserved, DOWN |

## Example job
```bash
#!/bin/bash
#SBATCH --job-name=test-job
#SBATCH --partition=compute
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --time=00:10:00

hostname
sleep 10
```

## Common commands
| Command | Purpose |
|---|---|
| `sbatch job.sh` | Submit a batch job |
| `sinfo` | Partitions and nodes |
| `squeue` | Queue |
| `scontrol show nodes` | Node detail |
| `scancel JOBID` | Cancel a job |

> Do not replace, rebuild or modify the existing custom Slurm configuration without project-lead approval.
