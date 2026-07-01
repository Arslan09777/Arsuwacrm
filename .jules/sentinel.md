## 2025-05-15 - RBAC and Rate Limiting for Sensitive Config API
**Vulnerability:** WhatsApp configuration endpoints (`POST`, `DELETE`) lacked explicit role-based access control and rate limiting.
**Learning:** In multi-user environments, simple authentication (checking if a user exists) is insufficient for sensitive configuration changes; explicit RBAC ensures only authorized roles (e.g., `admin`) can modify account-wide settings.
**Prevention:** Use standardized authorization helpers like `requireRole` and enforce rate limits on all mutation endpoints that interact with external APIs (like Meta's) to prevent abuse and resource exhaustion.
