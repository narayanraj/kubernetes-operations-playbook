# Pod Lifecycle

Stages:

Pending
↓
ContainerCreating
↓
Running
↓
Succeeded / Failed

---

## Pending

Pod accepted but not scheduled.

Common causes:

- Insufficient CPU
- Insufficient Memory
- Missing PVC

---

## Running

Container operational.

Health checks active.

---

## Failed

Container exited unexpectedly.

Investigation required.

---

## Restart Loop

Repeated failures lead to:

CrashLoopBackOff

Investigation focuses on:

- Logs
- Configuration
- Dependencies