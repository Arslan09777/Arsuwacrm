## 2026-07-02 - [MEDIUM] Timing attack vulnerability in Automation Cron
**Vulnerability:** Automation cron endpoint used non-constant-time comparison for the `x-cron-secret` header.
**Learning:** Security fixes for timing attacks in one part of the codebase (e.g., Flows cron) were not consistently applied to other similar endpoints (Automations cron), despite reusing the same secret.
**Prevention:** Perform a codebase-wide audit for similar patterns when implementing security hardening in one module.
