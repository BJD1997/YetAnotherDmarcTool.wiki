# How Reports Are Attributed to a Domain

**TL;DR:** each record in a report is attributed by its own `header_from`,
not by the report's overall `policy_published/domain` — so subdomain
traffic doesn't get silently folded into the parent's stats.

## The rule

A single DMARC aggregate report can legitimately bundle mail for an
organizational domain *and* any number of its subdomains under one
`policy_published/domain` — RFC 7489 §7.2 keeps that report-level field and
each record's own `header_from` deliberately separate, precisely because
subdomain mail is evaluated under the parent's [inherited policy](DMARC-Subdomain-Policy-Inheritance).
Attributing every record in a report to the report's own domain (the naive
reading) folds all of that subdomain traffic permanently into the parent's
stats.

| Scenario | Where the record's volume ends up |
|---|---|
| `header_from` matches a registered domain exactly | That domain |
| `header_from` is a subdomain of a registered domain, itself unregistered | The nearest registered ancestor (visible under [Detected Domains](Detected-Domains) as a suggestion to register it) |
| `header_from` matches no registered domain at all, no registered ancestor either | Nowhere yet — surfaced as a detected domain |

Every record is matched by its own `header_from` at ingestion. The
report-level domain (`policy_published/domain`) is still tracked
separately, for report browsing and policy-stability calculations — just
not for per-record attribution.

## Worked example

A report addressed to `example.com` contains 100 records: 80 with
`header_from: example.com`, 20 with `header_from: mail.example.com`
(a registered subdomain). Attributed by report domain alone, all 100 would
count toward `example.com`'s pass rate. Attributed by `header_from`
(what YADT does): 80 count toward `example.com`, 20 toward
`mail.example.com` — each domain's dashboard reflects its own traffic.

## Which organization a report belongs to

Before any of the above, a report has to be tied to an organization:

- **An organization's own mailbox** (Microsoft 365, connected in Settings):
  everything that arrives there belongs to that organization.
- **The operator-hosted mailbox** (a `+tag` address per domain, shared by
  every organization that uses one): each email is matched on the hosted
  address in its **`To:` header**. Report senders always put the `rua=`
  address there — a record listing several addresses gets either one email
  with all of them in `To:` or one email per address, and both match.

The one setup that doesn't match: **forwarding** reports from another
address to a hosted address. A forward keeps its original `To:`, so the
hosted address isn't in it and the report is skipped as unmatched (counted
in the worker log's `hosted reports poll: … unmatched` line). Point `rua=`
at the hosted address directly instead of forwarding to it.

## Forged reports and sender verification

Reporting addresses are public — they're published in DNS — so anyone can
email a "report" to one. Every report email is therefore checked against
the verdict the receiving mailbox (Exchange Online) stamps on it in its
`Authentication-Results` header:

| Report email's own DMARC result | What happens |
|---|---|
| `pass` (or Microsoft's `bestguesspass`) | Verified: counted everywhere as normal |
| `fail`, `none`, or anything else | Stored, but left out of every pass rate, sender list, rating and report view |
| No verdict in the headers | Counted as normal (same as reports ingested before this check existed) |

Only the topmost `Authentication-Results` header is read — the receiving
server adds its own on top, so a header a forger wrote into their message
never counts.

A verified report also **replaces** an earlier unverified one with the same
report ID, so a forger can't block a genuine report by sending a fake copy
of it first. The reverse doesn't happen: an unverified copy never replaces
a verified one.

The authenticated sender domain is stored with each report. It isn't
required to match the reporter named inside the report: large senders
legitimately differ (Yahoo sends from `dmarc.yahoo.com` for reports that
name `yahooinc.com`).

## Where you'll see this

Report drill-down, and each domain's DMARC pass-rate feeding its
[domain rating](Domain-Rating-Explained).

## See also

- [Report Ingestion Troubleshooting](Report-Ingestion-Troubleshooting)
- [Detected Domains: Finding Unregistered Senders](Detected-Domains)
- [DMARC Subdomain Policy Inheritance](DMARC-Subdomain-Policy-Inheritance)

---
*[← Core Concepts](Core-Concepts) · [Home](Home)*
