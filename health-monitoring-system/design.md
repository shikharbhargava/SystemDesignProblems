# Edge Deployment Health Monitoring

## Goal

Collect health and application telemetry close to each edge cluster, keep monitoring useful during a WAN outage, and provide a centralized fleet view without moving raw camera data into the monitoring system.

## Topology

```text
Edge computes                    Per-site cluster                    Central server
─────────────                    ────────────────                    ──────────────
SNMP-managed devices ──SNMP──> Existing SNMP manager ─┐
Edge application ──OTLP/metrics───────────────────────┼─> Telemetry gateway
Cluster services ──metrics/health checks──────────────┘       │
                                                               ├─> Local dashboard/alerts
                                                               ├─> Durable disk buffer
                                                               └─mTLS outbound──> Ingest/API
                                                                                     │
                                                       fleet dashboard/alerts <──> Queue
                                                                                     │
                                                               Time-series store + inventory

Existing cluster DB/files ─────────────── separate, controlled sync ─────────────> Central DB/object store
```

See [architecture.svg](architecture.svg) for the architecture diagram.

## Components and responsibilities

### Edge computes

- The application exports counters, gauges, and histograms using OpenTelemetry metrics (OTLP) or a Prometheus scrape endpoint. Keep this separate from camera frames, video, and other application payloads.
- Give each compute a stable `compute_id`; attach its site, cluster, application, and deployment-version attributes at the collector.
- Expose liveness/readiness checks and an application heartbeat so a stopped process can be distinguished from an idle workload.

### Per-cluster collection and operations

- **Existing SNMP manager:** continue polling the managed hardware. Export its normalized poll results and poller health (last successful poll, timeout/error count) to the telemetry gateway. Avoid a second poller querying the same devices.
- **Telemetry gateway:** receive application metrics, SNMP metrics, and cluster service metrics; add canonical resource attributes; validate/drop disallowed high-cardinality labels; batch and forward.
- **Cluster service metrics:** collect the cluster DB's availability, connection saturation, storage, and replication status; backend and frontend health; and the gateway's own queue, disk, and export health. Prefer service-native metrics and health endpoints.
- **Local continuity:** maintain a bounded, disk-backed sending queue so a WAN outage does not immediately lose telemetry. Keep a local dashboard and site-critical alert evaluation available if central connectivity is lost. Set queue capacity and local retention from the expected outage window and available disk, and alert before the queue fills.
- Do not put monitoring writes into the application's transactional database by default. Keep the health path isolated so a busy or unavailable application DB cannot disable collection.

### Central server

- **Ingest/API:** authenticate each cluster, validate payloads and timestamps, enrich against cluster/device inventory, and rate-limit faulty or noisy senders.
- **Durable queue:** decouple ingest from storage and dashboard query load; make retries idempotent using stable resource identity and timestamp/series identity.
- **Telemetry store:** use a time-series-optimized store for metrics and a separate object store or log store only if structured events/logs are needed. Keep this workload separate from the existing central application DB unless there is a measured reason to combine them.
- **Inventory/configuration:** own cluster and compute identities, expected services, deployment versions, and collection policy. Distribute configuration to clusters as a separate, authenticated control path.
- **Fleet UI and alerting:** show per-site and fleet status, freshness, trends, and deployment comparisons. Alert on missing telemetry as well as bad measured values.
- Keep the existing cluster DB and file synchronization flow separate from telemetry ingestion. They have different payload sizes, consistency, retention, and recovery requirements.

## Telemetry to start with

| Source | Useful signals |
| --- | --- |
| SNMP-managed device | Reachability, uptime, CPU/memory/storage where supported, interface status/errors/traffic, temperature or power where supported, last poll time, SNMP timeouts/errors |
| Edge application | Process up/heartbeat, camera input state, frames received/processed/dropped, processing latency, errors, analytics jobs/results counts, model/version and processing queue depth |
| Cluster services | DB availability, connection count/saturation, replication/backup status where applicable, disk pressure; backend/frontend availability and request errors/latency; telemetry gateway health and buffer utilization |
| Central sync path | Last successful sync, pending bytes/items, sync duration/failures, and age of oldest pending item; track independently from health metrics transport |

