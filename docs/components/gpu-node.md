# GPU Node (`gpu01`)

`gpu01` is a Windows 11 laptop. AlmaLinux 10 runs inside it through WSL2 and joins Slurm like any other node.

| | |
|---|---|
| Address | 10.10.10.21, by cable on VLAN 10 |
| GPU | NVIDIA RTX 5050, 8 GB |
| Slurm resources | 16 CPUs, 6,581 MB memory, 1 GPU |
| Partition | `gpu`, one GPU job at a time |
| In service since | 22 December 2026 |

## Measured
One run on 22 December, multiplying two 4000 × 4000 matrices with PyTorch 2.11 and CUDA 12.8:

| Device | Time |
|---|---|
| Laptop CPU | 0.956 s |
| RTX 5050 | 0.018 s (about 53 times faster) |

## Submitting a GPU job
```bash
sbatch -p gpu --gres=gpu:1 job.sh
```
PyTorch is ready in `/opt/gpu-venv/bin/python` on the node.

## Joining and leaving
A small console app on the laptop checks the cable, clock, GPU, shared folders and Munge, then connects the node. Before the laptop is unplugged, the app drains it in Slurm and waits for running jobs to end.

## Limits
- A job in the `gpu` partition can start without asking for the GPU, and then uses only the CPU.
- `gpu01` is not covered by Netdata.
- The laptop is a trusted node. See [Security](../architecture/security.md#trust-limits).
- A second laptop (`gpu02`, 10.10.10.22) is planned and has not joined.
