# Observability & Logging Checklist

- [ ] **Structured Logs:** JSON format with timestamp, level, request ID, and context (zero PII or secrets).
- [ ] **RED Metrics:** Track Request Rate, Error Rate, and Duration (p50/p95/p99) for every service/endpoint.
- [ ] **Tracing:** Propagate trace IDs across API and background job boundaries.
- [ ] **Alerts:** Alert on user-facing symptoms (error spikes, latency, downtime), not noisy CPU blips.
- [ ] **Pre-Launch Gate:** Health check endpoint returns `200 OK` and dashboards show live traffic.