# Sentinel Security Journal

This journal records critical security learnings, vulnerability patterns, and prevention strategies for the wacrm project.

## 2025-05-22 - Missing Rate Limiting and Weak RBAC on Config Routes
**Vulnerability:** WhatsApp configuration API routes (/api/whatsapp/config and /api/whatsapp/config/verify-registration) lacked rate limiting and used inconsistent authorization checks. Specifically, POST/DELETE on config only checked for account existence rather than enforcing the 'admin' role.
**Learning:** Even internal settings routes are high-value targets for abuse (brute-forcing Meta tokens, DoS via Meta API limits, unauthorized configuration changes). Centralized auth helpers (requireRole) and rate limiters (checkRateLimit) are the first line of defense.
**Prevention:** Always use `requireRole('admin')` for destructive/configuration API routes and apply `RATE_LIMITS.adminAction` to all administrative endpoints.
