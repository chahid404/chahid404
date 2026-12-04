# Case studies

Short write-ups of the results listed on my profile.
Each one shows the problem, what I changed and the result.
Diagrams are simplified and leave out client-specific details.

- [1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans](#1-scaling-a-domain-scanning-platform-from-8-to-1000-parallel-scans)

---

## 1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans

**Venari Security** · Designed by me · AWS ECS on Fargate, AWS SDK, CloudWatch

### Problem

The platform scans a large number of domains and subdomains.
The original design ran every scan on one server.
The number of parallel scans was tied to the CPU cores of that server, so the limit was **8 scans at a time**.
With so many targets, scans waited in line and full scan runs took a long time.

### Before

```mermaid
flowchart LR
    Q[Domains and subdomains to scan] --> S
    subgraph S[Single server · 8 CPU cores]
        direction TB
        W1[Scan 1]
        W2[Scan 2]
        W3[...]
        W8[Scan 8]
    end
    S --> R[(Results)]
```

The server was the ceiling. More targets only meant a longer queue.

### What I changed

I designed a serverless architecture: each scan moved out of the server and into its own container task on **AWS ECS with Fargate**. There are no servers to manage for the scans.

- **One scan = one ECS task.** Each scan runs in its own container, independent of the others.
  Capacity no longer depends on one machine.
- **An orchestrator service** creates, supervises and removes the tasks through the **AWS SDK**.
- **CloudWatch** reports the status of every task, so the orchestrator follows each scan in real time.
- **Scaling follows demand.** The orchestrator starts as many tasks as there is work, and scales to **zero** when no scans are needed.
  No idle servers are paid for.

### After

```mermaid
flowchart LR
    Q[Domains and subdomains to scan] --> O[Orchestrator service]
    O -- "create / stop tasks (AWS SDK)" --> ECS
    subgraph ECS[AWS ECS on Fargate · 0 to 1,000+ tasks]
        direction TB
        T1[Scan task]
        T2[Scan task]
        T3[Scan task]
        TN[... 1,000+]
    end
    ECS -- task status --> CW[CloudWatch]
    CW -- status --> O
    ECS --> R[(Results)]
```

### Result

| | Before | After |
|---|---|---|
| Parallel scans | 8 | **1,000+** |
| Limited by | CPU cores of one server | Demand |
| Cost when idle | Server always running | Scales to zero (Fargate) |

Full scan runs finished much faster, and the platform stayed responsive under large scan loads.

### What I learned

- Tie capacity to the workload, not to the machine.
- Keep the orchestrator small: it only decides *how many* tasks run and *watches* them. The scan logic stays in the task.
