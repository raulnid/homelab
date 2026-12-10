# Homelab

A bare-metal Kubernetes cluster running in my home, built like production infrastructure: fully declarative, reconciled from Git, with its own PKI, identity provider, DNS, policy engine, and secret management. Nothing is clicked together by hand, and not a single secret lives in this repository.

[![Validate](https://github.com/raulnid/homelab/actions/workflows/ci.yaml/badge.svg)](https://github.com/raulnid/homelab/actions/workflows/ci.yaml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.35-326CE5?logo=kubernetes&logoColor=white)
![Flux](https://img.shields.io/badge/GitOps-FluxCD-5468FF?logo=flux&logoColor=white)
![Cilium](https://img.shields.io/badge/CNI-Cilium-F8C517?logo=cilium&logoColor=black)
![OpenBao](https://img.shields.io/badge/Secrets-OpenBao-1F2937)
![authentik](https://img.shields.io/badge/SSO-authentik-FD4B2D?logo=authentik&logoColor=white)

## Highlights

- **GitOps end to end.** FluxCD reconciles the whole cluster from this repository in dependency-ordered stages ([ADR-0001](docs/adr/ADR-0001-staged-flux-gitops.md)). Pruning is on, so Git is the only source of truth.
- **Zero secrets in Git.** Every credential lives in OpenBao and reaches workloads through the External Secrets Operator. Database passwords are rotated by OpenBao every 24 hours, and CI enforces zero leaked secrets with Gitleaks.
- **Private PKI with an offline root.** An offline root CA signs two name-constrained intermediates: step-ca for ACME and OpenBao for internal certificates ([ADR-0002](docs/adr/ADR-0002-private-pki-and-database-mtls.md)). Every web service is served over HTTPS signed by that root, and PostgreSQL uses mutual TLS (`verify-full` + 24-hour client certificates whose CN matches the role, on top of rotated passwords).
- **Single sign-on.** authentik is the identity provider for OpenBao, Grafana, Harbor, Jenkins, Forgejo, Miniflux, and Linkding, and fronts Hubble through its proxy. Group membership in authentik decides who is an admin in each one.
- **Split-horizon DNS.** The public `xzr.es` zone lives in Cloudflare. On the LAN, Blocky handles ad-blocking resolution and forwards `xzr.es` through CoreDNS to PowerDNS Authoritative; external LAN queries go to Quad9 over DoH/DoT, while unknown `xzr.es` names fall through CoreDNS to Cloudflare `1.1.1.1`.
- **Zero-trust network.** Every pod starts with default-deny ingress and egress ([ADR-0004](docs/adr/ADR-0004-default-deny-cilium-network-policies.md)). Each flow is an explicit Cilium policy pinned to pod labels and ports, node-to-node traffic is encrypted with IPsec, non-DNS pod-to-pod TCP boundaries enforce SPIRE mutual authentication ([ADR-0005](docs/adr/ADR-0005-spire-mutual-authentication-scope.md)), and Tetragon adds runtime security observability.
- **Policy automation & self-hosted delivery.** Jenkins pipelines defined as code build images with kaniko in ephemeral pods and push them to Harbor (`hub.xzr.es`). Kyverno syncs Harbor pull credentials across namespaces and injects `imagePullSecrets` on Pods without causing Flux drift ([ADR-0006](docs/adr/ADR-0006-kyverno-harbor-credential-distribution.md)).
- **Validated like application code.** GitHub Actions validates every Kustomization (`kustomize` + `kubeconform`), runs Kyverno policy unit tests (`kyverno test`), tests the Garage bootstrap Job for idempotency, lints Ansible, and scans Git history with Gitleaks.

## Architecture

```mermaid
flowchart LR
    internet((Internet)) --> cf[Cloudflare]
    cf --> vps[VPS]
    vps <-->|WireGuard| wg

    subgraph home[Home network]
        lan[LAN clients] -->|DNS| blocky[Blocky]
        lan -->|HTTPS| gw

        subgraph k8s[Kubernetes cluster]
            wg[WireGuard]
            gw[Cilium Gateway<br/>*.xzr.es TLS]
            blocky -->|xzr.es| coredns[CoreDNS]
            coredns -->|internal first| auth[PowerDNS Auth]
            gw --> apps[Applications]
            gw --> platform[authentik / Harbor / Grafana<br/>Jenkins / Forgejo / OpenBao]
        end
    end

    blocky -->|everything else, DoH/DoT| quad9[Quad9]
    coredns -->|unknown xzr.es names| cfdns[1.1.1.1]
```

Public traffic enters through a VPS. The cluster dials out to it over WireGuard, so nothing has to be port-forwarded at home. Inside the house, a single Cilium Gateway terminates TLS for every `*.xzr.es` service, and Cilium LB-IPAM announces service IPs on the LAN over L2.

### Trust chain

```
Homelab Root CA                      offline, never touches the cluster
├── Homelab Step Intermediate CA     step-ca · ACME with DNS-01 against PowerDNS
└── OpenBao Intermediate CA          OpenBao PKI · per-service roles, exact names only
```

Both intermediates are name-constrained to `xzr.es` and `svc.cluster.local`, so a compromised issuer still could not mint a certificate for any other domain. cert-manager requests every certificate. The gateway wildcard comes from step-ca, and internal certificates such as the PostgreSQL server and client certificates come from OpenBao roles restricted to exact names.

### Secrets and identity

```mermaid
flowchart LR
    bao[(OpenBao)] -->|Kubernetes auth| eso[External Secrets Operator]
    eso --> s[Kubernetes Secrets]
    s --> w[Workloads]
    bao -->|dynamic DB credentials| pg[(PostgreSQL)]
    ak[authentik] -->|OIDC| w
    bao -.->|client secrets| ak
    eso -.->|harbor-pull| kyv[Kyverno]
    kyv -.->|sync + inject| w
```

OpenBao is the single source of truth for credentials. It stores static secrets, rotates PostgreSQL credentials, and runs the internal PKI. authentik's OAuth clients are defined as blueprints, and each client secret is stored once in OpenBao where both authentik and the application read it.

### GitOps pipeline

```
crds  →  infra-operators  →  infra-core  →  infra-services   →  apps
         Cilium              OpenBao        authentik           Homepage / Miniflux
         cert-manager        step-ca        Harbor / Forgejo    Linkding / Mealie
         External Secrets    Gateway        Jenkins             SiYuan / ProjectSend
         Kyverno             PostgreSQL     Grafana/Prometheus  Stremio / herakles
         CloudNativePG       PowerDNS       Loki / Alloy        WireGuard / wg-beacon
         Reloader            Blocky         Valkey / Garage
         Tetragon            CoreDNS        external-dns / Kyverno policies
```

Each stage is a Flux `Kustomization` depending on the previous one. That keeps operators, their CRDs, core platform services, and workloads in a predictable bootstrap order.

## Stack

| Area | Components |
|---|---|
| Platform | Kubernetes 1.35, containerd, Ubuntu 24.04, Ansible |
| GitOps & CI | FluxCD, Kustomize, Helm, Renovate, GitHub Actions (`kubeconform`, `kyverno test`, `gitleaks`, `ansible-lint`) |
| Networking | Cilium (eBPF, IPsec, SPIRE mutual auth, Gateway API, LB-IPAM, Hubble), WireGuard |
| Policy & Runtime | Kyverno, Tetragon |
| DNS | Blocky, PowerDNS Authoritative, external-dns, CoreDNS, Cloudflare |
| PKI | cert-manager, step-ca, OpenBao PKI |
| Secrets | OpenBao, External Secrets Operator, Reloader |
| Identity | authentik |
| Data & Backups | CloudNativePG (PostgreSQL), Valkey, Garage (S3 backup target on `patron`) |
| Observability | Prometheus (multi-window SLO burn-rate alerts), Grafana, Loki, Alloy, herakles (synthetic journeys) |
| Delivery | Jenkins, kaniko, Harbor, Forgejo |

## Hardware

| Node | CPU | Memory | Role |
|---|---|---|---|
| `nodo1` | 4 cores | 16 GB | control plane (SSD) |
| `nodo2` | 4 cores | 16 GB | worker (SSD) |
| `nodo3` | 4 cores | 16 GB | worker (SSD) |
| `patron` | 4 cores (i5-7400) | 8 GB | worker / HDD storage & Garage S3 backup target ([ADR-0007](docs/adr/ADR-0007-garage-s3-backup-target-on-patron.md)) |

## Architecture Decisions

Key design choices and deliberate homelab trade-offs (such as OpenBao's static auto-unseal and SPIRE's exclusion of DNS/Gateway traffic) are documented in [docs/adr/](docs/adr/README.md) and cross-referenced inline via `# ADR-XXXX:` comments in the manifests.

- [ADR-0001](docs/adr/ADR-0001-staged-flux-gitops.md) — Staged Flux GitOps Reconciliation
- [ADR-0002](docs/adr/ADR-0002-private-pki-and-database-mtls.md) — Offline-Root Private PKI and PostgreSQL mTLS
- [ADR-0003](docs/adr/ADR-0003-openbao-static-unseal-and-gateway-listener.md) — OpenBao Static Unseal and Gateway HTTP Listener
- [ADR-0004](docs/adr/ADR-0004-default-deny-cilium-network-policies.md) — Default-Deny Cilium Network Policies and IPsec Encryption
- [ADR-0005](docs/adr/ADR-0005-spire-mutual-authentication-scope.md) — SPIRE Mutual Authentication Scope on Pod-to-Pod Flows
- [ADR-0006](docs/adr/ADR-0006-kyverno-harbor-credential-distribution.md) — Kyverno for Harbor Pull-Secret Distribution and Pod Mutation
- [ADR-0007](docs/adr/ADR-0007-garage-s3-backup-target-on-patron.md) — Single-Node Garage S3 Backup Target on `patron`

## Repository layout

```
clusters/production/         Flux entry point: stage Kustomizations and CRDs
infrastructure/stages/       What each stage deploys
infrastructure/controllers/  One directory per platform component (plus Kyverno policy tests)
apps/production/             Applications
components/                  Default-deny + SPIRE network policies
ansible/                     Node OS config (iSCSI/NFS for Longhorn, journal cap, Garage dirs)
docs/adr/                    Architecture Decision Records
.github/workflows/           CI validation (Kustomize, Kubeconform, Kyverno tests, Gitleaks, Ansible)
```

## Roadmap

- Manage OpenBao internal configuration (auth backends, roles, policies, PKI & DB engines) with OpenTofu backed by Garage S3 remote state.
- Wire CNPG WAL archiving + scheduled backups and OpenBao Raft snapshots to Garage, with a tested restore runbook.
- Sign self-built images (`herakles`, `wg-beacon`) with Cosign and verify signatures at admission with Kyverno.
- SSO for Mealie.
