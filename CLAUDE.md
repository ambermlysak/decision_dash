# CLAUDE.md — decision_dash

This file provides guidance to Claude Code when working with code in this repository.

## Index: which file holds what

- `CLAUDE.md` (this file): the rules, the design contract, the as-built state in short lines, and the open gaps. A short line ends with `→ file, heading`, naming where its full text is.
- `docs/reference.md`: full field-by-field detail. The design contract in full; every Worker endpoint (the `/api/earnings` field list, `/api/quote` units, print vs tape, top-3, `/api/daily`); plan, channel, scan, rebuilt-bar, queue clock and session-brief facts; the open gaps in full.
- `docs/history.md`: the build plan with commits, incident write-ups, verification runs, closed gaps, and what was specified but never built.
- `DESIGN.md`: why the rebuild looks the way it does.

**Read `docs/history.md` when a task touches why something was built the way it was, and add new phase notes there, not here.** Read the matching heading in `docs/reference.md` before changing a surface or reading a new Worker field.

## What this is

A decision-first trading dashboard: the ground-up rebuild of `trading_dash`'s
presentation layer around one principle — **verdict first, with the trigger level
and the invalidation level, evidence on demand**. `DESIGN.md` is the design
rationale and cut list.

**Status:** phases 0–24 are shipped. Live at <https://ambermlysak.github.io/decision_dash/>. → docs/history.md, Build plan

**`mockup.html` is the HISTORICAL design reference, not a spec.** It was the
visual argument for the rebuild and it diverges from as-built wherever reality
won. Read it for layout intent; do not treat a disagreement with the running app
as a bug in the app. The known divergences:

| mockup shows | as-built | why |
|---|---|---|
| queue chip `TRIGGERED 10:42` | `AT/THROUGH LEVEL` · `APPROACHING` · `INTACT`, with an as-of | we hold ONE 15-min-delayed snapshot, not an intraday tape. Whether a level was touched between fetches is unknowable here, so a trigger *time* is fiction. |
| an **Income** tab | **Diversify** | the sleeve is categorized, not income-only |
| `ADD` / `HOLD` verdict badges on the sleeve | no verdicts at all | no AI touches the Diversify path in v1 |
| a per-name qualified/ordinary tax tag | omitted, with the Worker's reason on hover | not derivable — see the known gaps |

**This repo contains NO Worker code.** It is a frontend-only sibling of
`C:\dev\trading_dash` and consumes the same deployed Cloudflare Worker
(`stock-research-worker`). The two dashboards run side by side against the same
KV and crons; the old one stays live as the fallback and nothing done here may
break it.

## Relationship to trading_dash — read this first

- **The Worker lives in `C:\dev\trading_dash` and is edited THERE, under that
  repo's CLAUDE.md rules.** Any Worker change this project needs — a new endpoint,
  an `ALLOWED_ORIGINS` entry, a `CORS_ALLOW_HEADERS` entry — is a trading_dash
  task, committed in that repo. Amber deploys the Worker manually
  (`npx wrangler deploy`); **never run or assume a deploy**.
- **trading_dash's `CLAUDE.md` and `ARCHITECTURE.md` are authoritative** for
  endpoint behavior, KV keys, subrequest budgets, and every named failure mode.
  Do not re-derive or assume endpoint behavior — read those docs. When Amber's
  memory conflicts with them, the docs win and you should say so.
- **First-time setup dependency:** this site's GitHub Pages origin must be added
  to `ALLOWED_ORIGINS` in trading_dash's `worker.js` and deployed before any page
  here can call the API. Until then every fetch fails CORS — that is the expected
  state, not a bug here.

## The design contract

These decisions are settled (rationale in `DESIGN.md`). Do not relitigate them
silently; flag if a task conflicts.

