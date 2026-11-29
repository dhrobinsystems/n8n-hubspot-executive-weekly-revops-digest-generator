# Changelog

All notable changes to `n8n-hubspot-executive-weekly-revops-digest-generator` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-29

### Added
- **Weekly Executive RevOps Digest Workflow (`workflow.json`):** Added scheduled Monday morning digest generation compiling pipeline velocity, SLA compliance, email bounce rates, workflow error counts, and quota pacing.
- **Sandbox Mode & Threshold Exception Engine:** Added `SANDBOX_MODE=true` dry-run telemetry and threshold checks against `SLA_COMPLIANCE_TARGET_PCT`, `MAX_BOUNCE_RATE_PCT`, and `MAX_WORKFLOW_ERRORS`.
- **Slack & Email Delivery Gates:** Added `ENABLE_SLACK_DELIVERY` and `ENABLE_EMAIL_DELIVERY` delivery gates with fault-tolerant execution (`continueOnFail: true`).
- **Repository Documentation & Examples:** Added `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.