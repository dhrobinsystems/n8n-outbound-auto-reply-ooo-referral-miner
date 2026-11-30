# n8n-outbound-auto-reply-ooo-referral-miner

An event-driven n8n workflow that ingests outbound reply webhooks from **Smartlead** or **Instantly**, classifies **Out-of-Office (OOO)** auto-replies, extracts return dates to snooze follow-up sequences until the prospect returns (plus buffer days), and mines mentioned alternate contacts (e.g., *"reach out to Sarah while I'm out"*) into **HubSpot** with Slack notifications.

```
+-----------------------------+     +------------------------------+     +-----------------------------+
| Smartlead / Instantly       | --> | Config & OOO / Referral      | --> | Filter: Confirmed OOO?      |
| Reply Webhook / Manual Test |     | Parser + Date Normalizer     |     +-----------------------------+
+-----------------------------+     +------------------------------+            |             |
                                                                           Yes  |             | No
                                                                                v             v
+-----------------------------+     +------------------------------+     +-----------------------------+
| Slack Alert on Snooze &     | <-- | HubSpot Contact Upsert +     | <-- | Safety Gate: Live Mode?     |
| Mined Referral Contacts     |     | Referral Contact Extraction  |     +-----------------------------+
+-----------------------------+     +------------------------------+            | Dry-Run
                                                                                v
                                                                     +-----------------------------+
                                                                     | Audit Log Dry-Run / Event   |
                                                                     +-----------------------------+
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

Cold outbound sequences waste prospects and burn sender reputation when automated follow-ups fire while a decision-maker is on PTO—or when valuable internal referrals mentioned inside OOO replies get buried in inbox threads instead of entering CRM pipeline.

| Engineering Concern | Naive Implementation Risk | How This Architecture Solves It |
| :--- | :--- | :--- |
| **Safe Rollout & Mutation Control** | Connecting a live reply webhook immediately pauses real prospects and creates CRM contacts from noisy auto-replies. | Enforces `OOO_MINER_DRY_RUN=true` by default so payloads, parsed return dates, and mined referrals can be inspected before enabling live writes. |
| **Missing Return Date Resilience** | Regex-only date extractors fail or return `NaN` when an OOO message says *"I'm away until next week"* without a calendar date. | Applies multi-format date parsing (ISO `YYYY-MM-DD`, `Month DD[, YYYY]`, relative weekday) and falls back cleanly to `DEFAULT_SNOOZE_DAYS` bounded by `MAX_SNOOZE_DAYS`. |
| **Return Buffer & Cap Guardrails** | Resuming a sequence on the exact morning a prospect returns can catch them in post-vacation catch-up overflow. | Adds `RETURN_BUFFER_DAYS` (default `+1` day) to the parsed return date while clamping maximum snooze duration to `MAX_SNOOZE_DAYS`. |
| **Referral & Alternate Contact Capture** | Prospects routinely name colleagues or team leads in OOO replies; manual copy-pasting loses warm internal leads. | Extracts explicit email addresses and named delegation phrases (*"reach out to..."*, *"loop in..."*, *"contact..."*) and maps provenance (`referred_by_email`). |
| **Idempotency & Payload Integrity** | Duplicate webhook deliveries can re-trigger downstream actions or overwrite state without traceability. | Generates a 16-character SHA-256 `event_hash` from sender, message ID, OOO flag, return/snooze dates, and extracted referrals and persists it on HubSpot (`ooo_last_event_hash`). |
| **API Transient Failure Recovery** | Brief outbound platform or HubSpot API hiccups drop sequence snoozes or contact updates. | Configures HTTP retry backoff (`maxTries: 3`) on outbound sequence snooze, HubSpot contact write, and Slack notification nodes. |

---

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Execution Flow

```text
[Webhook - Smartlead / Instantly Reply Event] ---+
                                                   +--> [Load & Normalize Engine Config]
