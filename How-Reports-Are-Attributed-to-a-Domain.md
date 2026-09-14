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
separately — used for report browsing and policy-stability calculations,
which genuinely are report-level concerns — just not for per-record
attribution.

## Worked example

A report addressed to `example.com` contains 100 records: 80 with
`header_from: example.com`, 20 with `header_from: mail.example.com`
(a registered subdomain). Attributed by report domain alone, all 100 would
count toward `example.com`'s pass rate. Attributed by `header_from`
(what YADT does): 80 count toward `example.com`, 20 toward
`mail.example.com` — each domain's dashboard reflects its own traffic.

## Where you'll see this

Report drill-down, and each domain's DMARC pass-rate feeding its
[domain rating](Domain-Rating-Explained).

## See also

- [Detected Domains: Finding Unregistered Senders](Detected-Domains)
- [DMARC Subdomain Policy Inheritance](DMARC-Subdomain-Policy-Inheritance)

---
*[← Core Concepts](Core-Concepts) · [Home](Home)*
