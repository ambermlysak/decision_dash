# History — decision_dash

Moved out of `CLAUDE.md` on 2026-12-31, word for word. New phase notes go here. Phrases such as "this file", "above" and "below" in the moved text refer to the old single `CLAUDE.md`.

## Status paragraph at the time of the split

**Status (as of 2026-12-19): phases 0–21 are SHIPPED, phase 22 (the off-watchlist scan, settings from channelParams) shipped 2026-12-19 except its live check**, the last shipped (phase 21,
channels) on 2026-12-17. Phases 0–7 made the dashboard feature-complete against the design
contract (2026-08-19); 8–20 extended it. Live at
<https://ambermlysak.github.io/decision_dash/>. See the build plan below for the
commit of each phase.

## Build plan — phases 0–21 shipped (as of 2026-12-17)

Rows are in phase order; `fix` rows sit where they landed chronologically.

| phase | what | commit |
|---|---|---|
| — | Scaffold: docs, design reference, gitignore | `c0e9895` |
| 0 | **Probe page** — live `/api/market/snapshot` round-trip in a browser; now `probe.html`, the permanent CORS canary | `668ed1a` |
| 1 | **Names** — 6-column table on `/api/watchlist/batch`, attention sort, expanders, one-verdict-store rendering, click-throughs | `e75ea7a` |
| 2 | **Today** static modules — regime line, session brief + timeline, calendar, levels watch, your-movers, sector heat | `f707f82` |
| 3 | **Action queue** — a pure function of the shared store + a PT clock; phase awareness, deadline logic, `?clock=` test override | `37ea389` |
| 4 | **Options** — verdict layer over `/api/long/batch` + `/api/long/:ticker`, lanes A–F, legend modal, deep links | `49bd5fb` |
| 5 | **Ticker page** — hero decision block + 4 evidence groups; base-rate-beside-rate on Record; no AI spend on load | `e4cbac1` |
| 6 | **Radar** — `/api/radar`, read-then-append adoption | `8408918` |
| 7 | **Diversify** — `/api/income/*`, categorized sleeves, no verdicts | `f832412` |
| 8 | **Session-brief stack** — all slots published for the current trading day, stacked with per-slot as-of; per-slot bank against the Worker's whole-payload rewrite | `504d1bb` |
| 9 | **Ticker verdict auto-fetch + refresh button in every branch; two record shapes normalised; WCAG AA ink palette** | `ecc8086` |
| fix | **Names column shift** — phase 7's `trendCell` shadowed phase 1's; renamed to `divTrendCell`. Names lost its Trend `<td>`, spilling 39 spans above the table and shifting every later column left | `b5d7f7b` |
| 10 | **Queue amendments** — HOLDs excluded on verdict grounds, tier-aware cap (1–4 uncapped, tier-5 fills to 6), tier-5 ordered by \|recRank\| with structure as a tiebreak, clickable cut chips expanding through `queueCard()`, expansion state moved into `state` so the 30-second re-render preserves it | `0c37c06` |
| fix | **Client-side verdict normalisers deleted** — `verdictCall()` / `verdictDrivers()` had become identity functions once the Worker normalised the record at the read boundary (trading_dash `254d10e`); every surface now reads `recommendation` / `drivers` directly | `4c48c4d` |
| 11 | **Daily top-3 options ranking** — the `top3` rider stored beside `macro`, the Top plays strip above the Options table (decomposable score, P(BE)\|cov, ¼-Kelly, episodes-to-50%, gap+drift, pool counts, exclusions), one informational queue line, a modal section rendered from `gates`, and `window.DD_BUILD` | `c163265` |
| 12 | **Ticker Earnings block** — `/api/earnings` rendered in four parts (header + facts + model read + provenance) in place of a `JSON.stringify(...).slice(0,240)` fallthrough that was the only branch that ever ran; the payload shape recorded in this file so it is never rediscovered by spending; `#build-tag` wired to `DD_BUILD` | `ea298d0` |
| 13 | **Top-3 serving window** — the Worker now walks back 5 calendar days over 7-day retention, so `top3: null` stopped meaning "no record under today's PT date"; the null copy, the modal's serving-window paragraph and the state comments now state the claim the Worker actually makes, and the stale render was re-checked against fixtures on both clocks | `1ce11b8` |
| 14 | **Print vs tape** — `GET /api/printtape?date=` in the shared sweep (two ET dates, no polling); a `print-tape` card kind above the level cards for every `divergent: true` record inside its pre-open window, demoting to a **Rest** group once the open passes; a *Print vs tape* hero vline under Catalyst rendering all three answers; the scan-failure banner and a day-state clause on the queue footnote | `3a528f1` |
| 15 | **Print-vs-tape schema 2 + the NYSE calendar** — a strict schema gate rendering an off-schema record as a stated fact in its own uncapped **Not read** group; the tape rendered as the PAIR of windows it now is, both readings with their own PT quote times and the verdict's window named in words; `consensusSource` / `consensusBankedTs` on the footer with the quarter-roll caveat on a live pass; `GET /api/calendar/holidays` replacing every weekday walk on the page (phase, deadlines, print-tape dates, the brief's no-session state) with a named weekday fallback; and a carry-over clause on the queue footnote derived from the prior date's own envelope | `e4119b2` |
| fix | **An error long row is never a satisfied cache** — `ensureLongRow` refetches on `row.status === 'error'` as well as on age, mirroring the Worker's own reuse rule; display unchanged | `58d8791` |
| 16 | **Print-vs-tape schema 3 — stages, the release-read revenue source, and an honest banner** — `PT_SCHEMA` 3 with 1 and 2 both on the mismatch path; queue membership moved from `divergent === true` onto `stage`, so a `candidate` (gate 1 fired, revenue half open) cards beside a `divergent` with its own amber chip; the ticker vline renders all FIVE stages by name with the record's own `stageReason`; the revenue line names its source (`release via Claude` / `yahoo`) with that source's as-of and renders a `revenueConflict` as BOTH figures plus the delta in amber rather than picking one; guidance separated into *not asked* (below gate 1) vs *release read pending* (in scope, not landed); and the scan-failure banner reconciled against the records so a day whose passes failed but whose records were written later reads as an info line, not a warning | `9686468` |
| 17 | **The 07:15 post-open read** — `postOpen{}` from `/api/daily` (trading_dash `345f9c3`) as the fourth brief slot, 06:00 → 07:15 → 11:30 → 13:15: schema gate, ptDate×ts cross-check, five `_instr.phase` outcomes rendered from phase AND `complete` (narrative card / dim finding card / `inconsistent`), write time and prices as-of both on the face, baseline notes, `inputs` verbatim in the expander, the key-presence discriminator splitting `not-written` / `field-absent` / `absent-unproven`, and the existing bank; the other three cards unchanged | `200f8cf` |
| 18 | **Fundamentals evidence group + on-demand related symbols** — design contract #1 amended to 5 groups; `groupFundamentals()` between Technicals and Positioning, read from the `/api/quote` payload already held (zero new requests on load): Growth / Profitability / Balance sheet / Cash flow (+ FCF yield, computed here) / Valuation, Yahoo field name and raw on hover, four absence states named apart (module · field · empty `{}` · refused negative P/E) and a published zero rendered as one; the fund (`quoteType` ETF) and price-only-fallback states as single stated lines; a provenance foot naming the verdict's and the quote's as-ofs; and a button that fetches `/api/peers` + 3 `/api/quote` sequentially, cached per session, rendered as "Yahoo recommended symbols (the API's recommendedSymbols), not an industry peer set" (label corrected in phase 19 task 0 — the first version said "co-viewed by Yahoo users", which nothing in the response states) with a cells-per-header assertion in code | the phase-18 commit () |
| 19.0 | **Phase-18 corrections** — `grossMargins` exactly 0 keeps rendering `0.0%` and gains a dim `as published` tag (Yahoo's zero is commonly a placeholder for banks and insurers); the related-symbols label now reads "Yahoo recommended symbols (the API's recommendedSymbols), not an industry peer set" — "co-viewed by Yahoo users" was a claim nothing in the response makes | `git log --grep "Phase 19.0"` |
| 19.1 | **Watchlist add and remove on Names** — `wlMutate()` as the one write path for Radar adopt / add / remove (read at click time, one mutation in flight with the pre-save check under the lock, 60 cap enforced client-side, empty list refused, `count === previousCount + delta` checked); add with symbol shape + `/api/quote` confirmation, an "N of 60" count and an on-face statement that the new row spends one verdict; remove as a two-step in-page confirm in the expander with session undo; expander open state moved from a DOM class into `state.namesOpen` | `git log --grep "Phase 19.1"` |
| 19.2 | **Swing as a main Names column + the Names table invariant** — 7 columns (Ticker · Verdict · Key level · Trend · **Swing** · Earnings · Options) from one `NAMES_HEAD` array that the header, every colspan and the assertion all read; `namesSwingCell()` with three distinct renders (σ + signal · σ + dim `no signal` · dash naming null vs key-absent) and the gate read from the batch ENVELOPE (`swingThreshold` / `swingBars`, which never existed per row); the duplicate expander chip removed, the gate line kept; every Names `<tr>` asserted against the header count on every render via `tableAssertRow()` (generalised from phase 18's `fundAssertRow`), logging `NAMES_ROW_CELL_MISMATCH` | `git log --grep "Phase 19.2"` |
| 19.3 | **Names verdict filters** — chips All · BUY · HOLD · SELL · no record, each with its count, multi-select, All clears; keyed off `rating` (`namesCat()`), so HOLD (recRank 0, a published verdict) and no record (recRank null) never share a chip; applied before grouping, so the attention groups and their order survive and an emptied group is omitted; hidden rows stated on the count line ("showing N of M · filter: … · K hidden"); "requested but not returned" rows show under All and no record only; state in `state.namesFilter`, which survives re-render and re-read and resets on load | `git log --grep "Phase 19.3"` |
| 19.4 | **Names column sorting** — a click on a sortable header flattens the attention groups into one list, a second reverses, "reset to attention order" restores the default; direction shown in text (`▲ asc` / `▼ desc`) as well as the glyph and in words on the count line; keys are the value each cell already shows (`recRank` with 0 between BUY and SELL; `|levelPct|`; **`crossGap`**, null whenever `trendCell()` renders its dash; `swingZ`; `daysToEarnings` upcoming only); nulls last both ways, ties on ticker; Options not sortable (load-state dependent) and says so; combines with the filters; state in `state.namesSort` | `git log --grep "Phase 19.4"` |
| 20 | **Tracked plans and stops** — the Worker's `plan` on the Names cell and expander, queue card, ticker hero and ladder through one renderer; price-through-stop display; two stop events added to queue tier 3; call flags and the old-era note; regenerate carries the plan into the shared store; `?planfix=1` | `git log --grep "Phase 20"` |
| 21.1 | **Channels tab** — design contract #1 amended to five tabs; `#channels` between Names and Options, in `VIEWS`, the shared-sweep routes and the focus re-read; `channelParams` captured off the batch envelope; a header of per-state counts with the batch as-of and a `?` legend holding all methodology (thresholds named from `channelParams`, initial values not scored, the turn test's known weakness, news never checked); six groups in order — Turn confirmed and At a rail as 6-column tables (call + confidence + `confidenceMissing` in order + verdict/conflict line · position bar ±`bandZ` with clamp · tilt/width/touches/ADX · the channel plan · `volChip()` + the best structure by direction) with a five-stage expander, then Breaking, Mid-channel, Not a channel and No reading as lists; the three no-data states kept apart; every full row asserted | `git log --grep "Phase 21.1"` |
| 21.2 | **Names: Swing → Channel** — design contract #10 amended; `namesChannelCell()` renders each state (call + confidence word + z · side waiting · breaking · mid · dim first gate reason · `channelReason`), a conflict as "conflicts with <rating>", and with the key absent the unchanged `namesSwingCell()` output whose tooltip says it is showing Swing; sorts on `swingZ`; filters and the 7-cell invariant unchanged | `git log --grep "Phase 21.2"` |
| 21.3 | **Queue: high-confidence channel turns** — a `turn_confirmed` + `high` row with no tier 1–4 is promoted to tier 4 and ranks last in it; a row already in tiers 1–4 keeps its place and gains the channel line; moderate never enters or alters the queue; one card per ticker; the card states its provenance on its face | `git log --grep "Phase 21.3"` |
| 21.4 | **Ticker page channel** — `tkChannelLine()` in the hero (state, call + confidence word, z, targets, void close, conflict, as-of) and the five stages in Technicals through the tab's renderer; off-watchlist, batch-loading and batch-failed named as their own states | `git log --grep "Phase 21.4"` |
| 21.5 | **Channel overlay on tk-chart** — the Worker's regression line, ±railZ rails and ±bandZ band edges drawn from `mid` / `slopePerBar` / `sigma` anchored at the row's `swingEvalX`, to the next session's bar when the chart holds one; a stated note under the chart naming why nothing is drawn, and the rebuilt-vs-shipped rail delta | `git log --grep "Phase 21.5"` |
| 21.6 | **Position dot colour follows the shipped state** — `chanDotCls()`: BUY turn green, SELL turn red, at a rail amber, breaking a hollow red ring, else cyan; clamping shown by an end cap, not a colour; state in the tooltip; key in the legend | `git log --grep "Phase 21.6"` |
| 21.7 | **Breaking and Mid-channel lines expand** — the five stages through `chanToggle()` / `chanStagesHtml()`, stage 4 led by the breaking block on a break, one null-plan wording (`CHAN_NO_PLAN`) on the tab and the ticker page, stage rows that wrap by container width at phone size | `git log --grep "Phase 21.7"` |
| 21.8 | **Extended in a trend** — `not_channel` + a shipped `swingSignal` as its own unscored Channels group (no call, grade, plan or card), out of Not a channel, with the groups-sum line; z back on every Names not_channel cell; the same wording on the ticker hero; a dashed regression line and ±railZ on the chart | `git log --grep "Phase 21.8"` |
| 21.9 | **Channels uses a wide screen** — `.wrap.chwide` on the Channels view only (cap 2000px); column widths moved to CSS; from 1440px a fixed layout with Ticker / Position / Express fixed and Plan > Channel call > The channel sharing the rest | `git log --grep "Phase 21.9"` |
| 21.10 | **Stage 4 shows what was checked and what is known** — Earnings (the only channel veto: the Worker's entry, or its decision restated from the row's date, session tag and quoteType), News NOT CHECKED, From today's verdict (drivers, summary, as-of — context), Market (the Options macro chip — context); two shared helpers extracted with unchanged output | `git log --grep "Phase 21.10"` |
| 21.11 | **Two new Worker fields rendered** — `channel.droppedNoClose` as one note beside the as-of on every channel surface plus a header count, absent kept apart from empty; the row's `quoteType` split in stage 4 into a value, *instrument type not returned* (null) and *does not publish* (absent) | `git log --grep "Phase 21.11"` |
| 21.12 | **Reward:risk removed** — `plan.rrMid` / `rrFar` / `rrReason` no longer render anywhere (Plan cell, stage 5, legend); stage 5 says the void level is a closing threshold, not a stop price; the legend's "initial values, not scored" sentence removed (Amber, 2026-12-18) | `git log --grep "Phase 21.12"` |
| 22.1 | **Off-watchlist scan on Channels** — `GET /api/channel/scan` once on the Channels view; *Off-watchlist · confirmed turns* under Turn confirmed with its date, scanned-of-universe, cap, turned / dropped / unenriched counts and the universe gates; every state named; 6-column rows through the full-row renderers with a no-verdict line, Options and earnings, the five-stage expander; + watch through `wlAdd()` / `wlMutate()`; feeds nothing else | `git log --grep "Phase 22.1"` |
| 22.2 | **Indicator settings named from `channelParams`** — legend stages 1 and 3 and one stage-3 settings line read `rsiPeriod`, the stochastic mode and lengths, `cciPeriod` and the MACD triple; the legend's CCI had read `bandBars` (20) against a live 14; a missing key prints n/p with its name | `git log --grep "Phase 22.2"` |
| 23.1 | **Rebuilt bars on channel surfaces** — `channel.repairedBars` as one calm note beside the as-of on every surface the dropped note reaches (`.chrep`, grey), its full provenance in stage 5 and on hover; `dropReasons` after the dropped note; a Channels header count and the scan's `repaired` / `repairFailed`; a three-sentence legend paragraph; absent and empty both render nothing | `git log --grep "Phase 23.1"` |
| 23.2 | **The plan's new states** — unknown says *not tested after <checkedThrough>*; `rebuiltTested` adds *<date> tested on hourly bars*; `breachRebuilt` says the extreme came from hourly bars; `breachUntested` names the earlier sessions never tested; provenance on hover; all inside `planCompact`/`planFull`, so every plan surface reads them; no tier, order or count changed | `git log --grep "Phase 23.2"` |
| 24.1 | **The strip** — every gate-passed name and scan row placed between floor and ceiling; `mockup-cards.html` committed | `git log --grep "Phase 24.1"` |
| 24.2 | **Cards** — chart, five level rows, checks meter and Details for names at or near an edge and for off-list turns | `git log --grep "Phase 24.2"` |
| 24.3 | **Three compact tables** — Middle, Stretched in a trend, No channel; the old groups, counts line and footnote removed | `git log --grep "Phase 24.3"` |
| 24.4 | **Two folds** — the backtest beside its base rate, and how it works; the legend modal removed | `git log --grep "Phase 24.4"` |
| 24.5 | **Plain words in the Names Channel column** | `git log --grep "Phase 24.5"` |
| 24.6 | **One date and one set of source tags on Channels** — anything below shows its own only when it differs | `git log --grep "Phase 24.6"` |
| 24.7 | **One date format across the dashboard** — *Dec 31* and *Dec 31, 15:36* in PT, the year only when it is not the current one | `git log --grep "Phase 24.7"` |
| 24.8 | **Dates compared with the latest trading session; weekdays back on decision deadlines** | `git log --grep "Phase 24.8"` |
| fix | **IV rank rendered as a fraction** — `ivRank` ships 0–1; `volChip()`, the ticker hero and the top-3 tooltip printed it raw (`IVR 0.1892`). One helper, `ivRankPts()`, renders all three ×100 (`IVR 19`); display only | `git log --grep "IV rank"` |

Doc-sync commits (no phase row): `557329e` (phase-1 payload facts), `e626a64`
(phase-5 payload facts), `0cfe1fa` (CLAUDE.md / DESIGN.md / README synced to
as-built after phase 7), `c9d5348` (the brief bank is per origin). Repo
bootstrap, also row-less: `0264044` (initial commit), `93ea650` (delete README.md).

## Worker-interface incidents

- **A FRESH `status: 'error'` LONG ROW IS NEVER A SATISFIED CACHE.** `ensureLongRow`
  gated on age alone, so the 40 error rows a failed 07:05 PT crumb sweep banked on
  2026-09-02 could not be healed by expanding the row for the whole 4h freshness
  window; the gate now also refetches on `row.status === 'error'`, mirroring the
  Worker's own reuse rule on `/api/long/:ticker` (trading_dash, same-day fix). The
  row still RENDERS as a finding with its reason while the refetch is in flight —
  this changed the refetch gate and nothing about the display.

- **A hash route that reads the shared store must start the shared sweep.**
  Deep-linking straight to `#ticker/NVDA` rendered a watchlist name as
  off-watchlist, with its levels and session tag missing, because only
  `#today`/`#names`/`#options` triggered `loadShared()`.

- **A NEW TTL ONLY APPLIES TO RECORDS WRITTEN AFTER THE DEPLOY** — `expirationTtl`
  is set at `put()` time. Friday 2026-08-28's record was written under the old 36h
  and expired ~01:15 PT Sunday, so on Monday 2026-08-31 the walk-back had nothing
  in range to find and the live envelope served `top3: null` regardless of whether
  `50bf2e5` was deployed. **The frontend cannot distinguish "walk-back not
  deployed" from "deployed, everything in range aged out"** — both are `null`, and
  the null copy names both. The first live stale render is possible only the
  morning after the first 1:15pm PT run that writes under the 7-day TTL.

## Render-scope facts (2026-08-20)

- **`index.html` is ONE inline `<script>` block (lines 1072–10237 of 10239 as of phase 22.1; the
  only other `<script>` is the lightweight-charts CDN tag at line 10), so every render helper
  shares one global scope and a duplicate `function` name silently replaces the
  earlier one for EVERY caller.** Phase 7 added a second `function trendCell(r)`
  for Diversify beside the phase-1 `function trendCell(s)` that renders the Names
  column. The later declaration won, so Names called the Diversify renderer for
  four commits. **Name cell helpers for their surface** (`divTrendCell`,
  `optionsCell`) and grep for the bare name before adding one.
- **A cell helper that returns a bare `<span>` where the caller concatenates
  `<td>`s does not render in the wrong style — it leaves the table entirely.**
  HTML foster-parenting hoists non-cell content out of a `<table>` and paints it
  *above* the table. The symptom was 39 italic `trend n/a` spans (one per row)
  running together above the Names header. **Every `*Cell()` called from a `<tr>`
  concatenation must return its own `<td>`;** a helper called from a flex row
  returns a `<span>`, and the two are not interchangeable.
- **The visible spill was the harmless half of that bug.** Losing one `<td>`
  left 5 cells under 6 `<th>`, so every column after Key level shifted LEFT:
  earnings dates rendered under the **Trend** header and the options
  `not loaded` state under **Earnings**, while Options sat empty. That is
  honesty rule 1 — one quantity under another's label — and it reads as
  plausible data, which is why it survived four commits unreported. **Assert the
  `<td>` count per row against the `<th>` count** when a table renderer changes;
  `renderNames()` was verified at 6/6 across 39 rows **in a browser, once**
  (`b5d7f7b`, re-checked at 40 rows in `4c48c4d`). **Since phase 19.2 it is an
  invariant in code**: every Names `<tr>` (data rows, expanders, group rows, the
  "requested but not returned" rows) goes through `tableAssertRow()` on every
  render against `NAMES_HEAD.length`, and a mismatch logs
  `NAMES_ROW_CELL_MISMATCH` naming the row. Proven by poisoning
  `namesSwingCell` to return a bare `<span>` — the exact phase-7 shape — which
  logged on all 39 rows. Other tables are listed in *Specified, never built*.
  Phase 20 was specified as a "six-cell" assertion; the table has 7 columns, so the
  existing one was kept and re-proven: 33 rows at 7 cells, 33 logged when poisoned.

- **A SORT KEY IS THE VALUE THE CELL SHOWS, AND ITS NULL IS THE CELL'S DASH**
  (phase 19.4). Each Names sort key is read through the same condition the
  cell renders through. Trend sorts on `crossGap`, and only when `trendCell()`
  would print it (`crossSpread` / `crossFast` / `crossSlow` all present); a row
  showing "—" is null. Earnings sorts on `daysToEarnings ≥ 0` only, so a stale
  past date sorts with the nulls, as the attention grouping excludes it. Nulls
  are last in BOTH directions and never coerced to 0, and `recRank` 0 (a HOLD)
  sorts between BUY and SELL, not with the no-record nulls. **Options is not
  sortable**: its chip depends on which long rows are loaded, and order must
  never depend on a load state (the phase-10 tier-5 rule, again).
- **A FIELD THE FRONTEND READS PER ROW CAN LIVE ON THE ENVELOPE** (phase 19).
  The expander's Swing line read `s.swingBars` for three phases and rendered
  "over n/p bars" on every name, because `swingThreshold` and `swingBars` ride on
  the `/api/watchlist/batch` ENVELOPE (`worker.js` ~14675), not on each row. It
  read as an honest absence and was a wrong one. They are captured into
  `state.swingThreshold` / `state.swingBars` with `'key' in d`, so an older
  Worker without them still renders "not published".
- **Names row-expander state lives in `state.namesOpen`, not on the DOM** (phase
  19). `toggleRow(tr)` toggled a `.hide` class, and `renderNames()` rebuilds the
  table on every `paintAll()` (a focus re-read, the long batch landing, any
  watchlist write), so an open row closed on any of them, and a remove confirm
  inside it would vanish mid-confirm. `toggleRow` is deleted; rows call
  `toggleNameRow(sym)`. Same rule as the queue's expansion state.
- **A badge hand-written in markup is a badge free to lie** (phase 12).
  `#build-tag` in the nav read `verdict-p11-1` and **nothing in the page ever
  wrote to it** — the visible build stamp and `window.DD_BUILD` were two
  independent strings, and the visible one is exactly what a "is the browser
  running the bundle I just pushed?" check reads. It is now rendered from
  `DD_BUILD`, same as every other badge here: from the source of truth, never
  typed beside it.
- **COPY THAT DESCRIBES THE WORKER'S READ PATH IS A CLAIM ABOUT THE WORKER, AND
  IT EXPIRES WHEN THE WORKER CHANGES** (2026-08-31). The top-3 null state read
  "KV holds no `top3:` record for the current PT date … the key is date-scoped,
  so this is also the expected reading outside a trading day" — three sentences
  of provenance, all correct when written, all false the moment `readTop3()`
  learned to walk back. Nothing broke and no test failed: a state string is not
  a number and no assertion covers it. **When a Worker fact recorded in this
  file changes, grep the rendered copy for the old fact in the same task** —
  `date-scoped`, `for the current PT date` and `has not run yet today` were the
  three phrases, all in one branch. The strings that explain an absence are
  exactly the strings nothing exercises.
- **A SEVERITY DECIDED BEFORE THE EVIDENCE IS READ IS A CLAIM THE SCREEN BESIDE
  IT REFUTES** (phase 16). `printTapeDayState()` tested `scanOk === false` and
  returned `scan-failed` **before** it looked at `records`, so a date whose
  morning passes failed and whose records were written later by the carry-over
  rendered an amber *"no print-vs-tape records exist for 2026-09-02"* directly
  above the two records it then painted. Both halves were individually true
  statements about a pass; together they were a contradiction, and the amber said
  the one that was wrong about the DAY. **A warning is a claim about an outcome,
  so it has to be computed from the outcome** — reconcile the failure against
  what exists before you pick the severity, and keep the failure itself either
  way. Nothing in a string test would catch this: both strings are strings the
  page is supposed to be able to produce. Caught by rendering the real
  `printtapeday:2026-09-02` shape and reading the painted banner beside the
  painted cards.

- **A FIELD READ OFF THE WRONG OBJECT RENDERS AS A CLAIM ABOUT THE WORKER**
  (phase 15). `consensusSource` and `consensusBankedTs` are RECORD-level, beside
  `schema`/`ticker`/`pass`; the renderer was handed `rec.print` and so read
  `undefined` on every card — printing *"consensus provenance not published by
  this Worker"* on three records that publish it. **A missing-field branch whose
  copy asserts something about the SOURCE is the dangerous kind**: it does not
  look like a bug, it looks like a finding, and it is the exact inverse of
  honesty rule 7. Nothing in a string test would have caught it either, because
  the string it produced is a string the page is supposed to be able to produce.
  Caught by reading the painted `.qsrc` against a fixture whose value was known.
  **Check the field's home in the Worker's own return literal before writing the
  branch that explains its absence.**
- **The string tests cannot see the DOM, and one of these bugs only exists
  there** (phase 12). The earnings block passed 53 string assertions with a
  revenue row ordered `4Q2025 · 3Q2025 · 1Q2026` — wrong, and contradicting the
  model's own chronological prose three inches above it. Nothing in a
  substring test could catch that; reading the **painted** `innerText` did.
  Verification for a render change ends in a real HTML parser (headless Chrome
  over CDP works with no install: `chrome --headless=new
  --remote-debugging-port=9222`), where `<td>`-per-row against `<th>`, orphaned
  cells, foster-parenting, computed opacity and `scrollWidth` overflow are all
  answerable and none of them are answerable from a string.

- **A `*/15` INSIDE A BLOCK COMMENT CLOSES IT** (phase 17). Writing the Worker's
  cron expression into a `/* … */` comment ended the comment at `*/` and broke the
  whole script block — every surface on the page, not just the brief. Spell cron
  expressions out in prose inside comments, and syntax-check the extracted
  `<script>` (`node --check`) before loading the page.

## Verification runs

  - **Live-tested 2026-11-27 against the shared list, twice:** 40 → add KO → 41
    (the POST carried all 40 prior names + KO) → remove KO → 40 (all 40, none
    extra), the server list set-equal and order-equal to the recorded one
    afterwards. The KO batch pull was served by a fixture, so no verdict was
    generated.

- **Verified on the fixture** (`p23/rows23.mjs`, labelled FIXTURE): with every new key stripped
  the page is identical to `2f5a3d1` on 288 of 288 compared items (40 rows × row / expander /
  Names cell / hero / plan full / plan compact / rung, 4 scan rows, header, scan header, queue,
  Names); with the keys present only the 8 rows carrying a non-empty field, 2 scan rows, the
  two headers and the queue's channel lines differ; counts, groups and the 8 queue cards are
  identical present and stripped.

## Known gaps: closed

Gap numbers are the permanent ones; open gaps are in `docs/reference.md`.

1. **~~No NYSE holiday calendar client-side~~ — CLOSED 2026-09-01 (phase 15,
   `e4119b2`).**
   It was a weekday rule only and Thanksgiving 2026-11-26 measured `intraday`.
   `GET /api/calendar/holidays` now publishes the Worker's own table and every
   trading-day walk on this page reads it; 2026-11-26 measures `post-close`, and
   the walk agrees with the Worker's on 8 dates checked. **What remains is not
   the gap but its fallback:** when the fetch fails, or past the table's runway
   (`through` = `2027-12-31`, beyond which every weekday reads as open), the
   weekday rule answers — rendered in amber on the phase line, named verbatim in
   the queue footnote, and reported as `source: 'weekday'` / `'calendar-stale'` by
   `tradingDayStatusIso()`. **Early closes are still modelled nowhere**: the
   endpoint returns `earlyCloses: null` WITH its reason, so the 1:00pm ET closes
   after Thanksgiving and on Christmas Eve read as full sessions on this page
   exactly as they do in the Worker's crons.

2. **~~Post-DST AMC prints classify `unknown`~~ — CLOSED Worker-side by
   trading_dash `b1c3a9e` (2026-08-18); this entry was not updated until
   2026-11-27.** The gap as written: Yahoo encodes after-close prints at a fixed
   `20:00Z`, which is 16:00 ET under EDT but 15:00 ET under EST — mid-session, so
   the wall-clock ≥16:00 cut read them `unknown` (10 of 28 AMC names in the
   Worker's measurement). `earningsTimingFrom()` now decodes the two fixed UTC
   anchors FIRST, by exact equality (`12:30:00Z` → `bmo`, `20:00:00Z` → `amc`),
   and keeps the ET wall-clock windows only as the fallback for a non-anchor
   time. **Residual, stated by the Worker:** an anchor is a convention, not an
   observation, so a genuine report at exactly 20:00:00Z that really was
   mid-session would read AMC. Design contract #4 now names the anchors too.
   Nothing on this page changed — the session arrives
   pre-classified. Not re-measured from this repo under EST.

16. **~~trading_dash's CLAUDE.md said the stretch block is null~~ — CLOSED 2026-12-18** (trading_dash `81bd8fc`): its doc now says the block is an object whose fields are all null, which is what its code ships. This page still tests both shapes.

26. **~~No live sector percents~~ — CLOSED 2027-01-01 (phase 26).** The snapshot carries `sectors`, and the tiles read it.

## Phase 24 — the Channels card board (2026-12-31)

Amber asked for the tab to read in plain words with far less text: the old one was a table plus five
lists, with a counts line, captions, a footnote and a long legend. The board follows
`mockup-cards.html` (made-up numbers, layout only).

**Decisions reversed or amended by Amber on 2026-12-31:**

| earlier rule | date | now |
|---|---|---|
| reward:risk is not rendered | 2026-12-18 | on the cards, one decimal, for now |
| no base rates on the tab | phase 21 | the backtest shows in a collapsed section, beside its base rate |
| no tab-level chart, none in the expander | phase 21 | a 30-session chart on every card and in every expander |
| an as-of on everything | phase 21 | one per section, the rest in Details; amended again that day to once per tab (24.6, below) |
| legends live in a `?` modal (contract 8) | 2026-08-18 | on Channels, two collapsed sections below the data |

**Checks that day.** Fixtures: 40 batch rows and 7 scan rows. Live data: 32 rows and 1 scan row, spend blocked.
- Printed levels and check counts against shipped fields: 97 compared on fixtures and 34 on a saved live
  batch, 0 different.
- Drawn right-edge floor, middle and ceiling against `rails` and `mid`: worst 0.006 over 32 fixture
  charts and 0.018 over 18 live ones, inside the two-cent limit.
- Cold Channels load: the same 9 requests before and after; opening Details or a row adds none; no
  `/api/ai/*` or `/api/earnings*` request.
- Queue cards, Names cells other than Channel, and the ticker page's channel blocks: unchanged.
- Visible words with everything collapsed: 786 before and 481 after on live data; 2,196 and 1,018 on fixtures.

### Follow-up the same day: dates and source tags (24.6, 24.7)

Amber asked for the date to appear once per tab, one date format everywhere, and no source tags per stock.
It amends "one as-of per section" from earlier that day. Detail: docs/reference.md, *Dates and source tags*.

**Changed along with the format:** option expiries in 2027 carry the year; deadlines lost their weekday; the
site clock reads PT instead of the browser's zone; analyst and news dates are PT days instead of UTC ones;
raw `printtape:` keys moved to the hover.

**Checks, on responses saved that day, spend blocked:**
- Dates / times / tags visible on Channels, live rows: collapsed 11/3/3 before and 8/1/4 after; a card's
  Details open 14/4/7 and 8/1/4; a Middle or No-channel row open 13/4/7 and 8/1/4. The 8 are 7 earnings
  dates and the page date; the 4 tags are one set.
- Planted differences all showed: bars through Dec 30, a stretch read Dec 30, a rebuilt bar, another source,
  a scan from Dec 30, and dates in 2025 with their year. Of 32 matching live rows, none showed an As of row.
- ISO dates in visible text with everything expanded: 0 on every tab, on two data sets and with `?planfix=1`.
  A date planted in every Worker sentence found the remaining sites; only names and headlines keep it.
- With dates masked, every row and card of Today, Names, Options, Diversify and NVDA's page read the same
  before and after. 12 column sorts, queue cards, Options order, Channels counts and request lists matched.
- No `/api/ai/*` or `/api/earnings*` request was sent.

### Two display fixes (24.8, 2026-12-31)

24.7 compared every reading with the day the page was fetched, so *bars through* would have shown on every
stock on weekends, holidays and before the open. It now compares with the latest session that has opened, and
the scan with the last one due. Deadlines got their weekday back.

**Checks, on that day's saved responses, spend blocked.** Details panels showing *bars through*, of 33:

| clock (PT) | expected session | scan due | showing |
|---|---|---|---|
| Sat Jan 2, 10:00 | Dec 31 | Dec 31 | 0 |
| Fri Jan 1, 10:00 (holiday) | Dec 31 | Dec 31 | 0 |
| Mon Jan 4, 05:30 | Dec 31 | Dec 31 | 0 |
| Thu Dec 31, 10:00 | Dec 31 | Dec 30 | 0, with the scan dated Dec 30 |
| Thu Dec 31, 14:30 | Dec 31 | Dec 31 | 0 |
| Mon Jan 4, 10:00 (control) | Jan 4 | Dec 31 | 32, every watchlist row |

- At Dec 31, 10:00 the scan as saved, written at 14:00 that day, is from the future, and its one row showed.
- With the calendar failing on Jan 1 the weekday rule expects Jan 1: 32 rows showed, under *holidays not modelled*.
- Planted differences still showed: older bars, an earlier stretch read, an older scan, a rebuilt bar, another tag.
- Deadlines: APLD *Thu Jan 7, 13:00 PT*; TSM *Wed Jan 13, 13:00 PT*.
- Queue cards, sorts, group counts and request lists were the same as in 24.7.

## Phase 25 — Today as cards (2026-12-31 to 2027-01-01)

Amber asked for Today to read like the Channels board: levels first, reasoning behind a click, no explanatory text
beside headers. Layout from `mockup-today.html` (made-up numbers). `buildQueue()` was not touched.

**Decisions (Amber, 2026-12-31):** briefs move to the top, four across, and the timeline goes; the queue becomes cards;
sector chips become a heatmap; one date and one set of source tags per tab. **2027-01-01:** the saved sector percents
were found to be normally the previous session's, and Amber chose a dated heatmap over waiting for a Worker change.

**Checks, on saved responses, spend blocked:**
- Queue cards (ticker, kind, tier, order, state chip), cut chips and the top-3 line: the same before and after at six
  clocks (Dec 31 05:45, 10:00, 14:30; Jan 7 10:00; Jan 13 14:30; Jan 14 10:00). `buildQueue()` is byte-identical.
- Near a level 3, movers 1, Radar 5, calendar 5: the same. Diversify events 6: three ex-dividends were already in the
  calendar five, so 3 rows were added.
- Visible words with everything collapsed: 1,058 before and 421 after on a cold load without a print tape or sector record;
  2,009 and 1,166 with print-tape and sector fixtures. Visible ISO dates 0.
- Cold load: the same 15 requests before and after, none to `/api/ai/*` or `/api/earnings*`, none with `refresh=1`.
- 17 brief fixtures: no card rendered empty.

**Found while building:** a heat strength of 65% put full green at 3.61:1; the first fixture missed it because its
largest move was red. Removing an old stylesheet comment left a stray `*/` that disabled the rule after it.

## Phase 26 — live sectors, SPY and QQQ, last-session briefs, cards from rows (2027-01-01)

The follow-up to phase 25, after trading_dash added `sectors` and `trend` to the snapshot. Both were seen in a live
response that day. `buildQueue()` was not touched.

**Decisions (Amber, 2027-01-01):** SPY and QQQ against their averages on the market line; futures back before the open; an
empty brief slot shows the last session's, dated, which reverses phase 8's "another day's record is never a card"; table
rows open the stock's card; sector tiles show the snapshot's moves, which closes gap 26.

**Checks, spend blocked:**
- Queue cards, chips, cut names, top-3 line and table counts: the same before and after at six clocks.
- Row cards: AMZN, APLD and a print-tape CRWV were identical in markup to their Act on cards, apart from which *Why* is
  open; HD and CRWV outside the queue matched their batch rows. No count moved and no request was added.
- Briefs: seven arrangements on a trading day, a holiday, a Saturday and a Monday. Every dated card had its label, and
  `?clock=` wrote nothing.
- Tiles: 77 compared with the snapshot per clock, 0 different; worst contrast 5.15:1.
- Cold load: the same 15 requests. Visible ISO dates 0.

**Found while building:** the first version of the two-day brief store kept only today and the last session. Before the
calendar loads, Jan 1 counts as a session, so a write then would have dropped Dec 31. It now keeps four dates.

## Specified, never built

Recorded 2026-11-27. Each was confirmed absent on that date: no commit in
`git log` and no code in `index.html` (grep for the named identifier, and a read
of the relevant renderer). **The specification dates are as given in the
2026-11-27 review; the specs themselves are not recorded anywhere in this repo,
so the dates could not be checked here.** None of these is a gap in a built
surface — they are things that were asked for and not started.

| specified | item | confirmed absent |
|---|---|---|
| 2026-11-05 | **Header re-read button** (`rereadAll`) — one control that re-runs the shared sweep | `rereadAll` / `reread`: 0 hits in `index.html`; no commit |
| 2026-08-25 | **Street ratings graphic** | `groupStreet()` renders the distribution as a text line (`N strong buy · N buy · …`), no graphic |
| 2026-08-25 | **Chart-pattern reinstatement, with no confidence number** | patterns remain behind the old-terminal escape hatch (design contract #7) |
| 2026-08-20 | **Table render invariant** — assert cells-per-row equals the header count in code | **PARTLY built.** Asserted in code on every render for the related-symbols table (phase 18) and **every Names row** (phase 19.2: `tableAssertRow()` over `tableCellsOf()`, logging `NAMES_ROW_CELL_MISMATCH`). **Options, the Top-3 decomposition, the Earnings history and the Diversify tables still do NOT** |

*Shipped and removed from this table in phase 19: Swing as a main Names
column (19.2), Names filter-by-verdict chips (19.3), Names column sorting
(19.4). **Still unbuilt as of phase 19: the header re-read button
(`rereadAll`)** — phase 19 did not touch it.*

**The one-time global-scope collision audit was never done as a task.** No
commit or doc entry records one; the only collision check on record is the
`trendCell` fix itself (`b5d7f7b`). A quick read-only check on 2026-11-27 (for
this doc round, not the audit): 213 column-0 `function` declarations in the
inline script, **0 duplicate names**, and 0 duplicate column-0 `const`/`let`/`var`
names. That covers top-level declarations only — not nested helpers, not names
assigned onto `window`, and not a shadowing that lives inside one function.
