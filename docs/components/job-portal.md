# Job Portal

A web form that writes and submits the Slurm script for the user. Version 5 has been the only portal since 22 December 2026, at `https://192.168.2.40/` on the student network.

```
Browser ──► 192.168.2.40 ──► HAProxy :443 ──► login01:8501 or login02:8501
                                               │
                    FreeIPA (password) ◄───────┤
                    MariaDB (sessions, jobs) ◄─┤
                    sbatch as the user ────────┴──► Slurm
```

## What users can do
- Run Python, C and C++: uploaded, pasted or from a template
- Run once, sweep over many values, use MPI, or chain jobs
- Watch the log live and read a plain-English reason when a job fails
- See all cluster jobs, node states and their own usage
- Download results, re-run a job, or clone and edit it

Members of the FreeIPA `admins` group also get an administration page.

## Why version 5 replaced version 4
| | Version 4 | Version 5 |
|---|---|---|
| Built with | Streamlit, one file | FastAPI, plain HTML and JavaScript |
| Jobs run as | One service user | The signed-in user |
| Browser refresh | Session lost | Still signed in |
| Session and job records | SQLite file on shared storage | MariaDB on `mgmt01` |

## Tested on 22 December 2026
- Requests to the shared address alternated between `login01` and `login02`.
- The failover test passed.
- Jobs completed under the user's own account.

## Version 5.1
Version 5.1 adds GPU jobs, CUDA, notebooks, job arrays and the user's own sbatch scripts. GPU access is limited to the FreeIPA group `gpuusers`. It has been **delivered, but its installation is not confirmed**.

## Limits
- If MariaDB stops, nobody can use the portal. Running jobs continue.
- VPN users appear to come from one address, so they share its limit for failed sign-ins.
