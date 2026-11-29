# Sample Execution & Sanitized Output Reference

This document illustrates a sanitized sandbox execution of `n8n-hubspot-executive-weekly-revops-digest-generator` using synthetic placeholder values (`example.invalid`).

---

## 1. Sample Workflow Output Payload (`SANDBOX_MODE=true`)

```json
{
  "ok": true,
  "generated_at_utc": "2026-11-30T08:00:00.000Z",
  "telemetry_source": "SANDBOX_SAMPLE_TELEMETRY",
  "kpis": {
    "pipeline_velocity_usd_per_day": 4000,
    "open_pipeline_value_usd": 480000,
    "sla_compliance_pct": 91.3,
    "sla_breach_count": 4,
    "email_bounce_rate_pct": 1.5,
    "bounced_emails_count": 48,
    "workflow_error_count": 2,
    "quota_pacing_pct": 90,
    "closed_won_this_week_usd": 112500,
    "weekly_quota_target_usd": 125000
  },
  "exceptions": [],
  "delivery_status": {
    "mode": "SANDBOX_SIMULATED",
    "slack_dispatched": false,
    "email_dispatched": false,
    "simulated_channels": [
      "slack",
      "email"
    ]
  },
  "digest_brief": {
    "slack_text": "*Monday Morning Executive RevOps Brief*\n• *Pipeline Velocity:* $4,000/day (Open Pipeline: $480,000)\n• *Quota Pacing:* 90% ($112,500 / $125,000)\n• *SLA Compliance:* 91.3% (4 breaches)\n• *Email Bounce Rate:* 1.5% (48 bounced)\n• *Workflow Errors:* 2 error event(s)\n• *Exceptions:* None — all KPIs within guardrails",
    "email_recipient": "exec-briefs@example.invalid",
    "email_subject": "[Weekly RevOps Brief] Quota Pacing 90% | SLA 91.3% | Errors 2",
    "email_body_text": "WEEKLY EXECUTIVE REVOPS DIGEST\nGenerated At (UTC): 2026-11-30T08:00:00.000Z\nTelemetry Source: SANDBOX_SAMPLE_TELEMETRY\n\nPipeline Velocity (USD/day): 4000\nOpen Pipeline (USD): 480000\nQuota Pacing (%): 90% (112500 / 125000)\nSLA Compliance (%): 91.3% (Breaches: 4)\nEmail Bounce Rate (%): 1.5% (Bounced: 48)\nWorkflow Error Count: 2\nExceptions: None"
  }
}