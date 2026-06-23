# Node Not Ready

Worker node unavailable.

---

## Causes

Kubelet Failure

Network Failure

Disk Pressure

Memory Pressure

Cloud Instance Failure

---

## Investigation

kubectl get nodes

kubectl describe node

---

## Resolution

Restart kubelet.

Replace node.

Drain workloads.

Investigate infrastructure.