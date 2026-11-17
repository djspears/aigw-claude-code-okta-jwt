# Claude Code → Prisma AIRS AI Gateway with IdP JWTs (aigw-token)

Claude Code authenticates to a hybrid Prisma AIRS AI Gateway with short-lived JWTs from your identity provider (IdP)
instead of a static gateway key. A small helper script, `aigw-token`, signs the developer in once in a browser and then
renews tokens silently. Validated with Okta; works with any OIDC IdP that supports the device authorization grant.

## Files

| File | What it is |
|---|---|
| `aigw-token` | The helper script. Claude Code runs it as its `apiKeyHelper`; it prints a valid access token (cached, refreshed or newly signed in). Based on `github.com/thresh97/aigw-claude-code-jwt` (MIT) with two local patches (below). |
| `tok` | Optional wrapper: sets the IdP settings as environment variables, then runs `aigw-token`. Handy for running `tok login` / `tok status` in a terminal. Replace the issuer and client ID with your own. |
| `settings.example.json` | Claude Code settings template (Option A below): copy into `~/.claude/settings.json` or your managed settings and fill in the `<…>` values |
| `LICENSE` | MIT (original `aigw-token` © thresh97; modifications and docs © David Spears) |

## Quick start
```bash
git clone https://github.com/djspears/aigw-claude-code-okta-jwt.git
cd aigw-claude-code-okta-jwt
for t in bash curl jq openssl; do command -v "$t" >/dev/null && echo "ok  $t" || echo "MISSING  $t"; done
install -m 755 aigw-token /usr/local/bin/aigw-token      # or ~/.local/bin (sudo may be needed for /usr/local/bin)
# then: fill in settings.example.json -> ~/.claude/settings.json, run `claude`, approve the sign-in link once
```
Supported: macOS and Linux. **Windows:** run Claude Code and the helper in WSL (or Git Bash); the scripts need bash,
curl, jq and openssl. Admin prerequisites (gateway JWT settings, IdP app) are in **Setup** below.

Local patches in this `aigw-token` copy (not in upstream):
- `AIGW_DEVICE_PKCE=0` turns off PKCE on the device flow. **Required for Okta**: its device endpoint ignores
  `code_challenge`, then rejects `code_verifier` (`invalid_request: PKCE code challenge should be specified…`).
- `AIGW_HTTP_TIMEOUT` (default 15 s, connect 5 s) on every IdP call. A stalled call fails fast, and a refresh that gets
  no answer keeps the refresh token instead of forcing a new sign-in.

## How it works

```
Claude Code ──apiKeyHelper──► tok (optional) ──► aigw-token ──► IdP (device flow / refresh)
     │
     └── Authorization: Bearer <JWT> + x-portkey-config ──► AI Gateway ──► model provider
                                                            (checks signature + exp locally against the IdP's JWKS)
```

