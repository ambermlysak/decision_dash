# Reference — decision_dash

Field-by-field detail moved out of `CLAUDE.md` on 2026-12-31, word for word. `CLAUDE.md` holds the short current version of each line and all the rules. Phrases such as "this file", "above" and "below" in the moved text refer to the old single `CLAUDE.md`.

## Design contract: full text

1. **Surfaces:** five tabs — **Today** (regime line · action queue · levels watch
   · Radar · session briefs (06:00 → 07:15 → 11:30 → 13:15) · calendar · your-movers · sector heatmap; *order and form
   amended by Amber 2026-12-31, phase 25: see* Today cards *below*),
   **Names**, **Channels**, **Options**, **Diversify** — *amended from four by Amber
   2026-12-17, phase 21: Channels renders the Worker's channel detector* — plus the per-ticker page (hero decision
   block + **5** collapsed evidence groups: Technicals / Fundamentals /
   Positioning / Street & story / Record — *amended from 4 by Amber 2026-11-27,
   phase 18*). No Midday tab, no momentum scanner, no IPO calendar, no market-wide
   ≥10% movers, no sector prose on the main surface.
2. **The action queue is time-aware.** Morning = the plan; intraday = triggered /
   approaching / invalidated; post-close = what resolved + tomorrow. Each card:
   ticker · action · trigger · structure · invalidation · one-clause why · source
   + as-of. Assembled **client-side from payloads the page already fetches**
   (analysis records, long batch, econ calendar, movers). A server-side
   `/api/queue` is a later trading_dash task if warranted. **One card kind is
   not assembled client-side: `print-tape`**, which renders a banked
   `/api/printtape` record — the Worker measures the print against the tape and
   publishes the verdict, and the page renders THAT with its as-ofs rather than
   re-deriving it.
3. **One verdict store.** One ticker = one verdict record per trading day
   (`analysis:{TICKER}`). Every surface renders THAT record with its as-of. The
   ticker page revalidates and writes back to the same key; Names re-reads on tab
   focus and on the 30-second staleness sweep. **Two surfaces disagreeing on a
   verdict is a provenance bug, not cosmetics** — this rule exists because the old
   dashboard's watchlist and ticker page could disagree on the same day.
   **Amended 2026-12-16.** One verdict record per trading day still holds:
   `analysis:{TICKER}`, newest wins for the same day. **Plan state now persists
   across days beside it**, in `plan:{TICKER}`. The rating is the model's and can
   change every day. The stop is computed in code, can only tighten, and stays hit
   once hit. A `stopped` plan beside a BUY is therefore a valid pair, not a
   conflict to resolve in the page. Never derive one from the other.
4. **Earnings timing is a first-class input.** BMO → the hold/exit deadline was
   the *prior* session's close and the report day is reaction-only. AMC → the
   deadline is that day's close. **As built**, the Worker classifies from
   `calendarEvents.earnings.earningsDate` — Yahoo's fixed UTC anchors first
   (`12:30:00Z` = BMO, `20:00:00Z` = AMC, trading_dash `b1c3a9e`), then the
   wall-clock fallback (04:00–09:30 ET = BMO, ≥16:00 ET = AMC) —
   and ships `earningsTs` / `earningsSession` / `earningsIsEstimate` on every
   watchlist row; `unknown` → assume the earlier deadline **and label the
   assumption**. Estimated dates render `est.`
5. **Radar** (off-watchlist discovery): gates = market cap > $10B, price > $20,
   listed options with real OI, average dollar-volume floor; **max 5
   candidates/day** (3 mover + 2 sector slots), each with a mechanical one-line
   why and one-click add-to-watchlist. Adoption grows the sweep universe BOTH
   dashboards share. **As built**, `/api/radar` sources are Yahoo screeners
   (`day_gainers`, `most_actives`) plus the banked sector picks, ranked by rvol —
   not the S&P 500 + Nasdaq 100 sweep this document originally specified.
6. **Diversify is deliberately quiet** (was "Income"). Categorized sleeves —
   `income` | `cyclical` | `value` | `defensive` — with the category **assigned by
   the user** on each `income:tickers` entry and **never inferred**. It surfaces
   in Today only on events: ex-div ≤ 7d, a cut, payout > 90%, or price entering a
   stated add zone; it never feeds the action queue. **v1 ships NO AI verdicts** —
   no rating, no call, no badge, because no AI touches this path. The coverage
   strip is **counts** labelled *"list coverage, not portfolio weights — position
   sizes unknown"*, never percentages: this app has no position sizes, so a
   share-of-portfolio figure would measure nothing.
7. **Click-through is universal, and internal.** Any ticker → its ticker page. An
   option rec → Options with that name's row expanded. Hash deep-links
   (`#ticker/NVDA`, `#options/NVDA`) are the mechanism. **The interim
   old-terminal links are retired** — Names, the queue, the Today modules, the
   Radar rows, the Diversify rows and the Options rows all route internally.
   **Exactly ONE deliberate escape hatch survives**, on the ticker page: *"open X
   in the old terminal ↗"*, for the cards phase 5 did not carry over (chart
   patterns, the V/OI table, the projection overlay). Do not reintroduce others;
   do not remove that one.
8. **Methodology prose never sits above data.** Legends live in a `?` modal.
   *(Amended by Amber, 2026-12-31: on Channels two collapsed sections below the data
   replace the modal. Prose still never sits above data.)*
9. **Names edits the shared watchlist** (amendment approved by Amber
   2026-11-27, phase 19). A manual **add** in the Names header and a
   **remove** inside each row's expander join the Radar adopt as write paths to
   `watchlist:tickers` — all three through ONE function, `wlMutate()`. Add
   confirms the symbol on `/api/quote` first and states on its face that the
   new row will generate a verdict (one Claude call); the click is the consent.
   Remove is a two-step in-page confirm naming what it does and does not do.
10. **Names is 7 columns: Ticker · Verdict · Key level · Trend · Channel ·
   Earnings · Options** (amended from 6 by Amber 2026-11-27, phase 19 — this
   reverses DESIGN.md's cut of Swing to the expander; **Swing became Channel,
   still 7 columns, amended by Amber 2026-12-17, phase 21**). Attention order stays
   the default. **Names gains verdict filters (phase 19.3) and column sorting
   (phase 19.4)** — same amendment. A filter never hides a row silently: the
   count line states how many it hides.

## Worker interface facts (learned the hard way over there)

Spend, serving and probe rules from this section stayed in `CLAUDE.md`; its incidents are in `docs/history.md`.

### Watchlist and long batches

- **`/api/watchlist/batch` SILENTLY TRUNCATES at 30 symbols** (`.slice(0, 30)` in
  `handleWatchlistBatch`) and **requires `?symbols=`** — it does not read the
  saved list. A 39-name watchlist requested in one call returns 30 names, no
  error, no flag: a quietly short table that looks complete. **Chunk at 15**
  (what trading_dash does) **and assert the returned union against what you
  asked for**, rendering the difference as a named state. Found in phase 1;
  `/api/long/batch` caps at 60 (`LONG_MAX_SYMBOLS`) and needs no chunking today.
- `/api/long/batch` is a **cache read, not a computation**: uncached tickers come
  back in a top-level `missing[]` array with a per-symbol `not-loaded` reason,
  not in `rows`. In practice almost every row is not-loaded until someone expands
  it. "Not loaded" is a load state and must not render like "no trade here".
- **`ivRank` IS A FRACTION 0–1, NOT A RANK OUT OF 100** (trading_dash
  `ivRankFrom()`: `(iv − min)/(max − min)`, `toFixed(4)`, `0` on a flat history,
  `null` with `rankReason` under the minimum days; the Worker's own gates and its
  card text multiply by 100). **Fixed 2026-12-17 as a pre-phase-21 display bug**:
  `volChip()`, the ticker hero's vol line and the top-3 entry tooltip printed the
  raw fraction (`IVR 0.1892`) beside an Options legend that reads `rank ≤ 40`.
  All three now render through ONE helper, `ivRankPts()` (`Math.round(v × 100)`,
  so `IVR 19`; `0` renders `IVR 0`, never as absent), with the shipped fraction on
  hover (`ivRankTip()`). Display only — `buyable`, `buyableReason` and every
  comparison are untouched; the page decides nothing about vol. A null rank keeps
  its existing reason text. Verified on AAPL 0.1892 → 19, AMD 0.3488 → 35,
  AMZN 0.1726 → 17 (live) and 0 / 0.005 / 1 / null (fixture).

- **The watchlist batch carries earnings SESSION TIMING on every row**, read in
  `handleWatchlistBatch` off one `calendarEvents.earnings` object so all of it
  describes one report: `earningsDate` (a preformatted `"Mon D, 'YY"` string),
  `daysToEarnings` (integer, see below), `earningsTs` (the raw first
  `earningDate` entry as ISO 8601 UTC, or `null`), `earningsSession` (always one
  of `bmo` | `amc` | `unknown` — **never null**, so `unknown` is the Worker saying
  it could not tell and a MISSING key is an older Worker) and
  `earningsIsEstimate`. `index.html` reads all three (`sessionTag()` /
  `estimateTag()`, the queue's deadline tiers). There is still no field named
  `earningsTimestamp`; the session is derived Worker-side, never on this page.
  *History: until trading_dash `97f5be5` (2026-08-18) the batch carried only
  `earningsDate` + `daysToEarnings`, and this bullet said BMO/AMC could not be
  derived here.*
- **`daysToEarnings` goes negative** when the stored date is behind the report
  (seen at −13). Any "earnings within N days" filter needs a lower bound of 0 or
  it pulls stale past-dated rows into the urgent group.
- **`recRank` is `+confidence` for BUY, `0` for HOLD, `−confidence` for SELL.**
  `0` is a real rank and `null` is the absence of a record; sorting them together
  buries a no-record row among the HOLDs.

### Earnings endpoint

- **`GET /api/earnings/:ticker` — the full response shape, recorded so nobody
  rediscovers it by spending.** Read out of trading_dash's
  `handleEarningsAnalysis` / `gatherEarningsFacts`; confirmed on the wire
  against NVDA 2026-08-27 (`cached: true`, no call spent).
  - **top level:** `ticker` · `facts{}` · `analysis{}|null` · `ts` · `_meta{}`.
    Plus `cached: true` **only on a KV hit** — the flag is ABSENT on a fresh
    generation, so cache state is `=== true` vs field-absent and **never a
    truthiness test**. Plus `error` (a string) with `analysis: null` when the
    symbol has neither a report date nor any EPS history. Plus `factsOnly: true`
    under `?facts=1`.
  - **`facts`:** `ticker` · `company` · `reportDate` · `dateSource` ·
    `history[]{quarter, epsActual, epsEstimate, surprisePct}` ·
    `revenue[]{quarter, revenue, earnings}` ·
    `nextQuarter{epsEstimate, revenueEstimate, epsRevisedUp, epsRevisedDown, growthPct}` ·
    `currentQuarter{epsEstimate, growthPct}` ·
    `profile{marketCap, trailingPE, forwardPE, profitMargin, revenueGrowth, targetMean, currentPrice}` ·
    `reaction{}|null` · `news[]` · `newsStatus` · `newsWindow{}|null` · `newsSource|null`.
  - **`reaction`:** `reportDate` · `reactionDate` · `timing` · `isPartial` ·
    `priorClose` · `reactionClose` · `openGapPct` · `day1Pct` · `day5Pct` ·
    `sinceReportPct` · `volumeVsAvg` · `sessionsSince`.
  - **`analysis`:** `quarter` · `verdict` (BEAT|MISS|MIXED) · `headline` ·
    `scorecard[]{metric, actual, estimate, result}` · `highlights[]` ·
    `callCommentary[]{theme, detail, source}` · `priceAction` · `watchNext[]`.
  - **`_meta`:** `source` (`'Yahoo + Claude synthesis'`) · `ok` · `delayed` ·
    `note` · `asOf` · `ttlSeconds` (43200) · `fetchedAt`. **NO `model` field
    anywhere** — the model name is not published and must not be inferred from
    `source`.
- **`/api/earnings` gotchas, all of which the block names on its face.**
  `_meta.asOf` is `facts.reportDate` — a **calendar date for the report, not a
  fetch time**; `_meta.fetchedAt` is the fetch time, and **on a cache hit it is
  the ORIGINAL generation**, banked in KV with the rest of the object, not this
  request. `facts.history` is capped at **FOUR** quarters (`.slice(-4)`) and
  ships **oldest-first**. There is **no session (BMO/AMC) field and no
  `isEstimate` flag** on this payload at all: `reaction.timing` answers a
  different question (which session *traded* the print) and must not be
  substituted for one. `dateSource` is one of `Yahoo earnings call date` ·
  `Yahoo earnings calendar` · a price-gap fallback whose own string starts
  `inferred from…` (this is the only estimate signal, and it is what the
  `inferred` tag renders from) · `null`. The freshness window is **12h**
  (`EARNINGS_TTL`) while the KV `expirationTtl` is **48h**, so a record can be
  in KV and still regenerate — **"not expired" and "still a cache hit" are
  different questions**, as with `analysis:`. Reported revenue carries **no
  consensus anywhere**, so no revenue quarter can ever be scored a beat or a
  miss, and the Worker rewrites any scorecard entry with a missing estimate to
  `result: n/a` before it ships.

- **`/api/earnings` 403s without an `Origin` header.** A curl with only
  `x-dash-key` returns `{"error":"Forbidden"}` and 21 bytes. Send
  `-H "Origin: https://ambermlysak.github.io"`. A 403 here is the allowlist, not
  a bad key — and it is easy to misread as the record being missing.
- **`facts.revenue` quarters are FISCAL labels (`3Q2025`, `1Q2026`), not ISO
  dates, and do NOT sort lexicographically.** Sorting them as strings put
  `4Q2025` and `3Q2025` ahead of `1Q2026`, so the newest quarter rendered last
  while the model's own prose walked the same series forward in time — two
  orderings of one series on one screen. Parse `NQYYYY`; where a label does not
  parse, render payload order and **say so** rather than imposing an order the
  page cannot back. Caught by reading the painted DOM, not the JSON.

### Verdict store

- **`POST /api/ai/synthesis/:ticker` works for OFF-WATCHLIST tickers** and writes
  `analysis:{TICKER}`. Measured 2026-08-19 on COST (404 before, 200 after,
  ~20s). It returns `{ticker, type, analysis:{…}, ts, _meta}` — the record is
  nested under `.analysis` and its `ts` is **null there**; only the envelope and
  the stored record carry the timestamp, so the caller must re-read
  `/api/analysis/:ticker` rather than trust the POST body. `_meta.ttlSeconds` is
  172800 (48h), so a record outlives its trading day: **"not expired" and "is
  today's" are different questions** and the design contract asks the second one.

- **The verdict store now serves ONE record shape — the Worker normalises at
  the READ boundary** (Worker deploy confirmed live 2026-08-20). Records read
  `{rating, confidence, recommendation, drivers[]|null, summary, ts, schemaEra,
  driversSource}`. A legacy record keeps `schemaEra: 'legacy-synthesis'`, has its
  `recommendation` mapped from the retired `action`, and carries `drivers: null`
  with `driversSource: 'not-in-legacy-synthesis-shape'`; a nightly-batch record
  reads `schemaEra: 'canonical'` with `driversSource: 'record'`. The retired
  fields (`action`, `factors{}`, `trend`, `pattern`) are **gone from the read
  path** — measured absent on COST/WMT/KMB/MO/CLX/KO.
  **The client-side normalisers `verdictCall()` / `verdictDrivers()` are DELETED**
  (they had become identity functions); every surface reads `recommendation` and
  `drivers` directly. History, because the failure is worth keeping: the store
  used to hold two shapes, every surface read only `recommendation`, and a
  verdict generated by the button rendered "the record carries a rating but no
  one-line call" while carrying one under `action`.
- **THREE endpoints serve the verdict record and they do NOT carry the same
  metadata.** Measured 2026-08-20 before deleting the normalisers:
  `GET /api/analysis/:ticker` carries `schemaEra` + `driversSource`;
  `GET /api/watchlist/batch` is normalised (KO/MO/CLX carry `recommendation` as a
  string and `drivers: null`, no `action`, no `factors`) but publishes **no
  `schemaEra` and no `driversSource`**; the `POST /api/ai/synthesis` response
  body is normalised too — `.analysis` carries `recommendation` + `drivers[]` and
  no `action` — but carries **no `schemaEra`, no `driversSource`, and its inner
  `ts` is still null**. So a drivers-absent reason may quote `driversSource` only
  where the payload actually has one, and must say the payload publishes none
  where it does not. **Do not fabricate the reason from the field's absence.**
- **`drivers: null` is now a ROUTINE state, not an error**, and every render site
  must name it. It is null on every legacy record, arriving pre-normalised. The
  Names expander is the only surface that renders drivers; it renders
  `drivers n/p` with the payload's own `driversSource` on hover. Honesty rule 7:
  a refused measurement is a finding, and a null drivers list is the Worker
  telling us the source record never had one.

### Short interest and track record

- **`/api/short/:ticker` returns `periods` NEWEST-FIRST.** Reading it as
  oldest-first inverted the direction word: the Positioning header rendered
  "Shorts rising" beside a line reading "−9.7% vs prior", the label and the
  number contradicting each other on one screen. **Sort on `settlementDate`;
  never trust array order for a time series.** Found in phase 5.

- `/api/track/:ticker` can return `calibration.byRating: null` outright (seen on
  SMR) — guard it before indexing, and render the payload's own resolution
  reason instead of empty tiles.

### Daily brief payload

- **`/api/daily` is FOUR independent KV keys MERGED AT READ by
  `handleDailyGet`** — `daily:snapshot` (the 06:00 `open{}` plus the top-level
  `headline` / `newsCards` / …) · `daily:postopen` (07:15, `postOpen{}`) ·
  `daily:midday` (11:30, `midday{}` — its body field is **`narrative`**, not
  `body`) · `daily:eod` (13:15, `eod{}` — `body` plus `complete`). Each job writes
  only its own key; nothing writes a combined object; a sibling is cleared
  **only on a PT-date rollover** (`purgeStaleDailySlots()`), and every writer
  stamps `ptDate`. This is trading_dash's documented current state
  (its CLAUDE.md "KV records", ARCHITECTURE.md §`/api/daily`). So a later write
  on the same PT day can no longer drop an earlier slot.
  *History, kept because the bank exists because of it:* until trading_dash
  `254d10e` (2026-08-20) `generateDailySnapshot` deleted the sibling keys on
  EVERY write. Measured 2026-08-19: 17:56 PT served open 06:02 / midday 11:31 /
  eod 13:13; an 18:11 PT request-path self-heal rewrote it to open 18:11 / eod
  18:11 with `midday` GONE. From this repo the merge deploy was recorded as
  UNCONFIRMED on 2026-08-20 11:05 PT; it is not re-probed in this file since,
  and the four-key fact above is taken from trading_dash's docs and code, not a
  probe from here.
  **What the `dd:brief-slots` bank is still for.** It is no longer a defence
  against a whole-payload rewrite. It still (a) holds a slot this browser
  received across a later read that serves nothing for it — the no-snapshot
  fallback envelope carries no slot keys at all, and `postOpen: null` is the
  Worker's answer for a KV read failure as well as for no write; (b) keeps the
  newest-`ts` record per slot, so a wire that later serves an OLDER or no record
  for a slot renders the banked one marked `held locally`; and (c) does nothing
  visible on an ordinary day, because a banked slot whose `ts` matches the wire
  renders with no marker. See
  the session-brief rules below; gap 7 for its per-origin limit.
- **`/api/daily` now carries FOUR slots — `postOpen{}` is the fourth** (trading_dash
  `345f9c3`, 2026-11-13; probed live 2026-11-16). Per trading_dash's docs the four
  are four independent KV keys merged at read (`daily:snapshot` · `daily:postopen`
  · `daily:midday` · `daily:eod`), each written by one job, a sibling cleared only
  on a PT-date rollover. `postOpen` is **`daily:postopen`, schema 1**, written
  07:15 PT with a 07:30 PT retry: a SECOND reading of the morning that reads the
  06:00 record and never writes it. Shape: `schema · body · ts · dataAsOf ·
  complete · baseline ('06:00'|'none') · ptDate · reason · inputs{baselineParts[],
  missingSources[], indexSymbols, sectorSymbols, watchlistNames, movers, atLevel,
  termSpread, scheduledReleasesToday, stopReason} · _instr{phase, …}`.
  - **`ts` is ALWAYS the real write time** — no `ts: 0` sentinel; the Worker's
    dedup carries a content term (`complete === true && ptDate === today`), so a
    refusal is both servable and retryable. **`dataAsOf` is the freshest CASH-index
    `regularMarketTime`**, not the run time; individual names may be older.
  - **FIVE `_instr.phase` outcomes, each written with a fixed `complete`:**
    `complete` (true) · `degraded` (false — a down source named in
    `inputs.missingSources` and in the body; the narrative stands) · `refused`
    (false — `market-snapshot-unavailable` or `snapshot-predates-open`, fired
    BEFORE the Claude call) · `generation-failed` (false — `no-narrative`) ·
    `truncated` (false — `answer-truncated`).
  - **EVERY phase carries a `body`, and for three of them it is NOT a narrative.**
    `refused` / `generation-failed` / `truncated` store the Worker's own fixed
    statement of why there is no reading. **A truncated answer is DISCARDED, not
    stored** (`stopReason === 'max_tokens'`, read in `generatePostOpenRead`), so
    there is no cut-off paragraph to render — the task prompt for phase 17 assumed
    there was; the Worker code is authoritative. On a refusal fired before the
    counts (refusals 1 and 2) `inputs` carries only `baselineParts` +
    `missingSources`; every count is field-absent there, not null.
  - **THE KEY IS THE DISCRIMINATOR.** `handleDailyGet` emits `postOpen: postOpen ||
    null` on its SNAPSHOT envelope, so on a Worker at or after `345f9c3` the key is
    always present there; `null` means KV served nothing (no write, or a KV read
    failure — the Worker serves `null` for both). That envelope always carries
    `midday` too, on older Workers as well, which is how it is recognised. The
    no-snapshot FALLBACK envelope (`{loading, ts, _meta}`) carries no slot keys on
    ANY Worker, so there the absence proves nothing. `marketLevels` (on the 06:00
    record, same commit) also proves the deploy, but it sits on a different record;
    the key presence is the direct test.
  - `_instr` on a normal morning **shares the invocation** with morning-rows'
    sweep, so its `capCost` is a per-job measurement only when `invocationCapCost
    === capCost`; the card flags the shared case. Measured live 2026-11-16 07:16
    PT: `capCost 12`, `invocationCapCost 12` — that firing ran alone.

### Top-3 ranking

- **`/api/long/batch` carries a `top3` RIDER — the daily top-3 options ranking**
  (phase 11), the same envelope pattern as `macro`. **THREE ENVELOPE STATES AND
  THEY ARE NOT INTERCHANGEABLE**, which the Worker's own `readTop3()` comment
  states outright: an **absent key** is a Worker predating the rider
  (field-absent); **`top3: null`** is this Worker reporting that KV holds no
  `top3:{PT-date}` record; a **record carrying `entries: []`** is the gates
  having run with nothing surviving — a valid published result. The value alone
  cannot separate the first two, so the frontend captures
  `state.top3KeyPresent` (a `hasOwnProperty` on the envelope) **beside**
  `state.top3`. A fourth state is ours, not the Worker's: the rider rides on
  that envelope, so **a long batch that failed to fetch is not field-absent** and
  must never be rendered as a claim about what the Worker publishes.
  `top3State()` returns exactly one of `failed` · `not-loaded` · `field-absent` ·
  `no-record` · `record`.
- **The `top3:` key is written by a 1:15pm PT cron, and `readTop3()` SERVES THE
  NEWEST SURVIVING RECORD — not today's key alone** (trading_dash `b730011`, then
  `50bf2e5` on 2026-08-31). It reads `top3:{ptDate()}` and, on a miss, walks back
  up to `TOP3_SERVE_WALKBACK_DAYS` (**5**) calendar days; retention is `TOP3_TTL`
  (**7 days**, raised from 36h in the same commit). So the ordinary reading on a
  trading morning, on a Monday, and after a holiday is the **previous session's
  record, served unmodified under its own `ptDate` and `asOf`** — the Worker
  attaches no `served` marker, because a second field claiming the same fact is a
  second field that can disagree. `top3: null` therefore now means **nothing
  survives anywhere in the serving window**, which is a stronger claim than the
  old "not 1:15pm PT yet"; the strip's null copy says the stronger thing.
  A re-run rewrites the key whole. A partial run still writes but does not stamp
  its dedup key (`complete: false` + `incompleteReason`); **`complete === false`
  is the test, never `!complete`.**
