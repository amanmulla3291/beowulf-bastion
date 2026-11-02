# Acceptance Testing

Services starting is not enough; the system must pass functional tests, with evidence recorded in timestamped logs.

## Network
- [ ] Master to workers
- [ ] Master to switch
- [ ] Master to upstream
- [ ] Workers to Master
- [ ] Workers cannot reach the Internet
- [ ] Workers cannot reach the Student network
- [ ] Workers cannot reach switch management

## Services
- [ ] Munge status and cross-node authentication
- [ ] slurmctld / slurmd status
- [ ] NFS exports and mounts
- [ ] Local package mirror
- [ ] Firewall zones active

## Slurm
- [ ] Node registration
- [ ] Partition availability
- [ ] Job submission, execution and correct output
- [ ] Partition restrictions
- [ ] Multi-node execution (at least 2 workers)

## Storage
- [ ] Shared home mounts
- [ ] Shared project mounts
- [ ] Write from a worker
- [ ] Quota reporting

## Regression
Run everything above and keep a timestamped result log (stored outside the repo, summarised in docs).
