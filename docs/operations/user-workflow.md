# Running a Job

Every user needs a FreeIPA account from an administrator. The first password must be changed at the first sign-in.

## From a browser
1. On the student network, open `https://192.168.2.40/` and sign in.
2. Choose a language, then paste, upload or pick a program.
3. Choose a size and submit.
4. Watch the log, then read or download the results. The page can be refreshed or closed while the job runs.

## Over SSH
1. Connect to a login node.
2. Save the program in your home folder or under `/projects`. Every node sees the same files.
3. Load software if needed: `module avail`, then `module load NAME`.
4. Submit with `sbatch job.sh`. A sample script is in [Slurm](../components/slurm.md#example-job).
5. Follow it with `squeue`, and read the output file when it ends.

For the GPU, add `-p gpu --gres=gpu:1`.

## What happens in between
1. Munge proves that the request is genuine.
2. Slurm finds a node with enough free cores and memory, or keeps the job waiting.
3. The node reads the program over NFS and runs it as you.
4. Output goes back to the same folder.
5. Slurm records the time and memory used. See it with `sacct`.

## Good habits
- Ask for the cores, memory and time you need. Smaller requests start sooner.
- Use `/scratch` for heavy temporary data, and copy results back before the job ends. It is not backed up.
- Do not run heavy programs on the login nodes.
