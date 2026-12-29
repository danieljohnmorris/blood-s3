# Contributing to `blood-s3`

Thank you for your interest in contributing to `blood-s3`!

## Requirements

- Blood toolchain `0.0.26` (`blood --version`)

## Local Verification

Before opening a pull request, make sure all verification gates pass cleanly:

```sh
blood check --all-errors
blood lint
blood test
BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1 blood test --release
```

## Guidelines

- Keep `blood-s3` pure Blood with zero C/CRT FFI.
- Never log or format `secret_access_key` or `session_token` in `Show` implementations or error strings.
- Validate all S3 inputs (buckets, keys, regions, expiry bounds, ranges) before signing or sending requests.
- Add regression tests (using `http.Client.Stub` and official SigV4 test vectors) for every bug fix or feature.
