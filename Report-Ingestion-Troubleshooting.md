# Report Ingestion Troubleshooting

## First sync fails right after setting the mailbox address

Expected if the two Microsoft-side consent steps aren't done yet — setting
the mailbox address is the more discoverable action, so this ordering is
common. The dashboard shows the same consent-guidance links directly next
to the sync error:

1. **Mail access consent**: the organization's Global Admin must click the
   mail-access admin-consent link and approve it (grants the app's Mail
   Access application, app-only `Mail.Read`, permission in the tenant).
2. **Exchange Application Access Policy** (done outside this app, in
   Exchange Online PowerShell) — this is the step that matters for
   security: without it, an app-only Graph token for `Mail.Read` can read
   **any** mailbox in the tenant, not just the shared one.

Full commands for both → **[Onboarding Your First Organization](Onboarding-Your-First-Organization)**
step 3.

## Consent steps are done, but sync still isn't confirmed

Click "Resync now" (or wait for the next scheduled poll, every 10 minutes).
As platform admin, `/admin/job-runs` shows every mailbox-poll attempt across
all organizations — a `success` row for this org's `mailbox_poll` job
confirms it end-to-end, and doubles as confirmation the Application Access
Policy is scoped correctly (a mis-scoped policy fails here, not silently).
Run `Test-ApplicationAccessPolicy` again if that row keeps failing.

## No reports ingested at all, from any organization

Check `ENTRA_MAIL_CLIENT_ID`/`ENTRA_MAIL_CLIENT_SECRET` are set —
both ways of ingesting reports (an org's own mailbox, and the
operator-hosted mailbox) go through this one app registration. Unset, the
dashboard still runs fine and does DNS checks, but nothing is ever
ingested. See **[Configuration Reference](Configuration-Reference)**.

## A specific report arrived but doesn't show up

Two causes, both logged by the worker:

- **Its email failed sender verification** — the mailbox poll's job stats
  (`/admin/job-runs`) show an `unverified_senders` count, and the worker log
  has a `failed sender authentication` line with the sender's domain. The
  report is kept but not shown; see
  [Forged reports and sender verification](How-Reports-Are-Attributed-to-a-Domain#forged-reports-and-sender-verification).
- **It was forwarded to a hosted address** instead of sent to it directly —
  counted as `unmatched` in the `hosted reports poll` log line. See
  [Which organization a report belongs to](How-Reports-Are-Attributed-to-a-Domain#which-organization-a-report-belongs-to).

---
*[← Troubleshooting & FAQ](Troubleshooting-and-FAQ) · [Home](Home)*
