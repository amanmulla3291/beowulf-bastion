# Track 3: Slurm Workload Management & Scheduling Optimisation

**Problem:** How should resources be allocated fairly and efficiently across users and jobs, and how can administrators understand execution, usage and failures?

**Research:** architecture; sbatch/srun/salloc; job lifecycle; partitions and limits; CPU/memory allocation; priorities and fair-share; QoS; accounting with sacct; cgroups; failure analysis and exit codes; utilisation; monitoring integration.

**Practical work:** disposable test environment or approved test partition; multi-user job-state capture; CPU/memory request behaviour; compare at least two scheduling approaches; accounting analysis; sample scripts and test report.

**Constraint:** do not replace, rebuild or modify the existing custom Slurm configuration without explicit approval.

## Outcome on the cluster
The cluster runs Slurm 26.05.6 from EPEL, so the constraint above about a custom build no longer applies. Accounting, required associations, node weights, cgroup device limits and a GPU partition are in service. See [Slurm](../components/slurm.md).

**Not done or not recorded:** quality-of-service limits, a comparison of two scheduling approaches, a multi-node MPI test.