1. **Surfaces:** five tabs (Today, Names, Channels, Options, Diversify) plus the ticker page: hero and 5 collapsed evidence groups (Technicals / Fundamentals / Positioning / Street & story / Record). No Midday tab, momentum scanner, IPO calendar, market-wide ≥10% movers, or sector prose on the main surface. (amended 2026-12-17) → docs/reference.md, Design contract
2. **The action queue is time-aware** (morning plan, intraday state, post-close result) and assembled client-side from payloads already fetched. Only `print-tape` cards render a verdict the Worker measured. (git 2026-09-01) → docs/reference.md, Design contract
3. **One verdict store:** every surface renders `analysis:{TICKER}` with its as-of, one record per trading day. The plan persists across days in `plan:{TICKER}`. Never derive one from the other; a stopped plan beside a BUY is valid. (amended 2026-12-16) → docs/reference.md, Design contract
4. **Earnings timing:** BMO → the deadline was the prior session's close; AMC → that day's close; `unknown` → assume the earlier one and label the assumption. Estimated dates render `est.` (git 2026-11-27) → docs/reference.md, Design contract
5. **Radar:** market cap > $10B, price > $20, listed options with real OI, a dollar-volume floor; at most 5 a day (3 mover + 2 sector), each with a mechanical one-line why and one-click add. (git 2026-08-19) → docs/reference.md, Design contract
6. **Diversify is quiet:** categories are assigned by the user, never inferred. It reaches Today only on events (ex-div ≤ 7d, a cut, payout > 90%, price in an add zone) and never feeds the queue. No AI verdicts. Coverage is counts, never percentages. (git 2026-08-19) → docs/reference.md, Design contract
7. **Click-through is universal and internal,** by hash links. Exactly one old-terminal link survives, on the ticker page; add no others and do not remove it. (git 2026-08-19) → docs/reference.md, Design contract
8. **Methodology prose never sits above data;** legends live in a `?` modal, except on Channels, where two collapsed sections below the data replace it. (amended 2026-12-31) → docs/reference.md, Design contract
9. **Names edits the shared watchlist:** Radar adopt, add and remove all go through `wlMutate()`. Add confirms the symbol on `/api/quote` and says it spends one verdict; remove is a two-step confirm. (amended 2026-11-27) → docs/reference.md, Design contract
10. **Names is 7 columns:** Ticker · Verdict · Key level · Trend · Channel · Earnings · Options. Attention order is the default; verdict filters and column sorting exist, and a filter always states how many rows it hides. (amended 2026-12-17) → docs/reference.md, Design contract

## Honesty rules (inherited from trading_dash — non-negotiable)

The full set with their incident histories is in trading_dash's docs. The ones a
frontend can violate, condensed; every one of these shipped broken over there at
least once:

1. Never display one quantity under another's label (HV is not IV).
2. Never present a hardcoded or generated number as computed. An empty cell
   renders `—` with a reason on hover — a wrong number is more expensive than a
   blank.
3. When a source is unavailable, render unavailable with a reason — never a
   fallback value. A plausible stand-in is indistinguishable from the real thing.
4. Every displayed number carries a source and an as-of, shown once per tab, and
   per item whenever it differs. Badges are rendered from
   the `_meta` a fetch returned, **never hand-written in markup**. Staleness
   re-evaluates on a 30-second timer; `delayed` (property of the source) and
   `stale` (property of our copy) are different states and a badge can be both.
5. Model confidence renders ordinal (Low / Moderate / High), never a percentage.
   Numbers scored against realized outcomes (Brier) stay numeric.
6. **`x == null` and `x === 0` must never render the same way.** Guard the null
   before the arithmetic — `(null * 100).toFixed(0)` is `"0"`, a fabricated
   measurement. **A rendered bar is a rendered number too** (a null divided to 0
   and clamped to a bar floor draws a real bar for a missing measurement).
7. **A refused measurement is a finding, not an absence.** Coverage that declines
   to publish renders dim and neutral, naming its own numbers — never a blank.
   `return ''` in a render helper is where this hides: ask whether it withholds a
   *control* (fine) or a *fact* (bug).
8. No hit rate, win rate or accuracy figure renders without its base rate beside
   it with the signed edge — not in a tooltip, beside the number. A rate below
   its base rate must never drive ranking or selection.
9. **The frontend is ALWAYS newer than the Worker for a while.** GitHub Pages
   deploys on push; the Worker deploys manually. Handle a field the deployed
   Worker doesn't send yet as its own named state (`field-absent`), not a falsy
   early-return that paints nothing. Test new field consumption against the
   *currently deployed* Worker before pushing.
10. Sparklines that suppress the zero baseline label min and max on the axis as
    required elements.

## Spend, serving and probe rules

- **AI spend on load — the rule and its ONE exception (amended phase 9).** The
  rule was "nothing on any page spends a Claude call on load". It is now:
  **nothing spends on load, EXCEPT the ticker page, which generates a verdict
  when the store holds no record for the current trading day.** That one path is
  `POST /api/ai/synthesis/:ticker` from `maybeAutoVerdict()`. Everything else —
  `/api/earnings`, `/market/sectors` uncached — stays button-only and is never
  wired to load. The exception is bounded by four guardrails, all tested:
  one attempt per ticker per page session (`verdictAutoTried`), one in-flight
  generation per ticker (`verdictJobs` — rapid re-loads join it rather than
  spending again), never on an unknown state (a network or 5xx failure on the
  store read renders the error and spends nothing), and no auto-retry after a
  failure — the button is the retry path.
- **`?facts=1` is the SPEND-FREE probe, and it sits BEHIND the cache check.**
  On a cached ticker it returns the whole banked payload (`cached: true`,
  analysis included); on an uncached one it gathers the upstream facts and
  returns `analysis: null, factsOnly: true` **without reaching the model**. Use
  it to establish cache state before clicking anything — that is how NVDA was
  confirmed a hit and LLY confirmed a miss without spending. It also means
  `factsOnly` is a THIRD cache state: it carries no `cached` flag yet spends
  nothing, so reporting a bare missing `cached` as "this spent a call" would
  assert a charge that never happened.
