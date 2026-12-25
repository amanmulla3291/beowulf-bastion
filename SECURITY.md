# Security Policy

## Never commit
- Munge keys, SSH private keys, certificates, tokens, passwords
- Raw switch configuration exports and pre-change snapshots (they expose topology, accounts and rules)
- Private automation (`bastion-ansible/`, `bastion-scripts/`), the PXE node list and its settings
- Real user lists or account data
- SNMP community names, VPN host names and app gateway tokens

## Publishing considerations
This repository describes internal network layout, address plans and firewall/NFS policy. Even though the addresses are private-range, consider keeping the repo **private** until it has been reviewed for what it reveals about your infrastructure.

## Reporting
Report security concerns to the project lead directly rather than via public issues.
