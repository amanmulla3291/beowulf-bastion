# Identity (FreeIPA)

FreeIPA on `mgmt01` gives each person one account for SSH, files, jobs and the portal. All seven PCs and `gpu01` are enrolled. The realm is `BASTION.LAN` and the domain is `bastion.lan`.

| Question | Component | What it does here |
|---|---|---|
| Who are you? | Kerberos | Checks the password and issues a time-limited ticket |
| What is your identity? | LDAP directory | Gives the same user and group numbers on every node, so NFS ownership matches |
| May you enter this machine? | HBAC rules | Allows or refuses a user, host and service combination |
| Who applies the answer? | SSSD on each node | Asks FreeIPA at sign-in and caches the result |
| Where are the machines? | Built-in DNS | Resolves names in `bastion.lan` |

## Signing in over SSH
1. The login node receives the user name and password.
2. SSSD asks FreeIPA about the user.
3. Kerberos checks the password and issues a ticket.
4. HBAC rules decide whether the user may use SSH on that machine.
5. The user lands in a home folder that comes from NFS.

## Verification
```bash
sudo ipactl status     # on mgmt01: every service RUNNING
id USERNAME            # the same number on every node
kinit USERNAME; klist  # shows the ticket
```
The end-to-end account test passed on 9 December 2026.

## Known issues
- There is one FreeIPA server and no replica.
- On 22 December a new user changed the first password, but no home folder was created. A fix is not recorded.
