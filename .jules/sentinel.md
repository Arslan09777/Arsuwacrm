## 2025-05-15 - Standardizing WhatsApp Admin Security
**Vulnerability:** WhatsApp configuration and diagnostic endpoints lacked rate limiting and used inconsistent authentication checks, potentially allowing unauthorized access or denial-of-service through Meta API abuse.
**Learning:** Some endpoints manually checked `auth.getUser()` and profile linking instead of using the standardized `requireRole` helper. Diagnostic endpoints (`verify-registration`) that call external APIs are high-value targets for abuse and must be rate-limited even if they are read-only.
**Prevention:** Always use `requireRole` and `checkRateLimit` for any endpoint under `/api/whatsapp/config`. Use `toErrorResponse` to ensure consistent error shapes without leaking internals.
