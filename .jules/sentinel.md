# Sentinel Security Journal

## 2025-05-14 - [Authorization Bypass in Broadcast API]
**Vulnerability:** The `/api/whatsapp/broadcast` endpoint verified account membership but not roles, allowing users with the `viewer` role to trigger outbound Meta API actions (sending mass messages).
**Learning:** Migration to multi-tenant architectures often leaves "membership checks" where "role checks" are required. A user being part of an account doesn't imply they have permission to perform all actions in that account.
**Prevention:** Use a centralized `requireRole(minRole)` helper instead of manual `getUser` + `profile` lookups in every API route. Standardize sensitive endpoints to fail-closed on role mismatch.
