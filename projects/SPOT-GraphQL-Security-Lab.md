# SPOT GraphQL Security Lab

**v0.3.0 | December 26, 2026**

## What it does

A localhost-only educational API lab using synthetic accounts and records to demonstrate and validate defensive controls.

## What I built

Session expiration and revocation; server-side access policies and ownership checks; data visibility rules; input validation; resource protection; audit reporting; SQLite persistence and database constraints.

## Engineering evidence

Imported local release validation records 233 passing tests, 0 failures, 2.32 seconds, 100% pass rate, commit e8972de. The report indicates verified file integrity and a clean working tree.

## Client value

Demonstrates API development, defensive control design, regression testing, safe error handling and validation reporting.

## Limits

Synthetic records, no production identity provider, no application-level database encryption, audit records are not tamper-resistant, and not intended for production deployment. The imported report is not independently authenticated.
