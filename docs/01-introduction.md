# 1. Introduction

Beowulf Bastion turns ordinary lab PCs into one shared computer. A user signs in with one account, submits a program, and Slurm runs it on a free node. The compute nodes are never exposed to the campus network.

"Beowulf" is the general name for a cluster made from ordinary PCs. "Bastion" refers to the isolation: users reach the login nodes, and everything behind them stays private.

## Design goals
- Keep cluster traffic separate from the campus network
- Install compute nodes the same way every time, without USB sticks
- Configure every PC from one place, with runs that can be repeated safely
- One identity for SSH, files, jobs and the web portal
- One copy of each user's files, visible from every node
- Let a beginner run a first program without knowing Linux or Slurm
- See the health of the whole cluster on one screen
- Keep a copy of everything unique off the management node

## What each part does
| Part | Role |
|---|---|
| `mgmt01` | Scheduler, accounts, DNS, shared storage, databases, package mirror, monitoring |
| `login01`, `login02` | Where users arrive: SSH and the job portal |
| `node01`–`node04` | Run CPU jobs |
| `gpu01` | Runs GPU jobs, one at a time |
| `sw-project` | Managed switch that separates the networks |

## Constraints
The i7-3770 is a 2012 desktop processor, each PC has one disk, and each PC has one network cable. Those limits explain several choices in the [decision log](decisions.md).
