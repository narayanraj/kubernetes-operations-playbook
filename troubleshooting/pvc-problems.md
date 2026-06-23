# PVC Issues

Symptoms:

Pods remain Pending.

---

## Causes

Storage Class Missing

Provisioner Failure

Volume Attachment Failure

---

## Investigation

kubectl get pvc

kubectl describe pvc

---

## Resolution

Fix storage class.

Restore provisioner.

Expand storage if required.