1. **First sign-in (once per developer).** `aigw-token` starts an OAuth 2.0 device authorization (RFC 8628) and prints
   `Sign in to the AI Gateway: open <link> and confirm code <code>`. Claude Code shows that message. The developer opens
   the link (the IdP's own sign-in page), signs in with SSO/MFA and approves. On the next message the helper collects an
   access token (~5 min) and a refresh token and caches them (`~/.cache/aigw-token`, mode 600).
2. **Every request.** Claude Code sends the JWT as `Authorization: Bearer` with an `x-portkey-config` header. The gateway
   verifies signature, expiry and scopes against cached IdP public keys (no IdP call per request), runs guardrails, calls
   the provider with its own credentials, and logs the request under the token's `sub`.
3. **Renewal.** Claude Code re-runs the helper every 5 minutes, after a 401/403, and when the cached JWT has expired
   (Claude Code 2.1.246+). The helper uses the refresh token; if that is expired or revoked, it starts a new sign-in.

No client secret is needed on developer machines: the device flow uses a **public** client, so only the client ID is
configured. A client secret is used only for shared/CI machines (`AIGW_AUTH_MODE=client-credentials`, secret in a file
readable only by the service account via `OIDC_CLIENT_SECRET_FILE`).

## Setup

### 1. Gateway (admin, once)
- Hybrid gateway with `JWT_ENABLED=ON` (set through Helm values).
- In Strata Cloud Manager: **AI Security → AI Gateway → Admin Settings → Authentication → JWT Authentication → JWKS URI**
  = your IdP's JWKS URL (Okta: `<issuer>/v1/keys`). Org-wide; several URLs can be comma-separated (gateway 2.21+).
- A routing config (provider) whose ID goes in the `x-portkey-config` header. Prefer a provider-only config; a config
  that forces `override_params.model` breaks Claude Code when it requests a different model.

### 2. IdP (Okta example)
- **Applications → Create App Integration → OIDC → Native Application.** Grants: **Device Authorization** + **Refresh
  Token**. Client authentication: none (public client). Assign the users or groups allowed to use Claude Code.
- **Authorization server → Access Policies:** a rule for this app allowing the device grant and the scopes
  `openid offline_access` plus your gateway scopes; access token lifetime **5 min**; refresh token lifetime per policy.
- **Claims on the access token:**
  - `scopes` (custom claim) with gateway scopes such as `completions.write`. Okta puts scopes in `scp`; the gateway reads
    `scope`/`scopes`. Missing gateway scope → error 033.
  - `portkey_workspace` / `portkey_oid` if the gateway serves more than one workspace/org.
  - **No `email` claim** unless every user is a member of the gateway workspace (otherwise
    `403 User is not a member of the resolved workspace`).

### 3. Workstation

#### Build / install (there is nothing to compile)
`aigw-token` and `tok` are **bash scripts**: "building" means installing the tools they call and making them executable.

| Tool | Used for | macOS | Linux (Debian/Ubuntu) |
|---|---|---|---|
| bash ≥ 3.2 | runs the scripts | built in | built in |
| curl | IdP calls (discovery, device flow, token, revoke) | built in | `sudo apt install curl` |
| jq | JSON (cache, claims, responses) | `brew install jq` | `sudo apt install jq` |
| openssl | base64url, PKCE (when on) | built in (LibreSSL is fine) | `sudo apt install openssl` |
| date, stat, tr, base64, cksum | timestamps, cache key | built in (BSD and GNU both handled) | coreutils |
| Claude Code | client | 2.1.246+ | 2.1.246+ |

```bash
# 1. Check the tools
for t in bash curl jq openssl; do command -v "$t" >/dev/null && echo "ok  $t" || echo "MISSING  $t"; done

# 2. Syntax check (optional: shellcheck aigw-token tok)
bash -n aigw-token && bash -n tok && echo "syntax ok"

# 3. Install (keep tok next to aigw-token: tok runs the aigw-token in its own folder)
install -m 755 aigw-token /usr/local/bin/aigw-token     # or ~/.local/bin
install -m 755 tok /usr/local/bin/tok                    # optional wrapper (Option B)
```
Don't put the scripts under `~/Documents`, `~/Desktop` or `~/Downloads` (macOS privacy controls can block them).

#### The `tok` wrapper
Replace the `<…>` placeholders in `OIDC_ISSUER` and `OIDC_CLIENT_ID` with your IdP's values, and adjust `OIDC_SCOPE` to the scopes your gateway requires:

```bash
#!/usr/bin/env bash
# Wrapper: runs aigw-token with your IdP settings. Usage: tok [login|status|logout|token]
D="$(cd "$(dirname "$0")" && pwd)"
export AIGW_AUTH_MODE=device
export OIDC_ISSUER="https://<your-okta-domain>/oauth2/<auth-server-id>"   # e.g. .../oauth2/default
export OIDC_CLIENT_ID="<native-app-client-id>"
export OIDC_SCOPE="openid offline_access completions.write"
export AIGW_DEVICE_PKCE=0
export AIGW_TOKEN_CACHE="$D/.cache"
export AIGW_TOKEN_LOG="$D/helper.log"
exec "$D/aigw-token" "$@"
```

| Variable | Meaning |
|---|---|
| `AIGW_AUTH_MODE` | `device` (a person signs in once) or `client-credentials` (shared/CI; also `OIDC_CLIENT_SECRET_FILE`) |
| `OIDC_ISSUER` | Authorization server issuer; endpoints come from `$OIDC_ISSUER/.well-known/openid-configuration` |
| `OIDC_CLIENT_ID` | The native (public) OIDC app |
| `OIDC_SCOPE` | `offline_access` (silent renewal) + the gateway scopes |
| `AIGW_DEVICE_PKCE=0` | Required for Okta |
| `AIGW_TOKEN_CACHE` | Token/refresh-token cache (`tok` keeps it next to itself in `.cache`; default `~/.cache/aigw-token`) |
| `AIGW_TOKEN_LOG` | Optional one-line-per-run log, never contains tokens |

Other options (`AIGW_REFRESH_MARGIN`, `AIGW_RETRY_WINDOW`, `AIGW_CLAUDE_SETTINGS`, `AIGW_HTTP_TIMEOUT`, …) are documented in
the header of `aigw-token`.

#### Configure Claude Code

**Option A: settings only** (recommended for rollout, push as managed settings):
```json
{
  "apiKeyHelper": "/usr/local/bin/aigw-token",
  "env": {
    "ANTHROPIC_BASE_URL": "https://<gateway-host>",
    "ANTHROPIC_CUSTOM_HEADERS": "x-portkey-config: <config-id>",
    "ANTHROPIC_MODEL": "<model-id>",
    "AIGW_AUTH_MODE": "device",
    "OIDC_ISSUER": "https://<your-okta-domain>/oauth2/<auth-server>",
    "OIDC_CLIENT_ID": "<native-app-client-id>",
    "OIDC_SCOPE": "openid offline_access completions.write",
    "AIGW_DEVICE_PKCE": "0"
  }
}
```

**Option B: wrapper.** Put `tok` next to `aigw-token`, edit its `OIDC_ISSUER`, `OIDC_CLIENT_ID` and `OIDC_SCOPE`, and set
`"apiKeyHelper": "/path/to/tok"`. Keep `ANTHROPIC_BASE_URL` and `ANTHROPIC_CUSTOM_HEADERS` in the settings `env`.

Either way: **don't set `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN`** (they override the helper; `ANTHROPIC_AUTH_TOKEN`
also disables the re-run on 401/expiry). Start Claude Code from a shell that doesn't export a gateway key.