SNMP OIDs and device-specific metric availability depend on the hardware MIBs and the metrics your SNMP manager already exposes. Start by exporting the manager's existing normalized metrics rather than duplicating vendor-specific polling logic.

## Data model and cardinality

Use a consistent resource identity on every point:

`tenant_id`, `site_id`, `cluster_id`, `compute_id` (when applicable), `device_id` (when applicable), `service`, `deployment_version`, `environment`.

Use metric names and units consistently, and include a timestamp and source. Put changing or unbounded values (per-frame IDs, image names, arbitrary URLs, raw analytics objects) in metrics labels. They create unbounded time-series cardinality and may expose sensitive data. If event-level detail is required, send it through a separately governed event/log path with sampling, access controls, and retention.

Example metric point:

```text
edge_frames_processed_total{
  site_id="site-17",
  cluster_id="cluster-a",
  compute_id="edge-03",
  service="vision-worker",
  deployment_version="2026.12.1"
} 128450
```

Use counters for cumulative work/errors, gauges for current state/queue depth, and histograms for latency. The central side can derive rates and percentiles.

## Data flow and failure behavior

1. The SNMP manager polls devices and exports normalized metrics; application binaries export their own metrics and health signals.
2. The cluster gateway adds identity, validates labels, batches data, and writes to its bounded local queue.
3. It forwards telemetry over an outbound mutually authenticated TLS connection. Prefer outbound-only cluster connectivity; do not require the central server to initiate connections into edge networks.
4. Central ingest validates and queues accepted data before acknowledging it. The gateway retries transient failures with backoff and removes queued data only after acknowledgment.
5. Dashboards show data freshness. If a cluster is silent, central alerting reports it as **unknown/stale**, not healthy. On recovery, buffered data is ingested with original timestamps.
6. If local storage is exhausted, apply an explicit policy: preserve recent health/critical signals, drop or aggregate lower-priority data, and emit a buffer-overflow alert. Never silently report successful delivery for discarded data.

## Security and operations

- Use SNMPv3 with authentication/privacy where supported; protect SNMP credentials and rotate them. If legacy devices require SNMPv2c, isolate the management network and treat community strings as secrets.
- Use per-cluster client certificates, TLS in transit, encryption at rest, least-privilege service identities, and role-based UI access.
- Do not collect image/video payloads or personally identifying analytics unless separately required and approved. Establish retention and deletion policies for telemetry and logs.
- Monitor the monitoring pipeline itself: collection success, last successful poll/export, queue depth/oldest age, disk usage, central ingest rejects, storage health, and alert delivery.
- Define alert thresholds from observed baselines. Start with hard failures (device/service down, no heartbeat, disk/queue near capacity, poll failures, sync stalled) before tuning anomaly alerts.

## Rollout

1. Inventory clusters, edge computes, SNMP device models/MIBs, and what the SNMP manager can export.
2. Agree on stable IDs, metric names/units, label allowlist, and which signals are metrics versus events/logs.
3. Pilot the gateway and central ingest on one cluster; test WAN loss, process restart, full buffer, and recovery/replay.
4. Add dashboards and alerts for freshness, device/application availability, processing health, cluster services, and sync lag.
5. Roll out by cluster, set queue/disk limits and retention from measured rates, and review cardinality and storage growth.

## Decisions to confirm during implementation

- Exact SNMP manager export interface, available OIDs, device count, and polling cadence.
- Number of clusters/computes, expected telemetry rate, and maximum WAN outage to support.
- Central storage and retention requirements, plus whether event/log telemetry is in scope.
- Required alert delivery channels and target detection/recovery times.
