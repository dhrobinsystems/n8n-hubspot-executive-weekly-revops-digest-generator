# n8n-hubspot-executive-weekly-revops-digest-generator

**Automated n8n reporting workflow that compiles pipeline velocity, SLA compliance, bounce rates, workflow error counts, and quota pacing from HubSpot into a single Monday morning executive brief delivered via Slack and email.**

```
+-----------------------+       +----------------------------------------+       +-----------------------+
|  Monday Morning       | ----> |  n8n Executive Weekly RevOps Digest    | ----> |  Slack Executive /    |
|  Schedule Trigger     |       |  1. Workflow Config Node (No $env)     |       |  Channel Digest       |
|  (Mon 08:00 default)  |       |  2. Sandbox vs. Live Telemetry Fetch   |       +-----------------------+
+-----------------------+       |  3. KPI Math & Guardrail Evaluation    | ----> |  Executive Email      |
                                |  4. Sandbox vs. Live Delivery Gate     |       |  Digest (SMTP)        |
                                +----------------------------------------+       +-----------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Leadership and RevOps teams lose hours every Monday assembling weekly performance summaries across CRM dashboards, lead SLA logs, email deliverability reports, and workflow error histories—often discovering SLA slippage or automation failures too late in the week.

| Reporting & Ops Challenge | Manual / Ad-Hoc Failure Mode | Architectural Solution in This Workflow |
| :--- | :--- | :--- |
| **Fragmented Weekly Metrics** | Pipeline pacing, SLA compliance, bounce rates, and workflow errors live in separate views with inconsistent definitions. | Aggregates all five core metrics into one deterministic KPI payload and renders both Slack and email briefs from the same computed object. |
| **n8n Cloud & `$env` Restrictions** | Workflows relying on `$env` inside Code nodes fail with `access to env vars denied` on n8n Cloud or restricted self-hosted instances. | Stores all configuration parameters inside an editable **`Workflow Configuration (Edit Here)`** `Set` node (`typeVersion: 3.4`) so it runs immediately with zero `$env` dependencies. |
| **Division-by-Zero & Missing Data** | Empty deal sets or zero email volume cause `NaN` or `Infinity` in velocity or bounce-rate formulas. | Guards every denominator (`qualifiedDeals`, `slaTotal`, `delivered`, `quotaTarget`) with safe fallbacks before computing percentages or rates. |
| **Exception Highlighting** | Executives have to scan every number manually to spot SLA drops, bounce spikes, or workflow errors. | Compares computed metrics against `sla_compliance_target_pct`, `max_bounce_rate_pct`, and `max_workflow_errors` to surface clear exceptions. |
| **Safe Staging & Dry Runs** | Testing digest workflows on Monday morning risks spamming executive Slack channels or mailing lists. | Defaults to `sandbox_mode: true` using deterministic synthetic telemetry and simulated delivery until explicitly switched to live mode. |
| **Fault-Tolerant Delivery** | A transient Slack or SMTP error aborts the entire weekly digest run without recording execution state. | Configures `onError: "continueRegularOutput"` on external API/Slack/SMTP nodes so runs finish cleanly and emit structured status metadata. |

---

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### Visual Flow Diagram (Mermaid)

```mermaid
flowchart TD
    A["Monday Morning Digest Schedule"] --> B["Workflow Configuration (Edit Here)"]
    B --> C{"Gate: SANDBOX_MODE Telemetry?"}
    C -- "True (Default)" --> D["Load Sandbox RevOps Telemetry"]
    C -- "False (Live)" --> E["Fetch HubSpot Deals Snapshot"]
    E --> F["Normalize Live HubSpot Telemetry"]
    D --> G["Compute RevOps KPIs & Executive Brief"]
    F --> G
    G --> H{"Gate: SANDBOX_MODE Delivery?"}
    H -- "True (Default)" --> I["Simulate Slack & Email Delivery (Sandbox)"]
    H -- "False (Live)" --> J["Post Executive Digest to Slack"]
    J --> K["Send Executive Digest Email"]
    I --> L["Finalize Executive Digest Output"]
    K --> L
```

### Stage-by-Stage Node Breakdown

1. **Triggers, Config & Telemetry Collection**
   - **`Monday Morning Digest Schedule`** (`scheduleTrigger` v1.2): Triggers weekly on Mondays at `08:00` in your n8n instance timezone, or on demand via **Execute Workflow**.
   - **`Workflow Configuration (Edit Here)`** (`set` v3.4): Defines `sandbox_mode`, `enable_slack_delivery`, `enable_email_delivery`, `weekly_quota_target_usd`, `sla_compliance_target_pct`, `max_bounce_rate_pct`, `max_workflow_errors`, and `exec_email_recipient` directly on the canvas with no `$env` access required.
   - **`Gate: SANDBOX_MODE Telemetry?`** (`if` v2): Routes sandbox runs to **`Load Sandbox RevOps Telemetry`** and live runs to **`Fetch HubSpot Deals Snapshot`** (`POST https://api.hubapi.com/crm/v3/objects/deals/search`, `httpRequest` v4.2) + **`Normalize Live HubSpot Telemetry`**.

