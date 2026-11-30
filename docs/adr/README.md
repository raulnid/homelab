# Architecture Decision Records

Short records documenting *why* key infrastructure decisions in this homelab were made, what alternatives were rejected, and what trade-offs are intentionally accepted. Manifests that implement each decision carry an inline `# ADR-XXXX:` comment pointing back here.

| ID | Title | Status | Area |
|---|---|---|---|
| [ADR-0001](ADR-0001-staged-flux-gitops.md) | Staged Flux GitOps Reconciliation | Accepted | GitOps |
| [ADR-0002](ADR-0002-private-pki-and-database-mtls.md) | Offline-Root Private PKI and PostgreSQL mTLS | Accepted | Security / PKI |
| [ADR-0003](ADR-0003-openbao-static-unseal-and-gateway-listener.md) | OpenBao Static Unseal and Gateway HTTP Listener | Accepted | Secrets / Threat Model |
| [ADR-0004](ADR-0004-default-deny-cilium-network-policies.md) | Default-Deny Cilium Network Policies and IPsec Encryption | Accepted | Networking |
| [ADR-0005](ADR-0005-spire-mutual-authentication-scope.md) | SPIRE Mutual Authentication Scope on Pod-to-Pod Flows | Accepted | Zero Trust / Networking |
| [ADR-0006](ADR-0006-kyverno-harbor-credential-distribution.md) | Kyverno for Harbor Pull-Secret Distribution and Pod Mutation | Accepted | Policy / Delivery |
| [ADR-0007](ADR-0007-garage-s3-backup-target-on-patron.md) | Single-Node Garage S3 Backup Target on `patron` | Accepted | Storage / DR |
