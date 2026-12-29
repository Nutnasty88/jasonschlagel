# SPOT GraphQL Security Lab

**v0.7.0 · Mad Hatter Edition · December 29, 2026**

[Public repository](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab) · [Release](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.7.0)

## What it does

A localhost-only educational GraphQL API lab with synthetic accounts and records, designed to demonstrate and validate defensive security controls.

## What I built

- Session expiration, revocation and authenticated profile handling.
- Thread-safe session lifecycle management, atomic token rotation, account-wide revocation, credential-free inventory and optional per-account session limits.
- Server-side authorization, role-based access control, ownership and visibility rules.
- Input validation, bounded resource usage and sanitized errors.
- Absolute HTTP request reception deadlines, monotonic time accounting, configurable socket inactivity timeouts and positive finite timeout validation.
- Real loopback socket tests and repeated stability validation.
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

Demonstrates API development, defensive design, regression and real-socket testing, session lifecycle management, safe error handling, local persistence, transport timeout configuration and evidence-based reporting.

## Limits

Synthetic data only; no production identity provider, no application-level database encryption, audit records are not tamper-resistant at creation time, and unsigned snapshot manifests require independent trust. Sessions remain in memory, limits are per manager instance, and revocation does not cancel previously authorized in-flight requests. HTTP reception deadlines do not bound GraphQL execution or response writing. Not intended for production deployment. Passing tests demonstrate covered behavior rather than complete security.
