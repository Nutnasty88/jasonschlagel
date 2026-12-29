# SPOT GraphQL Security Lab

**v0.9.0 · Mad Hatter Edition · December 29, 2026**

[Public repository](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab) · [Release](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.9.0)

## What it does

A localhost-only educational GraphQL API lab with synthetic accounts and records, designed to demonstrate and validate defensive security controls.

## What I built

- Session expiration, revocation and authenticated profile handling.
- Thread-safe session lifecycle management, atomic token rotation, account-wide revocation, credential-free inventory and optional per-account session limits.
- Server-side authorization, role-based access control, ownership and visibility rules.
- Input validation, query resource checks and sanitized errors.
- Per-query resolver-call accounting and configurable limits from 1 to 32 calls, with independent budgets and HTTP/CLI enforcement.
- Absolute HTTP request reception deadlines, monotonic time accounting, configurable socket inactivity timeouts and positive finite timeout validation.
- Real loopback socket tests and repeated stability validation.
- Single-root mutation preflight validation before resolver execution.
- HTTP and persistent SQLite mutation rejection tests, including server restart verification.
- Privacy-conscious mutation rejection auditing with correlated sanitized client error references.
- Optional SQLite persistence with database constraints.
- Privacy-conscious structured audit reporting and offline dashboards.
- SHA-256 verification of local audit snapshots against a trusted manifest.
- Automated regression validation and GitHub Actions CI.

## Engineering evidence

| Release checkpoint | Automated tests passed | Additional subtests passed |
| --- | ---: | ---: |
| v0.3.0 | 233 | — |
| v0.4.0 | 338 | 21 |
| v0.5.0 | 431 | 21 |
| v0.5.1 | 431 | 21 |
| v0.6.0 | 476 | 21 |
| v0.7.0 | 504 | 31 |
| v0.8.0 | 538 | 69 |
| v0.9.0 | 557 | 69 |

The v0.9.0 public release records **557 passing automated
tests and 69 passing subtests in 6.72 seconds**, with 19 additional
tests compared with v0.8.0. All 115 release manifest entries
were verified locally. GitHub Actions preparation CI #13 and
final release CI #14 succeeded. The annotated release tag
resolves to commit `d3dd94b`.

- [v0.9.0 regression evidence](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.9.0/evidence/v0.9.0-regression-tests.txt)
- [v0.9.0 SHA-256 manifest](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.9.0/SHA256SUMS.txt)
- [Preparation CI #13](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52580647594)
- [Final release CI #14](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52580891827)
- [v0.9.0 release notes](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.9.0)

The v0.8.0 public release records **538 passing tests and
69 passing subtests in 5.85 seconds**, with 34 additional tests
compared with v0.7.0. All 112 release manifest entries were
verified locally. GitHub Actions preparation CI #11 and final
release CI #12 succeeded. The annotated release tag resolves
to commit `e2317f1`.

- [v0.8.0 regression evidence](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.8.0/evidence/v0.8.0-regression-tests.txt)
- [v0.8.0 SHA-256 manifest](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.8.0/SHA256SUMS.txt)
- [Preparation CI #11](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52574820420)
- [Final release CI #12](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52575185617)
- [v0.8.0 release notes](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.8.0)

The v0.7.0 public release records **504 passing automated tests and 31 passing subtests in 5.29 seconds**, with 28 more tests than v0.6.0. The 15 deadline tests passed on 20 consecutive local runs (300 test executions). Local release integrity verification passed all 106 manifest entries. GitHub Actions runs #9 (preparation commit) and #10 (final release commit d7672d0) succeeded.

- [v0.7.0 regression record](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.7.0/evidence/v0.7.0-regression-tests.txt)
- [Deadline stability record](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.7.0/evidence/v0.7.0-deadline-stability.txt)
- [SHA-256 manifest](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/v0.7.0/SHA256SUMS.txt)
- [Final release CI run](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52511051754)
- [v0.7.0 release notes](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.7.0)

The public v0.5.0 regression record reports **431 passing tests and 21 passing subtests in 3.78 seconds**. The release CI run succeeded. The previous local v0.3.0 evidence is not independently authenticated.

- [v0.5.0 regression record](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/main/evidence/v0.5.0-regression.txt)
- [v0.5.0 CI run](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52199541641)
- [v0.5.0 release notes](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.5.0)

## Client value

Demonstrates API development, defensive design, regression and real-socket testing, session lifecycle management, configurable query resolver budgets, mutation preflight validation, correlated security auditing, safe error handling, local persistence, transport timeout configuration and evidence-based reporting.

## Limits

Synthetic data only; no production identity provider, no application-level database encryption, audit records are not tamper-resistant at creation time, and unsigned snapshot manifests require independent trust. Sessions remain in memory, limits are per manager instance, and revocation does not cancel previously authorized in-flight requests. HTTP reception deadlines do not bound GraphQL execution or response writing. Resolver budgets apply to queries, not mutations, and do not bound execution time, CPU usage, memory usage or individual resolver costs. Mutation preflight validation is a structural single-root-field policy, not a general transaction rollback or execution-time guarantee. Not intended for production deployment. Passing tests demonstrate covered behavior rather than complete security.
