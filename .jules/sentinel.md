# Sentinel's Security Journal

## 2026-06-25 - Securing WhatsApp Configuration Endpoints
**Vulnerability:** WhatsApp configuration API routes lacked Role-Based Access Control (RBAC) and rate limiting. Any authenticated user (including `viewer` or `agent` roles) could modify or delete the account's integration, leading to potential service disruption or unauthorized registration attempts.
**Learning:** While Row-Level Security (RLS) protects the database rows, API routes that interact with external services (like Meta API) or perform critical mutations must explicitly enforce roles and rate limits to prevent abuse and privilege escalation.
**Prevention:** Standardize authorization using the `requireRole` helper. Always apply `RATE_LIMITS.adminAction` rate limiting to administrative mutations. Centralize error handling with `toErrorResponse` to avoid leaking stack traces.
