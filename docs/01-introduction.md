# 1. Introduction

Beowulf Bastion is a centrally managed HPC cluster that combines multiple physical computers into one computing environment where resources can be shared, managed and allocated to different users.

Instead of running workloads independently on single machines, computers are connected through a dedicated network and coordinated by a central **Master Node**. Machines that contribute compute resources are **Worker Nodes**. A user connects, prepares a program, submits a job, and the workload manager (Slurm) allocates resources.

## Design goals
- Centralised cluster administration
- Distributed computational resources
- Controlled network communication
- Centralised shared storage
- Multi-user job scheduling
- Secure communication between cluster services
- Resource allocation and utilisation
- Automated administration and validation
- Configuration backup and recovery

## Major components
| Component | Role |
|---|---|
| Management infrastructure | Master node: Slurm controller, Munge, NFS, firewall, mirror, admin tooling |
| Compute infrastructure | Six workers providing CPU, RAM and local storage |
| Network infrastructure | D-Link switch + VLANs separating HPC, management, student and unused traffic |