- `/api/analysis/:ticker` **404s for any ticker with no stored record** (every
  off-watchlist name) and carries **no `_meta`** — just
  `rating/confidence/recommendation/drivers/summary/ts`. A 404 here is the
  normal off-watchlist state, not a failure, and must never trigger generation.
- Two more paths that spend, both through `/api/watchlist/batch`:
  - **ADD SPENDS ONE VERDICT, and the spend is the batch pull, not the save.**
    After saving, `wlPullIntoStore()` fetches `/api/watchlist/batch?symbols=X` to
    put the row in the shared store, and that batch queues
    `refreshTickerAnalysis` for a name with no stored recommendation. The add
    control says so before the click.
  - **NEVER fetch ad-hoc symbols through `/api/watchlist/batch`.**
    `handleWatchlistBatch` collects every requested name with no stored
    `recommendation` into `needsAnalysis` and, gated by `maySpend`, runs
    `refreshTickerAnalysis` — a Claude call — for each (`worker.js` ~14649–14660).
    An unanalysed related symbol requested there would spend. The related-symbols
    table uses `/api/quote`, which cannot.
- `API_BASE` and `DASH_KEY` sit at the top of each page's script block. `DASH_KEY`
  is sent as `x-dash-key`. **Any NEW custom request header is a two-repo change**:
  it must be added to `CORS_ALLOW_HEADERS` in trading_dash's `worker.js` or the
  browser silently blocks the request at preflight — nothing arrives at the
  Worker, nothing appears in its logs.
- **`file://` is rejected** (Origin: null). Test over http:
  `npx http-server <explicit path> -p 8123` — `http://localhost:*` and
  `http://127.0.0.1:*` are allowlisted. Start it with an explicit path, never
  `.`, and confirm the served byte count matches the file on disk before
  debugging the page.
- **An edit is live only after `git push`.** Pages serves the last pushed commit.
  When a change doesn't take: curl the live HTML and grep for it, then confirm
  the *browser* is running that bundle (assert a new identifier in the page —
  curl bypasses the browser cache).
- Batch endpoints (`/api/watchlist/batch`, `/api/long/batch`) are KV reads — one
  per symbol. Cheap, not free; don't add polling loops.
- A single negative probe right after a Worker deploy is UNCONFIRMED — stale
  isolates serve pre-deploy code for ~a minute. Re-probe before concluding.

## As built: Worker fields the page reads