## Verify

```bash
tok login          # or: aigw-token login (with the env vars set) — shows the link, waits for approval
tok status         # token claims + seconds to expiry (never the token itself)
```
- `status` shows `sub`, gateway scopes, your workspace, no email claim, ~300 s expiry, `refresh_token: "cached"`.
- In Claude Code, a session longer than 5 minutes keeps working (silent renewal).
- Gateway logs show the user = token `sub` and `auth_type=JWT`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `invalid_request: PKCE code challenge should be specified…` (Okta) | `AIGW_DEVICE_PKCE=0` |
| `User is not assigned to the client application` after approving | The browser approved as another user (existing Okta session). Use a private window, sign in as the assigned user, get a fresh code |
| `401 Invalid API Key. Error Code: 03` | Not a JWT, or JWT auth off / wrong gateway |
| `403 … Error Code: 033` | No gateway scope in the token, or an `email` claim for a non-member |
| `400 Either x-portkey-config or x-portkey-provider header is required` | Add `ANTHROPIC_CUSTOM_HEADERS` with the config ID |
| `401 No matching key found for kid` | JWKS URI in SCM doesn't match the issuer |
| Vertex `"thinking.type.enabled" is not supported…` | Config forces a different model than Claude Code requested; use a provider-only config or set Claude Code's model IDs to match |
| Helper hangs or `apiKeyHelper failed: timed out` | Use this patched copy (`AIGW_HTTP_TIMEOUT`) |
| `status` says refresh token "cached" but renewal fails `invalid_grant` | It was revoked or expired at the IdP; run `login` again |

Sign out / revoke: `tok logout` (revokes the refresh token at the IdP and deletes the local cache).
