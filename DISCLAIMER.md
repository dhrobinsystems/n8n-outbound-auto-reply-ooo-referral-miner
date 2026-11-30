```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-outbound-auto-reply-ooo-referral-miner`  
**Maintainer:** DH Robin Systems (`dhrobinsystems.com`)

---

## 1. Educational & Architectural Purpose Only

The n8n workflow definitions, text-parsing heuristics, date-normalization logic, configuration templates, and documentation in this repository (`n8n-outbound-auto-reply-ooo-referral-miner`) are provided strictly for **educational, reference, and architectural demonstration purposes**. They do not constitute legal, compliance, deliverability, sales, or guaranteed operational advice.

## 2. No Warranty & Limitation of Liability

To the maximum extent permitted by applicable law, this software and its accompanying documentation are provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied, including but not limited to implied warranties of merchantability, fitness for a particular purpose, accuracy, non-infringement, or uninterrupted availability.

In no event shall the author, contributors, or **dhRobin Systems** be liable for any direct, indirect, incidental, special, exemplary, punitive, or consequential damages (including, without limitation, unintended sequence pauses, missed follow-ups, inaccurate return-date parsing, erroneous CRM contact creation or overwrites, API rate-limit suspensions, spam/compliance violations, or business interruption) arising out of or in any way connected with the use, misuse, modification, or inability to use this repository, even if advised of the possibility of such damages.

## 3. Outbound Sequencing, CRM Mutation & Referral Extraction Risks

Automated reply processing and CRM contact creation carry inherent operational risks:

- **Heuristic Parsing Errors:** Natural-language OOO messages and delegation phrases vary widely; date parsers or referral extractors may misread dates, infer placeholder contact addresses, or capture signatures/disclaimers if not reviewed.
- **Unintended Sequence Snoozes or CRM Writes:** Disabling dry-run mode (`OOO_MINER_DRY_RUN=false`) or pointing webhooks at unverified campaigns can pause sequences unexpectedly or write properties/contacts to live HubSpot records.
- **API Rate Limits & Webhook Retries:** Bursting reply webhooks or misconfigured endpoints can trigger HTTP `429` or `5xx` errors across Smartlead, Instantly, HubSpot, or Slack.

You must test thoroughly in a sandbox/staging environment using `OOO_MINER_DRY_RUN=true` and synthetic test records (`zzz_TEST_`) before connecting to live outbound campaigns or production CRM data.

## 4. Regulatory, Privacy & Platform Terms Compliance

You are solely responsible for ensuring that your outbound messaging, auto-reply handling, and CRM contact creation comply with:

- Applicable data-protection, privacy, and anti-spam / commercial-electronic-message laws (including GDPR, CCPA/CPRA, CAN-SPAM, and CASL).
- Internal CRM data-governance and consent policies governing newly added referral contacts.
- The Terms of Service, Acceptable Use Policies, and API Rate-Limit Policies of **HubSpot**, **Smartlead**, **Instantly**, **Slack**, **n8n**, and any connected provider.

By downloading, importing, or executing any part of this repository, you acknowledge that you have read, understood, and accepted full responsibility for all operational outcomes.