2. **KPI Calculation & Brief Formatting**
   - **`Compute RevOps KPIs & Executive Brief`** (`code` v2): Calculates `pipeline_velocity_usd_per_day`, `quota_pacing_pct`, `sla_compliance_pct`, `email_bounce_rate_pct`, and `workflow_error_count`, evaluates threshold exceptions, and builds both `slack_text` and `email_subject` / `email_body_text`.

3. **Sandbox Simulation, Delivery & Finalization**
   - **`Gate: SANDBOX_MODE Delivery?`** (`if` v2): Simulates Slack and email dispatch in **`Simulate Slack & Email Delivery (Sandbox)`** when `sandbox_mode` is `true`.
   - **`Post Executive Digest to Slack`** (`slack` v2.2) & **`Send Executive Digest Email`** (`emailSend` v2.1): Dispatches the digest to `YOUR_SLACK_CHANNEL_NAME` and `exec_email_recipient` in live mode with `onError: "continueRegularOutput"`.
   - **`Finalize Executive Digest Output`** (`code` v2): Produces the unified JSON summary containing `kpis`, `exceptions`, `delivery_status`, and `digest_brief`.

---

## Prerequisites & Required Scopes / Credentials

### Runtime & n8n Requirements
- **n8n Version:** `v1.40.0` or later (compatible with both n8n Cloud and self-hosted n8n).
- **Pre-Run Checklist:**
  - Confirm `sandbox_mode` is `true` in **`Workflow Configuration (Edit Here)`** before running manual tests.
  - Adjust `weekly_quota_target_usd` and threshold parameters (`sla_compliance_target_pct`, `max_bounce_rate_pct`, `max_workflow_errors`) to match your operating targets.
  - Confirm the n8n instance timezone matches your intended Monday morning schedule.

