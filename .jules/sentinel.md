## 2025-05-15 - [RBAC and Rate Limiting on Config Endpoints]
**Vulnerability:** Missing Role-Based Access Control (RBAC) and rate limiting on sensitive WhatsApp configuration endpoints.
**Learning:** Core configuration routes (`/api/whatsapp/config`) were relying on manual authentication checks and lacked explicit role enforcement (e.g., `admin` for mutations) and rate limiting, despite these patterns being established elsewhere in the codebase.
**Prevention:** Always use the standardized `requireRole` and `checkRateLimit` helpers for all API routes. Sensitive configuration changes must require the `admin` role.
