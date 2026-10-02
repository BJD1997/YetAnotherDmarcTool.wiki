# Roadmap

Rough direction, not promises.

## Per-domain trend (in v0.2.0-beta2)

Each domain's own page shows whether its DMARC pass rate is **trending up
or down**: recent days compared with the period before. A domain trending
down gets an alert in the **Action queue**, so a newly broken sender or DNS
change shows up before the grade drops.

## Ask AI how to fix an issue (in v0.2.0-beta4)

An **Ask AI** button on each issue: Action queue items, failing or warning
DNS checks, and senders with failing SPF/DKIM alignment. It opens a prompt
with only the facts behind that issue (for example the domain, the current
record, the sender's IPs and pass rates), shown in a preview first. From
there it opens in Claude or ChatGPT with the prompt filled in, or copies it
for Gemini and other AI tools. The link opens in your own browser; the app
itself never contacts an AI service. Organization names, user emails,
mailbox addresses and raw reports are never included. It's opt-in per
organization: off until an org admin turns it on, either in the onboarding
wizard or later in Settings.

## Notifications bell (in v0.2.0-beta3)

A bell in the top bar with a red dot for notifications nobody has acted on
yet, stored per organization. The worker creates them as reports come in,
instead of the app scanning reports on every page load:

- **New domain detected:** opens Domains to add or dismiss it.
- **New DKIM selector detected:** opens that domain's DKIM selectors. If the
  sender signing with it isn't approved yet, it opens that sender first, so
  it gets approved or rejected before the selector is monitored.

A notification counts as acted on once its domain, selector or sender is
handled, whoever did it. It replaces the "New in your reports" notice on
the Overview.

## Update now on Portainer (in v0.2.0-beta7)

Update now in the admin console for Portainer stacks: the stack's updater
asks Portainer's API to redeploy the stack with the new version, so
Portainer stays in charge of it. See
[Deploying with Portainer](Deploying-with-Portainer#updating).

## Rating period per organization (in v0.2.0-beta2)

The 90 days behind each domain's grade, the failing-messages count, "ready
to enforce", the Action queue's sender items and the Senders list's default
range become a setting per organization: 30, 60, 90 or 180 days. Shorter
reacts faster to a fix; longer is steadier.

## STARTTLS from TLS-RPT reports (in v0.2.0-beta1)

The STARTTLS check connects to each MX host on port 25, which Azure (and
many other cloud hosts) block. Instead, it can read the TLS-RPT reports
senders like Google and Microsoft already send: how many connections to
each MX host used TLS, and why any failed. That shows what real senders
experienced, not one test connection.

A setting picks where the result comes from:

- **Port 25 probe:** what it does today; the default where port 25 is open.
- **TLS-RPT reports:** the default on Azure.
- **Off:** no STARTTLS check at all.

Per domain, with TLS-RPT reports as the source:

- **Domain's TLS-RPT record points at the connected or hosted mailbox, and
  reports have come in:** pass or fail from those reports.
- **Record is set up, but no reports yet:** shown as *waiting for reports*,
  neither passed nor failed, and left out of the grade until reports arrive.
- **No TLS-RPT record reaching the app's mailbox, on Azure:** the check is
  off for that domain and left out of the grade, with a hint that adding
  TLS-RPT enables it.

## IMAP and Google Workspace report ingestion (planned for v0.3.0)

Today, mailbox-based report ingestion goes exclusively through Microsoft
Graph (Entra app-only) — great if you're on Microsoft 365, but it turns away
anyone on Google Workspace, a self-hosted Postfix/Dovecot mailbox, Fastmail,
or any plain IMAP box. Adding a generic **IMAP** connector (app-password
auth, plus OAuth2 for Google/Microsoft where available) would let this
ingest from essentially any mailbox and is the single biggest lever for
broader self-hosted adoption. DNS-checks-only use already needs no mailbox
at all — this is about the report side.

## API tokens and public API docs

Today the API serves the dashboard itself: it signs in with a browser
session and two-factor authentication, so there's no supported way to
script against it. **API tokens** — created per organization in Settings,
read-only to start, revocable, and logged — would let you pull pass rates,
sender inventory and DNS check results into your own monitoring, reporting
or scripts. The interactive API docs (`/docs`, `/openapi.json`, off by
default since v0.1.5) would then be published as the reference for them.

## Horizontal scale-out

A real message queue and multiple workers, for the many-tenant /
very-high-volume case that the current Postgres-backed work queue
deliberately doesn't target at the highest end. See
**[Scaling Horizontally](Scaling-Horizontally)** for what's already
supported today.

## Broader automated coverage

Extend the database-backed test suite (which now covers row-level security)
to the report-ingestion pipeline and HTTP routers. See
**[Running the Test Suite](Running-the-Test-Suite)** for what's covered
today.

---
*[← Contributing & Development](Contributing-and-Development) · [Home](Home)*
