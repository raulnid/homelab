# ADR-0002: Offline-Root Private PKI and PostgreSQL mTLS

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Internal web services (`*.xzr.es`) and cluster-internal infrastructure (PostgreSQL, OpenBao Raft, internal APIs) need TLS without relying on public Certificate Transparency logs for private hostnames or trusting broad wildcard issuers inside the cluster. Furthermore, static database passwords shared in Secrets are a weak single factor for the primary PostgreSQL cluster.

## Decision

Operate a two-tier private PKI rooted in an **offline Root CA** that never touches the cluster, signing two **name-constrained** intermediates (`xzr.es` and `svc.cluster.local`):

1. **step-ca** ([infrastructure/controllers/step-ca/configmap.yaml](../../infrastructure/controllers/step-ca/configmap.yaml)): handles ACME DNS-01 against PowerDNS for `*.xzr.es` HTTPS certificates consumed by the Cilium Gateway and LAN clients.
2. **OpenBao PKI** ([infrastructure/controllers/openbao/helmrelease.yaml](../../infrastructure/controllers/openbao/helmrelease.yaml)): issues internal certificates through per-service roles restricted to exact DNS names or role CNs.

For PostgreSQL (`pg-internal/pg`), enforce **mutual TLS (`sslmode=verify-full`)** on top of passwords:
- OpenBao's database secrets engine rotates each application's PostgreSQL password every 24 hours, synced via External Secrets Operator and rolled via Reloader.
- cert-manager issues a short-lived (24h) client certificate per application whose CN matches its PostgreSQL role.
- Client private key volumes are mounted with `defaultMode: 0440` and matching `fsGroup` because `libpq` refuses keys readable by `others`.
- Apps that also talk to public HTTPS endpoints (e.g., Miniflux feeds, Linkding previews, Jenkins) append the Homelab Root CA alongside system/certifi public roots so both internal OIDC (`auth.xzr.es`) and public websites verify cleanly.

## Consequences

- **Positive:** Compromising either intermediate CA cannot mint certificates outside `xzr.es` / `svc.cluster.local`. Database access requires both a 24h rotated password and a matching 24h client certificate.
- **Negative / Trade-off:** Every new PostgreSQL client needs a `Certificate`, `ExternalSecret`, and `0440` key mount; apps that bypass the system trust store (Python `requests`, Java JVM) need an explicit merged CA bundle.

## References

- [infrastructure/controllers/step-ca/configmap.yaml](../../infrastructure/controllers/step-ca/configmap.yaml)
- [apps/production/miniflux/deployment.yaml](../../apps/production/miniflux/deployment.yaml)
- [apps/production/linkding/deployment.yaml](../../apps/production/linkding/deployment.yaml)
- [infrastructure/controllers/jenkins/helmrelease.yaml](../../infrastructure/controllers/jenkins/helmrelease.yaml)
