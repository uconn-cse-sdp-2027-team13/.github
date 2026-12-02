# Queue-Based Job Orchestration on Kubernetes

**UConn CSE Senior Design Project (2026-2027) - Team 13**

A fault-tolerant, queue-driven batch job orchestration platform built on Kubernetes. Jobs reference CSV datasets stored in S3-compatible object storage, flow through Redis Streams in FIFO order under configurable concurrency limits, execute inside isolated Kubernetes Job pods, and persist lifecycle state, attempt history, pod events, and record-level progress in MySQL.

## Repositories

| Repository | Contents |
| :--- | :--- |
| [`job-orchestrator`](https://github.com/uconn-cse-sdp-2027-team13/job-orchestrator) | Multi-module Java 17 Maven project (`common`, `producer`, `consumer`, `scheduler`, `status-tracker`, and `api`) with shaded executable JARs, JUnit 5 tests, and GitHub Actions CI. |
| [`batch-workload`](https://github.com/uconn-cse-sdp-2027-team13/batch-workload) | Containerized Java 17 Maven worker (`Dockerfile`, `src/`, `pom.xml`) run inside each Kubernetes Job pod to stream CSVs from S3-compatible storage (or `/data` locally), validate records, batch-insert into MySQL, and checkpoint progress. |
| [`platform-infra`](https://github.com/uconn-cse-sdp-2027-team13/platform-infra) | Docker Compose stack (`compose/docker-compose.yml` for MySQL 8.0, Redis 7, and RustFS), SQL schema migrations (`migrations/`), and local setup/demo scripts (`scripts/`). |
| [`project-reports`](https://github.com/uconn-cse-sdp-2027-team13/project-reports) | Weekly progress update PDFs (`sdp_t13_meeting_updates_*.pdf`) tracking sprint milestones, architectural updates, and upcoming board tasks. |
| [`.github`](https://github.com/uconn-cse-sdp-2027-team13/.github) | Organization profile (`profile/README.md`), default `PULL_REQUEST_TEMPLATE.md`, and reusable Java 17 Maven CI workflow (`.github/workflows/reusable-ci.yml`). |

## Architecture Overview

```text
producer / api  -->  RustFS (S3) + MySQL + Redis Streams (jobs:stream)
                                                   |
                                                   v
status-tracker  <--  Kubernetes Pod  <--  consumer + scheduler
```

1. **Submission (`producer`, `api`)**: Generates or accepts CSV input stored in S3-compatible storage (RustFS locally), inserts a `QUEUED` job row in MySQL, and publishes a `JobMessage` to Redis Streams (`jobs:stream`). `api` also exposes HTTP endpoints for job submission, status/attempt/event queries, and health checks.
2. **Dispatch (`consumer`, `scheduler`)**: Checks active-job concurrency limits in MySQL, reads messages in FIFO order via a Redis consumer group, submits a Kubernetes `batch/v1` Job (`backoffLimit: 0`) through Fabric8, and marks the job `DISPATCHED`.
3. **Execution (`batch-workload`)**: Streams the CSV from object storage, validates rows, batch-inserts into `account_payment`, updates `file_progress` checkpoints, and exits with standard codes (`0` success, `10` retriable, `20` non-retriable).
4. **Tracking (`status-tracker`)**: Lists and watches labelled Kubernetes pods, records `pod_event` and `job_attempt` rows in MySQL, reconciles missed events on startup/reconnect, and drives `RUNNING`, `SUCCEEDED`, `RETRY_WAIT`, and `DEAD_LETTERED` state transitions.

## Tech Stack

- **Language & Build:** Java 17, Maven (multi-module shaded JARs), JUnit 5
- **Orchestration & Runtime:** Kubernetes (`batch/v1` Jobs via Fabric8), Docker, Docker Compose
- **Messaging & Storage:** Redis Streams (Lettuce), MySQL 8.0 (HikariCP / JDBC), S3-compatible object storage (AWS SDK v2 / RustFS)
- **CI:** GitHub Actions

## Local Quick Start

Clone `platform-infra`, `job-orchestrator`, and `batch-workload` side by side in the same parent directory:

```text
<workspace>/
|-- batch-workload/
|-- job-orchestrator/
`-- platform-infra/
```

Then run the walking skeleton script from `platform-infra`:

```bash
cd platform-infra
./scripts/demo-walking-skeleton.sh
```

See [`platform-infra`](https://github.com/uconn-cse-sdp-2027-team13/platform-infra) for prerequisites, `.env.example` settings, and script options (`--records`, `--timeout`, `--skip-build`, `--keep-services`).
