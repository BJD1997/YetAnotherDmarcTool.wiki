# Roadmap

Rough direction, not promises.

## Per-domain trend (planned for v0.1.6)

Each domain's own page shows whether its DMARC pass rate is **trending up
or down**: recent days compared with the period before. A domain trending
down gets an alert in the **Action queue**, so a newly broken sender or DNS
change shows up before the grade drops.

## IMAP report ingestion (top priority)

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
