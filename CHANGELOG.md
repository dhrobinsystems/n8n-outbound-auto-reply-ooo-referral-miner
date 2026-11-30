# Changelog

All notable changes to `n8n-outbound-auto-reply-ooo-referral-miner` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-30

### Added
- **OOO Reply Classifier & Return Date Extractor:** Added multi-pattern Out-of-Office detection and return-date parsing (ISO `YYYY-MM-DD`, `Month DD[, YYYY]`, and relative weekdays) with fallback snooze (`DEFAULT_SNOOZE_DAYS`), return buffer (`RETURN_BUFFER_DAYS`), and upper bound (`MAX_SNOOZE_DAYS`).
- **Alternate Contact / Referral Miner:** Added extraction of explicit email addresses and named delegation phrases (e.g., *"reach out to Sarah"*) with `referred_by_email` and `referral_context` metadata for HubSpot contact creation.
- **Outbound Sequence Snooze & HubSpot Sync:** Added sequence snooze call, HubSpot prospect OOO property update, and referral contact creation behind `OOO_MINER_DRY_RUN=true` default safety gates.
- **Event Fingerprinting & Slack Alerts:** Added SHA-256 event hashing (`ooo_last_event_hash`), HTTP retry backoff, and Slack Block Kit notifications for snoozed prospects and mined referrals.
- **Complete Repository Documentation:** Added full architectural `README.md`, `DISCLAIMER.md`, `.env.example`, `.gitignore`, and sanitized `examples/sample-output.md`.