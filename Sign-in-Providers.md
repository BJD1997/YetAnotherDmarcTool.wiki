# Sign-in Providers

From v0.3.0, every organization has **local accounts** (email, password and
an authenticator app) and, next to them, at most **one sign-in provider**:

| Provider | Set up by | What the server needs |
|---|---|---|
| Microsoft (Entra ID) | Platform admin: the organization's tenant ID | `ENTRA_SSO_CLIENT_ID` / `ENTRA_SSO_CLIENT_SECRET` |
| Google Workspace | Platform admin: the organization's Workspace domain | `GOOGLE_SSO_CLIENT_ID` / `GOOGLE_SSO_CLIENT_SECRET` |
| Any OpenID Connect provider (Authentik, Keycloak, Zitadel, Authelia, Okta, Auth0, ...) | The organization's own admin, in **Settings → Sign-in** (or the platform admin) | Nothing |

Local accounts keep working next to a provider, so someone without an
account at the provider can still be added from **Team**. People who sign in
through a provider for the first time become members, except the **admin
email** the platform admin set for the organization: that person becomes org
admin.

## The login page

- **Sign in with Microsoft** / **Sign in with Google** show when the server
  has those apps set.
- **Company account**: the person enters their work email address. The
  domain is looked up among **verified** domains, and the browser goes
  straight to that organization's provider with the address filled in.
  Public mailbox domains (gmail.com, outlook.com, ...) never match, and the
  login page never names an organization: an unknown domain gets "There's no
  company sign-in for this email address".
- **Direct link**: every organization has `https://<your server>/login/<name>`,
  which skips the email step. Org admins find it in Settings → Sign-in; the
  platform admin can change the name.

## Google Workspace

1. In the Google Cloud console: **APIs & Services → Credentials → Create
   credentials → OAuth client ID**, type **Web application**, authorized
   redirect URI `https://<your server>/api/auth/google/callback`. The
   consent screen can be "External"; the app only asks for `openid email
   profile`.
2. Set `GOOGLE_SSO_CLIENT_ID` and `GOOGLE_SSO_CLIENT_SECRET` (env file,
   Portainer stack variables, or the Azure template's **Sign-in** step) and
   restart.
3. Platform admin → Organizations → the organization → **Sign-in provider:
   Google Workspace**, and enter the Workspace's primary domain.

Only Google Workspace accounts of that Workspace get in: Google marks them
with the Workspace domain (`hd`), which personal Gmail accounts don't have.
One Workspace belongs to one organization.

## Your own OpenID Connect provider

In your provider, create an application (OAuth2/OIDC, confidential, with a
client secret):

- **Redirect URI**: shown in Settings → Sign-in, for example
  `https://dmarc.example.com/api/auth/oidc/callback`
- **Scopes**: `openid email profile`
- The provider must send the user's **email address**, and mark it verified
  (or not send `email_verified` at all).

Then in YADT, **Settings → Sign-in**: enter the **issuer URL**, client ID and
client secret, and click **Test sign-in**. A window opens where you sign in
at your provider; the test checks everything a real sign-in checks. **Save**
only works after a test passed with exactly those settings.

Examples of the issuer URL:

| Provider | Issuer URL |
|---|---|
| Authentik | `https://auth.example.com/application/o/<application slug>` |
| Keycloak | `https://sso.example.com/realms/<realm>` |
| Zitadel | `https://<instance>.zitadel.cloud` |

### What is checked on every sign-in

- The token is signed by the provider's keys and meant for this app (issuer,
  client ID, expiry, and a one-time value tied to this browser).
- It is checked against the organization the sign-in was **started for**,
  never against something the provider's answer says, so one
  organization's provider can't sign anyone into another.
- The email address must be on one of the organization's **verified**
  domains (or a subdomain of one).

### Providers on your own network

The server refuses to contact a provider on a private address (10.x,
192.168.x, 172.16–31.x, ...), so an organization admin can't use the issuer
URL to reach internal systems. If every organization on your server is
trusted, `OIDC_ALLOW_PRIVATE_ISSUERS=true` allows it (and plain `http://`
issuers too).

## Troubleshooting

Failed sign-ins show in **Settings → Sign-in activity** (and for the
platform admin, in Sign-ins) with a reason:

| Reason | Meaning |
|---|---|
| `email_domain_not_verified` | The email isn't on one of the organization's verified domains. |
| `email_not_verified` | The provider says the email address isn't verified. |
| `hd_mismatch` | A personal Google account instead of a Workspace account. |
| `organization_not_provisioned` | No organization uses this Microsoft tenant / Google Workspace, or the direct link's name is unknown. |
| `token_invalid` | The provider's answer didn't check out (wrong client secret, clock far off, expired). |
| `provider_unavailable` | The provider couldn't be reached, or its address isn't allowed (see above). |
