# DMARC Subdomain Policy Inheritance

**TL;DR:** a subdomain without its own DMARC record isn't automatically
unprotected — it inherits the parent domain's policy.

## The rule

A subdomain doesn't need its own `_dmarc.<subdomain>` TXT record to be
protected. When it has none, receivers walk up the DNS tree (RFC 9989): they
try `_dmarc.` of each parent in turn, one label at a time, and use the first
DMARC record they find, applying its `sp=` (or `p=` if `sp=` isn't set).
YetAnotherDmarcTool looks it up the same way (from v0.3.0-beta22), so:

- the parent doesn't have to be in your organization, or in
  YetAnotherDmarcTool at all;
- two-part endings such as `.co.uk` work without a list of them:
  `mail.example.co.uk` finds `example.co.uk`'s record.

The checker scores accordingly, instead of just reporting "no record found"
for every subdomain that relies on inheritance:

| Subdomain has own record? | Parent's policy | Subdomain check result |
|---|---|---|
| Yes | — | Scored on its own record, same as any apex domain |
| No | `p=reject` (or `sp=reject`) | `pass` — inherits `sp=reject`/`p=reject` |
| No | `p=quarantine` | `warn` — inherits quarantine, suggests moving to reject |
| No | `p=none` | `warn` — inherits none, "monitoring only, no enforcement" |
| No | No usable DMARC record either | `fail` — nothing protects this subdomain |

## Worked example

`mail.example.com` sends mail but has no `_dmarc.mail.example.com` record.
`example.com` publishes `p=reject`. Result: `mail.example.com` scores
`pass` — it inherits the reject policy automatically, no record of its own
needed.

Now say `example.com` instead publishes `p=quarantine`. Same subdomain,
same lack of its own record: `mail.example.com` scores `warn`, with a
suggestion that the parent move to `reject`.

## Publishing a record of its own

Once a subdomain publishes its own record, that record replaces the
parent's for it entirely: policy, `rua=` and alignment. Until then, its
reports go to the **parent's** `rua=` addresses, so they won't reach your
report mailbox.

The DMARC policy builder shows this for a subdomain without its own record:
which parent policy covers it, where its reports go today, and a warning
when the record you're building is weaker than that policy. For a domain
without reports yet it still recommends monitor-only (so nothing unexpected
gets blocked) and says to move back up once the reports look clean.

The builder's subdomain policy (`sp=`) and `np=` fields then only cover
subdomains of that subdomain. Receivers following the older rules
(RFC 7489) use the registered domain's record for those instead.

## Where you'll see this

- The DNS checks page for any subdomain without its own DMARC record — the
  result explains which parent policy it's inheriting, not just pass/fail.
- The DMARC policy builder, as described above.

## See also

- [SPF `~all` vs `-all`: Conditional Mode](SPF-Conditional-Mode) — resolves
  the effective policy the same way, for the same reason.
- [How Reports Are Attributed to a Domain](How-Reports-Are-Attributed-to-a-Domain)

---
*[← Core Concepts](Core-Concepts) · [Home](Home)*
