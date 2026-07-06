# Sentinel Security Journal

## 2025-05-23 - [Security Enhancement] Standardized RBAC and Rate Limiting for WhatsApp Config API
**Vulnerability:** WhatsApp configuration endpoints (`POST`, `DELETE`) were accessible by any authenticated user without explicit role checks and lacked rate limiting.
**Learning:** Manual authentication and account resolution logic can lead to inconsistent security enforcement. Decentralized security checks are harder to audit and maintain.
**Prevention:** Always use standardized security helpers (`requireRole`, `getCurrentAccount`) and implement rate limiting for all sensitive or destructive operations. Centralize shared logic like `supabaseAdmin` to ensure consistency.
