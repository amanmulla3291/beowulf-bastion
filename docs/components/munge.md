# Munge Authentication

Munge authenticates Slurm node-to-node communication using a shared secret key. It does **not** replace interactive user login.

## Procedure (summary)
1. Master generates the key.
2. Key is copied to each worker via SCP (not NFS).
3. Ownership and permissions are set appropriately.
4. `munged` is started on every machine.

## Verification
```bash
munge -n | unmunge     # expect: STATUS: Success
```
Cross-node authentication must also be tested.

The key itself is never stored in this repository.
