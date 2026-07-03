## 2025-05-22 - [Standardized Authorization for WhatsApp API]
**Vulnerability:** Authorization bypass in `whatsapp/send` and `whatsapp/react` endpoints. These routes verified account membership but lacked explicit role checks (e.g., `agent`), allowing 'viewer' roles to potentially trigger external Meta API actions (sending messages/reactions) before Row-Level Security (RLS) could block the subsequent database persistence.
**Learning:** Manual authentication and profile lookup patterns are error-prone and often overlook role-based access control (RBAC) in favor of simple membership checks.
**Prevention:** Always use the standardized `requireRole(role)` helper in API routes to enforce both authentication and the minimum required role in a single, auditable call.
