# GitHub App stateless installation-token format — local audit and disposition

**Date:** 2026-11-28  
**Scope:** This repository only (`Afrikoba-Global`, branch `phase68-deposit-atomicity-fix`, HEAD `8b30113bc0781e2559100ff39837acc659e79d61`)  
**Authority:** Local read-only audit plus uncommitted workflow patch; no deployment, production access, live token issuance or workflow re-enablement

---

## 1. Changelog requirements checked

From GitHub's notices:

- New installation tokens are `ghs_`‑prefixed JWTs (`ghs_APPID_JWT`), roughly 520 characters, with two dots after the prefix. Length varies; clients must not assume 40 characters.
- Temporary per-request override on `POST /app/installations/:installation_id/access_tokens`:
  - `X-GitHub-Stateless-S2S-Token: enabled` → force stateless JWT token.
  - `X-GitHub-Stateless-S2S-Token: disabled` → force classic opaque token.
  - Absent or any other value → normal rollout behaviour.
- Recommended acceptance regex for both formats: `ghs_[A-Za-z0-9\.\-_]{36,}`.
- Storage columns must accept at least 520 characters; tokens must be treated as opaque strings.

Sources:

- <https://github.blog/changelog/2026-04-24-notice-about-upcoming-new-format-for-github-app-installation-tokens>
- <https://github.blog/changelog/2026-05-15-github-app-installation-tokens-per-request-override-header>
- <https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out>

---

## 2. What the repository actually contains

| Check | Command / pattern | Result |
|---|---|---|
| Literal `ghs_` token handling | Repo-wide grep for `ghs_` | **No matches** |
| GitHub App auth code | `app_id`, `APP_ID`, `private_key`, `PRIVATE_KEY`, `installation_id`, `INSTALLATION_ID`, `create-github-app-token`, `@octokit/auth-app` | **No GitHub App auth code found.** Only `SSH_PRIVATE_KEY` appears, for deployment SSH, unrelated to App installation tokens. |
| Token length assumptions | `token.length`, `token.length()`, `length === 40`, `VARCHAR(40)`/`CHAR(40)` columns named for tokens | **No token-length validation found.** The `VARCHAR(40)` hits are business fields (`reference`, `account_code`, `event_type`, `reason`, etc.), not access-token storage. |
| Token regexes | `ghs_[A-Za-z0-9]{36}`, `ghs_[A-Za-z0-9]{40}` | **No matches** |
| Override header usage | `X-GitHub-Stateless-S2S-Token` | **No matches** |
| Token storage columns | Schema/migrations scan for token columns | **No GitHub App installation-token storage columns found.** Session/device-token tables store application JWTs or device tokens, not `ghs_` installation tokens. |
| Workflow token consumption | All files under `.github/workflows/` | Standard `actions/checkout`, `setup-node`, `upload-artifact`, `appleboy/ssh-action` etc. only. No workflow mints, parses, truncates or validates a GitHub App installation token. |

### Disposition

No repository code or workflow imposes a hardcoded installation-token length, shape or regex. There is nothing in this repository that the `ghs_` JWT rollout can break through token parsing or storage. The temporary override header is not used because this repository does not call `POST /app/installations/:id/access_tokens`.

This is a **static audit**, not a live header test. Live validation with `enabled` and `disabled` requires GitHub App credentials (App ID + private key + installation ID) that are not present in this repository and were not provided. No live token was requested.

---

## 3. What was actually breaking `Uptime & Health Monitoring`

Recent failed scheduled runs `#407`, `#406`, `#405` and earlier all fail in the **first probe**, not in authentication or token handling:

```text
Probe /health
::error::/health not 200 (last 000)
Process completed with exit code 1.
```

`000` means `curl` never received an HTTP response. Local reproduction on 2026-11-28:

| Target | Result |
|---|---|
| `https://www.afrikoba.com/health` | TLS failure — `SEC_E_CERT_EXPIRED`; `curl` exit 35, HTTP `000` |
| `https://afrikoba.com/health` | Same expired certificate, HTTP `000` |
| `https://app.afrikoba.com/health` | HTTP `502` (reverse proxy / backend unavailable) |
| `https://api.afrikoba.com/health` | HTTP `502` |
| `https://staging.afrikoba.com/health` | HTTP `200` |

The workflow had used `-s`, which suppressed the TLS error and left only the ambiguous `000`. Commit `660c0c3` changed the default probe target from the working `https://staging.afrikoba.com` to `https://www.afrikoba.com`; that marketing host's certificate has since expired. `vars.PROD_BASE_URL` is unset, so the bad default was used on every scheduled run.

---

## 4. Local fix applied (uncommitted)

`.github/workflows/uptime.yml` was patched:

1. Default target changed to `https://app.afrikoba.com`, the production health target documented in `DEPLOYMENT.md` §5. `vars.PROD_BASE_URL` still overrides it.
2. Production detection now treats `*.afrikoba.com` (except `staging.*`, `localhost`, `127.0.0.1`) as production, so `/health/db` readiness is exercised on the correct hosts.
3. All `curl` calls now use `-sS` (errors are printed), `--connect-timeout 5` and `--max-time 15`.
4. `/health` retries capture and print the underlying `curl` error before failing, with an explicit TLS/DNS/backend diagnostic line.
5. No token logic was added, because none is needed.

### Residual blocker (not a repository change)

`app.afrikoba.com` and `api.afrikoba.com` currently return **502**. Even with the corrected default, the workflow will remain red until the production reverse proxy/backend on `129.121.86.66` is restored. Renewing the expired certificate on `www.afrikoba.com`/`afrikoba.com` is also required if those hosts are to serve HTTPS at all. These are infrastructure actions and were not performed: no production access, deployment or live endpoint change was authorized.

---

## 5. Owner validation checklist (when App credentials are available)

Run against a disposable test installation, not production:

```bash
# 1. Force stateless token
curl -sS -X POST "https://api.github.com/app/installations/$INSTALLATION_ID/access_tokens" \
  -H "Authorization: Bearer $APP_JWT" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Stateless-S2S-Token: enabled"

# 2. Force classic token
curl -sS -X POST "https://api.github.com/app/installations/$INSTALLATION_ID/access_tokens" \
  -H "Authorization: Bearer $APP_JWT" \
  -H "Accept: application/vnd.github+json" \
  -H "X-GitHub-Stateless-S2S-Token: disabled"
```

For each response, assert only that the token is treated as an opaque string and that any storage/header path accepts at least 520 characters. Do not assert an exact length. Remove the override header from any production code after both paths are validated.

---

## 6. Boundary

This audit does not establish production financial readiness, production notification capability, or workflow green status. It only establishes that the GitHub App token-format change is not the cause of the observed failures and that no token-format code change is required in this repository. All changes remain uncommitted.
