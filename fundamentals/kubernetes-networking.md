# Kubernetes Networking

Every pod receives its own IP.

Communication:

Pod → Pod
Pod → Service
Ingress → Service

---

## Service Types

ClusterIP

Internal communication.

NodePort

Node-level access.

LoadBalancer

Cloud Load Balancer integration.

---

## Ingress

External entry point.

Responsibilities:

- SSL Termination
- Host Routing
- Path Routing

Example:

/api → API Service

/admin → Admin Service