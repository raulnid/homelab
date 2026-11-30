# ADR-0007: Single-Node Garage S3 Backup Target on `patron`

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Cluster workloads and future Longhorn replicas run on the three SSD-backed nodes (`nodo1`, `nodo2`, `nodo3`). Storing backups (PostgreSQL WAL/snapshots, OpenBao Raft snapshots, Longhorn backups) on the same SSD storage pool defeats fault isolation, while paying for external cloud object storage for high-churn homelab snapshots adds recurring cost and bandwidth overhead. A fourth node, `patron`, has a dedicated high-capacity HDD that is intentionally excluded from Longhorn SSD replication.

## Decision

Deploy a single-node **Garage** S3-compatible server pinned to `patron` ([infrastructure/controllers/garage/deployment.yaml](../../infrastructure/controllers/garage/deployment.yaml)) with `replication_factor = 1` ([infrastructure/controllers/garage/garage.toml](../../infrastructure/controllers/garage/garage.toml)):

- **Hardware / failure-domain separation:** `patron` hosts the backup target on its HDD (`/home/xzr/storage/k8s/garage`, prepared by [ansible/site.yaml](../../ansible/site.yaml)), while `nodo1`–`nodo3` run primary workloads and SSD storage.
- **Declarative, idempotent provisioning:** Rather than configuring Garage buckets and access keys via manual CLI commands, a Kubernetes Job ([infrastructure/controllers/garage/bootstrap-job.yaml](../../infrastructure/controllers/garage/bootstrap-job.yaml)) runs [bootstrap.py](../../infrastructure/controllers/garage/bootstrap.py) against Garage's admin API to assign the layout and idempotently import S3 keys and buckets (`longhorn`, `cnpg`, `openbao`) from OpenBao-synced Secrets.
- **Unit-tested infra code:** The bootstrap script is verified against a fake HTTP admin API in [bootstrap_test.py](../../infrastructure/controllers/garage/bootstrap_test.py) to guarantee idempotency across reruns and is executed in CI.

## Consequences

- **Positive:** Fast LAN-speed S3 target separated from the primary SSD failure domain, zero cloud egress cost, fully reproducible bucket/key setup from OpenBao + Git, and ready to serve as an OpenTofu remote state backend.
- **Negative / Trade-off:** `replication_factor = 1` on a single node means Garage itself is not HA and does not protect against whole-house physical loss (fire/theft). For true 3-2-1 disaster recovery, encrypted off-site replication from `patron` remains a future step.

## References

- [infrastructure/controllers/garage/garage.toml](../../infrastructure/controllers/garage/garage.toml)
- [infrastructure/controllers/garage/deployment.yaml](../../infrastructure/controllers/garage/deployment.yaml)
- [infrastructure/controllers/garage/bootstrap-job.yaml](../../infrastructure/controllers/garage/bootstrap-job.yaml)
- [infrastructure/controllers/garage/bootstrap.py](../../infrastructure/controllers/garage/bootstrap.py)
- [infrastructure/controllers/garage/bootstrap_test.py](../../infrastructure/controllers/garage/bootstrap_test.py)
- [ansible/site.yaml](../../ansible/site.yaml)