[Manual On-Demand Payload Test] -------------------+                 |
                                                                     v
                                                 [Parse OOO Return Date & Mine Referrals]
                                                                     |
                                                                     v
                                                      [Filter - Confirmed OOO Reply?]
                                                       /                           \
                                                   (Yes)                           (No)
                                                     /                               \
                                                    v                                 v
                                     [Safety Gate - Live Mode Enabled?]   [Audit Log - Dry-Run / Non-OOO Event]
                                        /                         \
                                    (True)                     (False)
                                      /                             \
                                     v                               v
             [Smartlead - Snooze Follow-Up Sequence]     [Audit Log - Dry-Run / Non-OOO Event]
             [HubSpot - Update Prospect OOO & Snooze State]
                                     |
                                     v
                        [Split Mined Alternate Contacts]
                                     |
                                     v
                      [Safety Gate - Live Referral Upsert?]
                        /                                 \
                    (True)                               (False)
                      /                                     \
                     v                                       v
     [HubSpot - Create Mined Referral Contact]     [Audit Log - Dry-Run / Non-OOO Event]
                     |
                     v
     [Slack - Notify SDR / AE on OOO & Referrals]
```

### Mermaid Execution Flow

```mermaid
flowchart TD
    T1["Webhook - Smartlead / Instantly Reply Event"] --> CFG["Load & Normalize Engine Config"]
    T2["Manual On-Demand Payload Test"] --> CFG
    CFG --> PARSE["Parse OOO Return Date & Mine Referrals"]
    PARSE --> ISOOO{"Filter - Confirmed OOO Reply?"}
    ISOOO -- "No" --> AUD["Audit Log - Dry-Run / Non-OOO Event"]
    ISOOO -- "Yes" --> GATE{"Safety Gate - Live Mode Enabled?"}
    GATE -- "False" --> AUD
    GATE -- "True" --> SNOOZE["Smartlead - Snooze Follow-Up Sequence"]
    GATE -- "True" --> HSPROS["HubSpot - Update Prospect OOO & Snooze State"]
    HSPROS --> SPLIT["Split Mined Alternate Contacts"]
    SPLIT --> REFGATE{"Safety Gate - Live Referral Upsert?"}
    REFGATE -- "True" --> HSREF["HubSpot - Create Mined Referral Contact"]
    REFGATE -- "False" --> AUD
    HSREF --> SLACK["Slack - Notify SDR / AE on OOO & Referrals"]
```

### Stage-by-Stage Node Reference

1. **Triggers (`Webhook - Smartlead / Instantly Reply Event`, `Manual On-Demand Payload Test`)**
   - Exposes `POST https://your-n8n-instance.example/webhook/ooo-referral-miner` for Smartlead/Instantly email-reply webhooks and supports manual test runs.
2. **Config & Parsing (`Load & Normalize Engine Config`, `Parse OOO Return Date & Mine Referrals`)**
   - Normalizes sender email, sender name, subject, and HTML-stripped reply text across Smartlead and Instantly payloads.
   - Evaluates OOO patterns, parses explicit or relative return dates, computes `snooze_until_iso` (`return_date + RETURN_BUFFER_DAYS`, or `now + DEFAULT_SNOOZE_DAYS`, capped at `MAX_SNOOZE_DAYS`), and mines alternate contacts.
3. **OOO Classification & Safety Gates (`Filter - Confirmed OOO Reply?`, `Safety Gate - Live Mode Enabled?`, `Safety Gate - Live Referral Upsert?`)**
   - Routes non-OOO replies or dry-run executions to **Audit Log - Dry-Run / Non-OOO Event** without mutating external systems.
4. **Sequence Snooze & HubSpot Sync (`Smartlead - Snooze Follow-Up Sequence`, `HubSpot - Update Prospect OOO & Snooze State`, `Split Mined Alternate Contacts`, `HubSpot - Create Mined Referral Contact`)**
   - Pauses/snoozes the prospect's outbound sequence until `snooze_until_iso`, updates the prospect's HubSpot contact properties, and creates HubSpot contact records for mined referrals with provenance metadata.
5. **Rep Notification & Audit Trail (`Slack - Notify SDR / AE on OOO & Referrals`, `Audit Log - Dry-Run / Non-OOO Event`)**
   - Sends a concise Slack summary with detected return date, snooze target date, and mined referral count.

---

## Prerequisites & Required Scopes / Credentials

### Software & Runtime Requirements
- **n8n Version:** `v1.65.0` or newer.
- **Node.js `crypto` Access:** Ensure `NODE_FUNCTION_ALLOW_BUILTIN=crypto` (or `*`) is enabled in self-hosted n8n environments.
- **Webhook Reachability:** Public HTTPS n8n webhook endpoint configured in Smartlead/Instantly reply webhook settings.

