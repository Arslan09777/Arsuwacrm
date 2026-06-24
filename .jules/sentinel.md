## 2025-05-15 - RBAC Standardization and Rate Limiting on WhatsApp API

**Vulnerability:** Inconsistent role enforcement and missing rate limiting on WhatsApp configuration and messaging API routes.
**Learning:** Some API routes only checked for authentication and account existence, skipping the formal RBAC roles (owner, admin, agent, viewer) defined in the codebase. This allowed any member of an account (including viewers) to potentially send messages or modify configuration if they knew the endpoint.
**Prevention:** Always use the standardized `requireRole(role)` helper in API routes to enforce RBAC. Combine it with `toErrorResponse(err)` to ensure secure error handling that doesn't leak stack traces. Apply `checkRateLimit` to all mutation-heavy or sensitive endpoints.
