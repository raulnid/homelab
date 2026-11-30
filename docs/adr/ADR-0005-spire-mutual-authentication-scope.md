# ADR-0005: SPIRE Mutual Authentication Scope on Pod-to-Pod Flows

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Cilium IPsec encrypts node-to-node traffic and Cilium network policies enforce identity-based L3/L4 filtering, but standard policies rely on Cilium's distributed IP-to-identity cache without cryptographic verification of the peer workload identity. Cilium's built-in SPIRE integration ([infrastructure/controllers/cilium/release.yaml](../../infrastructure/controllers/cilium/release.yaml)) issues SPIFFE SVIDs per Cilium security identity and performs an out-of-band mTLS handshake between Cilium agents before caching the authenticated pair in eBPF.

However, blindly adding `authentication: { mode: required }` to every policy breaks traffic or causes deadlocks:
- Non-pod entities (`world`, `host`, `remote-node`, `kube-apiserver`, `ingress`) do not carry pod SPIFFE SVIDs.
- Requiring SPIRE authentication on CoreDNS (`:53`) or CoreDNS → PowerDNS (`:1053`) creates a cold-boot circular dependency with `spire-server` and triggers UDP first-packet drops while the out-of-band handshake completes.
- Cilium recommends enforcing `authentication: { mode: required }` on **ingress** (`fromEndpoints`) rather than egress to avoid source-side IP-cache edge cases.

## Decision

Enforce `authentication: { mode: required }` on **all non-DNS pod-to-pod TCP ingress (`fromEndpoints`) rules** across the cluster:

- **Secrets & PKI** ([components/network/pki-and-secrets.yaml](../../components/network/pki-and-secrets.yaml)): `openbao-server` (`external-secrets`, `cert-manager`, Raft peers) and `step-ca` (`cert-manager`).
- **Databases** ([components/network/databases.yaml](../../components/network/databases.yaml)): PostgreSQL primary clients, CNPG instance replication/operator, ProjectSend MySQL (adding CNI-level cryptographic peer identity where MySQL lacks client-cert mTLS), and Valkey replication.
- **Storage** ([components/network/storage.yaml](../../components/network/storage.yaml)): Garage backup target ingress.
- **DNS control API** ([components/network/dns.yaml](../../components/network/dns.yaml)): PowerDNS HTTP API (`:8081`) only.
- **Observability** ([components/network/observability.yaml](../../components/network/observability.yaml)): Prometheus scrapes, Alertmanager, Grafana → Prometheus, and Alloy/Grafana → Loki.
- **Platform & CI** ([components/network/control-plane.yaml](../../components/network/control-plane.yaml), [components/network/apps.yaml](../../components/network/apps.yaml)): Hubble (`relay ← ui ← authentik`), intra-Harbor pod traffic, and Jenkins agents → controller.

Intentionally **excluded** from SPIRE mutual auth:
- All `fromEntities` rules (`world`, `host`, `remote-node`, `kube-apiserver`, `ingress`), including LAN VIPs (PostgreSQL, Valkey, step-ca ACME, Loki) and Gateway-to-backend HTTP routes.
- CoreDNS (`:53`) and PowerDNS authoritative DNS (`:1053` UDP/TCP).
- `spire-server` (`:8081` from host-network `spire-agent` pods).

## Consequences

- **Positive:** Cryptographically verified workload identity across every internal data, secret, storage, and telemetry boundary without sidecar containers, paired with IPsec data-plane encryption.
- **Negative / Trade-off:** The first TCP SYN between a new identity pair may see a brief handshake delay before the eBPF auth entry is cached. `cilium-spire/spire-server` becomes a critical availability dependency for establishing *new* authenticated identity pairs (existing cached pairs continue working until expiry).

## References

- [infrastructure/controllers/cilium/release.yaml](../../infrastructure/controllers/cilium/release.yaml)
- [components/network/pki-and-secrets.yaml](../../components/network/pki-and-secrets.yaml)
- [components/network/databases.yaml](../../components/network/databases.yaml)
- [components/network/storage.yaml](../../components/network/storage.yaml)
- [components/network/dns.yaml](../../components/network/dns.yaml)
- [components/network/observability.yaml](../../components/network/observability.yaml)
- [components/network/control-plane.yaml](../../components/network/control-plane.yaml)
- [components/network/apps.yaml](../../components/network/apps.yaml)