- `/api/watchlist/batch` needs `?symbols=` and silently truncates at 30: chunk at 15 and name whatever was not returned. → docs/reference.md, Watchlist and long batches
- `/api/long/batch` is a cache read (cap 60). Uncached tickers arrive in `missing[]` as `not-loaded`, which is not "no trade here". → docs/reference.md, Watchlist and long batches
- Batch rows carry `earningsDate`, `daysToEarnings`, `earningsTs`, `earningsSession` (`bmo`, `amc` or `unknown`, never null) and `earningsIsEstimate`. A missing session key means an older Worker. → docs/reference.md, Watchlist and long batches
- `daysToEarnings` goes negative, so any "within N days" filter needs a lower bound of 0. → docs/reference.md, Watchlist and long batches
- `recRank` is +confidence for BUY, 0 for HOLD, −confidence for SELL; null means no record. → docs/reference.md, Watchlist and long batches
- `ivRank` is a fraction 0–1. Render it only through `ivRankPts()` (×100). → docs/reference.md, Watchlist and long batches
- A long row with `status: 'error'` is refetched whatever its age. → docs/history.md, Worker-interface incidents
- `/api/earnings/:ticker` returns `facts{}`, `analysis{}|null`, `ts` and `_meta`, plus `cached`, `error` or `factsOnly` only in some states. No model name is published. → docs/reference.md, Earnings endpoint
- On `/api/earnings`, `_meta.asOf` is the report date and `fetchedAt` is the original generation. It carries no BMO/AMC field and no revenue consensus. → docs/reference.md, Earnings endpoint
- `/api/earnings` returns 403 without an `Origin` header; that is the allowlist, not a bad key. → docs/reference.md, Earnings endpoint
- `facts.revenue` quarters are fiscal labels: parse `NQYYYY`, never sort them as strings. → docs/reference.md, Earnings endpoint
- `POST /api/ai/synthesis/:ticker` works off-watchlist. Its inner `ts` is null, so re-read `/api/analysis/:ticker` afterwards. Unexpired does not mean today's. → docs/reference.md, Verdict store
- Verdict records have one shape: `rating`, `confidence`, `recommendation`, `drivers[]|null`, `summary`, `ts`. → docs/reference.md, Verdict store
- Only `GET /api/analysis/:ticker` also carries `schemaEra` and `driversSource`; never invent a reason where they are absent. → docs/reference.md, Verdict store
- `drivers: null` is routine: render `drivers n/p` with the payload's reason, never a blank. → docs/reference.md, Verdict store
- `/api/short/:ticker` is newest-first: sort on `settlementDate`, never trust array order. → docs/reference.md, Short interest and track record
- `/api/track/:ticker` can return `calibration.byRating: null`: guard it and render the payload's reason. → docs/reference.md, Short interest and track record
- A hash route that reads the shared store must start the shared sweep, `loadShared()`. → docs/history.md, Worker-interface incidents
- `/api/daily` is four keys merged at read: the 06:00 record (`open{}`), `postOpen`, `midday` (its body field is `narrative`) and `eod`. → docs/reference.md, Daily brief payload
- `postOpen` is schema 1. `_instr.phase` is `complete`, `degraded`, `refused`, `generation-failed` or `truncated`; `ts` is the write time and `dataAsOf` the price time. On the snapshot envelope a missing key means an older Worker; null means nothing was served. → docs/reference.md, Daily brief payload
- `top3` on the long batch: absent key = older Worker, null = no record in the window, `entries: []` = nothing passed the gates. Never merge them. → docs/reference.md, Top-3 ranking
- The top-3 record is written 1:15pm PT and served for up to 5 calendar days back, under its own `ptDate`. → docs/reference.md, Top-3 ranking
- `TOP3_WALKBACK_DAYS` and `TOP3_RETENTION_DAYS` are hand-carried copies of Worker constants; a Worker change would not show here. → docs/reference.md, Top-3 ranking
- A new Worker TTL applies only to records written after the deploy. → docs/history.md, Worker-interface incidents
- A top-3 score never renders as a bare number: show its components, with every weight and floor from `top3.gates`. → docs/reference.md, Top-3 ranking
- The top-3 score uses `E[$]`, not `E[R]`; `E[R]` renders labelled *not scored*. → docs/reference.md, Top-3 ranking
- A missing top-3 score input excludes the candidate; it never scores zero. → docs/reference.md, Top-3 ranking
- `top3` entries are flat, not lane-nested; label them through `top3StructureLabel()`. → docs/reference.md, Top-3 ranking
- `/api/radar` is banked once per PT date: render its banked time and do not refetch on a tab switch. → docs/reference.md, Radar
- `/api/printtape?date=` is a KV read keyed by ET report date; it cannot spend. → docs/reference.md, Print vs tape
- Print vs tape: `meta.ran === false` (no pass ran) and `records: []` (nobody reported) are different facts. → docs/reference.md, Print vs tape
- Read a print-tape record's `stage`, never `divergent`. Stages: `not-run`, `refused`, `agree`, `candidate`, `divergent`. → docs/reference.md, Print vs tape
- The print-tape schema is 3, tested by strict equality before any other field is read. → docs/reference.md, Print vs tape
- The print-tape revenue actual names its source: `yahoo` or `release-via-claude`. → docs/reference.md, Print vs tape
- A `revenueConflict` renders both figures and the difference; the page never picks one. → docs/reference.md, Print vs tape
- `tape.pre` and `tape.post` are separate readings; `tape.usedWindow` names the one the verdict read. → docs/reference.md, Print vs tape
- `consensusSource` and `consensusBankedTs` sit on the print-tape record, not on `print`. → docs/reference.md, Print vs tape
- Extended-hours volume is refused, with its reason shown; there is no volume line. → docs/reference.md, Print vs tape
- `implied` is not an earnings-isolated move and must not be labelled as one. → docs/reference.md, Print vs tape
- `guidance: null` means *not asked* below gate 1 and *release read pending* at or above it. → docs/reference.md, Print vs tape
- `/api/calendar/holidays` is the only NYSE calendar. Every trading-day walk uses it, with a weekday fallback named on screen. Early closes are not modelled. → docs/reference.md, Trading calendar
- `/api/watchlist/save` and `/api/income/save` replace the whole list: re-read the server copy at click time and edit that. → docs/reference.md, List writes
- `wlMutate()` is the only watchlist write: one mutation in flight, pre-save checks under the lock, 60-name cap enforced here, `count === previousCount + delta` checked. → docs/reference.md, List writes
- `income:tickers` is a separate list of `{ticker, addBelow, category}`; the save strips other fields. → docs/reference.md, Income list
- When `exDivIsPast`, render "last <date>", never upcoming; never project an ex-div date. → docs/reference.md, Income list
- The Fundamentals group reads `/api/quote`, a raw Yahoo passthrough. The fundamentals each verdict was prompted with are not published. → docs/reference.md, Fundamentals and peers
- Growth, margins and ROE are fractions; `debtToEquity` is percent-scaled and renders ÷100 beside Yahoo's raw. → docs/reference.md, Fundamentals and peers
- Keep a missing module, a missing field, an empty `{}`, a refused negative P/E and a published zero apart. → docs/reference.md, Fundamentals and peers
- The price-only quote fallback is recognised by shape; `_meta` does not flag it. → docs/reference.md, Fundamentals and peers
- `/api/peers/:ticker` runs on click only and is not an industry peer set. → docs/reference.md, Fundamentals and peers

