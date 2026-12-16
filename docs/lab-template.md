# Lab NN: <Lab title>

> Copy this file to `<MODULE>/NN-short-name/README.md` when starting a new lab.

## Objective
What this lab achieves, in one or two sentences, and why it matters in a real network.

## Topology

```mermaid
flowchart LR
    C[Client<br/>10.1.10.50] -->|HTTP :80| VS[BIG-IP Virtual Server<br/>10.1.10.100:80]
    VS --> S1[Web server 1<br/>10.1.20.11:80]
    VS --> S2[Web server 2<br/>10.1.20.12:80]
```

| Device | Interface / VLAN | IP address |
|--------|------------------|------------|
| BIG-IP | external (self IP) | 10.1.10.5 |
| BIG-IP | internal (self IP) | 10.1.20.5 |

## Prerequisites
- BIG-IP version, modules provisioned, VLANs and self IPs in place.

## Configuration

### Option A: tmsh
```bash
# commands here
```

### Option B: GUI (Configuration Utility)
1. **Local Traffic > ...**
2. Screenshot: `![step](images/step1.png)`

## Verification
Show proof the lab works: command output, curl results, statistics, screenshots.
```bash
tmsh show ltm virtual <name>
```

## Troubleshooting
Problems I hit and how I fixed them.

| Symptom | Cause | Fix |
|---------|-------|-----|
| | | |

## Lessons learned
- Key takeaway 1
- Key takeaway 2

## References
- F5 documentation links
