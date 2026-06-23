# CrashLoopBackOff Troubleshooting Guide

## What Is CrashLoopBackOff?

CrashLoopBackOff indicates that a container starts successfully but repeatedly crashes after startup.

Kubernetes attempts to restart the container, but repeated failures trigger exponential backoff.

---

## Common Causes

### Application Startup Failure

Example:

* Invalid configuration
* Missing environment variables
* Application exceptions

---

### Missing Secrets

Example:

Database password not available.

Application exits during startup.

---

### Dependency Failure

Example:

Application cannot connect to:

* Database
* Redis
* External API

---

### Resource Constraints

Container exceeds memory limits.

Kubernetes terminates workload.

---

## Investigation Workflow

### Step 1

Check pod status.

```bash
kubectl get pods
```

---

### Step 2

Describe pod.

```bash
kubectl describe pod <pod-name>
```

Review:

* Events
* Restart count
* Scheduling issues

---

### Step 3

Check logs.

```bash
kubectl logs <pod-name>
```

For previous crash:

```bash
kubectl logs <pod-name> --previous
```

---

### Step 4

Validate configuration.

Review:

* ConfigMaps
* Secrets
* Environment Variables

---

### Step 5

Validate dependencies.

Confirm:

* Database reachable
* Redis reachable
* External services available

---

## Recovery Actions

Depending on root cause:

* Fix configuration
* Update secrets
* Increase resources
* Rollback deployment

---

## Prevention

* Health checks
* Startup validation
* Automated testing
* Monitoring and alerting

The objective is not only to restore service but to prevent recurrence.
