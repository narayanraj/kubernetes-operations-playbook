# Pending Pods

Pod accepted but not scheduled.

---

## Causes

Insufficient CPU

Insufficient Memory

Node Taints

PVC Pending

Resource Quotas

---

## Investigation

kubectl describe pod

Review:

FailedScheduling events

Node capacity

Taints and tolerations

---

## Resolution

Add nodes.

Adjust requests.

Fix storage dependencies.