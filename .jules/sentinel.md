## 2025-05-15 - Standardized Auth and Rate Limiting for WhatsApp Config

**Vulnerability:** WhatsApp configuration API endpoints (`/api/whatsapp/config` and `/api/whatsapp/config/verify-registration`) lacked explicit RBAC checks (e.g., `admin` role) and rate limiting. They used manual, fragmented authentication logic that bypassed the project's standard security context helpers.

**Learning:** When developing API routes in a multi-tenant application with RBAC, it's easy to rely on "is there a user" checks while forgetting to enforce specific roles for destructive or sensitive configuration actions. Standardizing on a common set of auth helpers (`requireRole`) and rate-limiting patterns makes these security gaps easier to spot and fix.

**Prevention:** Always use `requireRole` or `getCurrentAccount` in API routes to establish a secure context. Apply `RATE_LIMITS.adminAction` to all administrative mutations (POST/PATCH/DELETE). Maintain a registry of sensitive endpoints and their required roles to ensure consistent protection.
