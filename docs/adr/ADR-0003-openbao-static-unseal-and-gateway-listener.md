# ADR-0003: OpenBao Static Unseal and Gateway HTTP Listener

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

OpenBao is the root of secrets, database credential rotation, and internal PKI for the entire cluster. On bare-metal nodes without a cloud KMS (AWS KMS / GCP KMS / Azure Key Vault), power loss or node reboots leave a Shamir-sealed OpenBao unavailable until manually unsealed, blocking External Secrets, cert-manager, and every database-backed service. Additionally, the OpenBao UI (`vault.xzr.es`) is exposed through the Cilium Gateway, which terminates TLS at Envoy and forwards traffic to backend Services over HTTP unless backend TLS policies are configured.

## Decision

Accept two deliberate homelab trade-offs in [infrastructure/controllers/openbao/helmrelease.yaml](../../infrastructure/controllers/openbao/helmrelease.yaml):

1. **Static auto-unseal from a Kubernetes Secret (`seal "static"`):** Mount the unseal key from `openbao/openbao-unseal` so all 3 Raft replicas unseal automatically after a reboot with no external cloud dependency.
2. **Dual TCP listeners:** Keep TLS enabled (`tls_disable = 0`) on `:8200` for all in-cluster API traffic (ESO, cert-manager, Raft peer forwarding), and expose an HTTP listener (`tls_disable = 1`) on `:8080` exclusively for the Cilium Gateway HTTPRoute ([infrastructure/controllers/openbao/httproute.yaml](../../infrastructure/controllers/openbao/httproute.yaml)).

Mitigations in place:
- Node-to-node traffic is encrypted at the CNI layer via **Cilium IPsec** ([infrastructure/controllers/cilium/release.yaml](../../infrastructure/controllers/cilium/release.yaml)).
- Cilium default-deny policies ([components/network/gateway.yaml](../../components/network/gateway.yaml) and [components/network/pki-and-secrets.yaml](../../components/network/pki-and-secrets.yaml)) restrict `:8080` strictly to the Cilium Gateway (`ingress` entity) and `:8200`/`:8201` to SPIRE-authenticated pod endpoints.
- Audit logging writes to `/dev/stdout` and is shipped to Loki by Alloy.

## Consequences

- **Positive:** Unattended recovery after power outages and node restarts; zero cloud KMS lock-in or cost; clean Gateway API routing for `vault.xzr.es`.
- **Negative / Trade-off:** Anyone with `cluster-admin` or direct `etcd` read access can read `openbao-unseal` and unseal OpenBao. This is an explicit, documented boundary: in a single-operator homelab, `etcd` compromise is already full cluster compromise. If a dedicated hardware HSM or external Transit KMS is added later, `seal "static"` can be migrated cleanly via seal migration.

## References

- [infrastructure/controllers/openbao/helmrelease.yaml](../../infrastructure/controllers/openbao/helmrelease.yaml)
- [infrastructure/controllers/openbao/service-http.yaml](../../infrastructure/controllers/openbao/service-http.yaml)
- [infrastructure/controllers/openbao/httproute.yaml](../../infrastructure/controllers/openbao/httproute.yaml)
- [components/network/gateway.yaml](../../components/network/gateway.yaml)