- **The serving window is NOT PUBLISHED on any payload this page fetches.**
  `gates` carries every weight, anchor and floor — and it rides on a *record*,
  so the one state that has to describe the window (no record) has nothing to
  read it from. `TOP3_WALKBACK_DAYS` / `TOP3_RETENTION_DAYS` in `index.html` are
  therefore **hand-carried copies** of the Worker's constants, they say so
  everywhere they render (`TOP3_WINDOW_NOTE`, on the null state, the stale badge
  and both modal branches), and **a Worker-side change to either would not show
  up on this screen**. Publishing the window on the envelope is a trading_dash
  task.

- **The score is a weighted composite over FIXED anchors, and it is
  decomposable.** Six components (`probMarket` · `probMeasured` · `sharpe` ·
  `win` · `beEm` · `dollars`), each clipped to [0,1], each shipping its raw
  input, its anchor, the clipped component, its weight and the points it
  contributed. **No score may render as a bare number** — the strip prints it
  against the record's own `weightTotal` and expands into the full table.
  `beEm` is INVERTED and its `anchor` is a **span**, not a threshold, so it is
  labelled as one; printing it as a divisor would assert arithmetic the record
  does not do. **Every weight, anchor, floor and rule string on this surface —
  including the ? modal's gate section — is rendered FROM `top3.gates`**, never
  typed into markup, for the same reason `state.longGates` is.
- **`E[$]` is in the blend and `E[R]` is deliberately not.** The candidate's own
  `upsideTruncatedReason` is the argument: an uncapped long is scored only as far
  as the largest observed move while "capped structures are not truncated this
  way", and the ranking mixes lane B (uncapped) with lane C (capped). E[R] still
  renders in the breakdown, explicitly labelled *not scored*.
- **A missing score input EXCLUDES the candidate; it never scores zero.** Same
  for the concentration gate — a missing `expectancyEpisodesTo50` FAILS it. The
  strip renders each entry's `episodes-to-50%`, `¼-Kelly`, `P(BE) | cov 1y/3y`
  and `gap` **with `drift` adjacent** (through the same `pcovCell()` and
  `gapDriftBit()` the candidate table uses — one renderer, so the two surfaces
  cannot drift apart).
- **A `top3` entry is FLAT where a long row is lane-nested.** `expiry`/`dte` live
  on the lane entry in `/api/long/:ticker` and are carried down onto the entry
  here, so `structureLabel()` is reached through a shim (`top3StructureLabel()`)
  that rebuilds the `{L, c}` shape rather than a second label renderer.

### Radar

- **`/api/radar` is banked once per PT date** (`ttlSeconds` ~36h, `cached: true`,
  `ptDate`). Render its banked time; do not refetch on a tab switch — a discovery
  list that changed every time you looked at it would not be the day's list. The
  envelope carries `refused`/`reason`, `complete`, `sources[]` (with per-source
  `ok`/`reason`), `funnel{}`, `gates{}` and `considered`; each is its own named
  state and `complete: false` renders the candidates that DID clear alongside the
  named down source.

### Print vs tape

