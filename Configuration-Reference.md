# Configuration Reference

Every environment variable YADT reads, grouped by what it's for. Source of
truth is always [`.env.example`](https://github.com/BJD1997/YetAnotherDmarcTool/blob/master/.env.example)
in the repo — copy it to `.env` and fill in what you need; this page is the
readable walkthrough of the same file.

**TL;DR — the minimum to get a running dashboard:** `PUBLIC_BASE_URL`,
`POSTGRES_PASSWORD`, `DMARC_APP_DB_PASSWORD`, `FERNET_KEY`. That's local
email+password+TOTP login and DNS best-practice checks, with nothing
Microsoft-side to configure. Report ingestion (from either path) additionally
needs `ENTRA_MAIL_CLIENT_ID`/`ENTRA_MAIL_CLIENT_SECRET` — without it, the
dashboard runs fine but never ingests a report.

## Core (required)

| Variable | Required | What it does |
|---|---|---|
| `PUBLIC_BASE_URL` | **Yes** | The HTTPS URL your reverse proxy exposes this at, e.g. `https://dmarc.yourdomain.com`. Part of the Entra SSO OAuth redirect URI — get it right before enabling SSO. |
| `POSTGRES_PASSWORD` | **Yes** | Password for the Postgres *owner* role, used only by the one-off `migrate` container. |
| `DMARC_APP_DB_PASSWORD` | **Yes** | Password for the separate, non-superuser `dmarc_app` role the app actually connects as at runtime — this is what makes [row-level security](Multi-Tenancy-and-Row-Level-Security) apply at all (superusers and table owners are exempt from RLS regardless of `FORCE ROW LEVEL SECURITY`). |
| `FERNET_KEY` | **Yes** | Encrypts TOTP secrets (every local-auth user, including the platform admin) and any stored per-org custom credentials. Platform-admin login enrolls TOTP, so this fails closed without it. **Losing or changing it makes existing TOTP enrollments undecryptable** — back it up, and don't reuse it across instances. Generate: `openssl rand -base64 32 \| tr '+/' '-_'` or `python3 -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`. |
| `POSTGRES_USER` / `POSTGRES_DB` | No (defaults fine) | The Postgres owner role name and database name. |
| `FORWARDED_ALLOW_IPS` | Recommended | Your reverse proxy's own IP, so real client IPs — not the proxy's — get logged in sessions and the sign-in audit log. Leave unset (trusts nothing external) if you're not behind a reverse proxy. |

## Report ingestion — Entra App A: Mail Access

| Variable | Required | What it does |
|---|---|---|
| `ENTRA_MAIL_CLIENT_ID` / `ENTRA_MAIL_CLIENT_SECRET` | Required for report ingestion | **Not optional the way the rest of this page is.** Both ways of getting reports in — an organization's own connected mailbox, and the operator-hosted mailbox — authenticate to Microsoft Graph through this one app-only app registration (client-credentials flow). Leave it unset and the dashboard still runs fine, DNS best-practice checks work with zero Microsoft-side config, but **no report is ever ingested by either path.** |

## Login — Entra App B: Dashboard SSO

| Variable | Required | What it does |
|---|---|---|
| `ENTRA_SSO_CLIENT_ID` / `ENTRA_SSO_CLIENT_SECRET` | Optional | Genuinely optional — local email+password+TOTP login works fine with this unset. Enables "Sign in with Microsoft" (delegated OIDC) for organizations on Microsoft 365. |

## Operator-hosted reporting mailbox

| Variable | Required | What it does |
|---|---|---|
| `HOSTED_REPORTS_TENANT_ID` / `HOSTED_REPORTS_MAILBOX_ADDRESS` / `HOSTED_REPORTS_ADDRESS_DOMAIN` | Optional (all three or none) | For organizations with no mailbox of their own to dedicate: issues `<local-part>+<tag>@HOSTED_REPORTS_ADDRESS_DOMAIN` addresses that land in the shared mailbox via plus-addressing. `HOSTED_REPORTS_ADDRESS_DOMAIN` **must** be the same domain as `HOSTED_REPORTS_MAILBOX_ADDRESS` — plus-addressing doesn't route across domains. Leave all three blank to disable the feature entirely. |

## Cloudflare (optional)

| Variable | Required | What it does |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ZONE_ID` | Optional | Auto-creates the RFC 7489 §7.1 authorization record each domain needs on `HOSTED_REPORTS_ADDRESS_DOMAIN`'s zone. Use a scoped API Token (`Zone:DNS:Edit` on that one zone), never the legacy Global API Key. Leave blank to fall back to manual setup instructions instead. |

## Platform admin bootstrap

| Variable | Required | What it does |
|---|---|---|
| `PLATFORM_ADMIN_BOOTSTRAP_EMAIL` / `PLATFORM_ADMIN_BOOTSTRAP_PASSWORD` | Recommended | If no platform admin exists yet, the `migrate` container creates one from these on startup. Change the password after first login — these vars can then be left as-is; bootstrap is a no-op once an admin already exists. |

## security.txt (optional, RFC 9116)

| Variable | Required | What it does |
|---|---|---|
| `SECURITY_CONTACT_EMAIL` | Optional | Publishes `/.well-known/security.txt` with this contact for vulnerability reports. Leave blank to not serve it — there's nothing RFC-9116-correct to publish without at least one contact. |

## This instance's own MTA-STS policy (optional)

| Variable | Required | What it does |
|---|---|---|
| `MTA_STS_POLICY_HOSTNAME` / `MTA_STS_POLICY_BODY` | Optional | Not organization-facing — organizations publish/host their own via the Policy Builder, and this app stays read-only toward their DNS. This is only for the *operator's own* domain, if it sends mail and you want to publish its MTA-STS policy through this same app instance. `MTA_STS_POLICY_HOSTNAME` must exactly match the `Host` header of incoming requests. Leave both blank to not serve it at all. |

## Updates (optional)

| Variable | Required | What it does |
|---|---|---|
| `IMAGE_TAG` | Optional | Which published tag `docker compose pull`/`up` fetches. Leave unset to track `latest`. Deliberately separate from `APP_VERSION` (baked into the image at build time) — never override `APP_VERSION` via env. |
| `UPDATER_SHARED_SECRET` | Optional | Enables the "Update now" button in the admin console — a container with Docker socket access (host-root-equivalent). Leave blank to not run it; the admin console still shows "update available" notices from the periodic check either way, just without a one-click trigger. Generate: `openssl rand -hex 32`. |

## Scale-out (optional — sensible defaults, only set when scaling)

See **[Scaling Horizontally](Scaling-Horizontally)** for the full picture. Quick reference:

| Variable | Default | What it does |
|---|---|---|
| `WORKER_CONCURRENCY` | `4` | Consumer loops per worker replica. |
| `WORKER_QUEUE_POLL_INTERVAL_SECONDS` | `5` | Idle queue poll interval. |
| `WORKER_JOB_STALE_SECONDS` | `1800` | Reclaim a job stuck `running` this long (i.e. its worker crashed) — must exceed your longest job. |
| `WORKER_HEALTH_PORT` | `8080` | Liveness endpoint port. |
| `LEADER_DATABASE_URL` | unset → falls back to `DATABASE_URL` | Set to a **direct, unpooled** Postgres connection if a transaction-mode pooler (e.g. PgBouncer) sits in front of `DATABASE_URL` — the leader's advisory lock is session-scoped and misbehaves under transaction pooling. |
| `RATE_LIMIT_BACKEND` | `memory` | Set to `postgres` when running multiple `api` replicas, so the auth rate limiter is shared and correct across them instead of in-memory-per-process. |
| `DATABASE_READ_URL` | unset | Offloads report/trend/posture dashboard reads to a second connection. Entirely opt-in — see [Scaling Horizontally](Scaling-Horizontally) for what's actually safe to point this at today. |

---
*[← Deploying on Azure](Deploying-on-Azure-Container-Apps) · [Onboarding Your First Organization →](Onboarding-Your-First-Organization)*
