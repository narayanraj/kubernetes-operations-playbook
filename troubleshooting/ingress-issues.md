# Ingress Troubleshooting

Symptoms:

404

502

503

SSL Errors

---

## Investigation

kubectl get ingress

kubectl describe ingress

Check:

Ingress Controller

Backend Service

DNS

Certificates

---

## Resolution

Correct routing rules.

Validate TLS configuration.

Verify service endpoints.