## 2025-05-15 - Constant-time secret comparison for cron endpoints
**Vulnerability:** Insecure string comparison (`!==`) was used for the `x-cron-secret` header in the automations cron route, making it susceptible to timing side-channel attacks.
**Learning:** While some routes (like flows cron) correctly implemented `timingSafeEqual`, the pattern wasn't applied consistently across all internal-only endpoints.
**Prevention:** Always use `timingSafeEqual` from `node:crypto` for secret/token comparisons. Ensure the pattern includes a length pre-check to avoid `timingSafeEqual` throwing on mismatching buffer lengths.
