## 2025-05-15 - Authorization Bypass in WhatsApp API Routes
**Vulnerability:** API routes (`whatsapp/templates/sync`, `whatsapp/templates/submit`, and `whatsapp/media/[mediaId]`) were performing authentication (`supabase.auth.getUser()`) but lacked Role-Based Access Control (RBAC).
**Learning:** Manual account resolution (`resolveAccountId`) was being used as a placeholder for tenancy, but it didn't check the `account_role`. This allowed 'viewer' roles to perform state-changing Meta API actions.
**Prevention:** Use the standardized `requireRole(role)` helper in all API routes. It enforces both authentication, tenancy, and the minimum required role in a single call.

## 2025-05-15 - Information Leakage in API Errors
**Vulnerability:** Catch blocks were returning `error.message` or logging full errors to the client, potentially exposing stack traces or database schema details.
**Learning:** Standardizing on `toErrorResponse(error)` ensures that only classified security errors (401/403) have their messages returned, while unknown errors are collapsed to a generic 500.
**Prevention:** Always wrap API route logic in a try/catch that returns `toErrorResponse(error)`.
