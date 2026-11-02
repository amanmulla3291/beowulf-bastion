# User Workflow

1. **Connect** to the Master via the approved SSH path.
2. **Prepare** the program and inputs in shared home or a project directory.
3. **Submit**: `sbatch simulation.sh`
4. **Slurm receives** the request and evaluates resources.
5. **Allocation**: a suitable worker is chosen, or the job stays pending.
6. **Authentication**: Slurm components authenticate via Munge.
7. **Data access**: the worker reads files via NFS.
8. **Execution** on the worker's local CPU and memory.
9. **Completion**: status is reported via Slurm; outputs are in shared storage.
10. **Retrieval**: the user reads results from the Master.