### HubSpot, Slack & SMTP Credentials
- **HubSpot Credential:** Private App or OAuth token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`) with `crm.objects.deals.read`.
- **Slack Credential (Optional):** Slack Bot token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) with `chat:write` for `YOUR_SLACK_CHANNEL_NAME`.
- **SMTP Credential (Optional):** SMTP credential (`YOUR_SMTP_CREDENTIAL` / `YOUR_SMTP_CREDENTIAL_ID`) for sending the executive digest email.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Import Workflow
1. In n8n, open **Workflows → Import from File** and select `workflow.json`.
2. Leave `sandbox_mode` set to `true` in **`Workflow Configuration (Edit Here)`**.

### Step 2: Run Zero-Credential Sandbox Test
1. Click **Execute Workflow** on the canvas without attaching external credentials yet.
2. Open **`Finalize Executive Digest Output`** and verify:
   - `ok` equals `true`.
   - `telemetry_source` equals `"SANDBOX_SAMPLE_TELEMETRY"`.
   - `kpis` includes computed values for `pipeline_velocity_usd_per_day`, `quota_pacing_pct`, `sla_compliance_pct`, `email_bounce_rate_pct`, and `workflow_error_count`.
   - `delivery_status.mode` equals `"SANDBOX_SIMULATED"` with `slack_dispatched: false` and `email_dispatched: false`.

### Step 3: Bind Credentials & Configure Targets
1. Attach your HubSpot credential to **`Fetch HubSpot Deals Snapshot`**.
2. Attach your Slack credential to **`Post Executive Digest to Slack`** (replacing `YOUR_SLACK_CHANNEL_NAME`) and SMTP credential to **`Send Executive Digest Email`**.
3. Update `exec_email_recipient` and `weekly_quota_target_usd` in **`Workflow Configuration (Edit Here)`**.

### Step 4: Controlled Live Cutover
1. Set `sandbox_mode` to `false`, and toggle `enable_slack_delivery` / `enable_email_delivery` to `true` in **`Workflow Configuration (Edit Here)`**.
2. Save and **Activate** the workflow, then run a single manual execution to verify Slack and email delivery before the Monday morning schedule fires.

---

## Configuration / Environment Variables & Parameters

All runtime settings are configured directly inside the **`Workflow Configuration (Edit Here)`** node (and mirrored in `.env.example` for documentation parity):

| Parameter (`Workflow Configuration` / `.env`) | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `sandbox_mode` / `SANDBOX_MODE` | Boolean | `true` | Yes | Uses sample telemetry and simulates Slack/email delivery when `true`. |
| `weekly_quota_target_usd` / `WEEKLY_QUOTA_TARGET_USD` | Number | `125000` | Yes | Weekly closed-won quota target in USD used to compute `quota_pacing_pct`. |
| `sla_compliance_target_pct` / `SLA_COMPLIANCE_TARGET_PCT` | Number | `90` | No | Minimum acceptable SLA compliance percentage before flagging a digest exception. |
| `max_bounce_rate_pct` / `MAX_BOUNCE_RATE_PCT` | Number | `3` | No | Maximum acceptable email bounce rate percentage before flagging a digest exception. |
| `max_workflow_errors` / `MAX_WORKFLOW_ERRORS` | Number | `5` | No | Maximum acceptable workflow error count before flagging a digest exception. |
| `exec_email_recipient` / `EXEC_DIGEST_RECIPIENT_EMAIL` | String | `exec-briefs@example.invalid` | Conditional | Target email address receiving the executive digest when email delivery is active. |
| `enable_slack_delivery` / `ENABLE_SLACK_DELIVERY` | Boolean | `false` | No | Enables live Slack digest posting when `sandbox_mode` is `false`. |
| `enable_email_delivery` / `ENABLE_EMAIL_DELIVERY` | Boolean | `false` | No | Enables live SMTP digest email sending when `sandbox_mode` is `false`. |

---

## Data / Payload / Field / Assertion Reference

### Core Computed KPI Fields

| Field | Type | Formula / Description |
| :--- | :--- | :--- |
| `pipeline_velocity_usd_per_day` | Number | `(qualified_deals * (open_pipeline_value_usd / qualified_deals) * (win_rate_pct / 100)) / avg_sales_cycle_days` |
| `quota_pacing_pct` | Number | `(closed_won_this_week_usd / weekly_quota_target_usd) * 100` |
| `sla_compliance_pct` | Number | `(sla_met_count / sla_total_leads) * 100` (defaults to `100.0` when `sla_total_leads === 0`) |
| `email_bounce_rate_pct` | Number | `(emails_bounced / emails_delivered) * 100` (defaults to `0.0` when `emails_delivered === 0`) |
| `workflow_error_count` | Number | Count of workflow error events recorded for the reporting window |

### Digest Brief Output Schema

```json
{
  "slack_text": "*Monday Morning Executive RevOps Brief*\n• *Pipeline Velocity:* $4,000/day (Open Pipeline: $480,000)\n...",
  "email_recipient": "exec-briefs@example.invalid",
  "email_subject": "[Weekly RevOps Brief] Quota Pacing 90% | SLA 91.3% | Errors 2",
  "email_body_text": "WEEKLY EXECUTIVE REVOPS DIGEST\nGenerated At (UTC): 2026-11-30T08:00:00.000Z\n..."
}
```

---

## Error Handling, Rate Limits & Edge Cases

- **Zero Denominators:** If `qualified_deals_count`, `sla_total_leads`, `emails_delivered`, or `weekly_quota_target_usd` is zero, the KPI node avoids division by zero and falls back to safe numeric defaults (`1`, `100.0%`, `0.0%`, or `1`).
- **HubSpot API Failure in Live Mode:** `Fetch HubSpot Deals Snapshot` uses `timeout: 15000` and `onError: "continueRegularOutput"`; if HubSpot returns an error, `Normalize Live HubSpot Telemetry` marks `telemetry_source: "LIVE_HUBSPOT_PARTIAL_FALLBACK"` and increments `workflow_error_events` rather than aborting.
- **Slack or SMTP Delivery Failure:** Both delivery nodes use `onError: "continueRegularOutput"` so a single failed channel does not block finalization.
- **No `$env` Dependency:** All configuration values live inside **`Workflow Configuration (Edit Here)`**, avoiding `access to env vars denied` errors in n8n Cloud or restricted self-hosted deployments.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Digest always shows sample numbers | `sandbox_mode` is still `true` in **`Workflow Configuration (Edit Here)`**. | Complete sandbox checks, then set `sandbox_mode` to `false` and save the workflow. |
| Live HubSpot fetch reports partial fallback | HubSpot credential lacks `crm.objects.deals.read` or is not selected on **`Fetch HubSpot Deals Snapshot`**. | Select your HubSpot credential in **`Fetch HubSpot Deals Snapshot`**, verify scopes, and re-run. |
| Slack or email digest is not sent in live mode | `enable_slack_delivery` or `enable_email_delivery` is `false`, or credentials/channel placeholders were not updated. | Set the relevant delivery flag to `true`, replace `YOUR_SLACK_CHANNEL_NAME`, and attach credentials. |
| Digest fires at an unexpected hour | n8n instance timezone differs from team local time. | Check your n8n workflow/instance timezone setting and adjust **`Monday Morning Digest Schedule`**. |

---

## Repository Layout

```text
n8n-hubspot-executive-weekly-revops-digest-generator/
├── workflow.json                 # Importable n8n v1/v2 weekly executive RevOps digest workflow
├── README.md                     # Full architectural documentation, KPI formulas, setup & troubleshooting
├── DISCLAIMER.md                 # Standalone liability limitation & CRM automation risk disclaimer
├── LICENSE                       # MIT License (© 2026 dhRobin Systems)
├── CHANGELOG.md                  # Semantic changelog starting at v1.0.0
├── .env.example                  # Sanitized environment configuration reference template
├── .gitignore                    # Ignores local secrets, .env files, test artifacts & OS files
└── examples/
    └── sample-output.md          # Sanitized sample weekly RevOps digest output payload & brief
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-executive-weekly-revops-digest-generator`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
