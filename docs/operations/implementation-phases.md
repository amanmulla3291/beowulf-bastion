# Implementation Phases

## Phase 0: Pre-change backup
Capture network, firewall, Slurm/Munge, storage and NAT state; download the switch config; prepare rollback.

## Phase 1: Switch configuration
Create VLANs 10/20/100/999; configure Azlea uplink and Master trunk; assign worker and management ports; disable unused ports; set switch management address; save and download the config.

## Phase 2: Master configuration
VLAN interfaces and static addressing; firewall zones; Munge; Slurm controller; shared storage; XFS quotas; package mirror; review legacy forwarding/NAT; verify Tailscale.

## Phase 3: Worker installation
Manual USB install; hostnames; static HPC IPs; SSH; packages; Munge key; Slurm build; NFS mounts; firewall; verify isolation. The first worker is the validation pilot.

## Phase 4: Acceptance testing
Network isolation, services, Slurm jobs, storage/quotas, full regression, rollback validation, final documentation.