- **`GET /api/printtape?date=` — PRINT vs TAPE, the earnings-divergence records**
  (trading_dash `02aac87`, **schema 3 since `96abde3`**, 2 from `b6b90c1`). KV assembly only: zero fetches, zero writes, nothing
  recomputed. `requireSecret` (`x-dash-key`), **not `aiGuard`** — it cannot spend,
  and debiting the Claude ceiling for a read would let a page poll exhaust the
  crons' budget. `date` defaults to **`etToday()`**, and every key is ET-dated
  (`printtape:{TICKER}:{ET-DATE}`), retained `PRINTTAPE_TTL` = **7d**. Written by
  **five** passes outside the branch chain: a consensus PRE-BANK at 13:15 PT on
  the session *before* the report, then 05:30 / 06:15 PT for BMO names (which
  also carry the prior session's AMC reporters forward) and 13:30 / 14:30 PT for
  AMC names.
  - **Envelope:** `records[]` · `meta{date, asOf, ran, ranReason, eligible[],
    measured[], banked[], skipped[], unreadable[], passes[], **stages{}**,
    divergencePct, **stageNames[]**, schema}` · `_meta`. **`meta.stages` groups
    the day's tickers by stage and the Worker builds it OFF THE RECORDS, not off
    the pass entries** — a pass entry says what THAT pass concluded, and a name
    whose stage moved between passes would otherwise be listed under two of them.
    This page counts stages the same way, off the records, and **cross-checks its
    counts against `meta.stages` in the sweep log (`AGREE` / `!! DISAGREES !!`),
    exactly as it cross-checks the calendar walk** — but it never RENDERS from
    `meta.stages`, because two sources for one count is how they drift. **THERE IS NO `meta.scanOk`.** `scanOk` / `scanReason` are published
    **per pass** inside `meta.passes[]`, because the BMO and AMC passes succeed
    and fail independently and one top-level flag would have to pick one of them
    to describe. Do not synthesise one. `scanOk === false` IS THE TEST — absent
    means a Worker that does not publish it.
  - **`meta.ran === false` and `records: []` are DIFFERENT FACTS.** `ran: false`
    is "no pass wrote a day index" (a weekend, an NYSE holiday, or a date past the
    TTL); `ran: true` with an empty `records` is the job having run and found that
    nobody on the watchlist reported — the ~95% answer, and a measurement. The
    endpoint comment says this outright and the frontend keeps them apart.
  - **Record:** `schema` · `ticker` · `reportDate` · `session` (`bmo`|`amc`|
    `unknown`) · `earningsTs` · `earningsIsEstimate` · `pass` · `ts` · `print` ·
    `tape` · `implied` · **`stage`** · **`stageReason`** · `divergent` ·
    `refusalReason` · `divergenceTest` · `guidance` · **`releaseRead`** ·
    `baseRate` · `passes[]` · **`consensusSource`** · **`consensusBankedTs`**
    (both schema 2, both RECORD-LEVEL), plus `carriedForward` **only after a
    merge** (field-absent on a single-pass record, never `null` there) and
    `carriedOverFrom` only on a carry-over pass.
  - **SCHEMA 3 SPLIT THE TEST INTO TWO GATES, AND `stage` IS WHERE A RECORD SITS
    BETWEEN THEM.** GATE 1 is free and structured — EPS actual > EPS consensus
    (same quarter, string equality, nothing relaxed) AND the used tape window's
    `changePct <= meta.divergencePct`. GATE 2 is the revenue beat. `stage` is one
    of `not-run` · `refused` · `agree` · `candidate` · `divergent`
    (`meta.stageNames`), with its own `stageReason`, and **`divergent` is DERIVED
    from it and never assigned independently** — `true` at `divergent`, `false`
    at `agree`, `null` at the other three.
    **THIS PAGE READS `stage`, NEVER `divergent`.** The boolean is the lossy
    projection: it is `null` for BOTH `refused` and `candidate`, so reading it
    would put a gate-1 finding under the words "not answered" and drop every
    candidate on the floor as though it were a refusal.
    **WHY THE SPLIT, MEASURED ON AVGO 2026-09-02:** EPS 3.32 vs 3.238 and both
    tape windows landed by the 14:30 PT pass; the revenue actual was **still
    absent from Yahoo 14 hours later** at the 06:15 PT carry-over (NVDA's was
    absent six days after its own print). Asked as one five-input test that name
    can only ever answer `null` — correct, and it tells a reader nothing. Under
    the split it is **`agree`**: gate 1 is fully readable and NEGATIVE (the
    pre-market sold 2.9871% against a 3.00% gate, **0.0129pp short**) and the
    test is an AND, so no revenue figure could change it. **That short circuit is
    a LOGICAL one, not a guess, and it is the common case.**
  - **A `candidate` IS A FINDING, NOT AN ABSENCE.** Gate 1 fired and gate 2 is
    open: an EPS beat the tape sold, on screen within ninety minutes of the print
    instead of hidden behind a `null` for the days Yahoo takes to publish a
    revenue actual. It is NOT `printTapeComplete` and it DOES carry over.
  - **THE REVENUE ACTUAL HAS TWO POSSIBLE SOURCES AND `revActualSource` NAMES
    WHICH.** `yahoo` is `earnings.financialsChart.quarterly`, an aggregator's
    transcription that lands days late; `release-via-claude` is the figure read
    out of the coverage window by ONE Claude call (`printTapeReadRelease`, which
    returns the guidance class and the revenue actual TOGETHER) and validated
    three ways before it is believed — finite and positive, re-derived within 1%
    from the model's own `revenueValueText` (the units trap: "15.95" for
    $15.95bn reads downstream as an ordinary catastrophic miss), and inside a 4x
    plausibility band against the consensus for the same quarter. A figure
    printed without its source is a number whose provenance the page is
    withholding, so **the revenue line names the source and that source's own
    as-of** (`print.revenue.asOf` for a release read, `print.asOf` for Yahoo).
  - **`print.revenue` IS TWO SHAPES AND `status` IS THE TEST.** With a `status`
    it is a REFUSAL (`not-found-in-release`, with the reason); **without one it
    is the release read's own MEASUREMENT** — `value` · `valueText` ·
    `valueReDerived` · `currency` · `quote` · `quoteNote` · `sourceTitle` ·
    `sourcePublisher` · `sourceDate` · `sourceUrl` · `sourceNote` · `source` ·
    `asOf`, the citation resolved **BY INDEX** from the numbered coverage block
    and never from a URL the model wrote. At schema 2 this key could only ever be
    a refusal; a renderer that still assumes that would drop the provenance of
    the number the verdict was decided on.
  - **`revenueConflict` IS A FINDING, NOT SOMETHING TO RESOLVE.** When Yahoo
    publishes its own actual later and the two disagree by more than
    `tolerancePct` (1%), the merge **KEEPS the release figure** — the company's
    own words are the primary source and the aggregator is derived — and records
    `print.revenueConflict {release, yahoo, diffPct, tolerancePct, note}`. Under
    tolerance it records `print.revenueCrosscheck` with the same shape plus
    `agrees`. **The page renders BOTH figures and the delta, in amber, and says
    "Yahoo later disagrees" — it never picks one**, because which of the two is
    describing a different quarter, a restatement or a different revenue line is
    not decidable from here, and a silently-chosen figure looks exactly like an
    agreed one. **The agreeing cross-check renders too**, dim: rendering only the
    disagreement makes a silent screen mean "not checked" and "checked and fine"
    at once.
  - **`releaseRead` IS THE ONCE-PER-TICKER-PER-REPORT STAMP** (`{ts, pass,
    revenueFound}`), set only when the model ANSWERED and carried forward
    unconditionally by the merge, so a ceiling rejection stays retryable and an
    empty answer is never re-asked. Its ABSENCE on a gate-1 record means no call
    has answered yet, which is not a refusal — a refused call carries its own
    `status`.
  - **`meta.passes[]` GAINED `candidates[]` AND `written[]`, and the carry-over
    now appends its entry to the REPORT DAY'S index whenever it SCREENED
    anything** (widened at schema 3 from "when it MEASURED something"). That
    entry carries `pass: '<label>-carryover'`, `ranOn` naming the morning it ran,
    `written` beside `measured`, and a `scanOk` describing the **prior-day index
    read** — the carry-over runs no eligibility scan at all. AVGO's real
    `printtapeday:2026-09-02` is why it exists: both morning passes on the report
    day logged `scanOk: false` and the record that answered the day was written
    the NEXT morning.
  - **`divergent` IS THREE-VALUED AND `null` IS A REFUSAL, NOT A "NO".** It fires
    on exactly one direction — EPS beat AND revenue beat AND `changePct <= -3.0`,
    read from `tape[tape.usedWindow]` and from nowhere else.
    An unknown session, an unpublished actual or a missing consensus means the
    question could not be asked; `refusalReason` always says which.
  - **The print's numbers are FLAT; `print.eps` and `print.revenue` are the
    REFUSAL sub-objects.** Measurements live at `epsActual` / `epsEst` /
    `epsSurprisePct` / `revActual` / `revEst` / `revSurprisePct`; an `eps` or
    `revenue` KEY appears only when that half refused, and the two halves refuse
    INDEPENDENTLY. A whole-block refusal is `print.status`.
  - **An actual and a consensus are only ever compared WITHIN ONE QUARTER**
    (`print.quarter`, string equality on the period-end). This is the bug the
    whole record exists to avoid: taking the newest of each would have printed
    PANW at a confident 13% miss that never happened.
  - **TWO PASSES BECAUSE YAHOO'S ACTUALS LAG AND ITS CONSENSUS EXPIRES.** Pass 1
    banks the consensus while `earningsTrend.0q` still names the reported quarter;
    pass 2 catches the actual, by which time the quarter's REVENUE consensus
    exists in no module at all. So a single line of numbers can have **two read
    times behind it** — `print.carriedFromTs` / `carriedFromPass` /
    `carriedFields` — and the provenance footer says *"consensus banked <time>,
    actual <time>"* rather than one as-of.
  - **`PRINTTAPE_SCHEMA` IS **3** AND THE TEST IS STRICT EQUALITY, on this page as
    on the Worker. TWO BUMPS NOW, AND EACH MOVED SOMETHING THIS PAGE READS.**
    Schema 1 → 2 moved the TAPE'S NUMBERS: a schema-1 record carries `changePct`
    at the TOP of the `tape` block, a schema-2 reader looks for it inside a
    per-window sub-block, so a real 14% reaction renders `tape n/p`. Schema 2 → 3
    moved the VERDICT into `stage`: a schema-2 record carries none, and a reader
    deriving one from `divergent` would report every unanswered name as `refused`
    when the split calls most of them `agree` or `candidate`. Both are MISREADS,
    not gaps. `ptSchemaOk()` gates before any field is read; an off-schema record
    renders `record schema N — this page reads schema 3` with the record's own
    ts, in its own **Not read** group, **outside the cap** (whether it would have
    been actionable is exactly what cannot be said) and named in the queue
    footnote. **The Worker's endpoint applies the same equality one layer up**,
    so a record normally cannot reach this gate at all: an off-schema DAY INDEX
    reads as absent (`ran: false`) and an off-schema record lands in
    `meta.unreadable[]`. Measured 2026-09-01 after the schema-2 deploy and again
    2026-09-03 after the schema-3 one — every date from 08-28 to 09-03 answered
    `ran: false`, because the day indices sitting in KV were written under the
    previous schema. The frontend gate is for the case the endpoint's guard does
    not cover: a FUTURE schema this page predates.
  - **`meta.ranReason` NAMES TWO CAUSES AND THERE ARE THREE.** Its text is "the
    job did not run that day, or the day is older than PRINTTAPE_TTL"; the third
    is a day index at another schema reading as absent. The `did-not-run` state
    renders the Worker's string verbatim and APPENDS the third cause rather than
    substituting for it — the frontend cannot tell which one applies. Publishing
    the schema-mismatch cause on `ranReason` is a trading_dash task.
  - **`tape` IS A PAIR OF WINDOWS AND NOTHING IS HOISTED.** `tape.pre` and
    `tape.post`, each independently a reading or a `{status, reason}` refusal,
    plus `tape.sessionWindows` (which were attempted: `bmo` → pre only, `amc` →
    both) and **`tape.usedWindow`** naming the one the verdict read — the freshest
    by `quoteTime`, **re-derived after every merge and never carried**. The
    Worker publishes NO top-level `changePct`, because a duplicated number beside
    the window it came from is a second field that can disagree with the first;
    `ptTapeBit()` reads `tape[w]` and never a copy. A window that refused is
    `{status: 'unavailable'|'not-applicable', reason}` — `not-applicable` is a
    BMO print's post-market, `unavailable` is a quote older than the print
    (the staleness guard, which is what makes the two-window read safe without
    consulting a clock).
    **THE CARD RENDERS BOTH READINGS WHEN BOTH EXIST**, ordered by `quoteTime`
    (chronological — for an AMC print that is post then pre, the order they
    happened in), each with its own PT quote time, and the used one is named IN
    WORDS (`(verdict on pre)`) as well as inked, because status is never conveyed
    by colour alone. One reading present → it renders alone with the other's
    reason on hover. The extended-hours caveat renders ONCE.
  - **`consensusSource` AND `consensusBankedTs` ARE RECORD-LEVEL, NOT ON `print`.**
    Read out of `printTapeMeasure`'s return, where they sit beside
    `schema`/`ticker`/`pass`. **Reading them off `print` renders "consensus
    provenance not published by this Worker" on a record that publishes them** —
    a false claim about the Worker, not merely a missing line. Found on the
    painted card, not in the JSON. They answer two different questions:
    `consensusSource` (`pre-banked` | `live-pass`) is where THIS record's estimate
    figures came from; `consensusBankedTs` is whether a bank was taken at all, and
    `pre-banked` with a null ts is its own named state on the footer.
    **A `live-pass` record carries a caveat that is not decoration:** Yahoo's
    `earningsTrend.0q` rolls forward once the actual is ingested — measured by the
    Worker at 48 minutes on MDB, 2026-09-01 — and the reported quarter's REVENUE
    consensus survives that roll in no module, so a refusal on a live-pass record
    may be the roll rather than a number Yahoo never published.
  - **`meta.passes[].carryOver` IS `{date, screened[], measured[], skipped[],
    divergent[]}` OR `null`, AND AN EMPTY `screened` IS AMBIGUOUS ON THE WIRE.**
    The Worker's 05:30 / 06:15 PT BMO passes re-measure the PRIOR session's AMC
    reporters (both AMC passes sit inside the ninety minutes after the print and
    Yahoo's actuals lag it by hours — MDB 2026-09-01, EPS +18.09% against a
    post-market −14.56%, refused for a revenue actual that had not published).
    When the prior day's index is missing the Worker **logs it to its console and
    publishes no field**, so `screened: []` reads identically to "the prior day
    held no AMC names". `printTapeCarryNote()` therefore names the cause from the
    PRIOR DATE'S OWN ENVELOPE, which this page already fetches — `did-not-run`,
    `scan-failed`, `route-absent`, `failed` — and says the status is not published
    where neither payload answers. **That is a derivation from two payloads, not a
    field**; publishing a carry-over reason on the day index is a trading_dash
    task. `hasOwnProperty('carryOver')` separates an older Worker (key absent)
    from this one (`?? null`, so the key is always present).
  - **`tape.volume` IS REFUSED UNCONDITIONALLY AND THE REFUSAL IS THE
    MEASUREMENT, and it now rides on EACH WINDOW.** Yahoo publishes no extended-hours volume field anywhere, and
    the v8 1m `includePrePost` feed cannot be separated from the closing auction
    (measured: pre-market 0 on every bar for 5 of 5 names; 4 of 5 carried the
    whole post-window figure on the single session-boundary bar). `volumeStatus`
    + `volumeReason` ride on every tape block. **There is no volume line on the
    card** because there is no honest number to put on one — the reason renders
    in the provenance footer instead.
  - **`implied` IS NOT AN EARNINGS-ISOLATED MOVE.** It is the long row's
    front-expiry ATM-IV move over that expiry's whole DTE, and labelling it "the
    implied earnings move" would be the HV-as-IV failure again. `basis` says so in
    words and `straddlesReport` says whether the expiry is even on the far side of
    the print.
  - **`guidance: null` IS TWO DIFFERENT FACTS AT SCHEMA 3, AND THE STAGE
    SEPARATES THEM.** The release read fires for any record that reached GATE 1 —
    `candidate` OR `divergent` (it was `divergent === true` alone before, which
    the measured evidence says was almost never reachable, since the revenue
    actual Yahoo needs days to publish was the very input the verdict was waiting
    on). So **below gate 1** (`not-run` · `refused` · `agree`) a null guidance is
    *"not asked — the Worker reads the release only for a record that reaches
    gate 1"*; **at or above it** it is *"release read pending"*, a call in scope
    that has not landed. Rendering both as the first reports a question the
    Worker is going to answer as one it refuses to. A REFUSED call is a third
    state and carries its own `status` + `reason`.
    One Claude call per ticker per report either way; a candidate the call turns
    into a divergent has spent ONE in total, not two. Its `source` is the
    earnings **news window**, not the release: there is no 8-K or press-release
    feed wired to this Worker, and `class: 'not-found'` is the honest answer when
    the window carried nothing.
    `PRINTTAPE_GUIDANCE_CLASSES` = `raised | held | cut | not-found`.
  - **`baseRate` is always `{status:'not-measured'}`** — scoring "how often does a
    beat-and-fade recover" needs a logged history of these records resolving
    forward and none exists; the feature only runs forward from its first deploy.

### Trading calendar

- **`GET /api/calendar/holidays?date=` — THE NYSE CALENDAR, and it retired this
  page's weekday arithmetic** (trading_dash `b6b90c1`). A pure computation over
  the Worker's `NYSE_HOLIDAY_TABLE` — zero fetches, zero binding ops, nothing
  written — gated with `requireSecret` like `/api/printtape`, for the same reason
  (it cannot spend, and debiting the Claude ceiling for a read would let a page
  poll exhaust the crons' budget). Response: `date` · `isTradingDay` · `reason`
  (`weekend` | `nyse-holiday` | `weekday`) · `prevTradingDay` · `nextTradingDay` ·
  `prevTradingDayIsPriorCalendarDay` · `holidays[]{date, name}` (13 entries) ·
  `through` (`2027-12-31`) · `calendarStale` · `calendarStaleNote` ·
  `earlyCloses: null` **with its reason** (early closes are modelled nowhere in
  that Worker) · `_meta`.
  - **ONE COPY OF THE CALENDAR.** Every trading-day walk on this page goes
    through `nextTradingDayIso` / `prevTradingDayIso` / `tradingDayStatusIso`,
    which read `state.calendar`. Two copies is how they drift, which is why the
    table is fetched rather than typed into `index.html` — the opposite of the
    `TOP3_WALKBACK_DAYS` situation, where the constants ARE hand-carried and say
    so everywhere they render.
  - **FETCHED ONCE PER PAGE LOAD, INSIDE `loadShared()` AND BEFORE
    `printTapeDates()`.** The ordering is structural: a date list built before the
    calendar arrived would be a weekday walk that no later fetch could correct.
    The focus re-read does NOT refetch (a pure computation over a hardcoded list
    cannot return a different answer), but **a failure is not cached** — only a
    success is — so one blip does not strand the session on the weekday rule.
    Measured: 1 request on load, still 1 after a second sweep, 2 after a poisoned
    failure, recovering to `rule: 'calendar'`.
  - **THE FALLBACK IS THE OLD BEHAVIOUR AND IT IS RENDERED, NEVER ASSUMED.**
    `calendarSource()` returns `{ok, rule, reason, n, through}`; the phase line
    reads `NYSE calendar` or an amber `holidays not modelled`, and the queue
    footnote prints the failure verbatim. `tradingDayStatusIso()` returns a
    `source` of `calendar` · `weekday` (the fallback) · `calendar-stale` (past
    `through`, where every weekday reads as open, holidays included) · `weekend`
    (unambiguous under both rules, so it carries NO "read by weekday" caveat —
    a caveat beside a Saturday would be doubt about a reading that has none).
  - **VERIFIED AGAINST THE WORKER'S OWN WALK, 8 dates, 0 disagreements**
    (2026-09-04/07/08, 2026-11-25/26/27, 2026-12-25, 2027-01-01). `loadShared()`
    also cross-checks our walk against the envelope's own `prevTradingDay` /
    `nextTradingDay` on every load and logs AGREES / DISAGREES — two
    implementations of one walk is how they drift.

### List writes

- **`/api/watchlist/save` and `/api/income/save` REPLACE the whole list.** Every
  mutation must re-read the server copy at click time and edit that — never a
  locally-held snapshot, which silently drops anything changed elsewhere since the
  fetch. Both Workers snapshot the pre-write value (`watchlist:prev` /
  `income:prev`) and log a shrink past 30%, which makes a clobber recoverable but
  does not prevent it. Proven in phase 6 by corrupting the local list to 3 names
  and confirming the outgoing POST still carried 40.
- **ONE watchlist write path: `wlMutate(label, edit, preflight)`** (phase 19).
  The Radar adopt, the Names add and the Names remove all call it, and it is
  the only code that POSTs `/api/watchlist/save`. It reads the server list at
  click time (a failed read saves NOTHING), applies the caller's edit to that
  copy, refuses an empty list, a duplicate and anything past **`WL_MAX` = 60**,
  POSTs, and checks the response. **One mutation in flight across all three
  callers** (`wlMutation`); a second click is refused with a named reason, never
  queued, never retried.
  - **THE 60 CAP IS CLIENT-SIDE because the Worker's is silent.**
    `handleWatchlistSave` uppercases, dedupes and `.slice(0, 60)`s with no error,
    so a 61-name POST would save 60 and return `count: 60` as a success. This
    page never sends a list longer than 60.
  - **The response is checked: `count === previousCount + delta`.** The Worker
    returns `{ok, count, previousCount}`, with `previousCount` read from KV at
    save time. Anything else renders `WL_COUNT_MISMATCH` with both numbers. When
    `previousCount` differs from the length this page read at click time, the
    success message says another write landed in between.
  - **A PRE-SAVE CHECK MUST RUN UNDER THE LOCK.** The add's symbol check
    (`GET /api/quote`, `wlQuoteCheck()`) is passed as `preflight` and runs
    inside the lock. The first version ran it before taking the lock, and the
    fixture run showed a remove clicked during an add's quote check going ahead
    with its own read-and-save. A lock that covers only the write, not the
    decision to write, is not one mutation in flight.

  - **The symbol check:** shape `^[A-Z0-9.\-]{1,10}$` after upper-casing, then
    `/api/quote` must carry `price.regularMarketPrice`. An unknown symbol comes
    back HTTP 200 in the fallback shape with no price and `_meta.ok: false`
    (probed live on ZZQXJ, 2026-11-27) and is refused as "Yahoo has no quote";
    the fallback WITH a chart price is refused separately, because a chart price
    alone does not confirm the listing.
  - **Remove** re-reads at click time, removes only that ticker, and then drops
    it from `state.stocks` / `asked` / `notReturned` / `longRows` /
    `longMissing` / `namesOpen` and repaints every surface. A remove whose read
    finds the ticker already gone saves nothing and drops it from view to match
    the server. Each removal leaves "removed X, undo" for the page session;
    undo runs the add path with all of its checks (and so spends like an add).

### Income list

- **`income:tickers` is a DIFFERENT list from `watchlist:tickers`** and holds
  `{ ticker, addBelow, category }` entries. `/api/income/save` allowlists exactly
  those three fields and strips the rest. The category round-trips verbatim; the
  batch row reports `categorySource` / `addBelowSource` so a rendered category can
  be traced to the saved entry.
- **`exDivIsPast` is load-bearing on income rows.** Yahoo's `exDividendDate` is
  routinely the *most recent past* one rather than the next, so a past date must
  render "last <date>", never as upcoming. Funds publish no ex-div date at all and
  the next is deliberately NOT projected from cadence — a projected date renders
  identically to a declared one.

### Fundamentals and peers

- **Fundamentals and peers — what the Worker reads, what reaches this page, and
  what this page renders.** Code read from trading_dash `worker.js` and **probed
  live 2026-11-27 23:56 UTC** (GET only: `/api/quote` for NVDA · KO · JPM · SCHD,
  `/api/peers` for NVDA · KO).
  - **Two different fundamentals sets feed the two verdict writers**, both from
    Yahoo `quoteSummary` (`price, summaryDetail, defaultKeyStatistics,
    financialData, assetProfile, recommendationTrend`):
    - **`refreshTickerAnalysis`** (the nightly verdict) puts into its FUNDAMENTALS
      prompt block: sector · industry · trailing P/E · forward P/E · PEG · net
      margin (`profitMargins`) · revenue growth · earnings growth · debt/equity ·
      ROE. (Short % of float, institutional ownership, dividend yield and the
      analyst mean target ride in its separate SENTIMENT block.)
    - **`gatherSynthesisFacts`** (`POST /api/ai/synthesis`) builds
      `facts.fundamentals` = trailing P/E · forward P/E · price/book · profit
      margin · revenue growth · ROE · debt/equity · market cap · short % of
      float. No PEG, no earnings growth, no industry — the two writers of the
      SAME `analysis:` key are prompted with different evidence.
  - **Neither set is returned to this page.** Both are consumed as prompt text
    only. `refreshTickerAnalysis` writes `{...analysis, ts}` to `analysis:`;
    `handleAi` writes `{...result, ts}` and returns `{ticker, type, analysis,
    ts, _meta}` — no `facts`. `GET /api/analysis/:ticker` serves the normalised
    verdict record only. So **a verdict's evidence is not inspectable from any
    payload this page fetches**; the Fundamentals group says so on its face.
  - **`/api/quote/:ticker` is a raw `quoteSummary` passthrough and it is where
    the Fundamentals group reads.** Modules on an equity (NVDA, KO, JPM):
    `assetProfile, recommendationTrend, summaryDetail, calendarEvents,
    upgradeDowngradeHistory, price, defaultKeyStatistics,
    netSharePurchaseActivity, insiderTransactions, financialData`. Every field
    is Yahoo's `{raw, fmt[, longFmt]}`. Measured raw values:

    | field | NVDA | KO | JPM | SCHD |
    |---|---|---|---|---|
    | `financialData.revenueGrowth` | 1.032 | 0.074 | 0.102 | module absent |
    | `.earningsGrowth` | 1.077 | 0.083 | 0.099 | — |
    | `.grossMargins` | 0.74921 | 0.62318 | **0** (a published zero) | — |
    | `.operatingMargins` | 0.66082 | 0.32172 | 0.44788 | — |
    | `.profitMargins` | 0.62535 | 0.28654 | 0.34592 | — |
    | `.returnOnEquity` | 1.17364 | 0.40593 | 0.18013 | — |
    | `.totalCash` | 97.73B | 16.60B | 1.59T | — |
    | `.totalDebt` | 38.15B | 42.48B | 1.34T | — |
    | `.debtToEquity` | 14.306 | 107.449 | **`{}`** | — |
    | `.currentRatio` | 4.084 | 1.377 | **`{}`** | — |
    | `.operatingCashflow` | 158.86B | 16.23B | −84.16B | — |
    | `.freeCashflow` | 99.24B | 4.35B | **`{}`** | — |
    | `defaultKeyStatistics.forwardPE` | 9.063 | 27.554 | 12.629 | `{}` |
    | `.pegRatio` | 0.19 | 2.62 | 1.55 | `{}` |
    | `.priceToBook` | 13.604 | 11.212 | 2.441 | `{}` |
    | `.enterpriseToEbitda` | 14.696 | 25.628 | **`{}`** | `{}` |
    | `summaryDetail.trailingPE` | 16.164 | 28.732 | 13.547 | 19.186 |
    | `.priceToSalesTrailing12Months` | 10.044 | 8.207 | 4.497 | `{}` |
    | `price.marketCap` | 3.63T | 419.01B | 857.66B | `{}` |
    | `price.quoteType` | EQUITY | EQUITY | EQUITY | **ETF** |

    SCHD's payload carries only `assetProfile, summaryDetail,
    defaultKeyStatistics, price` — no `financialData` at all.
  - **Units, established from the values, not assumed.** Growth, margins and
    ROE are **fractions** (NVDA `revenueGrowth` raw 1.032, Yahoo `fmt`
    "103.20%"). Money fields are raw currency units in
    `financialData.financialCurrency` (USD on all three equities).
    **`debtToEquity` is PERCENT-SCALED**: NVDA raw 14.306 against totalDebt ÷
    (bookValue × sharesOutstanding) = 38.148B ÷ (11.062 × 24.147B = 267.1B) =
    0.1428, i.e. 14.28 on Yahoo's scale. KO agrees within the per-share
    approximation (42.48B ÷ (8.687 × 4.302B) = 1.137 vs 1.074). The group
    renders it ÷100 as a ratio **with Yahoo's raw beside it** (`0.14× (Yahoo
    14.31)`) so the conversion is visible. **What `revenueGrowth` /
    `earningsGrowth` compare (quarterly YoY or otherwise) was NOT established**
    by the probe and is not stated on the page.
  - **Yahoo has THREE kinds of absence on this payload, plus a refused value,
    and a zero that is none of them.** The module is missing (SCHD
    `financialData`); the field is missing from the module; or — new here —
    **the field is present as an EMPTY OBJECT `{}`** with no `raw` (JPM
    `debtToEquity`, `currentRatio`, `freeCashflow`, `enterpriseToEbitda`). A
    reader testing `x.raw == null` merges the last two; `fundRead()` keeps all
    three apart and names each. A negative P/E is refused (renders not
    published, the raw on hover). **JPM `grossMargins` arrives as a real
    `{raw: 0, fmt: "0.00%"}`** and renders `0.0%` — a published zero, not an
    absence, so it is never converted to a dash. Since phase 19 task 0 it carries
    a dim **`as published`** tag whose hover says Yahoo publishes an exact zero
    here and that for banks and insurers the field is commonly a placeholder,
    not a measured margin. The tag fires on `grossMargins === 0` only.
  - **`_meta` on `/quote`:** `source: 'Yahoo Finance'` (or `'Alpaca + Yahoo
    Finance'` when the Alpaca snapshot succeeds — all four probes read Yahoo
    only), `ok: true`, `delayed: true`, `note: '15-min delayed'`, **`asOf: null`**,
    `ttlSeconds: 60`, `fetchedAt` (ISO, the Worker's read time). The group's
    as-of is `fetchedAt`, labelled as such, with the null `asOf` named.
  - **The price-only fallback.** When the Worker's Yahoo `quoteSummary` read
    fails, `handleQuote` builds the result with `chartMetaToQuoteSummary(meta,
    ticker)` — **`price` (symbol, names, exchange, marketState, regular-market
    price / previous close / volume / day high / day low) and `summaryDetail`
    (52-week high/low) ONLY**: no `financialData`, no `defaultKeyStatistics`,
    no `assetProfile`, no `quoteType`. **Its `_meta` does not flag the
    fallback** (`ok` is true whenever the chart read succeeded), so the shape is
    the test: no `financialData` AND no `defaultKeyStatistics` AND no
    `quoteType` → `fallback`. Not forced live; verified against a fixture of
    exactly that shape.
  - **Where this page renders a fundamental — three places, from three payloads:**
    1. The **Names expander** chips, from `/api/watchlist/batch`: `fwd P/E`,
       `P/E` (trailing), `short`, `analyst` upside, `52w`, `sector`.
    2. The ticker page's **Earnings block `Profile` line**, from `/api/earnings`
       `facts.profile` (button-only).
    3. The ticker page's **Fundamentals group** (phase 18), from the `/api/quote`
       payload the page already fetches — zero new requests on load.
  - **`GET /api/peers/:ticker` — PROBED LIVE 2026-11-27.** `handlePeers` fetches
    Yahoo `/v6/finance/recommendationsbysymbol/{ticker}`, attaches `_meta`, and
    returns Yahoo's body otherwise untouched. Origin-allowlist only (the global
    `isAllowedOrigin` 403); no KV, no `requireSecret`, no `aiGuard`. Shape on the
    wire: `{finance: {result: [{symbol, recommendedSymbols: [{symbol, score}]}],
    error: null}, _meta: {source: 'Yahoo Finance', ok: true, delayed: true,
    note: null, asOf: null, ttlSeconds: 21600, fetchedAt}}`. **5 symbols each,
    every one with a numeric score**, sorted descending: NVDA → TSLA .130 ·
    AMZN .128 · AAPL .126 · AMD .123 · META .119; KO → PG .222 · JNJ .183 ·
    DIS .182 · VZ .165 · JPM .163. **They are not an industry set** (TSLA and
    AMZN for NVDA; DIS, VZ and JPM for KO), and no fundamentals ride on them, so
    a comparison is 1 + N requests. The page calls it ON CLICK ONLY.



