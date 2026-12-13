# AetherGrid — Intelligent Cloud Control Plane

A polished, interactive portfolio demo for cloud engineering, distributed systems, SRE, and privacy-aware infrastructure.

## Run it
No Node.js, npm install, API key, or cloud account is required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Click **Simulate incident**, confirm, and observe regional traffic redistribution.
4. Click **Restore region** to complete the recovery sequence and record simulated RTO.

You can also serve it locally:
```bash
python3 -m http.server 8080
```
Then open http://localhost:8080.

## What it demonstrates
- Multi-region active-active topology (US West, EU Central, Asia Pacific).
- SLO-oriented observability: availability, p95 latency, request rate, replication lag, error budget.
- A simulated regional incident and traffic failover.
- Recovery workflow and measured recovery time objective (RTO) demonstration.
- Privacy/security controls: encryption at rest and in transit, PII redaction, policy-controlled replication.
- Event stream for health checks, routing decisions, key rotation, and replication checkpoints.
- Responsive interface for desktop and mobile.

## Important scope statement
This is a **front-end simulation**, not a production cloud control plane. Metrics are illustrative and no real cloud resources, customer data, network traffic, keys, or deployments are touched. The dashboard intentionally avoids pretending that mock telemetry is live infrastructure.

## Architecture
See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the system design, failure model, consistency trade-offs, and production evolution plan.

## Suggested interview walkthrough (3–5 minutes)
1. Start with the SLO panel: explain why availability alone is insufficient and why p95 latency and error budget matter.
2. Trigger a regional incident. Explain health quorum and why a single failed probe should not trigger failover.
3. Point out traffic redistribution. Discuss weighted, latency-aware routing and capacity headroom.
4. Restore the region. Explain recovery validation, gradual traffic ramp-up, and replication catch-up.
5. Finish with privacy controls: encryption, least privilege, PII minimization, key rotation, and region-aware data policy.

## Engineering extensions
- Replace simulated state with a typed API and event-driven backend.
- Add OpenTelemetry metrics/traces/logs and Prometheus-compatible exporters.
- Implement a policy engine for routing and data residency.
- Add chaos experiments with controlled blast radius and automated rollback.
- Persist incident timelines and SLO burn-rate alerts.
- Add contract tests, accessibility tests, and CI deployment.

## License
MIT — see `LICENSE`.