## As built: tracked plans

- `plan` is on every batch row, on `/api/analysis/:ticker`, and beside `analysis` on the synthesis POST. → docs/reference.md, Plan facts
- `plan` has four states: key absent, null, `state: 'unknown'` with a reason, or a plan (`none`, `open`, `stopped`, `closed`). Each renders differently; unknown never reads as intact. → docs/reference.md, Plan facts
- Every plan renders through `planCompact()` / `planFull()`, on every surface. → docs/reference.md, Plan facts
- PRICE THROUGH STOP is display only: it changes no state and never says when the level was crossed. → docs/reference.md, Plan facts
- Never parse a stop out of call text. → docs/reference.md, Plan facts
- `generateVerdict()` copies `plan`, `changedSince`, `basisAfterStop` and `flags` into the shared store. → docs/reference.md, Plan facts
- `?planfix=1` overlays labelled test plans in memory and switches verdict generation off. → docs/reference.md, Plan facts

## As built: Channels

- The page decides nothing about channels: states, calls, confidence and gates render as shipped. → docs/reference.md, Channel facts
- Three "no data" states, never merged: key absent, `channel: null` with `channelReason`, and `not_channel`, which is a finding. → docs/reference.md, Channel facts
- `stretch` can be an object of nulls; test `stretch == null || stretch.barsAgo == null`. → docs/reference.md, Channel facts
- Express direction comes from the structure, never from `type`. → docs/reference.md, Channel facts
- `chanStagesHtml()` renders the five stages on the ticker page only; the Channels tab uses `chanBoardDetails()`. → docs/reference.md, Channels board facts
- Deliberately absent: VWAP, seasonality, open interest on watchlist rows, channels on Radar. → docs/reference.md, Channel facts
- Reward to risk (`plan.rrMid`, one decimal) shows on the Channels cards only, "for now" (Amber, 2026-12-31; reverses 2026-12-18). → docs/reference.md, Channels board facts
- The Names Channel column sorts on `swingZ` and falls back to the Swing cell when the key is absent. → docs/reference.md, Channel facts
- The ticker page renders the same batch-row `channel`; off-watchlist, batch loading and batch failed are their own states. → docs/reference.md, Channel facts
- The chart overlay draws shipped numbers anchored at the row's `swingEvalX`, and says why when it draws nothing. → docs/reference.md, Channel facts
- Channels is a card board (Amber, 2026-12-31): strip, cards, three compact tables, two folds, details on a click. → docs/reference.md, Channels board facts
- A null plan has one wording on the ticker page, `CHAN_NO_PLAN`. → docs/reference.md, Channel facts
- Every card carries the 30-session chart, drawn from `series` (Amber, 2026-12-31; reverses "no tab-level chart"). No series: no chart. → docs/reference.md, Channels board facts
- Channels shows its date and time once, at the top (Amber, 2026-12-31). → docs/reference.md, Dates and source tags
- Anything below it shows a date only when it differs, and then always (Amber, 2026-12-31). → docs/reference.md, Dates and source tags
- One date format app-wide, in PT: `ddDay()`, `ddStamp()`; no visible ISO dates (Amber, 2026-12-31). → docs/reference.md, Dates and source tags
- Source tags show once per tab, on a stock only when they differ (Amber, 2026-12-31). → docs/reference.md, Dates and source tags
- The backtest figures show in a collapsed section beside their base rate (Amber, 2026-12-31). They are typed from a record: `CHAN_BOARD_TEST`. → docs/reference.md, Channels board facts
- A near row's side comes from `channel.near`, never `side`; its `conflict: false` means not compared. → docs/reference.md, Channels board facts
- *Stretched in a trend* is `not_channel` plus a shipped `swingSignal`: unscored, with no call, plan or Today card. → docs/reference.md, Channel facts
- Only the Channels view may exceed the 1280px width cap (up to 2000px). → docs/reference.md, Channel facts
- In stage 4 only the earnings line is a channel veto; news, the verdict and the market are context. → docs/reference.md, Channel facts
- `droppedNoClose` is a note, never a gate. Absent means an older Worker, not "nothing dropped". → docs/reference.md, Channel facts
- The batch row's `quoteType` is read only in stage 4's earnings line. → docs/reference.md, Channel facts
- The off-watchlist scan is one `GET /api/channel/scan`, on the Channels view only. → docs/reference.md, Off-watchlist scan facts
- Every scan state has its own render, never an empty table; HTTP 404 is an older Worker, not `ok: false`. → docs/reference.md, Off-watchlist scan facts
- Scan rows are read with no rating and carry no `quoteType`, `changePct` or `earningsDate` string. → docs/reference.md, Off-watchlist scan facts
- An unenriched scan row is either past the cap (`chainOi: null`) or a failed earnings read; tell them apart by `chainOi`. → docs/reference.md, Off-watchlist scan facts
- Scan rows feed nothing else: not the queue, Names or any watchlist count. → docs/reference.md, Off-watchlist scan facts
- + watch on a scan row is the Names add (it spends one verdict), behind a two-step confirm. → docs/reference.md, Off-watchlist scan facts
- Indicator settings are named from `channelParams`, never typed; a missing key prints n/p. → docs/reference.md, Off-watchlist scan facts
- `channel.repairedBars` is `[]` when none and absent on an older Worker; both render nothing. → docs/reference.md, Rebuilt-bar facts
- `channel.dropReasons` pairs by index with `droppedNoClose`. → docs/reference.md, Rebuilt-bar facts
- Rebuilt bars have one wording, `chanRepairedTxt()`; on Channels it sits in Details behind an amber dot. It decides nothing. → docs/reference.md, Rebuilt-bar facts
- When a rebuilt last bar has no volume, `breaking.volumeReason` says the volume test did not run. → docs/reference.md, Rebuilt-bar facts
- An unknown plan shows its last recorded stop as *not tested after* `checkedThrough`. → docs/reference.md, Rebuilt-bar facts
- Plan fields `breachUntested`, `breachRebuilt` and `rebuiltTested` are absent unless set, and change no tier, order or count. → docs/reference.md, Rebuilt-bar facts