## Plan facts (phase 20)

The stop is the Worker's, tracked across days. Reason: NVDA's "stop" was a phrase
in the model's one-line call and moved from 124 to 118 overnight. Wire contract:
trading_dash `docs/decision-dash-plan-note.md`.

- **Where it is on the wire** (probed 2026-12-17): `plan` on every batch row, on
  `GET /api/analysis/:ticker`, and on the synthesis POST **beside `analysis`, not
  inside it**. `changedSince`, `basisAfterStop` and the nested `flags{}` object are
  top-level on the batch row and the analysis record, and are OMITTED on records
  written before plan tracking. `stopReason`, `closedReason`, `lastCall` and
  `prevCall` are on the two single-ticker payloads only.
- **The `plan` field has FOUR states and each renders differently:** key absent →
  *plan not published* (older Worker); `null` → *no plan tracked yet*;
  `{state:'unknown', reason}` → *plan state unknown* with the reason, never as
  intact (it may still carry a side and stop, shown as *not tested*); anything else
  is the plan: `none · open · stopped · closed`. A state this page does not know
  reads as unknown. `stop: null` on an open plan is "no stop could be computed",
  not 0. `closedThrough: null` is "session not closed", not "no".
- **One renderer:** `planCompact()` is the line, `planFull()` is that line plus
  detail. Names cell and expander, queue card (as *invalidation*), ticker hero and
  ladder rung all go through it. `stopBasis` is shown verbatim; every plan shows its
  `asOf`. **The plan outlives the call**, so a row with no verdict still renders it.
- **PRICE THROUGH STOP** is a display of two held facts: an open plan's stop and the
  delayed batch price, with both as-ofs and *not yet confirmed by the Worker*. It
  never changes the state shown, writes nothing, and never says when the level was
  crossed. The Worker does not re-test the stop between analyses.
- **Never parse a stop out of call text.** An old-era record (`plan: null`, no
  plan-era fields) carries a note under its call saying nothing tracks that stop.
- **`generateVerdict()` copies `plan`, `changedSince`, `basisAfterStop` and `flags`**
  into the shared store (`planCopyFields()`), deleting any key the new record lacks.
- **`?planfix=1`** overlays hand-built plans, flags and the ratings they need onto 20
  named watchlist tickers, in memory only, with a red ⏱ TEST PLAN FIXTURE chip
  wherever one shows. It switches verdict generation off. Combine with `?clock=`.

## Channel facts (phase 21)

*Phase 24 (2026-12-31) replaced the Channels tab's table, groups, position bar, legend modal and
header counts. Where a line below describes those, "Channels board facts (phase 24)" is as-built. The
field semantics, the ticker page, the Names column and the queue below still stand.*

The Worker's channel detector (`channelRead()` in trading_dash `worker.js`; its
CLAUDE.md "The channel detector" is authoritative for every field) ships a
`channel` block on every `/api/watchlist/batch` row and `channelParams` on the
envelope. Probed live 2026-12-17 15:40 (local clock): 33 of 33 rows carry the key, the
envelope carries all 21 params.

- **THE PAGE DECIDES NOTHING ABOUT CHANNELS.** `state`, `call`, `confidence`,
  `conflict`, `side`, `tilt`, `plan.againstTilt`, `plan.extended` and every gate
  result render as shipped. No shipped number is compared to a threshold here.
  `state.channelParams` (captured in `loadShared()` with the same `'key' in d`
  guard as `swingThreshold`) exists only so a tooltip and the legend can NAME a
  figure. The position bar's clamp is drawing: the dot stops at ±`bandZ` and says
  `clamped`, the shipped z is printed beside it.
- **THREE "NO DATA" STATES, on every surface, never merged** (`chanRead()`):
  the `channel` KEY absent → an older Worker, *"the deployed Worker does not
  publish channel"*; `channel: null` → render `channelReason` (the Worker always
  sends one; its absence is named too); `state: 'not_channel'` → a FINDING,
  rendered with `gate.reasons`. A state this page does not know renders its name
  in the No reading group, never as a guess. If EVERY row lacks the key, the tab
  renders the one older-Worker statement instead of six empty groups.
- **`stretch` IS AN OBJECT OF NULLS, NOT `null`, when no rail close is recent**
  (`channelRead()`: `{rsi: null, …, asOf: null, barsAgo: null}`). trading_dash's
  CLAUDE.md says "the block is null"; the code wins. The test is
  `stretch == null || stretch.barsAgo == null`, covering both, and the bar count
  in "no rail close in the last N bars" is `channelParams.turnLookback + 1`.
- **Combinations that cannot occur get no render path, and do not crash:**
  `plan.extended` is only reachable on `turn_confirmed` (`at_rail` needs the price
  at the rail); `conflict` cannot be true on a `high` turn (High requires the
  rating to equal the call). An unexpected combination renders its fields plainly.
- **EXPRESS DIRECTION IS READ FROM THE STRUCTURE, NEVER FROM `type`**
  (`chanStructDir()`). Lane F's `bull put spread` carries `type: 'PUT'` and is
  bullish; its `bear call spread` carries `CALL` and is bearish (worker.js lane F
  literal). Mapping, from the Worker's lane definitions: A/B (`longCandidate`,
  single leg) CALL → long call (bull), PUT → long put (bear); C (debit vertical)
  CALL → call debit vertical (bull), PUT → put debit vertical (bear); F by its
  `structure` string, `bull put spread` (bull) · `bear call spread` (bear); D
  (calendar/diagonal) and E (straddle/strangle) → *"non-directional, not on
  either side"*; anything else → *"direction not known for <structure>"*. The
  best structure is still `bestCandidate()`'s (highest `expectancyMean`); the
  page says in words when it is on the other side or absent and never invents one.
- **One renderer for the five stages** (`chanStagesHtml()`): the tab's row
  expander and (task 4) the ticker page's Technicals group.
- **Deliberately absent:** a base-rate column or any placeholder for one, VWAP,
  seasonality, an open-interest line, channels on Radar, and a tab-level chart.
  None is in the payload. The legend still says no hit rate or base rate ships;
  **its sentence calling the thresholds "initial values, not scored against
  forward returns" was removed 2026-12-18 (phase 21.12), by Amber's decision,
  and was not replaced with any result or hit rate.**
- **REWARD:RISK IS DELIBERATELY NOT RENDERED** (Amber's decision, 2026-12-18,
  phase 21.12). The Worker still ships `plan.rrMid` / `plan.rrFar` /
  `plan.rrReason`; the page ignores all three: not as a number, not as n/p,
  not in a tooltip, the `?` legend or the queue. It used to print in the
  Channels Plan cell and stage 5 (`chanPlanHtml()`, the only site); the hero
  line and the queue's channel line never carried it. Entry zone, target mid,
  far target, void close, the extended note and the against-tilt note are
  unchanged. Stage 5 (tab and ticker page) gained one line under the levels:
  *"the void level is a closing threshold, not a stop price"*. Do not restore
  R:R without Amber asking for it.
- **The Names Channel column** (`namesChannelCell()`, key `channel` in
  `NAMES_HEAD` / `NAMES_SORT`) sorts on `swingZ` — `channel.z` IS `swingZ`
  (read from `swingChannel`, not recomputed), so the key is the number the cell
  shows. With the `channel` key absent it returns `namesSwingCell()` unchanged
  except for a tooltip saying it is showing Swing because the Worker does not
  publish channel, so an undeployed Worker still renders. The expander's swing
  gate line stays. Filters and the 7-cell invariant are untouched.
- **The ticker page** (task 4) renders the SAME batch-row `channel`: one hero
  line in Express it / what's next (`tkChannelLine()` — state in words, call and
  confidence word, z, the plan's two targets and void close or *plan only at a
  rail*, conflict, `channel.asOf`) and the five stages in the Technicals group
  through `chanStagesHtml()`. The block is appended on EVERY Technicals path
  (chart loading, failed, thin), because it does not depend on the chart fetch.
  **The ticker page has states no other surface has** (`tkChannelSource()`): the
  batch has not landed, the batch failed, and **off-watchlist** — no batch row at
  all. Off-watchlist is NOT the older-Worker state and never reads as one: the
  detector runs only on batch rows. Verified on 11 fixture tickers plus KO
  (off-watchlist) and the older-Worker batch.
- **The tk-chart overlay** (task 5, `tkChannelOverlay()`) DRAWS SHIPPED NUMBERS:
  `value(x, k) = channel.mid + channel.slopePerBar · (x − swingEvalX) + k · channel.sigma`,
  k ∈ {0, ±railZ, ±bandZ} from `channelParams`, over the `regBars` completed bars
  ending at the bar dated `channel.asOf`. **The anchor is `swingEvalX` on the ROW**
  (not inside `channel`): `regBars − 1` when the window ends on the quote's
  session (post-settlement — measured live 2026-12-17 after the close, all three
  names `29`), `regBars` when it ends the day before. At `regBars` the lines run to
  the next session's bar when the chart holds one; otherwise they stop at the last
  completed bar and the note under the chart says the shipped rails refer to the
  next session. Nothing is drawn — and the note says why — for null, key-absent,
  off-watchlist, `not_channel`, an unknown state, missing params or fields,
  `swingAsOf ≠ channel.asOf`, an asOf bar the chart lacks, or a high/low/close gap
  inside the window. **`mid`/`sigma` ship at 2dp and `slopePerBar` at 4dp, and the
  Worker rounds AFTER adding, so a rebuilt rail can sit a cent off `rails.*`; the
  note prints both and the drawing is never adjusted to hide it.** Checked live
  2026-12-17 at swingEvalX 29: AAPL 328.08 / 350.22 vs shipped 328.08 / 350.21
  (upper +0.01), AMD 356.89 / 490.21 vs 356.89 / 490.21 (0), HD 330.30 / 356.40 vs
  330.30 / 356.40 (0). Line colours are read from `--violet` / `--amber` /
  `--ink-3`, not typed.
- **THE POSITION DOT'S COLOUR IS THE SHIPPED STATE AND CALL** (follow-up,
  `chanDotCls()`, the only place a dot colour is chosen, called by
  `chanPosBar()`): `turn_confirmed` + `BUY` → `--bull`, + `SELL` → `--bear`,
  `at_rail` → `--amber`, `breaking` → a hollow `--bear` ring, everything else
  (mid, not_channel, extended or not, an unknown state) → the neutral `--cyan`.
  **Clamping no longer changes the colour** (it turned the dot amber, which now
  means at a rail): a pinned dot gets an end-cap mark on the bar plus the
  `clamped` word, and the shipped z prints beside it. The state and the colour's
  meaning are in the bar's tooltip, and the state word sits in the Channel call
  cell, so the colour is never the only signal. The key is in the `?` legend.
  Today the bar renders only on the Turn confirmed and At a rail tables.
- **THE BREAKING AND MID-CHANNEL LINES EXPAND** (follow-up), through the same
  `chanToggle()` / `state.chanOpen` path as the full rows, into the same
  `chanStagesHtml()`. No chart in any expander; the ticker page holds the chart.
  The lists stay `<ul>` lists: each line is an `<li class="chx">` (role button,
  Enter/Space toggles, a click on the ticker link still navigates), and an open
  line is followed by a SECOND `<li class="chlexp">` with `flex-basis: 100%`,
  which in the flex-wrapped Mid list takes its own full-width line rather than a
  column slot. **The stage rows are flex-wrap, keyed to the container, not a
  media query**: the label is 190px and the value drops under it when the box is
  narrower than label + 260px. A `max-width` media query was tried first and
  never fired in a 390px emulation, because the header (`hdr-right`, the nav, the
  ticker input) already widens the layout viewport to 819px; measured after the
  change at 390px, every expander and stage value sits inside the 366px column,
  the value under its label. Breaking's stage 4 leads with the breaking block
  (`chanBreakingHtml()`: side · via · volumeRatio or volumeReason), the same
  helper the list line uses. **A null `plan` renders ONE wording,
  `CHAN_NO_PLAN`**: *"no plan — a plan is published only at a rail or on a
  confirmed turn"*, in stage 5 on the tab and the ticker page and on the ticker
  hero line. The Worker sets `plan: null` on every state but at_rail and
  turn_confirmed (worker.js `let plan = null; if (atRail) …`), so it is a
  design fact, not an n/p.
