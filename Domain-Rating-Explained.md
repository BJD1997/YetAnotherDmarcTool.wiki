# Domain Rating: How the 0–100 Score Is Calculated

**TL;DR:** a weighted score out of 100, from the latest check results plus
observed DMARC pass rate over a rolling 90-day window.

## The formula

| Factor | Weight |
|---|---|
| DMARC policy strength | 25 |
| DMARC pass rate (observed) | 20 |
| SPF | 10 |
| DKIM | 10 |
| MX | 10 |
| STARTTLS | 10 |
| MTA-STS | 5 |
| DANE | 5 |
| TLS-RPT | 5 |

`90+` is an A, `80+` a B, `70+` a C, `60+` a D, below that an F.

Traffic from sources explicitly reviewed and marked "blocked" is excluded
from the pass rate — confirmed abuse shouldn't drag a domain's score down
forever.

This weighting is a first pass, checked against real domains during
development but not treated as final — expect it to get tuned as more
domains run through it.

## Worked example

A domain with `p=reject` (full DMARC policy strength: 25/25), a 96%
observed pass rate (19/20), and clean SPF/DKIM/MX/STARTTLS (40/40) but no
MTA-STS/DANE/TLS-RPT (0/15) lands at 84 — a B, held back entirely by the
optional hardening layers, not by anything broken.

## Where you'll see this

The domain list and each domain's detail page. The [policy builder](https://github.com/BJD1997/YetAnotherDmarcTool#readme)
uses the same pass-rate signal to decide when it's actually safe to
recommend tightening `p=`.

## See also

- [DMARC Subdomain Policy Inheritance](DMARC-Subdomain-Policy-Inheritance)
- [SPF Conditional Mode](SPF-Conditional-Mode)

---
*[← Core Concepts](Core-Concepts) · [Home](Home)*
