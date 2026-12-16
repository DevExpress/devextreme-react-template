## Dependency audit alerts

Notes for the `resolve-audit-alerts` skill: fixing `pnpm audit` alerts with lockfile updates and scoped overrides.

### Conventions
- Commit message and PR title: `security: Fix pnpm audit alerts`, or something more specific for a single change, e.g. `security: Update semver (GHSA-rfgr-cjwv-66j6)`.
- PR: assign it to yourself, with no reviewers or labels. CODEOWNERS requests reviews.

### Checks CI runs
- `pnpm run build`. The deploy workflow runs `vite build`.

### Known quirks
Overrides that must stay (2026-12-16):
- `react-router@>=7.12.0 <8.3.0`: `react-router-dom` is pinned at 7.18.0, which pins the vulnerable `react-router` 7.18.0. Bumping `react-router-dom` to 7.18.7 (which pins `react-router` 7.18.7) would let the lockfile fix it instead.
- `minimatch@<11.0.1`: `eslint` is pinned at 10.8.0, whose `@eslint/config-array` uses minimatch 10, which has no fix. eslint 10.15.0 and later use `minimatch ^11`.