### Required Credentials
- **HubSpot Private App (`YOUR_HUBSPOT_CREDENTIAL`):**
  - `crm.objects.contacts.read`
  - `crm.objects.contacts.write`
- **Outbound Sequencer (`YOUR_OUTBOUND_CREDENTIAL`):**
  - API key / token credential configured for your outbound platform (Smartlead API key or Instantly API key).
- **Slack Bot (`YOUR_SLACK_CREDENTIAL`):**
  - `chat:write` scope with access to `YOUR_SLACK_CHANNEL_NAME`.

### Required Custom HubSpot Contact Properties
Create these custom contact properties under **Settings -> Data Management -> Properties -> Contact**:

| Internal Name | Label | Field Type | Purpose |
| :--- | :--- | :--- | :--- |
| `ooo_status` | OOO Status | Single-line text | Set to `OOO_SNOOZED` when OOO reply is processed. |
| `ooo_return_date` | OOO Return Date | Single-line text | Parsed return date (`YYYY-MM-DD`) or empty if unstated. |
| `ooo_snooze_until` | OOO Snooze Until | Single-line text | Effective follow-up resume date (`YYYY-MM-DD`). |
| `ooo_last_event_hash` | OOO Last Event Hash | Single-line text | 16-char SHA-256 fingerprint of the processed OOO event. |
| `referred_by_email` | Referred By Email | Single-line text | Original out-of-office contact's email on mined referrals. |
| `referral_context` | Referral Context | Multi-line text | Audit note recording extraction phrase and return date. |

---

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Environment
1. Copy `.env.example` to `.env` and keep `OOO_MINER_DRY_RUN=true`.
2. Import `workflow.json` into n8n and bind `YOUR_HUBSPOT_CREDENTIAL`, `YOUR_OUTBOUND_CREDENTIAL`, and `YOUR_SLACK_CREDENTIAL`.

### Stage 2: Dry-Run Webhook Payload Test
1. Open the workflow in n8n and trigger a test event with a synthetic OOO payload (e.g., `zzz_TEST_alex@example.invalid`, *"I am out of office until December 14. Please reach out to Sarah at sarah.lee@example.invalid while I'm out."*).
2. Inspect **Parse OOO Return Date & Mine Referrals** and **Audit Log - Dry-Run / Non-OOO Event** to confirm `is_ooo: true`, `return_date_iso`, `snooze_until_iso`, and `referrals` match expectations while `dry_run` remains `true`.

### Stage 3: Controlled Live Cutover
1. Create the 6 custom HubSpot contact properties listed above.
2. Set `OOO_MINER_DRY_RUN=false` and `OOO_MINER_TEST_PREFIX=zzz_TEST_`.
3. Send a test event for a `zzz_TEST_` contact and verify sequence snooze, HubSpot contact update/creation, and Slack notification.
4. Clear `OOO_MINER_TEST_PREFIX=`, activate the workflow, register `https://your-n8n-instance.example/webhook/ooo-referral-miner` in Smartlead/Instantly for email reply events, and clean up `zzz_TEST_` records.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `OOO_MINER_DRY_RUN` | Boolean | `true` | When `true`, parses OOO replies and mines referrals without executing sequence snoozes, HubSpot writes, or Slack posts. |
| `OOO_MINER_TEST_PREFIX` | String | `""` | Optional staging identifier prefix (e.g., `zzz_TEST_`) for test verification. |
| `DEFAULT_SNOOZE_DAYS` | Integer | `7` | Fallback snooze duration in days when an OOO message does not state a parseable return date. |
| `RETURN_BUFFER_DAYS` | Integer | `1` | Extra buffer days added after a parsed return date before resuming follow-ups. |
| `MAX_SNOOZE_DAYS` | Integer | `45` | Upper cap in days to prevent multi-month or erroneous far-future date jumps. |
| `OUTBOUND_PLATFORM` | String | `smartlead` | Target outbound platform identifier (`smartlead` or `instantly`). |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Slack channel name or ID receiving OOO snooze and referral alerts. |

---

## Data / Payload / Field / Assertion Reference

### Normalized Extraction Output Schema

