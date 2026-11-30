# ADR-0006: Kyverno for Harbor Pull-Secret Distribution and Pod Mutation

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Self-built images pushed to the private Harbor registry (`hub.xzr.es`) require a `dockerconfigjson` pull secret (`harbor-pull`) in every namespace that runs them, plus `imagePullSecrets` on every Pod spec. Duplicating an `ExternalSecret` and `imagePullSecrets` entry in every application directory (as originally done in `wg-beacon`) adds repetitive boilerplate and scales poorly as more custom images are added. At the same time, deploying a mutating admission controller in a single-replica homelab carries two operational risks:
1. A Kyverno outage could block `kube-system` or `flux-system` reconciliation.
2. Kyverno's default auto-generation mutates `Deployment`/`StatefulSet` specs directly, which can cause Server-Side Apply drift against Flux.

## Decision

Deploy Kyverno in `1-operators` ([infrastructure/controllers/kyverno/helmrelease.yaml](../../infrastructure/controllers/kyverno/helmrelease.yaml)) and manage Harbor pull credentials centrally in `3-services` ([infrastructure/controllers/kyverno/policies/](../../infrastructure/controllers/kyverno/policies/kustomization.yaml)):

1. **Single source of truth:** One `ExternalSecret` (`kyverno/harbor-pull`) reads `infra/harbor/pull` from OpenBao via `openbao-store`.
2. **Automatic namespace sync (`sync-harbor-pull`):** A Kyverno v1.20 CEL `GeneratingPolicy` (`policies.kyverno.io/v1`) reads `kyverno/harbor-pull` via `resource.Get` and applies it into all non-system namespaces (`generateExisting.enabled: true`, `synchronize.enabled: true`), propagating credential rotations automatically.
3. **Pod-only mutation (`inject-harbor-pull`):** A `MutatingPolicy` (`policies.kyverno.io/v1`) mutates Pods whose `containers` or `initContainers` pull from `hub.xzr.es/*` via CEL `JSONPatch` (because `spec.imagePullSecrets` is an atomic list in Kubernetes OpenAPI) to attach `imagePullSecrets: [{ name: harbor-pull }]`. Sets `autogen.podControllers.controllers: []` so only ephemeral `Pod` objects are mutated, keeping Flux-managed `Deployment` manifests drift-free.
4. **Fail-safe webhook scoping:** `config.webhooks` excludes `kube-system`, `kube-public`, `kube-node-lease`, `kyverno`, and `flux-system` so core cluster components and Flux can always recover even if Kyverno is down.
5. **Minimal footprint:** Single-replica controllers with `cleanupController.enabled: false` and explicit least-privilege `extraResources` RBAC on `secrets`.

## Consequences

- **Positive:** Any new app pulling from `hub.xzr.es/*` works automatically with zero pull-secret boilerplate; Kyverno also provides the foundation for future Cosign `verifyImages` and security enforcement policies, all unit-tested in CI via `kyverno test`.
- **Negative / Trade-off:** Kyverno's `backgroundController` holds cluster-wide `secrets` RBAC to synchronize cloned pull secrets, and policy changes live in `3-services` (meaning a cold bootstrap may retry `infra-services` once until `1-operators` finishes installing Kyverno CRDs).

## References

- [infrastructure/controllers/kyverno/helmrelease.yaml](../../infrastructure/controllers/kyverno/helmrelease.yaml)
- [infrastructure/controllers/kyverno/policies/harbor-pull-external-secret.yaml](../../infrastructure/controllers/kyverno/policies/harbor-pull-external-secret.yaml)
- [infrastructure/controllers/kyverno/policies/harbor-pull-policy.yaml](../../infrastructure/controllers/kyverno/policies/harbor-pull-policy.yaml)
- [apps/production/wg-beacon/deployment.yaml](../../apps/production/wg-beacon/deployment.yaml)
- [components/network/control-plane.yaml](../../components/network/control-plane.yaml)
