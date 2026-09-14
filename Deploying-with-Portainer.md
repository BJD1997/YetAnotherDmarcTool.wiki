# Deploying with Portainer Stacks

If you manage Docker through [Portainer](https://www.portainer.io/), use the
Portainer-tailored compose file — `docker-compose.portainer.yml` — with the
**Web editor** method described below, instead of the plain
[Docker Compose CLI path](Quick-Start-Docker-Compose). It's fully
self-contained: it pulls the published image (no build) and embeds the two
files the CLI compose bind-mounts (the Postgres init script for the RLS
role, and the resolver config) directly in the YAML, so there's nothing to
clone.

> ### ⚠️ Use the Web editor, not the Repository method
>
> With a Repository stack, Portainer only reads a `stack.env` file committed
> *in the repo* — the variables you type into Portainer's UI are silently
> ignored, so `${...}` placeholders fall back to their defaults. This is the
> single most common cause of "I set `API_HOST_PORT` but it's still trying
> to bind `:8000`" reports. The Web editor builds the stack's environment
> from the variables you actually set in Portainer, so they apply correctly.

## 1. Create the stack

**Stacks → Add stack → Web editor**, and paste the contents of
[`docker-compose.portainer.yml`](https://github.com/BJD1997/YetAnotherDmarcTool/blob/master/docker-compose.portainer.yml).

## 2. Set environment variables

Under **Environment variables**, add the settings below — they fill the
`${...}` placeholders in the compose file, the same options documented
inline in [`.env.example`](https://github.com/BJD1997/YetAnotherDmarcTool/blob/master/.env.example)
and in the [Configuration Reference](Configuration-Reference):

| Variable | Required | Notes |
|---|---|---|
| `FERNET_KEY` | **Yes** | Encrypts TOTP secrets & stored credentials at rest. Generate: `openssl rand -base64 32 \| tr '+/' '-_'` |
| `PUBLIC_BASE_URL` | **Yes** | Public HTTPS URL your reverse proxy serves this at, e.g. `https://dmarc.yourdomain.com` |
| `POSTGRES_PASSWORD` | **Yes** | Any strong password |
| `DMARC_APP_DB_PASSWORD` | **Yes** | A second, different strong password |
| `PLATFORM_ADMIN_BOOTSTRAP_EMAIL` / `PLATFORM_ADMIN_BOOTSTRAP_PASSWORD` | Recommended | Your first admin login (a no-op once an admin exists — change the password after first sign-in) |
| `FORWARDED_ALLOW_IPS` | Recommended | Your reverse proxy's IP, so real client IPs (not the proxy's) get logged |
| `IMAGE_TAG` | Optional | Image tag to run (default `latest`); pin to a release tag like `v0.1.4` if you prefer |
| `API_HOST_PORT` | Optional | Host port to publish (default `8000`); change if `8000` is taken |
| `ENTRA_MAIL_CLIENT_ID` / `ENTRA_MAIL_CLIENT_SECRET` | Optional | Report ingestion via Microsoft Graph — leave unset for DNS-checks-only |
| `ENTRA_SSO_CLIENT_ID` / `ENTRA_SSO_CLIENT_SECRET`, `CLOUDFLARE_*`, `HOSTED_REPORTS_*`, `SECURITY_CONTACT_EMAIL`, `MTA_STS_POLICY_*` | Optional | Feature-gated — leave unset to keep the feature off |

## 3. Deploy the stack

`migrate` runs first (schema migrations + bootstrapping the admin account),
then `api` and `worker` start. If `:8000` is already in use on the host
(e.g. another instance), set `API_HOST_PORT` to a free port. Point your
reverse proxy's upstream at this host's `:8000` (or your `API_HOST_PORT`).

## Updating

Change the `IMAGE_TAG` variable to the release you want and redeploy the
stack — Portainer re-pulls the image. The in-app "Update now" button is for
the CLI deployment only; it isn't wired into the Portainer path, which is
why the `updater` service is omitted from `docker-compose.portainer.yml`.

## Next step

**[Onboarding Your First Organization](Onboarding-Your-First-Organization)**

---
*[← Quick Start: Docker Compose](Quick-Start-Docker-Compose) · [Deploying on Azure →](Deploying-on-Azure-Container-Apps)*
