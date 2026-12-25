# Diagrams

The architecture diagram is in [docs/architecture/overview.md](../docs/architecture/overview.md). GitHub renders the Mermaid source directly.

## One job through the system

```mermaid
sequenceDiagram
    actor U as User
    participant P as Portal (login01 or login02)
    participant M as mgmt01
    participant N as Compute node
    U->>P: Sign in, submit program (HTTPS)
    P->>M: Check password (FreeIPA)
    P->>M: Write job folder (NFS), sbatch as the user
    M->>N: Slurm starts the job
    N->>M: Read program, write output (NFS)
    N->>M: Report completion and usage
    P->>U: Show log and results
```

## Network installation

```mermaid
sequenceDiagram
    participant N as New node
    participant M as mgmt01 (install window only)
    N->>M: PXE boot, DHCP request
    M->>N: Answer only if the MAC address is listed
    N->>M: Fetch installer (TFTP, HTTP)
    N->>N: Kickstart sets name, address, disks, accounts
    N->>M: Report "finished"
```