- **EXTENDED IN A TREND** (follow-up). Membership is two shipped fields:
  `channel.state === 'not_channel'` AND `swingSignal != null` (`chanExtended()`).
  The Worker decides `swingSignal` at ±`swingThreshold` on the same z; **the page
  compares no z to any number**. Side comes from `swingSignal` (`SELL` → above the
  line, `BUY` → below; `chanExtSide()`). These rows **leave Not a channel**, so no
  name counts twice, and the header prints *"N rows, groups sum to N"* (a
  mismatch would print MISMATCH in red). The group sits after Breaking and before
  Mid-channel, with the caption *"stretched from its regression line, but not in
  a channel — not a channel trade, no plan, no grade"* on its face; the longer
  reason (fading a trend is a different setup and is not scored) is in the `?`
  legend. **They are UNSCORED: no call, no confidence word, no plan, no Today
  card** (`queueChannelHigh()` reads `turn_confirmed` only, so nothing changed
  there), and the dot stays neutral cyan. Each line expands into the five stages.
  **Names:** every not_channel cell shows z again beside the first gate reason;
  an extended one reads *"extended · not a channel"* with its σ. Sorting is still
  `swingZ`. **Ticker hero:** the same wording, the side and the caption.
  **Chart:** for an extended row only, `tkChannelOverlay()` draws the line and
  ±railZ, dashed, in `--ink-2` / `--ink-3`, with no band edges and no plan level,
  and the note reads *"regression line only — not a channel: <first gate
  reason>"*; every other not_channel row still draws nothing. Live 2026-12-17
  after the close (swingEvalX 29): CRCL rebuilt 33.55 / 44.29 vs shipped
  33.56 / 44.29 (lower −0.01, the Worker rounding after adding), NVDA
  108.12 / 135.72 vs 108.12 / 135.72 (0).
- **THE CHANNELS TAB ALONE MAY USE A WIDE SCREEN** (follow-up). `.wrap`
  caps every view at `max-width: 1280px` with 24px side padding; `route()`
  toggles `.wrap.chwide` on the Channels view only, raising that cap to 2000px
  with the same padding. Column widths live in CSS (`th.chc-*`, from
  `CHAN_HEAD[].cls`), not inline: below a 1440px viewport they are the old
  widths (Ticker 108 · Channel call 230 · Position 200 · The channel 190 ·
  Plan 270 · Express the rest), so ≤1280 and phone width are unchanged
  (measured identical). From 1440px the table goes `table-layout: fixed`:
  Ticker 108, Position 200 and Express 280 are fixed, Channel call takes 19.5%
  and The channel 16.5% of the table, and Plan has no width, so it takes the
  rest, always the largest share. `calc()` widths were tried first and Chrome
  ignores them in a fixed table, splitting the three equally. Measured on the
  fixture (Plan / Call / Channel): 1600 → 396 / 300 / 254, 1920 → 601 / 362 /
  306, 2400 (capped at 1952) → 661 / 381 / 322; AAPL's Plan levels line went
  from 3 lines to 2 / 1 / 1 and The channel's first line from 2 to 1. Lists,
  list expanders and every table share `#chan-body`'s width. Every other view
  measured 1232px at 1600 / 1920 / 2400 before and after.
- **STAGE 4, "REASONS NOT TO", IS FIVE LABELLED LINES** (`chanStage4Html()`,
  called by `chanStagesHtml()`, so the Channels expander and the ticker
  Technicals block change together). In order:
  - **(breaking rows only) the breaking block**, still first.
  - **a · Earnings — always one line, and THE ONLY STAGE-4 LINE THAT IS A CHANNEL
    VETO.** A `vetoes[]` earnings entry renders as before (`not tested — …` when
    `checked: false`, which is the stock-with-no-date case). With none, it restates
    the Worker's decision with the row's shipped fields: `earnings <date> · in <d>
    days — outside the <earningsVetoDays>-day window` plus `sessionTag()` /
    `estimateTag()`; the date alone when `daysToEarnings` is absent; *"stored date
    passed Nd ago — no earnings veto reported"* when it is negative (the Worker's
    veto needs `0 ≤ d ≤ window`). If the shipped `d` sits inside the window with no
    veto — a combination the Worker does not produce — the line says only *"no
    earnings veto reported"* rather than assert "outside"; that comparison is a
    guard on our own restatement and decides nothing. No date and no entry: *"no
    earnings — <quoteType>"* when the row carries `quoteType`, otherwise *"no
    earnings veto reported"*. **The watchlist batch row carries no `quoteType`
    (probed live 2026-12-17)**, so live rows take the second form; the first is
    fixture-only.
  - **b · News** — the Worker's NOT CHECKED line, word for word.
  - **c · From today's verdict** — the batch row's analysis record: drivers through
    `namesDriversHtml()` (the Names expander's chips, extracted into ONE helper;
    `verdictDrivers()` no longer exists — deleted in `4c48c4d`), the summary, and
    the as-of through `verdictAsOfHtml()` in a `.rasof[data-ts]`, so the 30-second
    sweep re-ages it and a record past `VERDICT_FRESH_MS` reads `⚠ … old`. No
    record: *"no verdict record for this ticker"*. Context only, never a veto.
    **On the ticker page this reads the BATCH ROW, while the hero reads
    `/api/analysis`**, so a record regenerated since the batch landed can show a
    newer hero above older stage-4 drivers until the next sweep.
  - **d · Market** — `optMacroLineHtml()` (the Options chip, extracted, Options
    output byte-identical) after *"context only — not a channel input"*; *"macro
    not loaded on this view yet"* before the long batch lands, a sweep-failure line
    if it failed. Never fetched from here.
  Nothing in stage 4 changes state, call, confidence, the queue or any count.
  Verified: Names chips (40 rows) and the Options macro line byte-identical to
  `20c0a87`; cold Channels and one expand make the same requests before and after.
- **`channel.droppedNoClose` — A NOTE, NEVER A GATE** (trading_dash `0b83033`, deployed:
  39 of 39 live non-null channels carried it on 2026-12-18 08:02 PT, all `[]`). The Worker
  drops a daily entry only when the feed gave it no closing price (the 2026-12-17 blackout,
  trading_dash `60c0dc4`) and lists the dropped dates from its last 36 sessions, oldest
  first. **Three states, kept apart by `chanDropped()`**: an array with dates → the note;
  `[]` → nothing; the key ABSENT on a non-null channel → nothing as well, but that is an
  older Worker, not "nothing dropped", and the `?` legend says the note needs a Worker that
  reports dropped bars. The note has ONE wording, from `chanDroppedTxt()`: *"no close in
  the feed for <dates> — reading built without <it|them>, bars through <asOf>"* — the
  shipped dates and the shipped `asOf` printed side by side, **never compared**; how far
  behind a reading is goes uncomputed. It replaces the plain *bars through* wherever
  `chanAsOf()` renders it (Channels full rows, the Breaking and Extended lines, stage 5,
  the ticker hero), and is appended to the Names cell tooltip and the chart overlay note.
  The Mid-channel and Not-a-channel lists print no as-of, so they print no note. The
  header adds *"N readings built without a no-close bar"* when N > 0. It changes no
  state, colour, group, count or queue card (checked: counts, group keys and
  `buildQueue().selected` identical with every array deleted, 36 rows).
- **`quoteType` on the batch row** (trading_dash `1c61322`, deployed: 40 of 40 live rows,
  all `EQUITY`, 2026-12-18). Read in ONE place, stage 4's Earnings line, and only when the
  row has no earnings veto entry and no date: a value → *"no earnings — <quoteType>"*
  (the fund exemption); `null` → *"no earnings veto reported · instrument type not
  returned"*; the key ABSENT → *"… · this Worker does not publish quoteType"*. Nothing
  else on the page reads the row's `quoteType` (the Fundamentals group reads
  `price.quoteType` off `/api/quote`, a different payload).
- **Every Channels full row** goes through `tableAssertRow()` against
  `CHAN_HEAD.length` (6), logging `CHAN_ROW_CELL_MISMATCH`; the last render's
  count is in `state.chanAssert`.
- **Fixture:** `rows.mjs` in the phase-21 scratchpad builds each `channel` block
  with `channelRead()`'s own level arithmetic, labelled FIXTURE in `_meta.source`.

## Off-watchlist scan facts (phase 22)

trading_dash `f184108` built `GET /api/channel/scan` (KV `chanscan:{PT-date}`, written by the
2:00pm PT `channel-scan` job; its CLAUDE.md and `docs/history.md` "The off-watchlist channel scan"
are authoritative). **Probed live 2026-12-19 08:01 PT: the route answers HTTP 404 `{"error":"unknown
route"}` — the Worker with it is not deployed**, so every render below is fixture-verified only.

- **The wire, from the handler and `collectChannelScan`, not from a probe.** Origin-gated, KV read,
  no outbound fetch, no AI. Found: `{ok: true, requestedPt, schema: 1, ptDate, complete, reason,
  capped, stoppedAt{index, ticker, reason}|null, rows[]|null, stats{}, _readInstr, _meta}` — today's
  record or the newest within `CHANSCAN_SERVE_WALKBACK_DAYS` (**4** in `worker.js`; history.md says
  3), served under ITS OWN `ptDate`. Nothing: `{ok: false, requestedPt, reason, _instr}`. A row:
  `ticker · name · sector · exchange · marketCap · dollarVol · price · earningsTs · earningsSession ·
  earningsIsEstimate · daysToEarnings · earningsChecked · earningsReason · chainOi · chainExpiry ·
  enriched · unenrichedReason · channel` (the full block, read with NO rating). **No `quoteType`,
  no `changePct`, no `earningsDate` string on a row.** `stats`: `universe{source, gates{minMarketCap,
  minPrice, minDollarVol, exchanges[]}, exchangeInQuery, counts, removed, eligible, complete, reason}|null`
  · `universeSize` (off-watchlist) · `onWatchlist` · `cap` · `scanned` · `unscanned` · `fetchFailures`
  · `states` · `turned` · `enriched` · `unenriched` · `enrichCapHit` · `droppedOptions{total, belowOi,
  noChain, fetchFailed}` · `enrichFailures{quoteSummary}` · `asOf` · `ranAt` · `_instr`.
- **TWO KINDS OF UNENRICHED ROW, and `stats.unenriched` counts only one.** Past the enrichment cap
  (25): `chainOi: null`, no earnings, `unenrichedReason` names the cap. A failed `quoteSummary`:
  the chain PASSED (`chainOi` is a number) but no earnings were read; counted in
  `enrichFailures.quoteSummary`, not `unenriched`. The page tells them apart by `chainOi == null`
  (the shape), renders the first as *"not enriched — beyond the scan's enrichment limit"* and the
  second as the OI plus *"earnings not read — <unenrichedReason>"*, and puts the quoteSummary count
  in the header as *"N earnings read failed"*.
- **One request, `GET /api/channel/scan`, on the Channels view only** (`chanScanLoad()`, from
  `route()` and the Channels focus re-read), held in `state.chanScan`. Measured: a cold Channels
  load went 8 → 9 requests, the one added being this; 0 `/api/ai/*`, 0 `/api/earnings*`.