```json
{
  "sender_email": "zzz_TEST_alex@example.invalid",
  "sender_name": "Alex Rivera",
  "subject": "Automatic reply: Out of Office",
  "body_snippet": "I am out of office until December 14. Please reach out to Sarah while I'm out.",
  "campaign_id": "1001",
  "lead_id": "2002",
  "is_ooo": true,
  "return_date_iso": "2026-12-14",
  "snooze_until_iso": "2026-12-15",
  "snooze_until_unix": 1797292800,
  "referrals_found": 1,
  "referrals": [
    {
      "first_name": "Sarah",
      "last_name": "",
      "full_name": "Sarah",
      "email": "sarah@example.invalid",
      "source_phrase": "reach out to Sarah"
    }
  ],
  "event_hash": "7c9e2a41b608e3d4",
  "processed_at": "2026-11-30T09:54:00.000Z"
}
```

### Date & Referral Extraction Rules
- **Return Date Precedence:** ISO `YYYY-MM-DD` -> `Month DD[, YYYY]` (rolls to next year if past in current year without explicit year) -> relative weekday (`back/returning Monday` / `next Monday`) -> `DEFAULT_SNOOZE_DAYS` fallback.
- **Clamping:** Both parsed return dates and buffered snooze dates are capped at `now + MAX_SNOOZE_DAYS`.
- **Referral Deduplication:** Deduplicates extracted emails case-insensitively and excludes the OOO `sender_email` and `example.com` dummy addresses.

---

## Error Handling, Rate Limits & Edge Cases

- **Missing Sender Email or Empty Reply Body:** **Parse OOO Return Date & Mine Referrals** throws a descriptive validation error so malformed webhook deliveries are visible in execution logs rather than silently corrupting contacts.
- **Non-OOO Replies (Out-of-Scope / Bounce / Regular Reply):** **Filter - Confirmed OOO Reply?** routes non-OOO messages to **Audit Log - Dry-Run / Non-OOO Event** without pausing active sequences.
- **Zero Referrals Found:** **Split Mined Alternate Contacts** returns `[]` cleanly when no alternate contact or delegation phrase is present, still completing sequence snooze and prospect HubSpot update.
- **HTTP Retries:** Outbound sequence, HubSpot, and Slack HTTP Request nodes include retry settings (`maxTries: 3`) for transient network or rate-limit responses.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
| :--- | :--- | :--- |
| Workflow stops at **Filter - Confirmed OOO Reply?** with `is_ooo: false` | Auto-reply uses phrasing not matched by default patterns (e.g., non-English OOO template or custom sign-off). | Inspect `body_snippet` in **Parse OOO Return Date & Mine Referrals** and add domain-specific OOO phrases to `oooPatterns`. |
| `return_date_iso` is `null` despite a date in the email | Date format is numeric slash (`12/14/2026`) or outside current regex rules. | Confirm `snooze_until_iso` still applies `DEFAULT_SNOOZE_DAYS` safely, or extend date parsing patterns in **Parse OOO Return Date & Mine Referrals**. |
| HubSpot returns `400 PROPERTY_DOESNT_EXIST` | Custom `ooo_*` or `referred_by_email` / `referral_context` contact properties are missing in HubSpot. | Create all 6 custom contact properties listed in [Prerequisites](#required-custom-hubspot-contact-properties). |
| No changes applied to Smartlead or HubSpot | `OOO_MINER_DRY_RUN` is still set to `true`. | Set `OOO_MINER_DRY_RUN=false` after completing sandbox verification. |

---

## Repository Layout

```text
n8n-outbound-auto-reply-ooo-referral-miner/
├── .env.example              # Safe environment variable template for dry-run, snooze rules, and platform
├── .gitignore                # Excludes .env secrets, local logs, n8n state, and OS/editor files
├── CHANGELOG.md              # Semantic version history following Keep a Changelog
├── DISCLAIMER.md             # Standalone automation risk & liability limitation notice
├── LICENSE                   # MIT License (2026 dhRobin Systems)
├── README.md                 # Full architectural guide, rules, setup steps, and troubleshooting
├── workflow.json             # Importable n8n workflow JSON definition
└── examples/
    └── sample-output.md      # Sanitized OOO extraction output, HubSpot payloads, and Slack alert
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

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-auto-reply-ooo-referral-miner`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
