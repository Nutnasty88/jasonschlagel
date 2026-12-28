# SPOT GraphQL Security Lab

**v0.5.0 · Mad Hatter Edition · December 27, 2026**

[Public repository](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab) · [Release](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.5.0)

## What it does

A localhost-only educational GraphQL API lab with synthetic accounts and records, designed to demonstrate and validate defensive security controls.

## What I built

- Session expiration, revocation and authenticated profile handling.
- Server-side authorization, role-based access control, ownership and visibility rules.
- Input validation, bounded resource usage and sanitized errors.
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

The public v0.5.0 regression record reports **431 passing tests and 21 passing subtests in 3.78 seconds**. The release CI run succeeded. The previous local v0.3.0 evidence is not independently authenticated.

- [v0.5.0 regression record](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/blob/main/evidence/v0.5.0-regression.txt)
- [v0.5.0 CI run](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/actions/runs/52199541641)
- [Release notes](https://github.com/Nutnasty88/SPOT-GraphQL-Security-Lab/releases/tag/v0.5.0)

## Client value

Demonstrates API development, defensive design, regression testing, safe error handling, local persistence and evidence-based reporting.

## Limits

Synthetic data only; no production identity provider, no application-level database encryption, audit records are not tamper-resistant at creation time, and unsigned snapshot manifests require independent trust. Not intended for production deployment. Passing tests demonstrate covered behavior rather than complete security.
