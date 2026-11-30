# ADR-0001: Staged Flux GitOps Reconciliation

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Reconciling a full Kubernetes platform from a single flat directory causes race conditions on bootstrap and upgrades: CRDs do not exist yet when custom resources are applied, operators are not running when platform services request certificates or secrets, and applications fail when databases or ingress are not yet in place. At the same time, enabling `wait: true` across every intermediate infrastructure stage can block downstream reconciliation whenever a single non-critical operator takes time to roll out.

## Decision

Split Flux reconciliation into five dependency-ordered `Kustomization` stages with `prune: true` so Git remains the single source of truth:

```
crds  ->  infra-operators  ->  infra-core  ->  infra-services  ->  apps
```

- `crds` ([clusters/production/crds.yaml](../../clusters/production/crds.yaml)) uses `wait: true` so external CRD bundles (Gateway API, cert-manager, ESO, external-dns) are established before any operator runs.
- `infra-operators`, `infra-core`, and `infra-services` ([clusters/production/infrastructure.yaml](../../clusters/production/infrastructure.yaml)) separate operator installs (`1-operators`), foundational platform components (`2-core`: OpenBao, step-ca, Gateway, PostgreSQL, DNS, Cilium network policies), and higher-level services (`3-services`: Harbor, authentik, monitoring, logging, Garage, Kyverno policies). They intentionally use `wait: false` so one slow HelmRelease does not stall unrelated platform updates; Flux retries any dependent resource until its CRD or dependency becomes ready.
- `apps` ([clusters/production/apps.yaml](../../clusters/production/apps.yaml)) uses `wait: true` so application rollouts are reported accurately as healthy or degraded.

## Consequences

- **Positive:** Clear dependency graph, predictable upgrades, automatic pruning of removed manifests, and fast steady-state reconciliation without a single lagging controller blocking the whole cluster.
- **Negative / Trade-off:** On a cold cluster rebuild, `infra-core` or `infra-services` may fail their first reconciliation pass while Helm-managed CRDs (e.g., Kyverno, CNPG) finish installing, and succeed automatically on the next retry.

## References

- [clusters/production/crds.yaml](../../clusters/production/crds.yaml)
- [clusters/production/infrastructure.yaml](../../clusters/production/infrastructure.yaml)
- [clusters/production/apps.yaml](../../clusters/production/apps.yaml)
- [infrastructure/stages/1-operators/kustomization.yaml](../../infrastructure/stages/1-operators/kustomization.yaml)
- [infrastructure/stages/2-core/kustomization.yaml](../../infrastructure/stages/2-core/kustomization.yaml)
- [infrastructure/stages/3-services/kustomization.yaml](../../infrastructure/stages/3-services/kustomization.yaml)
