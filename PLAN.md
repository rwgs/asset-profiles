# Nothing in flight. T21 is closed, and it owes `v1/` nothing

## Planning review recorded — 2026-09-14

The [sourcing review](docs/data-sourcing-review-2026-09-14.md) keeps the separate
reference-data repo and records the recommended next sequence: T25 Canadian
coverage, W8/W9 before W4, and source-date handling in W11. W10 separately owns
the proposed full-constituent contract for P9; today's top-ten preview is not
full look-through. The fork published September 6 and 13 refresh commits, but
still has 49 ETF JSON records. W6's September 5 hit rate has not been remeasured.
No implementation is in flight, no dataset rebuild is owed, and no existing
fundamentals/licensing decision is reversed. The dated review is the current
assessment; the earlier work record below explains how this checkout got here.

The arc that has been running since the OpenFIGI sweep is finished. T19, T20
and T23 are all on `main` *and* applied to `v1/`, so every defect they correct
has stopped being served rather than only stopped being produced. **T21 joined
them on 2026-09-04 at `5ae7eae844` and is the cheap one**: it changes what the
pipeline does without changing a byte of what it publishes, so no rebuild is
owed.

**T23's rebuild is `66f8afc92e`**, committed on its own as `AGENTS.md`
requires: `diff: +11 / ~90551 / -11`, 90,570 files changed. A listing's venue
and currency now come from the source's own `mic` and `currency` columns
rather than from a guess at the Yahoo symbol suffix. Apple's record
(`US0378331005`) reads `AAPL` at `XNAS` against `XNYS` before, and `APC.DU` at
`XDUS` in `EUR` against Dubai's `DIFX` in `AED`.

**The scheduled refresh is no longer carrying an unreviewed publish.**
`refresh.yml` fires Sunday 06:00 UTC and auto-commits `v1/**` as the bot. Until
tonight it would have published T23's 47,285 listing corrections with nobody
reading the diff. It now has almost nothing left to change, which also makes it
a safe first exercise of `OPENFIGI_API_KEY` -- set 2026-09-03 at 20:59Z and
never yet used anywhere. A rejected key exits 2, and now that costs a failed
run rather than a wrong dataset.

## What the rebuild cost, and what it turned up

Rehearsing the whole build into a scratch tree first is what `AGENTS.md` asks
for, and the rehearsal reconciled to the real build exactly -- same 8,520 of
9,356 ISINs typed, same 323 dropped, same index. It also found three things the
task had not predicted, none visible from reading the code:

1. **11 published URLs retire and 11 start**, where T22's were 322. Every one
   is a group the source had already merged across two different companies
   under a shared ticker, so T23 only decides which of the two names wins:
   `SE0001174970.json` (Millicom) becomes `MIC.json` named *Macquarie
   Infrastructure*. Checked rather than assumed -- every retired key's listing
   symbols still resolve in the new index, so no record is dropped.
2. **29 of 49 ETF records change `sector_weights`**, every one toward *less*
   `Unknown`: largest -0.44pp, no axis gained or lost, nothing brought near
   T13's 0.5 omit threshold. The opposite of T19's effect on the same axis,
   and for the same reason -- a better primary means a better holdings join.
3. **1,919 records' `figi` changes and 265 lose it outright.** That is now
   **T24**, and it is the one finding worth acting on.

## T24 is the open question this raised

`group_cross_listings` promotes on a single test -- `exchange_mic` in
`{XNYS, XNAS, ARCX, BATS}` -- and `sorted` is stable, so a group with no US
member keeps source order. While `""` mapped to `XNYS` that test was true for
nearly every record and the rule barely discriminated. With real MICs it does,
and the fallback is now visible: of 1,997 changed primaries, **781 move to a
genuine US venue** (the intended fix) and **161 move to an LSE `0XXX.L`
international-board line** (not). STRABAG SE names `0MKP.L` rather than
Vienna's `STR.VI`.

It matters beyond display because `identifiers` comes from the primary
listing's source row, and composite FIGI is the best-covered identifier here --
42,817 against 9,400 ISINs -- and what T15's holdings bridge would join on.

