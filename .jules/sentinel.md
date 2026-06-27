## 2025-05-15 - [Timing Vulnerability in Cron API]
**Vulnerability:** Insecure direct string comparison (`!==`) was used to verify the `x-cron-secret` header in the automations cron route.
**Learning:** Standard string comparison in Node.js is not constant-time, allowing for potential byte-by-byte recovery of secrets via response-time deltas (timing attacks).
**Prevention:** Always use `crypto.timingSafeEqual` for comparing sensitive tokens or secrets. Ensure a length check is performed before the comparison to prevent `timingSafeEqual` from throwing on mismatched lengths.
