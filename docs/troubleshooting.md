# Troubleshooting — MailSure MCP

## Process will not start (HTTP)

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Exits immediately mentioning `OPENVERIFY_HTTP_AUTH_TOKEN` | Non-loopback bind without token | Set a strong token, or bind `127.0.0.1` for local-only |
| Compose fails on interpolation | Token unset in `.env` | `echo 'OPENVERIFY_HTTP_AUTH_TOKEN=…' >> .env` |
| Port in use | Another process on `OPENVERIFY_HTTP_PORT` | Change port or stop the other listener |
| `ENOENT` / `EACCES` mkdir `/var/task/data/runtime` | Defaults resolved under read-only Enzonic/Lambda package root | Prefer `OPENVERIFY_EPHEMERAL_STORAGE=true`; MailSure also **auto-remaps** when paths resolve under `/var/task` / `/var/runtime`. Or point `OPENVERIFY_DATA_DIR` / DB / upload / output at a writable path |
| `503 · App failed to start` / `STARTUP_FAILED` on Enzonic | Process exited before listen (often missing `OPENVERIFY_HTTP_AUTH_TOKEN` on non-loopback, or storage mkdir under `/var/task`) | Set token + ephemeral (or redeploy build with auto-remap); confirm `GET /health` returns HTTP **200** JSON — not the Enzonic HTML error page |

## Enzonic / Lambda `/var/task` ENOENT

Enzonic Deploy and AWS Lambda package the app under **`/var/task`**, which is **read-only**. Relative defaults (`./data/runtime`) become `/var/task/data/runtime`. MailSure remaps those paths into `os.tmpdir()` when `OPENVERIFY_EPHEMERAL_STORAGE=true` **or** when configured paths resolve under `/var/task` / `/var/runtime` (auto-detect). Render’s explicit `/data` paths are unchanged. See [mailsure-website.md](mailsure-website.md#enzonic-deploy-website-api--cors) for the website API + CORS env list.

### Exact Enzonic dashboard steps (when `/health` is still 503)

1. Open the Enzonic Deploy dashboard for `email-validation-tool.enzonic.dev`.
2. Confirm the deployment builds from **`main`** (or the PR that includes auto-ephemeral remap) and **Redeploy** after merge.
3. Set environment variables (do not paste secrets into chat/tickets):
   - `OPENVERIFY_TRANSPORT=http`
   - `OPENVERIFY_EPHEMERAL_STORAGE=true` (recommended even with auto-remap)
   - `OPENVERIFY_HTTP_AUTH_TOKEN=<strong-secret>` (**required** for non-loopback / `0.0.0.0`)
   - `OPENVERIFY_WEBSITE_API_ENABLED=true`
   - `OPENVERIFY_CORS_ORIGINS=https://eneelkant.github.io`
   - `OPENVERIFY_ALLOWED_HOSTS=localhost,127.0.0.1,email-validation-tool.enzonic.dev`
4. Redeploy, then verify: `curl -sS -o /dev/null -w '%{http_code}\n' https://email-validation-tool.enzonic.dev/health` → **200** with JSON body (not HTML `STARTUP_FAILED`).

HTTP mode binds the listener **before** SQLite initialization so cold-start probes can hit `/health` (`status: "starting"`, HTTP 200). Use `/ready` for true readiness (`200` only after SQLite + disposable dataset load). DB-dependent `/api/*` and MCP routes return `503` until ready.

## MCP client cannot connect (STDIO)

1. Confirm `npm run build` produced `dist/index.js`.
2. Use an **absolute** path in Claude Desktop configs.
3. Ensure the client’s cwd can resolve relative `dist/…` (Cursor/Gemini).
4. Check client logs for stderr from MailSure MCP (`OPENVERIFY_LOG_LEVEL=debug`).
5. Never write banners to stdout in wrappers — stdout is the MCP wire.

## HTTP 401 / 403

- **401** — missing or wrong Bearer token on `/mcp`.
- **403 Invalid Host** — `Host` header not in `OPENVERIFY_ALLOWED_HOSTS`. `X-Forwarded-Host` alone will not whitelist an evil Host.

## Validation surprises

| Observation | Explanation |
|-------------|-------------|
| `valid_domain` but mail bounces later | Domain/MX OK ≠ mailbox proof (SMTP off by default) |
| `temporary_error` | DNS/SMTP transient failure — retry; do not mark invalid |
| `disposable` false for a known throwaway | Local list stale — run `npm run update:disposable` (multi-source, fail-safe) or wait for the daily automation PR; keeps prior file on failure |
| Free webmail marked disposable | Should not happen — allowlist + free list win; check `data/free-email-providers.txt` (never overwritten by sync) and refresh disposable so overlaps are stripped |
| SMTP always `not_checked` | Expected unless `OPENVERIFY_SMTP_ENABLED=true` |

## CSV jobs

| Symptom | Fix |
|---------|-----|
| `Email column "…" not found` | Only when preferred `email_column` is set; pass a real header or omit it (auto-detect / first-column fallback) |
| Wrong column validated | Nonstandard headers without `email_column` fall back to the **first** column — set `email_column` explicitly |
| Job `failed` on huge file | Check `OPENVERIFY_MAX_CSV_BYTES` |
| Job stuck `running` | Check disk for output path; cancel via `cancel_validation_job` |
| Path rejected | Stay under upload/output **or** `OPENVERIFY_DATA_DIR` / process CWD allowlists (see [security-config.md](./security-config.md#csv-path-allowlists)) |

## Docker (when available)

```bash
# Required token
echo 'OPENVERIFY_HTTP_AUTH_TOKEN=change-me-to-a-long-random-value' >> .env
docker compose up --build
curl -sS http://127.0.0.1:8787/health
curl -sS -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:8787/mcp \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"ping"}'   # expect 401 without Authorization
docker compose down
```

## Useful commands

```bash
npm run typecheck && npm test && npm run build
node dist/index.js --transport stdio
node dist/index.js --transport http
npm audit --omit=dev
```
