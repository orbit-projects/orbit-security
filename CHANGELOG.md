# Changelog

All notable changes to `orbit-security` are recorded here. This project is in alpha; APIs may
change before a stable release.

## Unreleased

### Fixed

- Convert oversized integer values in rate-limit validation to the documented invalid-value
  result instead of leaking `OverflowError` from floating-point finiteness checks.

### Documentation

- Remove reserved distribution-name and workspace checkout instructions from the public README.
- Remove stale local test, lint, type-check, and build results from the development guide.
- Freeze the monotonic clock in fractional `Retry-After` rounding coverage so the expected header
  does not depend on interpreter and runner speed.
- Set pytest-asyncio's fixture loop scope explicitly to avoid relying on a changing default.
- Keep bounded in-process HTTP rate limiting as the initial cross-cutting security control.
- Move authentication and authorization capabilities to the new `orbit-auth` package.
- Document the supported Python 3.11–3.14 range.
