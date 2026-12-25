# Munge Authentication

Munge proves that a Slurm message is genuine, using one secret key shared by every node. It does not replace user sign-in, which is the job of [FreeIPA](identity.md).

Ansible copies the key from `mgmt01` to each node over SSH. By hand, the steps are:

1. Create the key on `mgmt01` with `mungekey --create`.
2. Copy it to each node, owned by `munge`, mode `0400`.
3. Start `munged` on every node.

## Verification
```bash
munge -n | unmunge              # on one node; expect STATUS: Success
munge -n | ssh node01 unmunge   # between two nodes
```

Munge rejects messages when clocks differ too much, so every node takes its time from `mgmt01`.

The key is never stored in this repository. It is replaced on every node when a GPU laptop leaves for good.
