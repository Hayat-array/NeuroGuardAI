# Frontend WebSocket dependency advisory and remediation

## Vulnerability

GitHub's advisory [GHSA-37g9-w4hg-h9qr](https://github.com/advisories/GHSA-37g9-w4hg-h9qr) (CVE-2026-140009) identifies a high-severity memory-exhaustion issue in the `ws` WebSocket package. Affected 8.x releases are below **8.23.0**.

The December 1, 2026 frontend npm audit failed because the old lockfile contained `ws@8.21.3`, which was vulnerable. It arrived through `socket.io-client` → `engine.io-client` → `ws`.

## Fix prepared in this pull request

- Retain the application's existing `socket.io-client@4.8.3` dependency and current app source.
- Add the **npm overrides** setting for `ws: ^8.23.0` in `frontend/package.json`, because `engine.io-client@6.6.6` declares `ws: ~8.21.0` and a normal transitive refresh would stay within the vulnerable release family.
- Update `frontend/package-lock.json` to install `ws@8.23.0`.
- Keep the security audit enabled, not bypassed.

The CI frontend job has passed on the dependency-update PR commit: `npm ci`, `npm audit --audit-level=high`, `npm run lint`, and `npm run build`. This validates the lockfile resolution and the automated frontend checks, not live Socket.IO connectivity or a Vercel deployment.

## After review

1. Review the dependency-only changes and rerun CI on the latest head commit.
2. Check real-time client/server connectivity manually or with integration tests.
3. Merge only after checking any Vercel preview deployment and production risk.
4. Re-run `npm audit` after future dependency updates; replace the override with a compatible upstream fix when one becomes available.
