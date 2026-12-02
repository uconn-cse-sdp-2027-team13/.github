# Queue-Based Job Orchestration on Kubernetes

**UConn CSE Senior Design Project (2026-2027) — Team 13**

A fault-tolerant, queue-driven batch job orchestration platform built on Kubernetes. Jobs reference CSV datasets stored in S3-compatible object storage, flow through Redis Streams in FIFO order under configurable concurrency limits, execute inside isolated Kubernetes Job pods, and persist lifecycle state, attempt history, pod events, and record-level progress in MySQL.

## Repositories

| Repository | Description |
| :--- | :--- |
| [`job-orchestrator`](https://github.com/uconn-cse-sdp-2027-team13/job-orchestrator) | Multi-module Java 17 / Maven control plane (`common`, `producer`, `consumer`, `scheduler`, `status-tracker`, and `api`). |
| [`batch-workload`](https://github.com/uconn-cse-sdp-2027-team13/batch-workload) | Containerized Java 17 worker executed inside each Kubernetes Job pod to stream CSV files from object storage, validate records, batch-insert into MySQL, and checkpoint progress. |
| [`platform-infra`](https://github.com/uconn-cse-sdp-2027-team13/platform-infra) | Local Docker Compose stack (MySQL 8, Redis 7, RustFS), SQL schema migrations, and end-to-end walking skeleton automation. |
| [`project-reports`](https://github.com/uconn-cse-sdp-2027-team13/project-reports) | Weekly progress updates, meeting minutes, and sponsor/advisor summaries. |
| [`.github`](https://github.com/uconn-cse-sdp-2027-team13/.github) | Organization profile, default pull request template, and reusable GitHub Actions CI workflows. |

## Architecture Overview

1. **Submission (`producer` / `api`)** — Generates or accepts CSV input stored in S3/RustFS, records the `QUEUED` job in MySQL, and publishes a `JobMessage` to Redis Streams (`jobs:stream`).
2. **Dispatch (`consumer` + `scheduler`)** — Checks active-job concurrency capacity, consumes messages in FIFO order via a Redis consumer group, creates a Kubernetes `Job` (`backoffLimit: 0`) via Fabric8, and marks the job `DISPATCHED`.
3. **Execution (`batch-workload`)** — Streams the CSV from object storage, validates and loads batches into `account_payment`, updates `file_progress` checkpoints, and exits with standard codes (`0` success, `10` retriable, `20` non-retriable).
4. **Tracking & Resilience (`status-tracker`)** — Watches Kubernetes pod lifecycle events, reconciles state on startup, persists `job_attempt` and `pod_event` history in MySQL, and schedules retries or dead-letter transitions.

## Tech Stack

- **Language & Build:** Java 17, Maven (multi-module shaded JARs), JUnit 5
- **Orchestration & Runtime:** Kubernetes (`batch/v1` Jobs via Fabric8), Docker / Docker Compose
- **Messaging & Storage:** Redis Streams (Lettuce), MySQL 8.0 (HikariCP / JDBC), S3-compatible object storage (AWS SDK v2 / RustFS)
- **CI:** GitHub Actions

## Local Quick Start

Clone `platform-infra`, `job-orchestrator`, and `batch-workload` side by side in the same parent directory:

```text
<workspace>/
├── batch-workload/
├── job-orchestrator/
└── platform-infra/
```

Then run the walking skeleton script from `platform-infra`:

```bash
cd platform-infra
./scripts/demo-walking-skeleton.sh
```

See [`platform-infra`](https://github.com/uconn-cse-sdp-2027-team13/platform-infra) for prerequisites and configuration options.