## As built: queue clock

- `buildQueue()` is a pure function of the shared store plus a PT clock; it never fetches. → docs/reference.md, Queue clock facts
- `?clock=<ISO>` freezes the queue's clock, with a red chip. Staleness badges stay on the real clock. → docs/reference.md, Queue clock facts
- The session phase reads the NYSE calendar; the weekday rule is the named fallback. → docs/reference.md, Queue clock facts
- Deadlines fall at 13:00 PT: BMO on the prior trading day, AMC on the report day. `unknown` and field-absent both assume BMO, in different words. → docs/reference.md, Queue clock facts
- No trigger times, ever: chips show the current price against the level, with an as-of. → docs/reference.md, Queue clock facts
- Tier 3 is at/through level or stop. A through-stop, or a stop-out from the current or previous trading day, cards whatever the rating. → docs/reference.md, Queue clock facts
- A `turn_confirmed` + `high` channel always cards, last in tier 4 unless already in tiers 1–4; `moderate` never affects the queue. → docs/reference.md, Queue clock facts
- A HOLD never cards on its verdict; clock-driven tiers 1–2 and tier-3 stop events still card it. → docs/reference.md, Queue clock facts
- Tier 5 orders by |recRank|; a loaded structure is only a tiebreak. → docs/reference.md, Queue clock facts
- Tiers 1–4 are uncapped; tier-5 fills only top the queue up to 6. An empty queue states a finding. → docs/reference.md, Queue clock facts
- The top-3 queue line is informational, takes no slot, and shows only for the current trading day's record. → docs/reference.md, Queue clock facts
- `print-tape` cards are a separate row family: only `candidate` and `divergent` card, below tiers 1–2 and above tier 3, and they never displace a tier 1–4 card. → docs/reference.md, Queue clock facts
- Queue expansion state lives in `state`, never as a DOM class. → docs/reference.md, Queue clock facts

## As built: session brief

- Four slots, in PT: 06:00 open, 07:15 post-open read, 11:30 pulse, 13:15 close. → docs/reference.md, Session-brief facts
- Every slot published today renders as its own card, in order, with its own PT as-of. → docs/reference.md, Session-brief facts
- The brief uses the queue's clock; never add a second one. → docs/reference.md, Session-brief facts
- A record from another PT date shows on the timeline, never as a card. → docs/reference.md, Session-brief facts
- The `dd:brief-slots` bank keeps the newest `ts` per slot for one PT date; `?clock=` never writes it. → docs/reference.md, Session-brief facts
- `held locally` appears only when the bank and the wire differ; do not "fix" it. → docs/reference.md, Session-brief facts
- A slot that has not run renders as a named state. Test `complete === false`, never `!complete`. → docs/reference.md, Session-brief facts
- The 07:15 slot gates on schema, reads `_instr.phase` and `complete` together, and never feeds the queue. → docs/reference.md, Session-brief facts

## Render rules