- **States, each its own render, never an empty table** (`chanScanStateOf()`): `not-loaded` ·
  `route-absent` (HTTP 404 — an older Worker; NOT `ok: false`, and the live state today) · `failed`
  (network or other HTTP) · `no-record` (`ok: false`, the reason verbatim) · `off-schema`
  (`schema !== 1`, nothing past it read) · `refused` (`rows: null`, the header plus *"no rows —
  <reason>"*) · `record`. On a record: `complete === false` is an amber *"scan incomplete"* banner
  with `stoppedAt` or the reason and *scanned of universe*, the kept rows below it; `complete: true`
  with no rows is *"scan complete — no confirmed turns off the watchlist"*; `capped: true` is in the
  header (*"capped at <cap> — <unscanned> smaller names not scanned"*); a `ptDate` other than
  `requestedPt` is an amber *"scan of D — older than today"* (a date equality, not a threshold), and
  the run time re-ages every 30 s from `stats.ranAt` (`.csage`). A row whose state is not
  `turn_confirmed` is not rendered and is counted in a line saying so.
- **Placement and columns.** *Off-watchlist · confirmed turns* sits directly under the watchlist's
  Turn confirmed group (`renderChannels()` inserts it before At a rail). Columns (`CHAN_SCAN_HEAD`,
  6, asserted through `tableAssertRow()` as `CHAN_SCAN_ROW_CELL_MISMATCH`, `state.chanScanAssert`):
  Ticker (name, price, link) · Channel call (`chanCallHtml(ch, CHAN_SCAN_NO_VERDICT)`: every
  shipped `confidenceMissing` entry, including the Worker's own *"no rating under 48 hours old"*,
  then *"off-watchlist — no verdict"*) · Position · The channel · Plan (the watchlist renderers;
  no reward:risk) · Options and earnings (`chainOi` with `chainExpiry`, the ET date of `earningsTs`
  with `daysToEarnings`, `sessionTag()` / `estimateTag()`). The expander is `chanStagesHtml(ch, sym,
  chanScanStageRow(row))`: stage 4's verdict line reads *"off-watchlist — no verdict record"*; its
  earnings and market lines are the watchlist's. Open state is `state.chanOpen` keyed `scan:SYM`.
- **SCAN ROWS FEED NOTHING ELSE.** Not the queue, Names, any watchlist count or the per-state
  counts; the header gains only *"S off-watchlist turns"* when S > 0. Checked on the fixture:
  `chanCounts()`, `buildQueue().selected`, the store size and the Names rows identical with the
  scan present and replaced by `ok: false`.
- **+ watch is the Names add, behind a two-step confirm.** The confirm shows `WL_ADD_CONSENT`, the
  one wording the Names add control now also renders, and calls `wlAdd()` → `wlMutate()`; nothing
  is requested before it (measured: 0 requests on the first click; on confirm `GET /api/quote/SYM`,
  `GET /api/watchlist`, `POST /api/watchlist/save`, `GET /api/watchlist/batch?symbols=SYM`, all
  fixtured). After a success, or whenever the symbol is in the store, the row reads *"on the
  watchlist now — this row stays until the next scan"*.
- **THE INDICATOR SETTINGS ARE NAMED FROM `channelParams`, never typed** (phase 22.2). The Worker
  changed them on 2026-12-18 (trading_dash `bc900d7`: slow stochastic 14/3/3, CCI 14, MACD 9/21/9)
  and ships `stochMode` · `stochSmooth` · `stochD` · `cciPeriod` · `macdFast` · `macdSlow` ·
  `macdSignal` · `rsiPeriod` on the envelope (probed live 2026-12-19: all present). Before this the
  legend read **`CCI(${bandBars})`, which printed 20 against a live CCI of 14** — a wrong key, not a
  stale one — and named no stochastic or MACD lengths. Now: the legend's stage-1 and stage-3
  paragraphs read `rsiPeriod`, `cciPeriod`, the MACD triple and the stochastic mode and lengths
  (`chanStochWords()`; `%K` length is `period`, which is what `channelStoch` is passed); stage 3
  prints one compact line, *"settings: RSI 14 · stochastic slow 14/3/3 · CCI 14 · MACD 9/21/9"*
  (`chanSettingsLine()`). A key the envelope lacks prints `channelParams.<key> n/p` (checked with
  all eight stripped). `chanPTxt()` now passes strings through, because `stochMode` is one.
  **The ATR length is not on the envelope** (`atrPeriod` is research-only in the Worker), so the
  legend says so rather than assume it equals `period`. The *15 of 21* weakness figure now says it
  was measured under the earlier fast stochastic, as the Worker's doc does. The ticker page's own
  client-side chips (`RSI(14)`, `MACD hist` 12/26/9 over the 6-month chart) are this page's
  computation, labelled as such, and are not the detector's settings; they were not changed.

## Rebuilt-bar facts (phase 23)

trading_dash BARFIX (`ccc5b7f` helper · `b56dc53` plan engine · `4d47692` batch and scan ·
`617c582` checks, 2026-12-24; its CLAUDE.md *"A REBUILT DAILY BAR COMES FROM YAHOO'S OWN HOURLY
BARS"* and `docs/history.md` *"The empty daily bar"* are authoritative). An empty daily entry
(2026-12-22: every field null, hourly series complete) is rebuilt from that session's hourly
bars and checked against the nearest intact days, or dropped with its reason. **Shapes, read
from `worker.js` at `617c582`, not from a probe:**

- `channel.repairedBars` — `[]` when none, ABSENT before BARFIX. Each entry is
  `barfixRebuild`'s provenance: `{date, source:'hourly', closeSource:'previousClose'|'hourly',
  closeNote, bars, expectedBars, sessionRule:'tradingPeriods'|'fallback-min-bars',
  checkedAgainst[≤3 dates], checked, highDiffPct, lowDiffPct, closeDiffPct}`. **The diffs are
  PERCENT, signed, and are the worst over `checkedAgainst` — not per date.** `expectedBars` is
  null on the fallback rule.
- `channel.dropReasons` — parallel to `droppedNoClose`, same index, one string per date (the
  rebuild's refusal, *"today's session: a forming or same-day bar is never rebuilt"* or *"no
  rebuild was attempted for this date"*); ABSENT before BARFIX.
- `channelParams` gains `barfixMinHourlyBars · barfixTolPct · barfixSelfCheckDates ·
  barfixStopBandPct · barfixMaxRange` (`'3mo'`, a string).
- `breaking.volumeReason` on a rebuilt LAST bar: *"the <date> bar was rebuilt from hourly bars and
  carries no volume, so the one-close-on-volume test did not run"*. A rebuilt bar inside the
  20-bar base is skipped by the average and ships no reason; the ratio still ships.
- Scan `stats.repaired` / `stats.repairFailed` count NAMES (≥1 bar rebuilt / ≥1 empty bar not
  rebuilt), not bars.

**Section 1 — rendered, deciding nothing:**

- **One wording, `chanRepairedTxt()`**: *"<date> rebuilt from hourly bars · close from <the
  official previous close | the last hourly bar> · no volume for that day"*, `; `-joined for two.
  An unknown `closeSource` prints `closeSource <value>`. It rides wherever the dropped note
  rides, through `chanAsOf()` (Channels full rows, the Breaking and Extended lines, stage 5's
  as-of line, the queue's channel line, the ticker hero, scan rows), and is appended to the Names
  tooltip and the chart overlay note. **Style `.chrep` (`--ink-2`), calmer than the amber
  `.chdrop`, because the reading is complete.** The provenance, in full, is its hover.
- **Stage 5** ends with `chanRepairedStageHtml()`: every entry's provenance as shipped (bar count
  against the published session length or the fallback, the dates checked, the largest high /
  low / close differences, the close source with its `closeNote`). It renders on every state,
  plan or no plan.
- **`chanDroppedTxt()` appends `· not rebuilt — <date>: <reason>`** per date when `dropReasons`
  ships a string at that index; nothing when the key is absent.
- **Headers:** Channels *"N readings include a rebuilt bar"* (`.chrep`) beside the dropped count;
  the scan *"N names read on a rebuilt bar"* and *"M names with a bar that could not be rebuilt"*
  (amber), each only when non-zero.
- **Absent and `[]` both render nothing**; the `?` legend's *Rebuilt from hourly bars* paragraph
  (three sentences, `barfixTolPct` named from `channelParams`) says the note needs a Worker that
  reports rebuilt bars. The Mid-channel and Not-a-channel lists print no as-of, so no note: a mid
  row's rebuilt bar shows in its Names tooltip, hero and stage 5 only.
- **The task said stage 3 shows `volumeReason`; it does not** — stage 4's breaking lead and the
  Breaking list line do (`chanBreakingHtml()`), and both print the rebuilt wording as shipped.

**Section 2 — the plan's BARFIX fields (trading_dash `b56dc53`, `planWire`).** On the batch
wire `breachUntested` (dates), `breachRebuilt` (one provenance object) and `rebuiltTested`
(an array of them) are **ABSENT unless set — never `[]`**, so an older Worker and "nothing
happened" are the same state here and both render nothing. **`rebuildFailed` is on the full
payloads only, not the batch**, and is not rendered. The two new unknown reasons — *"the <d>
session has no bar in the feed, so the stop cannot be tested for it"* (with an optional
*"(also untested: …)"*) and *"the rebuilt <d> low|high|close is within 2% of the stop; hourly
bars are not precise enough to call it"* — are not parsed: `planCompact` already printed
`reason` in full.

- **Every plan surface goes through `planCompact` / `planFull`**: the Names verdict cell, the
  Names expander, the queue card's invalidation line, the ticker hero, plus `planRung()` (the
  ladder label, `stop · untested` on unknown, unchanged) and the queue chip tooltips
  (`planAsOfText`, unchanged). So each change below is made once.
- **unknown**: *"last recorded <side> stop X, not tested after <checkedThrough>"* — the date is
  the shipped cursor, printed, never read out of the reason; amber reason first, as before.
- **open + `rebuiltTested`**: *"<date> tested on hourly bars"* (`.chrep`), the provenance on
  hover via `chanRepairedProvTxt()`. On any other state the same list goes on its own line in
  `planFull` (*"stop tested on rebuilt bars: …"*).
- **stopped + `breachRebuilt`**: *"extreme from hourly bars — no daily bar for <date>"*
  (amber) after *"traded to"*, provenance on hover. **stopped + `breachUntested`**: *"earlier
  session(s) <dates> never tested against the stop — no bar in the feed"* (amber) after
  *"was hit"*. Both also follow a `priorStop` line when it carries them.
- **No logic changed**: `planThrough` reads only `open`, `planFreshStopOut` only `stopped`, so an
  unknown plan is never a through-stop or a fresh stop-out card and is never shown as cleared.
  Verified on the fixture: Names order and group counts (5 / 1 / 34), Channels counts, the 8
  queue cards, the 17 cut rows, the fresh-stop set (APP, RDDT, VST) and the through-stop set
  (none) identical with the three fields present and stripped in memory, and restored.

## Channels board facts (phase 24)

`renderChannels()` writes `#chan-body`: strip, cards, scan cards, three tables, two folds. New
helpers use the `chanBoard` prefix. Every word, colour and count is keyed off a shipped field.

**Worker fields read** (trading_dash, 2026-12-31; live on 32 of 32 batch rows that day):

| field | shape | used for |
|---|---|---|
| `series` | `{dates[], closes[], x[]}`, the 30 fitted bars, oldest first; rebuilt bars in it, dropped ones not | the chart |
| `evalX` | the x the line is read at: 29 when the window ends on the quote's session, 30 when it ends before | the chart's right edge |
| `near` | `lower`, `upper` or null; only on `mid` rows past `channelParams.nearZ` | card group, side, pill |
| `checks` | null, or five `{key, pass, detail}` in order `at_edge`, `tilt_ok`, `touched`, `earnings_ok`, `turned` | the meter |
| `checksPassed` | count, or null | the meter, the sort |
| `pctToFloor`, `pctToCeiling` | signed percent to 1 decimal, or null with `distanceReason` | the Middle table |
| `plan` on near rows | the at_rail plan; `extended` is always true there and is not shown | the level rows |

- **Side** (`chanBoardSide()`): `near` first, then `side` on `at_rail` and `turn_confirmed` only.
- **Words** (`chanBoardWord()`): Turned up / down · Buy or Sell zone · no turn yet · Nearing buy or
  sell zone · Middle · Breaking down / up · Stretched in a trend · No channel. The Names cell uses the
  same function; the ticker page and the queue keep `CHAN_STATE_WORDS`.
- **Strip:** batch rows with `gate.pass` true, and the scan's rows. x is z over ±2.6; past that the chip
  is held at the end with an arrow. Drawn at one unit per pixel and redrawn on resize.
- **Cards:** `at_rail`, `turn_confirmed` and near rows, then scan rows. Sorted by `checksPassed`
  descending, then distance from the middle. Levels print `plan` as shipped; `rrMid` prints to one
  decimal; a null one is a dash with `rrReason` on hover.
- **Chart:** the line is `mid + slopePerBar * (x - evalX)`, the edges that ± `railZ` × `sigma`, the zone
  out to `bandZ` on the card's side. Drawn lines sat within 0.018 of the shipped rails on 18 live charts.
  A date in `repairedBars` is a hollow point. `not_channel` rows draw dashed and neutral.
- **Failed-check words** (`chanBoardOpenWord()`): not at the edge · slopes up / down · touched only N× ·
  earnings soon, or earnings date unknown when the veto is `checked: false` · no turn yet.
- **No-channel words** (`chanBoardReason()`), from the first gate reason's kind: `adx` → Trending up /
  down, or Trending when the tilt is flat; `drift` → Slopes too steeply; `width` → Too narrow;
  `touches` → Too few touches. An unknown kind prints its shipped detail. All reasons are in Details.
- **`conflict` is computed only at an edge.** On near, middle and refused rows it is false because
  nothing was compared, so Daily verdict reads *compared only at an edge*, never *agrees* (QUBT was near
  the floor under a SELL with `conflict: false` on 2026-12-31).
- **Details rows:** Channel · Stretch · Turn · Watch-outs · Confidence · Daily verdict · Option · Data
  notes (only when there is one) · As of (only when something differs from the page's date or tags; see
  *Dates and source tags*). Scan rows add + watch and its two-step confirm.
- **State:** `state.chanOpen` (keys `SYM` and `scan:SYM`) holds open cards and rows, `state.chanMore` the
  No channel table past six rows, `state.chanFolds` the two folds. All survive a re-render.
- **No-data states** sit in a No reading list under No channel, each with its own reason, with names
  the batch did not return. It is absent when empty. A batch with no `channel` key anywhere still
  renders the one older-Worker box.
- **Scan states** (`chanBoardScanHtml()`): each of the seven still has its own wording; refused,
  incomplete, capped and older-than-today are named beside or under the header.
- **As-of:** `chanBoardAsOf()` renders once, at the top of the tab, and is re-aged by the 30-second timer.
- **Backtest figures** (`CHAN_BOARD_TEST`): trading_dash `docs/history.md`, "The channel detector
  backtest, phase 2A — 2026-12-18", 64-bar input, SNDK excluded, variant V2, whose settings are today's.
  54.9% against a base rate of 54.3%, edge +0.7, SE 4.2, n 142. A new run or a settings change makes
  them stale. They cover confirmed turns only, not near or waiting rows.

## Dates and source tags (phase 24.6, 24.7)

**Decided by Amber, 2026-12-31.** The Channels tab shows its date and time once, at the top, with its
source tags beside it. Anything below shows a date or a tag only when its own differs, and then always.
**Amended the same day:** a reading's date is compared with the latest trading session, not with the day the
page was fetched.

- **The page-level date** is `chanBoardAsOf()`: `state.fetchedAt` and the batch `_meta` badges.
- **The expected session** (`chanBoardSession()`) is the most recent NYSE session that has opened, 06:30 PT, on
  the queue's clock. It walks the calendar the page already holds; if that failed, the top line says *holidays
  not modelled*.
- **Scan rows and the scan's date** are compared with the last scan due (`chanBoardScanSession()`): today's from
  14:00 PT on a trading day, the previous session's before that. So a scan from yesterday shows no date in the
  morning. 14:00 is `CHAN_SCAN_MIN`, a hand-carried copy of the Worker's `CHANSCAN_WINDOW_START_MIN`.
- **The top line adds *last session <date>*** when the page's day or the clock's day is not that session.
- **What counts as different** (`chanBoardDiffs()`): bars ending on another day than the expected session, a stretch
  read on another day, a dropped or rebuilt bar, a chunk fetched in another minute, another source or `delayed` / `ok` state, or one being
  fresh and the other stale. A scan other than the one due says so in its section header, in amber.
- **The As of row** in Details is hidden while nothing differs, and is re-checked on the 30-second timer.
  Weekends, holidays and the hours before the open no longer show it on every stock.
- **Each batch chunk keeps its own `_meta`** in `state.rowMeta`. The page used to keep only the last
  chunk's, which would have hidden a chunk that differed.
- **The indicator settings and the scan universe** moved to the *How it's worked out* fold. The scan's run
  time is no longer shown.

**Format.** `ddDay(v)` prints *Dec 31* and `ddStamp(v)` prints *Dec 31, 15:36*, both in PT. The year is added
only when it is not the current one. **A decision deadline alone carries its weekday**, through
`deadlineLabel()`: *Thu Dec 31, 13:00 PT* (Amber, 2026-12-31).

- A date-only string prints the day it names, with no zone shift. A number is an instant and prints its PT day.
- `ddText()` / `escD()` reprint ISO dates inside sentences the Worker or the model wrote; the words stay.
  **New Worker prose goes through `escD()`, not `esc()`.** Names, firms and news headlines stay as published.
- A bare *YYYY-MM-DD HH:MM* from the Worker is UTC (`toISOString()` cut at the minute), so it is read as UTC.
- Display only: `ptPartsOf`, `etDateOf`, `etIsoOf` and `isoAddDays` still return ISO for keys, sorting,
  comparing and URLs. Hovers that quote a raw field, and console lines, keep the raw value.

## Today cards (phase 25)

- **Order:** top line, market line, Session briefs, Act on, Near a level / Your movers / Coming up, Radar,
  Sectors, *How this page works* (one fold, six short paragraphs, the last being this run's own facts).
- **Top line** (`todayCardTop()`): the batch's fetch date and time, the last session, every payload's source tag
  once. `todayCardOwn()` gives a section its own time only when its data is from another session or past its TTL.
- **Market line:** stance pill, VIX, 10Y, futures before the open, SPY, QQQ, days to CPI, days to Fed. The VIX term
  structure is VIX's hover. The PPI/PCE countdown is no longer shown.
  - **SPY and QQQ** (`todayCardTrend()`) read the snapshot's `trend[]`: `symbol, price, changePct, marketTime,
    sessionDate, sessionState, sma50, sma200, above50, above200, smaThrough, droppedNoClose[], reason`. The words come
    only from `above50` / `above200`; null prints *50-day n/p* with the reason. Exactly at an average ships as `false`
    and reads *below*. Any `sessionState` but `current` adds the session date. No `trend` key (older Worker) or a failed
    snapshot: the old SPY chip from the daily-close macro record.
  - **Futures** (`ES=F`, `NQ=F` day change) show on a trading day before 06:30 PT, by the queue's clock. That phase
    starts at midnight on this page; it does not know when pre-market trading starts.
- **Brief states** (`todayCardBriefState()`; the reason is the line's hover):

| state | the card says |
|---|---|
| `today` | headline and two points; the 07:15 record has no headline field, so points only |
| 06:00 record with `snapshotStale: true` | adds *written <date>*, amber |
| `pending` | *Due 11:30 PT* |
| `pending-retry` (07:15 to 07:35) | *Due by 07:30 PT* |
| `missing`, `not-written` | *Not written*, with different reasons |
| 06:00 missing and the Worker says it could not be read | *Could not be read* |
| `absent-unproven` | *None, cause unknown* |
| `field-absent` | *Not published* |
| `generating` | *Being written*; on a Worker that sends `snapshotStale`, *Not written yet* |
| `refused` (`eod.complete === false`) | *Could not be generated* |
| `other-day`, older than the last session | *Not written*, *Due …* or *No session*, then *last written <date>* |
| no record today, one from the last session | that brief in full, an amber date label beside the time, today's status line above it |
| `undated` | *Day not confirmed*, with the record |
| `held` | *Held in this browser*, with the record |
| `unknown-schema` | *Not read: schema N* |
| `no-session` | *No session today: weekend* or *NYSE holiday* above the four cards; a card with no last-session brief says *No session* |
| 07:15 `degraded` | *Some sources were down*, with the record |
| 07:15 `truncated` / `refused` / `generation-failed` | *Cut off, so discarded* / *The Worker declined* / *Generation failed* |
| 07:15 `inconsistent` | *Record flags disagree* |
| a record with no body | *No text on this record* |

- **The points are the body's first two sentences**, cut at a sentence end followed by a capital. *Full brief* holds
  the whole text, the 07:15 record's inputs and flags, the write time and the source line.
- **The last session's brief** (Amber, 2027-01-01). `briefSlotStates()` attaches `last` to a slot that has nothing for
  today: the newer of the wire's record and the browser's, if its PT date is `prevTradingDayIso(today)`. The card is
  drawn with `data-past` and a `.tddate` label; *Full brief* gives its own written time, and says *kept in this browser*
  when `/daily` no longer serves it. A refused close recap still shows the last session's under *Could not be generated*.
- **`dd:brief-slots`** is now `{days: {<PT date>: {<slot>: record}}}`, newest four dates. The old `{ptDate, slots}` reads
  the same. Four are kept because, until the NYSE calendar arrives, a holiday counts as a session, and a write at that
  moment must not drop the real last session.
- **`loading` changed meaning on 2027-01-01.** That Worker sends `loading: true` whenever no briefing is stored and
  starts nothing. `snapshotStale` in the payload is how this page tells the two Workers apart.
- **Act on:** `todayCardQueue()` and `todayCardPrint()` draw `buildQueue()`'s rows in its order. Open *Why* panels live
  in `state.queueOpenSyms` and `state.printTapeOpenSyms`. A cut chip opens as the same card; its *Why* click folds it.
- **Cards from table rows** (Amber, 2027-01-01): `todayCardOf()` opens a card beneath a row of Near a level, Your movers or
  Coming up (watchlist stocks only). A stock in *Act on* gets the same card or cards; any other gets `todayCardQueue()` on
  its own `buildQueue().scored` row, with *not ranked* or *below the fill cap* under *Why*. Open rows are in
  `state.todayRowOpen`; their *Why* panels in `state.rowWhySyms`. The ticker in such a row is plain text; the card links.
- **Coming up** is the calendar's five items plus the Diversify events. An ex-dividend already in the five is not
  repeated.
- **Radar's add** was one click until phase 25; it is now *+ watch*, the spend wording, then *add*.
- **Sectors** (`todayCardTiles()`): percents from the snapshot's `sectors[]`: `symbol, name, price, changePct, marketTime,
  sessionDate, sessionState, reason`. The label (`todayCardTileDay()`): all `current`, none; all `closed`, *<date> close*;
  `previous`, *<date> session*, amber on a trading day from 06:50 PT; mixed, the oldest one's label plus how many tiles
  differ. A null tile is a dash with its reason; eleven nulls are one line.
  - Without the key the tiles use the generated read's percents, labelled *<date> session · written <time>*.
    `todayCardSectorDay()` names the write day only if that session had opened by then.
  - The text behind a tile is the generated read, matched on `etf`, with *written <date, time>* when it is stale or was
    written about another session than the tile's.
  - Colour runs to 50% of the hue at the set's largest absolute move; worst measured text contrast 5.15:1 (full green),
    7.13:1 (full red). Tiles sort best to worst; a missing percent is last.
- **Channels:** watchlist rows are expected to carry today's bar from 06:50 PT, 20 minutes after the open (Amber,
  2027-01-01). The top line's *last session* still changes at 06:30.

### Spend rules in full

*Moved from CLAUDE.md on 2027-01-01, unchanged except that `/api/daily` and the sector route no longer spend on a plain GET.*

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

- **trading_dash, 2027-01-01:** `GET /api/daily` only reads, and carries `snapshotStale`. The sector read is generated by
  the morning job or `?refresh=1`, kept two days and marked stale after four hours. This repo never sends `?refresh=1`.
  Seen deployed on 2027-01-01: `/api/daily` carried `snapshotStale`, and the snapshot carried `sectors` and `trend`.

## Contrast: why the ink tiers are what they are

*Moved from CLAUDE.md on 2027-01-01, unchanged.*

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

## Queue clock facts (phase 3)

- **The action queue is a pure function of the shared store plus a PT clock**
  (`buildQueue()`), and must stay one — that property is what makes the
  selection hand-checkable against the table `dumpQueueTable()` prints. No
  fetching, no hidden inputs.
- **`?clock=<ISO>` freezes the queue's clock** for driving all three phases in
  verification. It renders a red ⏱ TEST CLOCK chip whenever active and touches
  nothing else — staleness badges stay on the real clock, because our payload
  copies really are as old as they are.
- **CLOSED 2026-09-01: the frontend now HAS the NYSE holiday calendar.** It was
  a weekday rule only, so a market holiday read as a trading day (measured:
  Thanksgiving 2026-11-26 read `intraday`; it reads `post-close` now). The table
  arrives from `GET /api/calendar/holidays` — see the interface facts above — and
  everything that walks a trading day goes through the same two functions.
  **The weekday rule survives as the NAMED FALLBACK**, on a failed fetch or past
  the table's runway, and the phase line and queue footnote say which rule
  answered. `sessionPhase()` now reads `tradingDayStatusIso(pt.iso).open`, so a
  closure is post-close regardless of hour; the session brief's `no-session`
  state gates on the same rule the Worker's cron does and distinguishes a weekend
  from a closure.
- **BMO's deadline is the PRIOR trading day's close; AMC's is the report day's
  own close** (13:00 PT = 16:00 ET). `unknown` and field-absent both assume the
  earlier (BMO) deadline and say so on the card — with different wording,
  because "the Worker could not classify" and "an older Worker never sent the
  field" are different facts.
- **No trigger times, ever.** The page holds one 15-minute-delayed snapshot,
  not an intraday tape: whether a level was touched between fetches is
  unknowable here. State chips render the CURRENT price↔level relationship
  with its as-of (AT/THROUGH · APPROACHING · INTACT). The mockup's
  "TRIGGERED 10:42" is fiction this page refuses to produce.
- **Tier 3 is "at/through level or stop"** (amended 2026-12-17, phase 20). Two stop
  events card there **whatever the rating, a HOLD included**: an open plan whose
  delayed price is through its stop (chip `THROUGH STOP`) and a stopped plan whose
  `breachPt` is the current or the previous trading day (chip `STOPPED OUT`). A stop
  event is a fact, like a deadline. Tier-1 and tier-2 rows keep their tier.
  `dumpQueueTable()` prints plan state, side, stop, price, through-stop and
  `breachPt`. Names grouping and sort do not read the plan.
- **A HIGH-CONFIDENCE CHANNEL TURN ALWAYS CARDS** (amended by Amber 2026-12-17,
  phase 21). Only `channel.state === 'turn_confirmed'` AND `confidence === 'high'`,
  read as shipped (`queueChannelHigh()`); **moderate never enters or alters the
  queue**. Guards: a row with no tier 1–4 is PROMOTED to tier 4 (`kind:
  'channel'`, `chanPromoted`), so the uncapped half of the cap carries it; it
  ranks LAST within tier 4, after every other tier-4 card, so it never displaces
  or reorders a tier 1–3 card (it can push a tier-5 fill below the cap — that is
  the point); a row already in tiers 1–4 keeps its tier and position and only
  gains the channel line (`queueChannelLine()`); still one card per ticker, and
  the print-tape family is untouched. The card states on its face that it is in
  the queue for a high-confidence channel turn, source *Worker channel
  detector*, with `channel.asOf`; its chip reads `CHANNEL <call>` and its tier
  label says *promoted*, not TIER_LABELS[4]. The invalidation line stays the
  tracked plan; the channel's own void close is labelled *channel void close*.
  `dumpQueueTable()` prints `chanState` / `chanConf` / `chanHigh` /
  `chanPromoted`. Verified on a fixture with 20 fills: HD (BUY 41) was cut
  before and is `t4*` after, tier 1–3 order identical.
- **HOLDs are never queue candidates on verdict grounds** (amended 2026-08-20).
  A HOLD is a verdict, not an action. `recRank === 0` gets NO tier and renders in
  the scored table with its own reason, `HOLD — not actionable`, listed in the
  footnote separately from the no-record names — "the model published HOLD" and
  "no record exists" are different facts and must not share a label. The ONE
  exception is deliberate: **tiers 1–2 are clock-driven, not verdict-driven**, so
  a HOLD-rated name reporting earnings still cards, because the deadline is a
  fact of the calendar and does not depend on the rating. The old
  `'HOLD — fills only an otherwise-empty slot'` why-string described a rule NO
  CODE ENFORCED and rendered on a card sitting beside five others: a provenance
  line asserting a false claim about our own derivation. It is deleted.
- **Tier-5 order is |recRank| FIRST; a loaded structure is a tiebreak only**
  (amended 2026-08-20). `hasStructure` used to sort ahead of `|recRank|` inside
  tier 5. `state.longRows` is populated by expanding a row on the Options tab,
  so that made **queue membership a function of which Options rows happened to
  be loaded**. Measured on live Pages 2026-08-20: `longRows` held exactly one
  symbol, AAPL (HOLD, recRank 0), and it took the last slot ahead of MU (74),
  NVDA (73), TSM (72) and AMZN (72), all `hasStructure: false`. Conviction is the
  verdict; a loaded long row is a cache state, and **the verdict must never rank
  behind the cache**. Neither membership nor order may depend on a load state.
- **The cap is TIER-AWARE** (amended 2026-08-20). Tiers 1–4 always render as
  full cards, uncapped — an arithmetic limit must not evict a real deadline.
  Tier-5 conviction fills only top the queue up to `QUEUE_CAP` (6) total; when
  tiers 1–4 already number ≥6, zero fills render. `buildQueue()` returns
  `core` / `fillPool` / `fills` alongside `selected` and `cut` so the split is
  checkable. **An empty queue renders a stated finding naming what it looked
  at**, never a blank and never a padded slot: a quiet day is the answer.
- **The top-3 rider is ONE INFORMATIONAL LINE, not a card and not a tier**
  (phase 11). It renders below the cards, takes part in NO selection arithmetic,
  and says so on its face. The reason is the tier-aware cap: tiers 1–4 are
  clock-driven and a deadline is a fact of the calendar, so a *ranking* must
  never be able to cost one a slot. `buildQueue()` computes `top3Line` beside the
  tiers — so the line stays a pure function of the shared store plus the clock
  and prints in `dumpQueueTable()` — but `selected`/`core`/`fills` never see it.
  It renders **only** for entries whose record is keyed to the CURRENT trading
  day: an aged ranking belongs on the Options strip with its as-of, not in a
  queue line that would read as today's news. Absent, null, stale and failed
  records render nothing here, because the strip is where every one of those
  states is named and a queue line reporting the absence of an informational
  rider is noise, not a finding.
- **The `print-tape` card kind is a SEPARATE ROW FAMILY, not a tier** (phases 14,
  15). `buildQueue()` returns `ptRows` / `ptRest` / `ptGate` / `ptDayStates`
  beside the tiers, and
  the rows are deliberately kept OUT of `scored`: `scored` is one row per
  watchlist symbol keyed by symbol, and it is what `dumpQueueTable()` prints and
  what the HOLD / no-record footnote counts, while a print-tape record is keyed by
  ticker AND report date. Folding them in would put two rows under one symbol and
  corrupt both. The queue stays a pure function of the shared store plus the
  clock — `printTapeCard()` reads nothing `buildQueue()` did not already resolve.
  - **THE SCHEMA GATE COMES BEFORE THE DIVERGENCE TEST** (phase 15). `divergent`
    is a field this page would be reading out of a record whose field layout it
    does not know, so an off-schema record never answers a question here — it goes
    to `ptGate`, renders the gate card, and stays out of the cap arithmetic
    entirely. Its window is filtered on `reportDate` and `session` only, the two
    fields that key the record and that no schema bump has moved, so an aged one
    still drops.
  - **ONLY THE TWO GATE-1 STAGES CARD — `candidate` AND `divergent`** (phase 16;
    it was `divergent === true` alone). A candidate is an EPS beat the tape sold
    with the revenue half still open — the same setup as a divergent minus a
    figure Yahoo publishes days later — and the chip says exactly that on its
    face. `agree` is a real answer, `refused` is a refusal and `not-run` is a
    report that has not happened; all three render on the ticker page, where the
    question was asked about that one name, and none is an action, so none takes
    a card. **Membership reads `stage` and never `divergent`**: the boolean is
    `null` for `refused` AND `candidate`, so reading it would drop every
    candidate as though it were a refusal — the exact collapse schema 3 undoes.
  - **THE CHIP IS A STRICT PRECEDENCE and each rung outranks the next for a
    stated reason.** (1) THE CLOCK WINS — a demoted card says the open passed
    whatever the stage or the guidance found, because that is a fact of the
    calendar and both of those are readings. (2) A GUIDANCE **CUT** OUTRANKS THE
    STAGE — a sell-off with a stated reason is not the setup an unexplained one
    is, and that is as true of a candidate as of a divergent, because the release
    read returns the revenue actual and the guidance class in ONE call and a
    candidate whose revenue half came back empty can still carry a `cut`; leading
    with "revenue pending" there would bury the answer that is already in.
    (3) `candidate` → **CANDIDATE — REVENUE PENDING FROM RELEASE**, amber.
    (4) `divergent` → **PREP FOR OPEN**, since both gates fired and only the
    clock is left.
  - **PLACEMENT: above the tier-3 level cards, below the clock-driven tiers 1–2.**
    A print the tape sold is a live setup, but an earnings deadline is a fact of
    the calendar and outranks it.
  - **THE CAP STAYS TIER-AWARE.** These cards displace conviction FILLS
    (`QUEUE_CAP - core.length - ptRows.length`) and can never displace a tier 1–4
    card. Demoted cards sit in the **Rest** group, outside the cap arithmetic
    entirely — they are no longer competing for a pre-open slot.
  - **THE ACTION WINDOW IS THE NEXT REGULAR OPEN (06:30 PT), because options do
    not trade extended hours.** BMO → the report day's own open; AMC (and
    `unknown`) → the next session's. `printTapeWindow()` returns `prep` →
    `reacting` (the Rest group, chip *open passed — reaction in progress*) →
    `dropped` at that session's 13:00 PT close. Verified at every boundary on
    `?clock=`: 06:29 PT prep / 06:31 PT Rest / 12:59 PT Rest / 13:01 PT gone.
    **The chip's clock state outranks guidance** — a demoted card says the open
    passed whatever guidance found, because that is a fact of the calendar and
    guidance is a reading.
  - **TWO DATES ARE FETCHED PER LOAD AND THE SECOND IS NOT A NICETY.** A record is
    keyed to its ET REPORT date but its card lives on the NEXT open, so an AMC
    print on D is banked under D while its card renders on D+1 — by which point a
    single-date fetch is asking for D+1 and the record is not in that answer.
    `printTapeDates()` returns `[etToday, prevTradingDay]` and the union is what
    the queue reads. **The prior trading day is the NYSE calendar's, not a weekday
    walk** (amended 2026-09-01): over Labor Day 2026-09-07 the session before
    Tuesday 2026-09-08 is FRIDAY 2026-09-04, and the weekday walk asked for the
    Monday the exchange was shut — `ran: false`, and Friday's AMC prints
    unreachable from Tuesday's page while their records sat inside retention.
    Verified on `?clock=2026-09-08`: `['2026-09-08','2026-09-04']` with the
    calendar, `['2026-09-08','2026-09-07']` without it. Measured: exactly 2 `/printtape` requests per load, still 2
    after repeated re-renders. **No polling** — it rides `loadShared()`, so it
    refetches only when the sweep does.
  - **`?clock=` REACHES THIS FETCH, DELIBERATELY.** Everywhere else the test clock
    moves a derivation and never a payload. This endpoint is DATE-ADDRESSED — the
    date is the record's identity, not a staleness property — so a frozen queue
    clock asking for the live date would run one day's window logic over another
    day's records. Every as-of still comes from the record's own timestamps on the
    real clock.
  - **EPS RENDERS AT THE PRECISION THE SURPRISE WAS COMPUTED AT** (`fmtEps`, up to
    5dp, trailing zeros trimmed). Found live on PANW: `fmt(v, 2)` rendered the
    0.97745 consensus as 0.98, against which the Worker's own +4.35% does not
    reconcile — 1.02/0.98 is +4.08%. Two numbers contradicting each other on one
    line, and the kind of thing only a rendered screen shows.
  - **A failed eligibility scan renders ABOVE THE CARDS, never an empty group —
    BUT ITS SEVERITY IS DECIDED BY RECONCILING IT AGAINST THE RECORDS** (amended
    phase 16). `scanOk === false` means THAT pass checked no watchlist name. It
    does NOT mean the day went unanswered: another pass on the same day, or the
    next morning's carry-over appending to the same index, can have written
    records afterwards. So there are two forms and the split is on the record
    count:
    - **WARNING (amber, ⚠)** — scan failed AND the date holds **zero** records.
      Nothing was checked and nothing answered it later. A failure state, and not
      "nobody reported".
    - **INFO (neutral `.ptinfo`, no glyph)** — scan failed AND records exist
      anyway: *"bmo-pass1 / bmo-pass2 on 2026-09-02 failed (crumb) · 2 records
      written later by bmo-pass1-carryover (ran 2026-09-03)"*, with the Worker's
      own `scanReason` verbatim beneath it. The failure is still reported —
      dropping it would hide that the day's own passes checked nobody — but it is
      not a warning about a day that was answered.

    **THE BUG THIS FIXES, on the live 2026-09-02 index:** both morning passes
    logged `scanOk: false` (Yahoo crumb unavailable) and AVGO's record was
    written the next morning by the carry-over. The old `printTapeDayState()`
    tested `scanOk` **before** it looked at `records`, so the day short-circuited
    to `scan-failed` and the page printed *"no print-vs-tape records exist for
    2026-09-02"* in amber — **directly contradicted by the records it was about
    to render**, on one screen. `scan-failed` is now reserved for the zero-record
    case; every other state carries the failed passes forward in `st.scanFailed`
    (and the record writers in `st.writers`, read off the RECORDS' own `pass`
    field, because on a day whose scans failed the index's pass entries are
    exactly the ones that cannot be trusted to name the writer).
    Every day-state (`did-not-run` · `none-reported` · `route-absent` (HTTP 404,
    an older Worker) · `failed` · `not-loaded` · `records` · `scan-failed`) is
    named in the **queue footnote on every path**, including the ones that render
    no card and no banner, and the recovered-scan case is named there too — a
    state nothing renders is a state nobody can check.
- **Queue expansion state lives in `state`, NEVER as a class on the DOM.**
  `renderQueue()` rebuilds its whole subtree with `innerHTML` on the 30-second
  staleness cycle and on every `renderToday()`. Measured 2026-08-20: after
  reopening, `before === after` is **false** — the node is destroyed, not merely
  declassed — so `classList.toggle('open')` on `#qcut` or on a `.qcard` was wiped
  seconds after the click. `state.queueCutOpen` / `queueCutSyms` /
  `queueOpenSyms` outlive the render and persist until the user collapses them.
  **No timer is involved and none may be added** — re-rendering less often would
  hide the bug rather than fix it, and the 30-second re-derive is what keeps the
  queue's clock-driven states honest. Cut chips are clickable and expand IN
  PLACE through the same `queueCard()` renderer (`opts.cut`), so an expanded chip
  carries identical provenance, sub-lines and as-ofs to a queue card — there is
  no second card renderer and no sub-queue.

## Session-brief facts (phases 8, 17)

> **Drawn differently since phase 25** (Amber, 2026-12-31): four fixed cards and no timeline. Where a line below says
> *stack*, *timeline*, *footer* or `.po-finding`, the state is the same and its wording is in *Today cards* above.
> **Reversed on 2027-01-01:** "a record from another PT date is never a card" and "one PT date at a time" in the bank.
> The last session's brief is shown, dated. See *Today cards*.

- **FOUR slots, in session order: 06:00 open → 07:15 post-open read → 11:30
  pulse → 13:15 close.** Phases 8–16 built and measured the stack with three;
  where a fact below names only three, it was measured then.
- **The brief is a STACK, not a card.** Every slot published for the current
  trading day renders in session order, each with its own as-of. Rendering only
  the 06:00 record — which is what phases 2–7 did — meant the 11:30 and 13:15
  narratives were fetched on every load and thrown away, while the timeline
  reported that they existed. Fetching a fact and refusing to show it is the
  same class of bug as not having it.
- **The trading day is `ptPartsOf(queueNow()).iso` — the queue's clock, not a
  second one.** The old `briefTimeline()` called a private `ptMinutesNow()`,
  which `?clock=` could not reach, so the rollover was untestable. That function
  is deleted; do not reintroduce a local clock in this module.
- **Every rendered brief is stamped with ITS OWN PT date and must match today's.**
  `/daily` has a 24h TTL, so between the rollover and the next 06:00 run the
  endpoint still serves YESTERDAY's whole object. A record from another PT date
  renders as `other-day` on the timeline and NEVER as a card. Verified: clock
  2026-08-19 23:59 → 3 cards; 2026-08-20 00:01 → 0 cards (measured when the
  stack had three slots, before phase 17 added 07:15; the rollover rule is the
  same for all four).
- **The per-slot bank (`localStorage` `dd:brief-slots`) was built because the
  Worker used to replace the whole payload**; it merges at read now and the bank
  stays for the narrower reasons in the interface facts above. Rules, all
  load-bearing: only content with a real ts on today's PT date is banked;
  **newest ts wins per slot**, so a revision replaces and an absence never does;
  **one PT date at a time** — a bank stamped with any other date is dropped
  whole, which IS the rollover reset; **`?clock=` never writes**, so a test clock
  cannot corrupt real state; and a card served from the bank rather than the live
  payload **says so on its face** (`held locally · not in the current /daily`) —
  "we still hold this" and "the Worker still serves this" are different facts.
  When storage is unavailable the footer names it and the page degrades to
  payload-only rather than silently showing less.
- **The `held locally` marker is ALREADY divergence-only — do not "fix" it.**
  Verified by reading and on the live page 2026-08-20. `briefSlotStates()`
  computes `fromLive = Boolean(rec && live && live.ts === rec.ts)` and sets
  `st = fromLive ? 'today' : 'held'`. A banked slot whose record is still the one
  on the wire renders as an ordinary card with **no marker**; the marker appears
  only when the bank holds a record `/daily` no longer serves, or serves at a
  different `ts`. It was never an unconditional "this came from the bank" badge,
  so the Worker's move to merge-at-read (trading_dash `254d10e`) needed no
  frontend change here — the marker simply stops appearing as divergence stops
  happening.
- **A slot that has not run renders as a state, never as content.** The states
  are `today` · `held` · `undated` · `other-day` · `refused` (`eod.complete ===
  false`, the Worker's own placeholder) · `generating` (`middayLoading` /
  `eodLoading`) · `no-session` (weekend) · `pending` · `missing`. `complete ===
  false` IS THE TEST, never `!complete` — absent means an older Worker, and a
  real summary must not be relabelled as a failed one. These are the states of
  the 06:00 / 11:30 / 13:15 slots; the 07:15 slot has its own set
  (`unknown-schema`, `inconsistent`, `not-written`, `field-absent`,
  `absent-unproven`, …), listed below.
- **As-ofs render in PT** (`ddStamp`), because the slots are named for PT cron
  times; printing the reader's local clock beside a slot labelled "11:30" reads
  as the job running hours late.

- **THE 07:15 POST-OPEN READ IS THE FOURTH SLOT, rendered between the 06:00 card
  and the 11:30 one** (phase 17). It follows every rule above and adds no
  mechanism: own card, own as-of in PT, the trading day from
  `ptPartsOf(queueNow()).iso`, the same `dd:brief-slots` bank under the same
  rules. Its state function is `poBriefState()` (every new name is `poBrief*` /
  `PO_BRIEF_*`), called from `briefSlotStates()` for the slot flagged `custom`;
  the other three slots' path is untouched and their cards were measured
  byte-identical to the previous commit's (`outerHTML` 1008 / 567 / 516 chars).
  - **Labelled 07:15 even when the 07:30 retry wrote it**; the card's `written`
    time is the real `ts`. **Both times render on the face**: `written <ts>` and
    `prices as of <dataAsOf> (freshest index quote)` — on a non-narrative card,
    `quote snapshot as of`, because that card shows no prices.
  - **The day is the record's own `ptDate` CROSS-CHECKED against its `ts`.** Agree
    and equal today → card; agree on another date → `other-day` on the timeline,
    never a card; disagree (or either unusable) → `undated`, shown with the
    mismatch named on the face.
  - **Schema gate first: `schema !== 1` → `unknown-schema`**, timeline only, and no
    field beyond `schema` is read. An off-schema record is never banked.
  - **Rendering reads `_instr.phase` AND `complete` together.** A record whose two
    flags disagree with the pairing the Worker writes renders `inconsistent`,
    naming both, neither preferred. `complete` / `degraded` render as narrative
    cards (degraded naming `missingSources` on the face); `refused` /
    `generation-failed` / `truncated` render as a dim `.po-finding` card — the
    Worker's reason code and its own statement verbatim, under distinct heads
    (*Worker declined* / *Generation failed* / *Truncated … discarded*). A refusal
    is BANKED like any dated record: newest `ts` wins, so the 07:30 retry replaces
    a 07:15 refusal.
  - **`baseline` and `complete` are independent.** `baseline: 'none'` renders *no
    06:00 baseline today* even on a complete record; `baselineParts: ['prose']`
    renders *compared against the 06:00 prose only — numeric levels not banked*;
    `['levels']` alone is named too (the Worker documents it as a real state).
  - **The absence states, on the queue clock:** before 07:15 → `pending`;
    07:15–07:35 → `pending` (inside the firing window); after 07:35 →
    `not-written` when the key proves the Worker has the slot, `absent-unproven`
    on the no-snapshot fallback envelope (names both causes). `field-absent` (the
    snapshot envelope lacks the key — an older Worker) outranks the clock, since it
    is proven. Weekends/closures → `no-session`.
  - **`inputs` render in the expander, verbatim by field name**, with absent
    (`not published`), `null` (`null — not measured`) and `0` as three different
    renders. **The slot is not fed to `buildQueue()`.**
  - **`?clock=` moves the derivation, not the payload** — at a test clock of 07:10
    the live 07:16 record still renders as a card. Same as every other slot; a
    record dated after the test clock is not guarded against.

### Serving the batch from a fixture

*Moved from CLAUDE.md on 2027-01-01, unchanged:*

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
  Serving the batch from a labelled fixture is the alternative. → docs/reference.md,
  Serving the batch from a fixture


Phase 19 served the batch from a FIXTURE instead of blocking it (`scratchpad/p18/rows.mjs`: deterministic
rows over the real 40 tickers, `_meta.source` labelled FIXTURE, never sent to the Worker). Names renders at
full size that way, which a blocked batch cannot do. The cost: every Names render check in phase 19 read
fixture rows, not live ones.

### Known gaps — carried forward from the phase reports

These are stated, not fixed. Each is a real limit of the built surfaces.

3. **Tax character (qualified vs ordinary) is NOT derivable and is not shipped**
   (phase 7). DESIGN.md round-2 item 3 asked for it. No Yahoo module carries it,
   and it depends on the issuer's own 1099-DIV allocation *and* on the holder's
   holding period — neither of which the Worker can see. The Diversify tab
   surfaces the Worker's `taxCharacterNote` explaining the omission rather than
   estimating. Genuinely unbuilt, not deferred.
4. **`zeroFrac` classification caveats** (phase 7). `distributionKind` is decided
   by what fraction of consecutive payments repeat, against a 0.50 threshold.
   SCHD and VYM measure ~8% and classify `variable`, so their `growth5y` and `cut`
   render n/a-with-reason — **correct, not a bug**: a pass-through fund's payment
   moves almost every period, so a period-over-period decline is a fluctuation and
   a point-to-point 5y ratio is two noisy draws. The consequence is that no cut can
   ever be detected on a variable payer, which is a real blind spot rather than a
   clean refusal. A name sitting near the threshold could also flip kind between
   runs; nothing pins it.
5. **No position sizes anywhere.** The app knows which names are on a list, never
   how much is held. Every "coverage" figure is a count for this reason.
6. **Radar's universe is the Yahoo screeners, not the S&P 500 + Nasdaq 100 sweep**
   originally specified (design contract #5). Same gates, different population.
7. **The session-brief bank is per browser profile AND per ORIGIN** (phase 8).
   `localhost:8123` and `ambermlysak.github.io` keep separate banks, so a slot
   banked while testing locally is not there on the live site — measured
   2026-08-19: the local copy held the 11:31 midday and rendered it `held
   locally`; the live site, which never saw that payload, correctly rendered
   `missing`. More generally the bank can only hold a slot this browser actually
   received. **The worst case that motivated this entry is closed Worker-side**:
   `/daily` is separate keys merged at read (four since `345f9c3`), and since
   trading_dash `254d10e` (2026-08-20) a sibling is cleared only on a PT-date
   rollover, so a same-day write no longer drops a slot before you load the
   page. What remains is the per-origin, per-profile limit itself, and
   any slot the Worker stops serving (a KV read failure, the no-snapshot fallback
   envelope) before this browser fetched it — nothing client-side can recover
   that. The stack degrades correctly (the slot reads `missing`, not blank), but
   it degrades.
8. **The top-3 strip has never been rendered against a LIVE published record**
   (phase 11). The `top3:{PT-date}` key is written by a 1:15pm PT cron and the
   work was done that morning, so the live envelope carried `top3: null`
   throughout — which is exactly the *no-record* state, and that state WAS
   verified live. The three-entry, fewer-than-three, zero-entry and stale states
   were verified against a record built by running the Worker's own
   `top3Subscores` / `top3GateCandidate` / `top3Entry` / `top3GatesDeclared`
   over the live `/api/long/batch` rows and the live `analysis:` verdicts — real
   numbers through the real ranking code, but not a record the Worker itself
   wrote and served. **First load after a 1:15pm PT run is the check that closes
   this**, and the fields to confirm are the ones the fixture had to supply
   rather than read: `sweep.*`, `rowSource`/`rowAgeMs`, and `asOf` as sweep
   completion. **Still open on 2026-08-31**, and now with a second half: the
   *stale* render has also never been exercised against a live record. Measured
   that morning at 08:29 PT — key present, `top3: null`, `top3State()` =
   `no-record` — so the strip never reached the record branch at all. That is
   expected arithmetic rather than a fault (see the write-time TTL fact above),
   and it means the live stale check needs the morning after the first 1:15pm PT
   run under the 7-day TTL. The stale path is verified only against fixtures,
   on both the real clock and `?clock=`.
   **STILL OPEN as of 2026-11-27.** No commit, doc entry or verification note in
   this repo after 2026-08-31 records a live top-3 record rendering — fresh or
   stale. It may well have rendered on the live site since; nothing here says
   it was checked, so it is not closed.
9. **The print-tape card has never rendered from a LIVE record at all, and the
   reason changed on 2026-09-01** (phases 14, 15). Phase 14 left this open with
   three live records that were all `divergent: null` — only the REFUSED state was
   exercised. Schema 2 then made it stricter: **the Worker's endpoint applies
   strict schema equality to the DAY INDEX**, so those schema-1 indices now read
   as absent and `/api/printtape` answers `ran: false` for every date. Measured
   2026-09-01 after the deploy: 08-28, 08-31, 09-01 and 09-02 all `ran: false`,
   `records: []`, with real schema-1 `printtape:{PANW,DELL,MDB}:2026-09-01`
   records sitting in KV behind them. **So the schema-1 records do NOT reach the
   frontend gate — they never leave the Worker**, and the live page correctly
   renders `did-not-run` on both dates rather than a broken card. The frontend
   gate could therefore only be exercised against a FIXTURE.
   **Everything schema-2 is verified against fixtures only**
   (`scratchpad/fixtures.js`, built field-for-field from `printTapeMeasure` /
   `printTapeTapeFrom` / `printTapeDivergence`, every envelope labelled FIXTURE
   in the provenance footer through the ordinary `_meta.source` path — there is
   no fixture code path in `index.html`): pre+post both readable with
   `usedWindow: 'pre'`, post-only, pre-only (a BMO print's `not-applicable`
   post), `consensusSource` at both values and `pre-banked` with a null bank ts,
   `divergent: false`, and a schema-1 record hitting the gate.

   **STILL OPEN AT SCHEMA 3, AND THE SAME MECHANISM REPEATED ITSELF EXACTLY**
   (phase 16, 2026-09-03). The schema-3 Worker is deployed — `/api/printtape`
   publishes `schema: 3`, `meta.stages` and `meta.stageNames` — but every day
   index in KV was written by the schema-2 code, so the endpoint's strict
   equality reads them all as absent. **Measured 2026-09-03 09:52 PT: 08-28,
   08-31, 09-01, 09-02 and 09-03 ALL answer `ran: false`, `records: []`** with
   the real AVGO `printtape:AVGO:2026-09-02` record sitting in KV behind them.
   **So the live AVGO record — the one the whole gate split was designed around —
   could NOT be rendered through any path on this page.** The live check that
   was possible was done and passes: 1 calendar + exactly 2 `/printtape` requests
   per load, no polling; the calendar walk AGREES with the Worker's own on
   2026-09-03 (prev 2026-09-02, next 2026-09-04); both dates render `did-not-run`
   with the Worker's `ranReason` verbatim plus the schema cause appended; no
   banner, no info line; the footnote names both states; and the stage
   cross-check logs AGREE (over two empty maps, which is not a measurement and is
   labelled as such).
   **Everything schema-3 is therefore fixture-verified**, through the real
   `index.html` in headless Chrome over CDP reading the PAINTED DOM — 104 checks,
   0 failures: the 09-02 banner-info shape (two `scanOk: false` morning passes +
   a `bmo-pass1-carryover` entry with `ranOn`), the banner-warning shape, a
   `candidate`, a `divergent`, a `revenueConflict`, `agree` (AVGO's real numbers,
   which never card), all five stages on the vline, a schema-2 record hitting the
   gate, the four window boundaries on `?clock=`, contrast on the new `.ptinfo`,
   `<td>`-per-row against `<th>`, and the stage cross-check over a non-empty
   population plus a poisoned `meta.stages` proving it can fail.
   **The check that closes this is the first load after a pass writes a schema-3
   DAY INDEX** — the next AMC pass at 13:30 / 14:30 PT, or the next morning's BMO
   passes. The fields to confirm are the ones the fixture had to supply rather
   than read: `stage` / `stageReason` on a real gate decision, `print.revenue` as
   a MEASUREMENT (value + quote + citation) rather than a refusal,
   `revActualSource: 'release-via-claude'`, `releaseRead`, a real
   `revenueConflict` if Yahoo ever disagrees, and a `carryOver` pass entry with a
   real `ranOn` and `written`.
   **STILL OPEN as of 2026-11-27.** The only commit after 2026-09-03 (`200f8cf`,
   the 07:15 slot) does not touch print-tape, and nothing in this repo records a
   live schema-3 day index rendering. Same caveat as gap 8: unchecked, not
   known-broken.
10. **The two-date fetch's holiday gap is CLOSED (`e4119b2`); its cousin is not** (phases 14,
   15). `printTapeDates()` walks the NYSE calendar now, so after a Monday holiday
   it asks for the Friday. **But the fallback still inherits the old behaviour**:
   with the calendar fetch failed, the walk is the weekday rule again and an AMC
   print on the Friday before a Monday holiday is unreachable from Tuesday's page
   — one wasted KV assembly answering `ran: false`, not a wrong render, and the
   footnote says the calendar is unavailable. Nothing verifies the two together
   on a real holiday: this was written before Labor Day 2026-09-07, and as of
   2026-11-27 nothing in this repo records a check on it or on Thanksgiving
   2026-11-26. The next NYSE holiday is Christmas 2026-12-25.
11. **`?clock=` cannot exercise the bank's WRITE path** (phase 8), by design — a
   test clock that could write would be able to corrupt real state. The write
   path is therefore verified on the real clock with recorded payloads, and the
   read/reset path with the test clock. Nothing verifies the two together.
12. **No real populated plan had rendered when phase 20 shipped** (2026-12-17): the first is written by the 06:00 PT pass on 2026-12-18. Every state but `null` is fixture-verified only.
13. **The post-regenerate read-back accepts the first 200**, and `analysis:` and `plan:` are separate eventually-consistent keys, so it can briefly return an older copy of either.
14. **A scale-suspect confidence still feeds `recRank`**, so a 6 meant as 6/10 sorts as very low conviction, and the Top plays strip still shows its ordinal word.
15. **No live `turn_confirmed` + `high` row had rendered when phase 21 shipped** (2026-12-17): the live batch held one turn, AAPL `moderate`. High, the conflict, breaking-by-volume, an extended plan and the older-Worker state are fixture-verified only.

17. **The overlay's window is located by DATE, not cross-checked bar-for-bar against the Worker's window.** It takes the `regBars` chart bars ending at `channel.asOf`; the ticker page's chart is a separate 6-month fetch from the Worker's 3-month one. Matching rails at swingEvalX (deltas ≤ 0.01 on AAPL / AMD / HD) say the anchor is right; they cannot show that the first bar of the drawn window is the Worker's first bar, because the line is drawn from shipped numbers, not refitted. The `swingEvalX = regBars` branch (a pre-close load) was exercised only by mutating the row in memory on 2026-12-17 after the close — with a next-session bar (31 points, edge x = 30) and without one (30 points, the note shown) — never on a live pre-close payload.
18. **The phase-21 follow-up's phone layout was measured in a headless 390px emulation only**, not on a phone; the 819px layout viewport there comes from the page header, which predates this work and is not fixed. **The Extended overlay was checked live only after the close** (swingEvalX 29, CRCL and NVDA); its `swingEvalX = regBars` path is the Task 5 code and shares gap 17. **A breaking row with a null `volumeRatio`** (the `volumeReason` form of the stage-4 lead) is fixture-only (PANW); the one live break, ARM, carried a ratio.
19. **No live stage 4 has rendered.** From about 16:50 PT on 2026-12-17 every one of the 39 live rows came back `channel: null` with the Worker's reason "no close for 2026-12-17, inside the 36-bar window", so the Channels tab read 39 No reading and no expander existed; stage 4 is fixture-verified (11 cases plus macro not loaded) on the real page. The batch row now carries `quoteType` (21.11), but every live row read `EQUITY` on 2026-12-18, so the fund branch has still rendered only on the fixture. The wide layout (21.9) was measured in headless Chrome only.
20. **Rebuilt bars have rendered on the fixture only** (phase 23, 2026-12-26). The live Worker carries none of BARFIX: on a spend-blocked live load that day 33 of 33 rows had a `channel` with `droppedNoClose` (all `[]`), **0 carried `dropReasons` or `repairedBars`**, `channelParams` had 29 keys and no `barfix*`, the scan's `stats` had no `repaired` / `repairFailed`, and **no plan carried `breachUntested`, `breachRebuilt` or `rebuiltTested`**. trading_dash `617c582` is committed and NOT deployed; nothing on the page changes until it is. **The ticker chart overlay is the page's own `/api/chart` fetch, which BARFIX does not repair**, so on a day with an empty daily entry the overlay can still refuse for a gap the channel reading itself no longer has (shares gap 17). **CLOSES nothing in 19**; narrows gap 18's null-`volumeRatio` case by adding the rebuilt-bar `volumeReason` wording, still fixture-only.
    **Update, 2026-12-31:** Amber deployed the Worker change on 2026-12-26. That day's live rows carry `repairedBars`, `dropReasons` and the `barfix*` parameters, all with empty arrays, so a live rebuilt bar is still unseen.
21. **No company name on batch rows, no day change on scan rows** (phase 24). Neither field ships. A watchlist card shows no name and says so on the ticker's hover; a scan card shows a dash. Closing either is a trading_dash change.
22. **No live scan row with a chart or checks has rendered** (phase 24). The 2026-12-31 record held one row (OKTA) and carried neither `series` nor `checks`; it shows *checks after the next scan* and *chart after the next scan*. Verified on fixtures only. The same holds for a live `turn_confirmed` watchlist card and for live ceiling-side cards.
23. **The site header is wider than a phone.** At a 390px viewport it needs 819px, so phones lay the whole page out at 819px and scale it down. It predates phase 21; the Channels board itself fits 390px.
24. **Noticed in phase 24, not changed:** README says Names has 6 columns (it has 7) and lists three session briefs (there are four); `chanStage4Html()` keeps a scan-row branch (`_chanScan`) that nothing reaches now.
25. **Noticed in the date work (phase 24.7), not changed.** The price chart's axis labels use the chart library's own style; only its crosshair date uses ours. *Closed 2027-01-01:* the read-only `/api/daily` is deployed. *Closed 2027-01-01:* the "bars through" rows just after the open; see *Today cards*.
26. **CLOSED 2027-01-01:** live sector percents come from the snapshot.
27. **Seen on fixtures only:** every brief state except a record of today, one from the last session and an empty slot;
    `snapshotStale: true`; a populated generated sector read; and, in the snapshot's `sectors` and `trend`, every state
    but `previous` with both averages below.
28. **A brief written on a day with no session** (the 06:00 one of Jan 1, 2027) replaces the last session's in the Worker.
    From the next day it is not from a session, so the 06:00 card shows only *last written Jan 1*, unless this browser
    kept the last session's.
