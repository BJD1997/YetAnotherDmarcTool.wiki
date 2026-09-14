# Roadmap

Rough direction, not promises.

## IMAP report ingestion (top priority)

Today, mailbox-based report ingestion goes exclusively through Microsoft
Graph (Entra app-only) — great if you're on Microsoft 365, but it turns away
anyone on Google Workspace, a self-hosted Postfix/Dovecot mailbox, Fastmail,
or any plain IMAP box. Adding a generic **IMAP** connector (app-password
auth, plus OAuth2 for Google/Microsoft where available) would let this
ingest from essentially any mailbox and is the single biggest lever for
broader self-hosted adoption. DNS-checks-only use already needs no mailbox
at all — this is about the report side.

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
