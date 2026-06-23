# DNS Failures

Pods cannot resolve services.

---

## Investigation

nslookup

dig

Check:

CoreDNS Pods

Service Records

Cluster DNS

---

## Resolution

Restart CoreDNS.

Validate DNS configuration.

Verify network policies.