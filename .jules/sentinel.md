## 2025-05-14 - [RBAC and Rate Limiting on sensitive endpoints]
**Vulnerability:** Several sensitive WhatsApp API endpoints (POST /api/whatsapp/config, DELETE /api/whatsapp/config) were missing centralized RBAC checks and rate limiting, relying on manual account resolution.
**Learning:** Even with RLS, API routes should enforce centralized RBAC early (e.g., using `requireRole`) to prevent unauthorized actions and provide clear, consistent error responses.
**Prevention:** Always use `requireRole` and `checkRateLimit` on API routes that perform mutations or access sensitive third-party APIs.