- `index.html` is one inline script, so a duplicate `function` name silently replaces the first: grep before adding a helper. → docs/history.md, Render-scope facts
- Every `*Cell()` called from a `<tr>` must return its own `<td>`. → docs/history.md, Render-scope facts
- Assert cells per row against the header count when a table renderer changes (`tableAssertRow()`). → docs/history.md, Render-scope facts
- A sort key is the value the cell shows; nulls sort last both ways. Options is not sortable. → docs/history.md, Render-scope facts
- Check whether a field lives on the row or the envelope (`swingThreshold` and `swingBars` are on the envelope). → docs/history.md, Render-scope facts
- Names expander state lives in `state.namesOpen`, not on the DOM. → docs/history.md, Render-scope facts
- `#build-tag` renders from `DD_BUILD`; never hand-write a badge. → docs/history.md, Render-scope facts
- When a Worker fact changes, grep the rendered copy for the old claim in the same task. → docs/history.md, Render-scope facts
- Compute a warning's severity from the outcome, after reading the records. → docs/history.md, Render-scope facts
- Check a field's home in the Worker's return literal before explaining its absence. → docs/history.md, Render-scope facts
- Verify a render change in a real browser DOM, not by string tests. → docs/history.md, Render-scope facts
- Spell cron expressions out in words inside block comments: a star followed by a slash closes the comment. → docs/history.md, Render-scope facts

## Design system

Same tokens as trading_dash. CSS custom properties in `:root`; never hardcode a
hex. `--bull #23d18b` / `--bear #f25f5c` / `--amber #f4b740` (neutral + stale) /
`--cyan #5ec5ea` (data accent) / `--violet #b48ead` / `--bg-0..3` / `--ink-0..3`.

**Contrast is a constraint, not a preference (phase 9).** Every ink tier meets
WCAG AA (4.5:1) for body text against the whole `bg-0..bg-3` surface range,
worst case measured on `bg-3`:

| token | value | worst-case | role |
|---|---|---|---|
| `--ink-0` | `#f5f1eb` | 15.32:1 | primary |
| `--ink-1` | `#c9c5be` | 10.02:1 | secondary body |
| `--ink-2` | `#a9a6b5` | 7.23:1 | muted labels, nav — **was `#888591`, 4.77:1** |
| `--ink-3` | `#858391` | 4.64:1 | metadata, provenance, `.dim` — **was `#5a5862`, 2.47:1** |

`--ink-3` is the most-used ink on the site (49 CSS references) and sat under even
the 3:1 large-text floor. It powers `.dim`, every `.why` provenance string and
every "not published" reason — exactly the text that explains why a number is
missing. Unreadable, that text is the blank cell honesty rule 2 forbids.

**This is a DARK theme: raising contrast means moving the grays LIGHTER.** The
tiers keep ~1.4–1.55× contrast steps, so muted still reads as muted. Four tiers
were kept rather than consolidated — they carry distinct roles and the token
names are part of this contract.

**Never dim text with `opacity`.** It composites against the background and
silently halves contrast: `.tl .t.pend` at `opacity: 0.5` measured **2.15:1**,
the least readable text on the site, on the states whose whole job is to explain
an absence. Dim by choosing a lower ink tier. `opacity` on a *row* of already-AA
text is fine above ~0.72 (`.optrow.dimrow`, `.optcell.faded` measure 6.17:1);
below that it fails. Disabled controls (`.btn:disabled` at 0.5) are exempt —
WCAG 1.4.3 excludes inactive UI components.
Fonts: Fraunces (display serif), Geist (body), JetBrains Mono (numbers/labels).
Status is never conveyed by color alone.

## Known gaps: open

Numbers are permanent. Closed: 1, 2 and 16 (→ docs/history.md, Known gaps: closed).

- **3.** Qualified vs ordinary dividend tax is not derivable and is not shipped. → docs/reference.md, Known gaps
- **4.** No cut can ever be detected on a `variable` payer, and a name near the 0.50 threshold could flip kind. → docs/reference.md, Known gaps
- **5.** No position sizes anywhere, so coverage is a count. → docs/reference.md, Known gaps
- **6.** Radar's universe is the Yahoo screeners, not the S&P 500 + Nasdaq 100. → docs/reference.md, Known gaps
- **7.** The session-brief bank is per browser profile and per origin. → docs/reference.md, Known gaps
- **8.** No record of the top-3 strip being checked against a live published record. → docs/reference.md, Known gaps
- **9.** No record of a print-tape card being checked against a live record; schema 3 is fixture-verified only. → docs/reference.md, Known gaps
- **10.** The holiday gap in the two-date print-tape fetch is closed, but the weekday fallback still has it, and it is unchecked on a real holiday. → docs/reference.md, Known gaps
- **11.** `?clock=` cannot exercise the brief bank's write path, by design. → docs/reference.md, Known gaps
- **12.** No real populated plan had rendered when phase 20 shipped. → docs/reference.md, Known gaps
- **13.** The read-back after a regenerate accepts the first 200, so it can briefly show an older verdict or plan. → docs/reference.md, Known gaps
- **14.** A scale-suspect confidence still feeds `recRank`. → docs/reference.md, Known gaps
- **15.** No live `turn_confirmed` + `high` row had rendered when phase 21 shipped. → docs/reference.md, Known gaps
- **17.** The chart overlay's window is located by date, not checked bar for bar against the Worker's. → docs/reference.md, Known gaps
- **18.** The Channels phone layout was measured only in a headless 390px emulation. → docs/reference.md, Known gaps
- **19.** Stage 4 had rendered on the fixture only when this was written; its fund branch is still fixture-only. → docs/reference.md, Known gaps
- **20.** The rebuilt-bar Worker change was deployed on 2026-12-26 (Amber); no rebuilt bar has yet been seen rendered from live data. → docs/reference.md, Known gaps
- **21.** Watchlist batch rows carry no company name, and scan rows no day change, so those spots on the cards are empty or a dash. → docs/reference.md, Known gaps
- **22.** No live scan row with a chart or checks had rendered when phase 24 shipped. → docs/reference.md, Known gaps
- **23.** The site header is wider than a phone (819px at 390). → docs/reference.md, Known gaps
- **24.** Small leftovers noticed in phase 24: two stale README lines and a dead branch in `chanStage4Html()`. → docs/reference.md, Known gaps
- **25.** Chart axis labels; `/api/daily` can spend on load. → docs/reference.md, Known gaps

