# Frontend dependency audit finding

## Observed CI failure (December 1, 2026)

The repository's `CI` workflow completed with a failing `npm audit --audit-level=high` step in the frontend job. Backend unit/syntax checks, CodeQL analysis, and Python dependency audit completed successfully in that run.

The npm audit output reported a **high-severity `ws` memory-exhaustion denial-of-service advisory**, [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr), through `engine.io-client` and `socket.io-client`. The report counted 3 high-severity vulnerable package entries.

This document records the observed result; it does **not** claim the deployed application is exploitable or that the advisory is still present in newer dependency releases.

## Maintainer action checklist

1. In the `frontend/` directory, run `npm ci`, `npm audit --audit-level=high`, and `npm ls ws engine.io-client socket.io-client`.
2. Review the vulnerability details and check which upgraded `socket.io-client` / transitive dependency versions resolve it.
3. Prefer a compatible supported dependency update with the lockfile updated and committed. Do not blindly use `npm audit fix --force` because the report warned of a potentially breaking dependency change.
4. Confirm the frontend's real-time features work and `npm run build` and any tests succeed.
5. Rerun GitHub Actions and confirm the audit passes on the updated commit.

## Scope

This is remediation tracking only; **no package version, dependency lockfile, deployment setting or application behavior is changed here**.
