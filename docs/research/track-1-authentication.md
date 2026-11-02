# Track 1: Authentication, Login Architecture & Security

**Problem:** How can users securely access the login node, submit jobs and use shared storage while minimising unauthorised access and preserving availability?

**Research:** HPC authn/authz; FreeIPA/LDAP/Kerberos; PAM and SSSD; SSH keys and hardening; MFA; RBAC and least privilege; account lifecycle; admin/researcher/user access patterns; brute-force protection and audit logging; failover when FreeIPA is down; Slurm and NFS integration.

**Practical work:** architecture and flow diagram; test FreeIPA environment; successful and rejected auth demos; sample groups/roles/policies; hardening checklist and threat model; outage and recovery scenarios.

**Outcome:** Documented centralised-auth design, demonstrable prototype, controls and recommendations.
