# ImagePullBackOff

Container image cannot be downloaded.

---

## Causes

Incorrect Image Tag

Repository Missing

Registry Authentication Failure

Network Connectivity Problems

---

## Investigation

kubectl describe pod

Review Events.

Check:

- Image Name
- Tag
- Registry Access

---

## Resolution

Correct image tag.

Verify image exists.

Validate registry credentials.