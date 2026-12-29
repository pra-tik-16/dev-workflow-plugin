---
name: live-logs
description: Configures structured logging, RED metrics, health checks, and actionable production alerts.
---

# Live Logs

You cannot fix what you cannot see. Follow `references/log-checks.md`.

## Rules
1. **Structured JSON Logs:** Include timestamp, log level, request ID, and error context—zero PII, passwords, or tokens.
2. **Track RED Metrics:** Monitor Request Rate, Error Rate, and Duration (p50/p95/p99) per endpoint.
3. **Health Endpoint:** Expose a fast `/health` endpoint that verifies app and database connectivity.
4. **Signal Over Noise:** Alert on real user impact (error spikes, latency, downtime), not harmless warnings.