**`OTCM` is the lever and the reason this is a product question.** 11,745
listings moved `XNYS` to `OTCM`, `is_us` does not count it, and **822 records
have no US MIC but do have an OTC line** that would win if it did. Whether a US
over-the-counter line should outrank a European company's home venue is the
call T24 exists to make. Do not widen `is_us` without making it -- that moves
822 records a second time.

## What else is open, with nothing in flight

Not a plan -- a list, because choosing the next change is not this document's
to make:

- **T24**, above. Needs the product call before any code, and must not be
  bundled into a data rebuild, since it changes shard keys. Unlike T21, which
  turned out to change none.
- ~~**T21**, the shard-key collision.~~ **Done 2026-09-04 at `5ae7eae844`.**
  The `ECC` pair
  now folds in `normalize._absorb_isin_less_duplicates`, and anything that
  still collides raises `ShardKeyCollision` and exits 2 rather than dropping a
  record on iteration order. The stocks pass yields 90,513 records with 0
  collisions, against 90,514 and 1 before, and `ECC.json` rebuilds
  byte-identical to the published shard. Worth carrying forward: the entry
  predicted the count would *rise* to 90,514, and folding means it does not
  move at all -- the input shrinks instead, which is why nothing is owed a
  rebuild.
- **T25 and T26 were raised 2026-09-05 out of W6's measurement**, and both are
  gaps in ownership rather than in code. T25: nothing owns where non-US fund
  geography comes from, and the issuer map knows four issuers while 37 of the
  client's 74 CAD assets are issued by firms it does not contain. T26: the ISO
  10383 registry sat under *Candidate additions* while being the only item there
  that closes defects already shipped in the client. Neither needs a rebuild.
- **T18** is still open and none of the above closes it. A depositary receipt
  is deliberately an equity here: the record describes the right company under
  the wrong security's identifier. OpenFIGI cannot fix it -- its mapping
  response carries no ISIN field -- and GLEIF reaches only 777 of the 2,142,
  missing Hon Hai and TSMC entirely.
- **T15 is on hold by decision** and waits for a source that carries TSMC's
  Taiwan line rather than aliasing it to the NYSE ADR. **No phase owns finding
  that source**, which is what actually blocks it.
- **W4 is no longer gated on listing metadata. It is gated on coverage, and
  that is now measured rather than expected.** Four of the five defects that
  held it back are fixed in the data, and then **W6 measured what W4 would
  consume**: of the client's 86 equity assets, 5 of 5 equities resolve and **1 of
  81 funds**, at **0.0% of the value it holds a live snapshot for**. Wiring the
  client against that ships a feature that changes nothing for the portfolio it
  was for, so Phase 3 is what W4 waits on. W6 also found the phase is aimed at
  the wrong market -- eight UCITS universe entries against five TSX, for a
  portfolio that is 74 of 86 assets in CAD -- so **whether to re-shape the
  universe by holding value is a scope call this list cannot take**.
- **W8 and W9 are what W4 needs from this repository besides coverage**, and
  neither waits on Phase 3. The index is 11.2 MB over a 387 MB tree behind the
  spec's 1-day index TTL, and the `(ticker, MIC)` key the client actually holds
  is one the ETF tree cannot answer at all: **49 of 49 ETF records publish
  listings with no `exchange_mic`**. Both change a published artifact, so they
  are cheaper settled before anything pins to the current shape.

## Two things to know before touching the pipeline

- **`normalize.py` imports no source module, and must stay that way.** It is
  importable with `requests` and `pandas` absent, which is what keeps the bare
  install runnable. `apply_instrument_identity` takes plain dicts for that
  reason, and `build.figi_identity` computes them.
- **Never use composite FIGI as evidence about an ISIN, in either direction.**
  A record's `composite_figi` comes from the same source row as its wrong ISIN,
  so it is contaminated by the defect it would be vouching against.

## Two upstream facts that have not changed

- Upstream is on standby and the seven open pull requests have still never been
  through CI. P1 needs write access nobody here has, and is not worth waiting
  on -- the check it names is being run on *this* fork instead, which is what
  `validate-pr.yml` gaining a `workflow_dispatch` trigger is for.
- Work still lands on `origin/main` and each change still keeps an
  upstream-mergeable branch. That this fork publishes does not change where
  changes are offered.
