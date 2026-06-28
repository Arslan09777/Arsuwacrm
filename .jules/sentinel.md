## 2025-05-15 - [Constant-time secret comparison for cron endpoints]
**Vulnerability:** Timing attack on cron secret verification.
**Learning:** Using loose comparison (`!==`) for secrets allows attackers to recover tokens byte-by-byte via timing differences.
**Prevention:** Always use `crypto.timingSafeEqual` for secret or token comparisons, ensuring length checks are performed beforehand to avoid throws.
