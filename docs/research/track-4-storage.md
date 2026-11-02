# Track 4: HPC Storage, NFS & Performance Engineering

**Problem:** How can compute nodes access common data reliably while keeping identity, permissions, performance, backup and recovery consistent?

**Research:** NFSv4; shared homes; UID/GID consistency with FreeIPA; permissions/ACLs/NFS security; automounting; bottlenecks; concurrent access; tuning methodology; outage detection and recovery; backup/retention/recovery point; NFS vs BeeGFS vs Lustre; disk I/O telemetry.

**Practical work:** test NFS server/client; multi-user permission tests; repeatable benchmarks with recorded conditions; outage simulation in isolated lab only; backup and restore demo; alternatives comparison.

**Outcome:** Storage design, reproducible benchmarks, backup/recovery procedure, recommendations.