## Never built, and next

- Specified but not built: the header re-read button (`rereadAll`), the Street ratings graphic, chart patterns without a confidence number, and the cells-per-row assertion on the Options, Top-3, Earnings history and Diversify tables. → docs/history.md, Specified, never built

### Agreed next projects — NOT STARTED

*(The Fundamentals group + related-symbols comparison, item 1 here on
2026-11-27, shipped the same day as phase 18.)*

1. **Position awareness** — CSV import, lots held in the browser only, **no
   broker connection**. This is the first thing that would give the app position
   sizes (gap 5), and so the first thing that could make a coverage figure a
   weight rather than a count; until it ships, the "counts, never percentages"
   rule stands.
2. **Trade journal and mistake review**, built on the same browser-held store as
   (1).

## Working pattern

- Windows PowerShell 5.1; project at `C:\dev\decision_dash`; not VS Code.
- Claude Code auto-commits and auto-pushes at task completion. One commit per
  logical task. Never force-push, never rewrite published history, never commit
  secrets. Hold the commit when a task ends broken, unverified, or on an open
  question.
- Worker deploys are Amber's, manual, from trading_dash. Never run
  `npx wrangler deploy`.
- Kill background processes (http-server) when a task completes.

**The privacy hook.** A command it blocks is **never altered, split, encoded, wrapped in a
script or re-sent in another form**: ask me to run it with `!`. **Editing `worker.js`
through the Edit tool is not a workaround and sends nothing anywhere.** **Anything else
that would reach a blocked command's result by another route is a stop and a question to
me first, not after.**

## Verification standard

- **VERIFYING THE TICKER PAGE IN A BROWSER CAN SPEND, so the harness blocks the
  spend paths** (phase 18). `maySpend`-gated paths fire on ordinary loads:
  `maybeAutoVerdict()` POSTs `/api/ai/synthesis` for any ticker with no record
  for the current trading day, and `/api/watchlist/batch` queues
  `refreshTickerAnalysis` for any requested name with no recommendation.
  Measured 2026-11-27: opening KO, JPM and SCHD each attempted
  `POST /api/ai/synthesis` on load. A "no spend" verification therefore fails
  `/api/ai/*`, `/api/earnings*` and `/api/watchlist/batch` in the browser
  (CDP `Fetch.failRequest`) — the request is counted, never sent. Note that the
  failed batch stops the shared sweep, so request counts taken this way are
  comparable to each other, not to a production load.
  **Phase 19 served the batch from a FIXTURE instead of blocking it**
  (`scratchpad/p18/rows.mjs`: deterministic rows over the real 40 tickers,
  `_meta.source` labelled FIXTURE, never sent to the Worker). Names renders at
  full size that way, which a blocked batch cannot do. The cost: every Names
  render check in phase 19 read fixture rows, not live ones.

Same bar as trading_dash, abbreviated:

- Print, don't assert — computed beside expected, with deviations. "Verified"
  without a number is not verification.
- **A newly rendered figure gets eyes on it in a browser before the commit is
  done.** A value that is only wrong at the render layer (unit slip inside a
  `<td>`, percent vs fraction, wrong cell) is unreachable by any test that stops
  at the JSON.
- An empty comparison is not a pass — assert a non-zero population on both sides
  and print the count beside the verdict.
- Name the verification method's blind spot (curl cannot see CORS preflights or
  the browser cache; a DOM shim cannot see layout).
- Verify against a second case; one passing ticker is a coincidence.

## Before / after every task

Read `CLAUDE.md` and `DESIGN.md` first; do not work from assumptions carried from
prompts or prior sessions — if an instruction contradicts the code or these docs,
say so before acting. Update the docs in the same task that changes what they
describe. Report what you could not verify, separately and explicitly. When a bug
is found, add a rule here naming the specific failure that produced it.
