# Sample Execution Output & Payloads

This document illustrates sanitized input, extraction, HubSpot mutation, and Slack alert payloads for `n8n-outbound-auto-reply-ooo-referral-miner`.

---

## 1. Sample Inbound Reply Webhook Payload (Sanitized)

```json
{
  "campaign_id": "1001",
  "lead_id": "2002",
  "message_id": "msg-test-001",
  "from_email": "zzz_TEST_alex@example.invalid",
  "from_name": "Alex Rivera",
  "subject": "Automatic reply: Out of Office",
  "text": "Hi there, I am out of office until December 14. Please reach out to Sarah while I'm out or email sarah.ops@example.invalid for urgent items."
}