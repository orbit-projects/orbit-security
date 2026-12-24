# Orbit Security: development

This package declares Python `>=3.11,<3.15`. The supported range in `pyproject.toml` does not
replace the evidence from hosted CI for each interpreter.

## Local checks

```bash
python -m pip install -e ../orbit-core
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
python -m build
```

`pytest` includes deterministic token accounting tests and ASGI middleware tests using
`orbit-testing`; no external service is required. The limiter's optional `now` argument exists to
make clock and refill behavior deterministic in tests. Application code should omit it and use the
monotonic clock.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 24 tests, Ruff
lint and format checks, strict mypy, and wheel/sdist builds pass on each interpreter. These
deterministic local checks do not establish hosted CI results or behavior under multi-process,
distributed, or production traffic.

## Contribution guidance

Keep state bounded and synchronized, validate all public configuration, and preserve unrelated
response headers. Add focused tests for invalid values, concurrent decisions, clock rollback,
eviction, rejected-request short-circuiting, response header behavior, and cancellation where a
change affects those paths. Document whether a control is process-local or distributed. New
identity or authorization behavior belongs in the corresponding capability package, not in this
rate-limiter module.

## Release readiness

The package manifest is currently `0.1.0a1`, and the upstream repository has no Git tag. Its CI
checks the Python 3.11–3.14 matrix, dependency audit, and built wheel/source distribution, but it has
no package-publishing workflow. CI installs both built archives into isolated targets and imports
the package outside the checkout on each supported Python version. CI build and installation checks
do not establish provenance for a release.

Before a release:

- Update the package version and replace the `Unreleased` changelog heading with a dated entry.
  Review the CPython range, Core and testing-tool dependency bounds, license metadata, and packaged
  README.
- Require hosted CI, including the dependency audit and wheel/source builds, on the exact release
  commit.
- Install and exercise the wheel and source distribution in clean environments against the
  supported Core version. Inspect archive contents and metadata, including `Requires-Python` and
  dependency bounds.
- Review the bounded in-process limiter's key trust assumptions, process-local scope, eviction,
  proxy configuration dependency, concurrency behavior, and denied-response headers. Keep claims
  about shared or distributed quotas outside this package unless a separately validated adapter is
  added.
- Add and review a protected publishing workflow with artifact provenance and short-lived
  credentials, such as trusted publishing with OIDC where the registry supports it. Verify registry
  ownership and release permissions before enabling publication.

Do not publish from a local checkout or describe a release as production-ready without evidence for
these gates and the deployment boundaries in the README and operations guide.
