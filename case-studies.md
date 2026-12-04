# Case studies

Short write-ups of the results listed on my profile.
Each one shows the problem, what I changed and the result.
Diagrams are simplified and leave out client-specific details.

- [1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans](#1-scaling-a-domain-scanning-platform-from-8-to-1000-parallel-scans)

---

## 1. Scaling a domain-scanning platform from 8 to 1,000+ parallel scans

**Venari Security** · Designed by me · Apache Kafka, AWS ECS on EC2, AWS SDK, CloudWatch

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

I designed an event-driven architecture where each scan runs as its own container task on **AWS ECS**, backed by EC2 instances.

- **Scan commands come from Kafka.** Each "scan this domain" request is a command event on a Kafka topic.
- **One scan = one ECS task.** Each scan runs in its own container, independent of the others.
  Capacity no longer depends on one machine.
- **An orchestrator service** consumes the commands and creates, supervises and removes the tasks through the **AWS SDK**.
- **CloudWatch** reports the status of every task, so the orchestrator follows each scan in real time.
- **Scaling follows demand.** The orchestrator starts as many tasks as there is work, and goes down to **zero tasks** when no scans are needed.

### After

```mermaid
flowchart LR
    P[Scan requests] -- scan command --> K[[Kafka<br/>scan-commands]]
    K --> O[Orchestrator service]
    O -- "run / stop task (AWS SDK)" --> ECS
    subgraph ECS[AWS ECS on EC2 · 0 to 1,000+ tasks]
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
| Tasks when idle | Server always running | Zero tasks |

Full scan runs finished much faster, and the platform stayed responsive under large scan loads.

### Failure handling: how I would harden it today

At 1,000+ parallel tasks, some scans will crash, hang or fail again and again.
This is the design I would build today to make every failure visible and safe:

```mermaid
flowchart LR
    K[[scan-commands]] --> O[Orchestrator]
    O -- "commit offset only after<br/>the task is started and recorded" --> K
    O -- run task --> T[Scan task]
    T -- success --> D[[scan-events: done]]
    T -- "crash · non-zero exit" --> O
    O -- "hung past timeout: stop task" --> T
    O -- "failed, attempts < 3:<br/>retry with backoff" --> RT[[scan-retry]]
    RT --> O
    O -- "failed 3 times" --> DLQ[[scan-dlq]]
    DLQ --> A[Alert + manual review]
```

- **No lost scans.** The orchestrator commits the Kafka offset only after the task is started and recorded. If it crashes, the command is read again.
- **Safe retries.** Every command has a scan id. A repeated command for a scan that is already running or done is ignored, so a retry never scans twice.
- **Crashes.** The task's stop reason and exit code come from ECS and CloudWatch. A failed scan goes to a retry topic with backoff.
- **Hung scans.** Each task has a timeout. The orchestrator stops tasks that run too long and counts that as a failure.
- **Poison commands.** After 3 failed attempts, the command goes to a dead-letter topic and raises an alert, so one bad domain cannot block the rest.
- **Back-pressure.** A cap on running tasks protects the AWS account limits and the scanned targets. At the cap, the orchestrator pauses consuming from Kafka.

### What I learned

- Tie capacity to the workload, not to the machine.
- Keep the orchestrator small: it only decides *how many* tasks run and *watches* them. The scan logic stays in the task.
