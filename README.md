# blood-s3

[![CI](https://github.com/danieljohnmorris/blood-s3/actions/workflows/ci.yml/badge.svg)](https://github.com/danieljohnmorris/blood-s3/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-blood--s3-dc1f3a)](https://danieljohnmorris.github.io/blood-s3/)
[![blood.so](https://img.shields.io/badge/blood.so-listed-dc1f3a)](https://blood.so/project/danieljohnmorris--blood-s3/?utm_source=github&utm_medium=badge)
[![Blood](https://img.shields.io/badge/blood-0.0.26-8B0000)](https://blood-lang.org)
[![Zero FFI](https://img.shields.io/badge/FFI-zero%20C%2FCRT-brightgreen)](./package.blood)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

**Pure-Blood S3, Cloudflare R2, and MinIO object storage client (`namespace s3`) for [Blood](https://github.com/anomalyco/blood) (`v0.0.26`).**

Built directly on Blood's `std.crypto` (SHA-256 / HMAC-SHA256), `std.enc` (Base64), `pkg/http`, and `pkg/xml` — **zero C/CRT FFI**, deterministic AWS SigV4 signing verified byte-for-byte against official AWS test vectors, and unit-testable via `http.Client.Stub`.

- **Documentation (v0.2.0):** [danieljohnmorris.github.io/blood-s3/](https://danieljohnmorris.github.io/blood-s3/)

## Features

- **AWS SigV4 (`AWS4-HMAC-SHA256`):** Byte-for-byte verified against official AWS S3 `GET Object` and `Presigned URL` test vectors, strict input validation at the public signing boundary, STS `session_token` support, and redacted `Show` on `Credentials`, `SignedHeaders`, and `GetObjectOutput`.
- **AWS S3, Cloudflare R2, and S3-compatible providers:** `S3Config.aws(...)`, `S3Config.cloudflare_r2(account_id, bucket, creds)`, and `S3Config.custom(...)` with HTTPS enforced by default (`allow_http: false`) and TLS-safe dotted-bucket / IP-literal addressing checks.
- **Full Object & Multipart API:**
  - `get_object`, `get_object_range` (validates HTTP `206` and `Content-Range`)
  - `head_object`, `put_object` (requires non-empty `ETag`), `delete_object`
  - `delete_objects` (up to 1,000 keys, sends Base64 `x-amz-checksum-sha256`, returns full `DeleteObjectsResult` with per-object errors)
  - `copy_object` (parses `<CopyObjectResult>`, detects HTTP 200 embedded `<Error>`)
  - `list_objects_v2` (requests `encoding-type=url`, decodes keys/prefixes while keeping `NextContinuationToken` opaque)
  - `create_multipart_upload`, `upload_part`, `complete_multipart_upload` (detects HTTP 200 embedded `<Error>`), `abort_multipart_upload`
- **Pure Presigned URLs:** `presign_get` and `presign_put` require zero network calls, preserve leading-slash object keys, and enforce AWS's `1..=604800`s (7-day) expiry window.
- **Strict, Bounded XML Codec:** Depth-aware, root-validated state machine over `pkg/xml` with `std.bytes.Bytes` field accumulators, `with_max_response_bytes` enforced at the HTTP transport boundary, and overflow-checked `parse_u64_strict`.

## Install

```sh
blood pkg add github:danieljohnmorris/blood-s3@v0.2.0
```

## Quick start

```blood
let creds = s3.Credentials.new(access_key, secret_key)
let cfg = s3.S3Config.cloudflare_r2("my-account-id", "my-bucket", creds)?

let put_out = s3.put_object(cfg, "hello.txt", std.bytes.of_str("hello world").view_of(), "text/plain")?
let obj = s3.get_object(cfg, "hello.txt")?
let listed = s3.list_objects_v2(cfg, s3.ListOptions.new())?
let del = s3.delete_objects(cfg, ["hello.txt"])?

// Pure presigned URL (no network call)
let url = s3.presign_get(cfg, "hello.txt", 3600, std.time.Timestamp { ns: std.time.wall_ns() })?
```

## Security model & trust boundaries

- **Endpoint trust boundary:** `S3Config.endpoint` determines where signed requests, session tokens, and object payloads are sent. Treat endpoint configuration as privileged operator input—never bind it directly to untrusted user input without an allowlist.
- **Status & embedded-error validation:** Operations validate exact expected HTTP status codes (rejecting `3xx` redirects rather than treating them as success) and detect AWS HTTP `200 OK` embedded `<Error>` documents in `copy_object` and `complete_multipart_upload`.
- **Transport response caps:** Control-plane XML requests set `max_response_bytes = MAX_XML_RESPONSE_BYTES` (8 MiB) on `http.ClientRequest`; `get_object` enforces `cfg.max_object_bytes` (default 64 MiB).
- **Buffered downloads & uploads:** `get_object` enforces `cfg.max_object_bytes` (default 64 MiB) at the HTTP transport boundary; use multipart uploads for large objects.

## Verification

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Contributing & Security

- See [CONTRIBUTING.md](./CONTRIBUTING.md) for local verification and PR guidelines.
- See [SECURITY.md](./SECURITY.md) for vulnerability reporting.

## License

MIT — Copyright (c) 2026 Daniel John Morris
