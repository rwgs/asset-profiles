# Data sourcing and client boundaries — 2026-09-14

Recorded after reviewing Connect Plus, current free-provider documentation, and
the two repositories' plans. These are planning findings and recommendations;
no source, schema, publishing policy, or accepted decision changes in this review.

## Direction

Keep this repository as the shared reference-data source for instrument identity,
classification, and fund exposure. Collecting and validating an issuer source
once is useful across clients; static delivery avoids per-user provider keys for
this dataset. It does not solve missing source coverage or grant redistribution
rights to a feed that is free to query.

| Data | Owner / planned route |
| --- | --- |
| Instrument identity, listings, sector, country, fund structure | This repository; W9 and T26 own identity and venue work. |
| Fund country/sector weights and expense ratios | This repository, where an attributable source permits publication; T25 owns non-US geography. |
| Full fund constituents for overlap and concentration | Proposed extension here, W10; the current top-ten preview is insufficient. |
| Quotes, dividend events, earnings calendars, statements | The Wealthfolio provider layer and local storage under the existing scope decision. |
| Returns, risk metrics, income projections | Calculated in the client/backend from the user's dates, currency, and positions. |
| Connect Plus intelligence | Optional future provider integration; no public data-access contract establishes that this repository may consume or republish it. |

The [accepted exclusion](../DECISIONS.md#2026-05-09-never-publish-data-derived-from-yahoo-finance-or-anything-priced)
remains in force. SEC company facts are still a candidate requiring an explicit
scope decision, not an approved fundamentals extension.

## What was verified

- The fork published refresh commits on [September 6](https://github.com/rwgs/asset-profiles/commit/6f3e67882727b6f964054cafdf5ce1f489ca3f10)
  and [September 13](https://github.com/rwgs/asset-profiles/commit/3ca44bc4297c44ba125e0a36488aea439214807b).
  Its live ETF directory still contains **49 JSON records**, excluding `.gitkeep`.
  This confirms publication activity, not complete source coverage or fresh
  underlying filings. The local checkout remains at September 5; no data refresh
  or pull was performed for this documentation change.
- W6's portfolio hit rate is the **September 5 measurement**, not a new audit:
  one of 81 fund assets resolved, covering 0.0% of snapshot-position cost basis.
  Re-run it after coverage work; do not present it as today's portfolio result.
- `scripts/normalize.py` aggregates exposure from the fetched holdings but writes
  only `sorted(..., reverse=True)[:10]` into `top_holdings`. A full holdings count
  and aggregate weights do not make those ten records a full constituent feed.
- W8 and W9 remain open: a small lookup and a safe `(ticker, MIC)` match are
  required before client wiring. Known ticker collisions must remain misses.

## Source findings that affect the plan

**API Ninjas is not a free constituent fallback today.** Its [ETF documentation](https://api-ninjas.com/api/etf)
marks `holdings`, `num_holdings`, and `expense_ratio` as premium. The client plan's
older free-key candidate must not be carried into T25 as verified free access.

**Alpha Vantage deserves a fresh entitlement test, not a blanket exclusion.**
Its [documentation](https://www.alphavantage.co/documentation/) includes ETF
holdings, declared dividends, statements, earnings estimates, and transcripts;
the estimates/transcript sections were not marked premium when checked. That
alone does not prove normal free-key access, international coverage, or permission
to republish. Its [standard free allowance](https://www.alphavantage.co/support/)
is 25 requests/day. No personal-key requests or instrument-coverage tests were
run in this review. The older categorical claim that estimates have no free path
needs rechecking in the client; it does not un-defer them or admit them here.

**Issuer publication is not automatic permission to redistribute.** T25 should
record the source's applicable terms alongside provenance before publishing.
Index country weights, if selected, are a labelled proxy for a tracking fund,
not actual constituents; they cannot satisfy W10 or exact fund overlap.

**Connect Plus does not replace this plan on current evidence.** The [official page](https://wealthfolio.app/connect/)
lists Plus as coming soon, with briefs, holdings-relevant news, dividend and
fundamental insights, estimates, transcripts, and bundled AI. It does not name
a data vendor, establish international fund coverage, or document an API for
this dataset. Do not infer a launch with Wealthfolio 3.9 or build a dependency
on Plus from marketing. The public [session PR #1702](https://github.com/wealthfolio/wealthfolio/pull/1702)
and [AI-runtime PR #1710](https://github.com/wealthfolio/wealthfolio/pull/1710)
are infrastructure changes, not implementations of this reference dataset.

A separate contributor [reports a dividend addon prototype](https://github.com/wealthfolio/wealthfolio/issues/1704#issuecomment-5656515892)
and links [discussion #1730](https://github.com/wealthfolio/wealthfolio/discussions/1730).
The comment was verified; the discussion could not be retrieved. This is a
coordination point for the client's P2 work, not evidence of a Plus connection
or a new dividend task in this repository.

## Recommended sequence

1. Resolve T25 with one Canadian fund and a verified publishable source; expand
   by the consuming portfolio's value rather than by global record count.
   Retain UCITS as an international validation case. Do not begin both issuer
   collection and index proxies before the source decision.
2. Complete W8/W9 before W4 client wiring. A small manifest plus partitioned
   lookups is a candidate; ensure all fetched pieces belong to one revision.
3. Carry source as-of dates through the client under W11. A new build timestamp
   must not make an old filing appear current.
4. Add W10 only for full look-through. Basic geographic classification need not
   wait for it; top-ten previews must never be counted as complete coverage.

Implementation and source choices remain open where the corresponding task says
so. Free local API use and public redistribution are separate feasibility tests.
