# Disposable domain sync

MailSure classifies disposable domains from a **vendored local snapshot** (`data/disposable-domains.txt`). Validation requests never download remote lists.

## Refresh

```bash
# Multi-source fail-safe replace (default)
npm run update:disposable

# Validate thresholds without writing
npm run update:disposable -- --dry-run

# Single allowlisted HTTPS URL (legacy / ops)
npm run update:disposable -- --url https://raw.githubusercontent.com/...
```

GitHub Action: `.github/workflows/update-disposable-domains.yml` (daily + `workflow_dispatch`) runs the sync and opens an automation PR on `chore/update-disposable-domains`. It does **not** push `main` and does **not** auto-merge. Concurrent runs are serialized (`concurrency` group). No PR is opened when the vendored file is unchanged. Free-provider data is never written.

### Required repository setting

YAML `permissions: contents/pull-requests: write` is **not** enough by itself. A repository admin must also enable:

**Settings → Actions → General → Workflow permissions → “Allow GitHub Actions to create and approve pull requests”**

Without that checkbox, the workflow can sync and push the automation branch, then fail with `GitHub Actions is not permitted to create or approve pull requests`. The branch is kept (`delete-branch: false`) so you can enable the setting and re-run, or open a PR manually from `chore/update-disposable-domains` → `main`.

## Sources

| Group | Upstream | Artifacts |
|-------|----------|-----------|
| A | disposable-email-domains/disposable-email-domains | Blocklist; allowlist when present (tip removed 2026-04 — sync falls back to last known commit) |
| B | disposable/disposable-email-domains | `domains.txt`, `domains_strict.txt`, `domains.json` |
| C | FGRibreau/mailchecker | `list.txt` |
| D | ivolo/disposable-email-domains | `index.json` (exact), `wildcard.json` (apex / `*.` → parent match) |

## Guarantees

- Parse → normalize → validate; reject malformed entries
- Wildcards stored as apex domains; runtime parent matching covers subdomains
- Upstream allowlist ∪ curated free providers are **never** written as disposable
- `data/free-email-providers.txt` is **never** overwritten by sync
- Atomic publish (temp → rename); abort if absolute min count or shrink-ratio checks fail
- Per-source soft-fail / error isolation; publish aborts if no blocklist data survives
- Deterministic merge: sources fetched with bounded concurrency (default 4); results kept in declaration order; fallback URLs tried in declared order; published domain list sorted

## Fetch security

| Control | Behavior |
|---------|----------|
| HTTPS + host allowlist | Only `raw.githubusercontent.com`, `cdn.jsdelivr.net`, `disposable.github.io` |
| Redirects | `redirect: 'error'` (fail-closed — no follow / no bounce off-allowlist) |
| Response size | Stream-enforced per-source cap (default 16 MiB). `Content-Length` is an early reject only; bodies without / lying length are still counted and aborted mid-stream |
| Timeouts | Per-request `AbortSignal.timeout` (default 60s) |
| Min-count / shrink | Absolute floor (`DISPOSABLE_SYNC_MIN_COUNT`) and shrink-ratio vs previous publish; abort leaves previous file |
| Concurrency | Bounded pool (~4); one source failure (oversize, HTTP error, parse error, timeout) does not cancel siblings |
| Runtime path | Sync is opt-in CLI / Action only — never on each validation request |
