# Changelog

## v0.2.0 — 2026-12-29

### Added
- **Bounded exponential retry & jitter (`RetryConfig`, `S3Config.with_retry`, `is_retryable_status`, `retry_delay_ms`):** Automatic fresh-SigV4-signed retries on transient S3 `429`/`500`/`502`/`503`/`504`/`SlowDown`/`ServiceUnavailable`/`InternalError`/`RequestTimeout` responses with deterministic SplitMix64 full jitter and capped attempts (`MAX_RETRY_ATTEMPTS = 10`).
- **Property-based verification (`pkg/verify`):** Added 370 property trials verifying `retry_delay_ms` bounds, `uri_encode` / `uri_decode_s3_url` round-trip invertibility, and `canonical_query_string` permutation invariance (11/11 tests).

## v0.1.1 — 2026-12-29

### Security
- Hardened XML 1.0 validation, host canonicalization, batch deletes, and response checks (`738984d`).

## v0.1.0 — 2026-12-29
- Initial pure-Blood AWS S3, Cloudflare R2, and MinIO client release.
