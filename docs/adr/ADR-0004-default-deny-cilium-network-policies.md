# ADR-0004: Default-Deny Cilium Network Policies and IPsec Encryption

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

In a flat Kubernetes pod network, any compromised workload can reach databases, internal APIs, or external endpoints freely, and pod-to-pod traffic crosses the LAN in plaintext. Enforcing policies blindly without visibility breaks cluster services, while overly heavy L7 DNS proxying (`toFQDNs`) adds latency and breaks apps that fetch arbitrary user-supplied URLs.

## Decision

1. **Cluster-wide default-deny (`policyAuditMode: false`):** Apply [components/network/default-deny.yaml](../../components/network/default-deny.yaml) selecting every pod in the cluster, allowing only kubelet probes (`host`), Cilium `health`, and DNS egress to CoreDNS (`:53`).
2. **Audit-first policy authoring:** Build every per-flow `CiliumClusterwideNetworkPolicy` under `components/network/` from flows observed in Hubble audit mode before enforcing, pinning rules to pod labels and exact ports.
3. **Transparent IPsec encryption:** Enable Cilium IPsec (`encryption.type: ipsec`) in [infrastructure/controllers/cilium/release.yaml](../../infrastructure/controllers/cilium/release.yaml) so all cross-node pod traffic is encrypted on the wire.
4. **Explicit L3/L4 `world` egress instead of `toFQDNs`:** For workloads that fetch arbitrary domains (Miniflux feeds, Linkding bookmarks, Mealie recipe imports, Forgejo mirrors), allow `world` on TCP `443`/`80` rather than routing every DNS lookup through Cilium's L7 DNS proxy ([components/network/apps.yaml](../../components/network/apps.yaml)).
5. **Dual-hop gateway hairpin rules:** Pods reaching `https://*.xzr.es` via the Gateway VIP (OIDC back-channel to `auth.xzr.es`, kaniko pushing to `hub.xzr.es`, `herakles` synthetic probes) explicitly allow both `toEntities: [ingress]` on `:443` and `toEndpoints` on the final backend port, because Cilium's Envoy enforces the backend egress check at L7 even in audit mode ([components/network/gateway.yaml](../../components/network/gateway.yaml)).

## Consequences

- **Positive:** Lateral movement is blocked by default; every allowed network path is documented as code in `components/network/`; all node-to-node traffic is encrypted without sidecars.
- **Negative / Trade-off:** Every new service or operator requires explicit ingress/egress entries in `components/network/`. Host-network pods (`cilium`, `node-exporter`, `spire-agent`, `tetragon`) bypass endpoint policies by design.

## References

- [infrastructure/controllers/cilium/release.yaml](../../infrastructure/controllers/cilium/release.yaml)
- [components/network/default-deny.yaml](../../components/network/default-deny.yaml)
- [components/network/gateway.yaml](../../components/network/gateway.yaml)
- [components/network/apps.yaml](../../components/network/apps.yaml)
