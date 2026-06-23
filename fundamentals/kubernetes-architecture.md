# Kubernetes Architecture

A Kubernetes cluster consists of:

## Control Plane

Responsible for cluster management.

Components:

- API Server
- ETCD
- Scheduler
- Controller Manager

Responsibilities:

- Scheduling
- State Management
- Cluster Coordination

---

## Worker Nodes

Responsible for running workloads.

Components:

- Kubelet
- Container Runtime
- Kube Proxy

Responsibilities:

- Pod execution
- Networking
- Health reporting

---

## Desired State Model

Kubernetes continuously compares:

Desired State

vs

Current State

If differences exist:

- Restart pods
- Reschedule workloads
- Restore service

This reconciliation loop is the foundation of Kubernetes reliability.