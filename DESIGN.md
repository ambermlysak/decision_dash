# Dashboard Simplification Review — decision-first reconstruction

Reviewed live: dashboard.html (all 6 tabs) and index.html (NVDA), 2026-08-18, plus CLAUDE.md / ARCHITECTURE.md.
Scope per your answers: both pages, aggressive cuts, time-of-day aware, interactive mockup (separate file — nothing existing touched).

---

> ## BUILT — status as of 2026-12-17
>
> **This document is the design rationale and the cut list. It is NOT the
> as-built spec.** Everything below was the argument for the rebuild; the
> dashboard now exists and won some arguments back. `CLAUDE.md` holds the
> as-built design contract and the known-gaps list — read that for what the app
> does, and this for why.
>
> Phases 0–24 shipped, live at <https://ambermlysak.github.io/decision_dash/>.
> Phases 0–7 (to 2026-08-19) built what this document argued for; 8–20 (to
> 2026-12-17) extended it. The build plan in `docs/history.md` lists every commit.
> Five tabs — **Today · Names · Channels · Options · Diversify** — plus the per-ticker page.
>
> **Where as-built diverges from this document:**
>
> | here | as-built | why |
> |---|---|---|
> | tab 3 is "Income" (§Round 2 #3) | **Diversify** — categorized sleeves: `income` \| `cyclical` \| `value` \| `defensive`, category user-assigned per entry and never inferred | income-only was too narrow for what the sleeve is actually for |
> | the sleeve uses "the same verdict format" (§Round 2 #3) | **no verdicts at all in v1** — no rating, no call, no badge | no AI touches that path, so there is nothing to render a verdict from |
> | tax character flagged qualified vs ordinary (§Round 2 #3) | **not shipped**, with the reason on screen | not derivable — no Yahoo module carries it and it depends on the issuer's 1099-DIV allocation and the holder's holding period |
> | Radar universe = S&P 500 + Nasdaq 100 (§Round 2 #2) | Yahoo screeners (`day_gainers`, `most_actives`) + banked sector picks, ranked by rvol | same gates, different population — what `/api/radar` could actually source |
> | `mockup.html`'s queue chip `TRIGGERED 10:42` | `AT/THROUGH LEVEL` · `APPROACHING` · `INTACT`, each with an as-of | one 15-min-delayed snapshot is not an intraday tape; a trigger *time* is unknowable and would be fiction |
> | BMO/AMC from `earningsTimestamp` (§Round 2 #1) | from `calendarEvents.earnings.earningsDate`, shipped as `earningsTs`/`earningsSession`/`earningsIsEstimate` | `earningsTimestamp` is on an endpoint the batch does not fetch; `calendarEvents` was already in hand at zero added cost |
> | the action queue is "≤6 cards" flat, a HOLD may fill a slot (§1 Today) | **tier-aware cap**: tiers 1–4 (clock- and level-driven) uncapped, tier-5 conviction fills top up to 6; HOLDs never card on verdict grounds; tier 5 ordered by \|recRank\| with a loaded structure as tiebreak only — phase 10 (amended inline in §1) | a deadline is a fact of the calendar and must not lose a slot to a ranking; and queue membership had become a function of which Options rows were loaded |
> | nothing ranks option expressions across names (§3 Options) | a **daily top-3 ranking** banked by the Worker at 1:15pm PT, rendered as a Top plays strip above the Options table with a decomposable score, plus one informational queue line that takes no slot — phases 11, 13 (AS BUILT note in §3) | the Worker began publishing one; served for days after under its own as-of, so it is usually the previous session's |
> | no earnings-reaction card (§1 Today) | a **`print-tape` card kind** — an EPS beat the tape sold, from banked `/api/printtape` records; `candidate` and `divergent` stages card, demoting at the open — phases 14–16 (AS BUILT note in §1) | the one card kind not assembled client-side: the Worker measures print vs tape and the page renders its verdict |
> | the earnings-analysis panel stays button-triggered (§4 Ticker) | button-only still, now a four-part **Earnings block** (header · facts · model read · provenance) — phase 12 (AS BUILT note in §4) | the old renderer fell through to 240 characters of raw JSON on every response |
> | the queue's session phase and deadlines walk weekdays (implicit) | the **NYSE holiday calendar** from `GET /api/calendar/holidays`, with the weekday rule as a named, on-screen fallback — phase 15 (AS BUILT note in §Implementation reality check) | a weekday walk reads a market holiday as a trading day |
> | session brief: 6:00 → 11:30 → 1:15, "ONE narrative card that updates" (§1 Today) | a **four-slot stack** — 06:00 → 07:15 post-open read → 11:30 → 13:15 — each slot its own card and as-of — phases 8, 17 (revised inline in §1) | each slot is the day's next reading of the plan, not a replacement for it; the 6:00 brief is written before the open |
> | 4 collapsed evidence groups on the ticker page (§4) | **5** — Technicals / **Fundamentals** / Positioning / Street & story / Record; Fundamentals reads the `/api/quote` payload already held, scores nothing, and offers an on-demand Yahoo related-symbols table — phase 18 (AS BUILT note in §4) | the verdict is generated from fundamentals the page could not show; amended by Amber 2026-11-27 |
> | Names: 14 columns → 6, Swing σ in the expander (§2, cut list) | **7** — Swing between Trend and Earnings — phase 19 (AS BUILT note in §2) | Swing is a Worker-decided signal, an action rather than context; amended by Amber 2026-11-27 |
> | Names: one fixed attention sort, no filters (§2) | **verdict filter chips** with counts, applied inside the attention groups, hidden rows counted — phase 19.3 (AS BUILT note in §2) | amended by Amber 2026-11-27 |
> | Names default sort: attention, the only order (§2) | attention stays the default; **column sorting** on six of seven columns (not Options), nulls last both ways — phase 19.4 (AS BUILT note in §2) | amended by Amber 2026-11-27 |
> | one verdict record per ticker per day is the whole story (contract #3) | the record still stands, and a **plan persists across days beside it**: the Worker computes the stop, it only tightens, and once hit it stays hit. Rating and plan are never derived from each other, so a stopped plan beside a BUY is a valid pair — phase 20 | NVDA's "stop" was wording in the model's call and moved from 124 to 118 overnight, so nothing could ever be stopped out |
> | queue tier 3 is "at/through level", and a HOLD never cards on it (§1 Today) | tier 3 is **at/through level or stop**: an open plan with the price through its stop, or a stop-out from the current or previous trading day, cards whatever the rating — phase 20 | same NVDA incident: a stop being hit is a fact, like an earnings deadline, and must not depend on that day's rating |
> | four tabs (contract #1) | **five** — **Channels** between Names and Options renders the Worker's channel detector — phase 21 (AS BUILT note after §2) | the Worker began shipping a range reading with a gate that can say "not a channel"; amended by Amber 2026-12-17 |
> | Names column 5 is Swing (phase 19, §2) | **Channel** — the detector's state, call and confidence word over the same z; Swing output when the Worker does not publish channel — phase 21 (AS BUILT note in §2) | one column, one line: channel.z IS swingZ; amended by Amber 2026-12-17 |
> | channels on the watchlist only (§2b) | an **off-watchlist · confirmed turns** section on Channels from the Worker's daily scan, rows with no verdict, never in the queue or Names — phase 22 (AS BUILT note in §2b) | the Worker began scanning a size-and-liquidity universe once a day |
> | Channels is a table with lists, a `?` legend, no chart and no reward to risk (§2b) | a **card board** in plain words: strip, cards with a 30-session chart and reward to risk, three compact tables, two collapsed sections — phase 24 (AS BUILT note in §2b) | too many words for a glance; amended by Amber 2026-12-31 |
> | Today opens with one regime line, queue rows, a brief stack and sector chips (§1) | **cards**: chips, four brief cards, levels on the face with *Why* behind a click, three small tables, Radar cards, a dated sector heatmap, one fold — phase 25 (AS BUILT note in §1) | too many words for a glance; amended by Amber 2026-12-31 |
> | the queue's verdict-driven cards are level cards and capped fills (§1) | a **high-confidence channel turn** with no tier 1–4 is promoted to tier 4, ranked last in it, so it always cards — phase 21 | a confirmed turn at a rail with every grade condition met is an action with a level; amended by Amber 2026-12-17 |
>
> `mockup.html` remains the historical visual reference. Where it disagrees with
> the running app, the app is right and the table above says why.

---

## Diagnosis — what slows decisions today

1. **The decision is spread across six tabs.** A single trade idea on AMD lives in four places: the verdict in Watchlist, the option expression in Long, the sector context in Sectors, the catalyst in Market. You are the join. Nothing on the platform ever says "here are the 3 things worth acting on right now."

2. **Density without hierarchy.** A Watchlist row carries ~25 data points across 3 lines and 14 columns; an expanded Long row shows ~19 columns per candidate plus an 8-metric sub-line, times 6 lanes. Everything renders at equal visual weight, so the screen answers every question except "so what do I do."

3. **Methodology prose on screen.** The Long tab shows ~250 words of legend *above the first data row*. Sectors is ~1,100 words of narrative for 11 sectors. These are reference material rendered as if they were signal. Reading is not deciding.

4. **Surfaces that serve no decision you actually make.** Live today: the momentum scanner's top names were $2–$12 small caps (PFSA +181%, AIXC +245% at 478× volume) — names you'd never trade; Market Movers ≥10% is the same population; the IPO calendar was SPACs; post-market movers was empty; Midday is a blank tab most of the day. That's roughly a third of the platform's surface area.

5. **Four unreconciled Claude verdict streams.** Watchlist recommendation, per-ticker AI rating, sector opportunity/avoid (22 picks), and Market-tab watchlist signals all issue verdicts independently. Same model, four surfaces, no single queue.

6. **The highest-value screen defaults to empty.** Long opens with "not loaded" on 32 of 33 rows and offers a 96-second Load-all. The screen that expresses your primary strategy (buying options on conviction) is the one that can't say anything on open.

## The reconstruction — 3 tabs + a rebuilt ticker page

**Principle: verdict first, one line, with the trigger level and the invalidation level. Evidence on demand. A number earns pixels only if it can change an action.**

### 1. TODAY (replaces Market + Midday + Sectors + Scanner)

Time-aware — same surface, reordered by session phase:

- **Regime line** (one line, always on top): stance chip (MIXED etc.), VIX + term direction, 10Y, SPY trend, days to next FOMC/CPI. This compresses the current stance card + macro chip + half the index strip.
- **Action queue** (the centerpiece, tiers 1–4 uncapped, ≤6 cards total): ranked list assembled from the existing verdict streams. Each card = ticker · action verb · trigger level · structure to use · invalidation · why (one clause) · source + as-of. Morning = the plan; intraday = triggered / approaching / invalidated; post-close = what resolved + tomorrow's queue. **Amended 2026-08-20 — this originally read "≤6 cards" flat, with a HOLD permitted to fill a slot. Two things were wrong with that. (a) The cap was tier-blind, so an arithmetic limit could evict a real earnings deadline in favour of a conviction fill — a deadline is a fact of the clock and must not lose a slot to a ranking. Tiers 1–4 (deadline-today · reaction-day · at/through level · within 3%) therefore render uncapped; tier-5 conviction fills only top the queue up to 6 total, and when tiers 1–4 already number ≥6, zero fills render. (b) HOLDs are no longer queue candidates on verdict grounds. A HOLD is a verdict, not an action, and the queue is a list of actions. The trigger was measured on 2026-08-20: AAPL (HOLD, recRank 0) held the sixth card while NVDA (BUY, 73), MU (74) and TSM (72) sat in the cut list — AAPL won because it was the only name with a loaded Options row, so queue membership was decided by a cache state rather than by a verdict. Tiers 1–2 are clock-driven rather than verdict-driven and still card a HOLD-rated name that reports earnings; tiers 3–5 exclude HOLDs outright. An empty queue on a quiet day is now honest information and renders as a stated finding, not a gap to pad.**
  > **AS BUILT — Today as cards, phase 25 (Amber, 2026-12-31).** Session briefs come
  > first, then *Act on*. Which cards exist and their order did not change; only how
  > they are drawn. The face keeps what an action needs (level, stop, structure,
  > deadline) and everything that explains it opens under *Why*. The sector heatmap
  > uses saved percents, so it always names the session they belong to.
  >
  > **Phase 26 (Amber, 2027-01-01):** the sector tiles now show live moves from the
  > snapshot, the market line compares SPY and QQQ with their averages, an empty brief
  > slot shows the last session's under its date, and a table row opens its card.
  >
  > **AS BUILT — the `print-tape` card, phase 14, and it is the one card kind
  > this document did not anticipate.** The Worker now banks an
  > earnings-divergence record per watchlist name per report day
  > (`printtape:{TICKER}:{ET-DATE}`, four crons around the two print windows) and
  > publishes it at `GET /api/printtape?date=`. It fires on exactly ONE
  > direction — EPS beat AND revenue beat AND the tape sold it by ≥3% — which is
  > the narrowest thing on the platform and the reason it earns a card: it is a
  > *disagreement between two sources about the same event*, which is precisely
  > what the queue is for.
  >
  > Three decisions here are worth keeping. **First, the card never says buy
  > now.** Options do not trade extended hours, so the action window is the next
  > REGULAR OPEN (06:30 PT) and the chip reads *prep for open*; once that open
  > passes the card demotes to a **Rest** group reading *open passed — reaction
  > in progress* and drops at that session's close. A card that said "buy" against
  > a post-market price would be recommending a trade that cannot be placed.
  > **Second, `divergent` is three-valued and the third value is a refusal.** An
  > unknown session or an unpublished actual means the question could not be
  > asked, and `false` would claim it was; only `true` cards, while `false` and
  > `null` render on the ticker page with the Worker's own reason. **Third,
  > guidance is the anti-narrative check.** A beat the tape sold with a stated
  > guidance CUT is not an opportunity, it is a correctly-priced guide — so the
  > chip turns amber and reads *explained — guidance*, and a `not-found` says
  > *"no guidance found in <source> — divergence unexplained"* rather than the
  > word this feature would otherwise be tempted into. The source is named every
  > time because it is the earnings NEWS WINDOW, not the release: no 8-K feed is
  > wired to this Worker, and that limit belongs on the card's face.
  >
  > Two absences are deliberate and stated on screen. There is **no volume
  > line** — Yahoo publishes no extended-hours volume field and the one feed that
  > resembles it cannot be separated from the closing auction, so the refusal and
  > its measurement render in the provenance footer instead of a fabricated
  > number. And the **base rate is `not-measured`** with confidence *Low*: scoring
  > a beat-and-fade needs a logged history of these records resolving forward and
  > the feature only runs forward from its first deploy, so there is no rate to
  > put beside the finding and none is invented.
  >
  > **AMENDED 2026-09-01 — schema 2, and the schema is now a gate.** The Worker
  > bumped `PRINTTAPE_SCHEMA` to 2 and moved the tape's numbers: `tape` is a PAIR
  > of windows, `pre` and `post`, each independently a reading or a refusal, with
  > `usedWindow` naming the one the verdict read. An AMC print is traded twice in
  > extended hours — that evening's post-market and the next morning's pre-market
  > — and the second is the one that matters, because Yahoo needs overnight to
  > publish the actual the print half is compared against. **Both readings render
  > when both exist**, in the order they happened, each with its own quote time in
  > PT, and the used one is named in words (*"verdict on pre"*) rather than only
  > styled. Nothing is hoisted: the card reads `tape[w]` and never a copy, for the
  > same reason the record carries no top-level `changePct` — a duplicated number
  > beside the window it came from is a second field that can disagree with the
  > first.
  >
  > That move is exactly why **a record at another schema now renders as a stated
  > fact and never as numbers.** A schema-1 record read by a schema-2 reader finds
  > `tape.pre`/`tape.post` absent and would render a real 14% reaction as *"tape
  > n/p"* — a misread, not a gap. So the gate comes before any field is read, the
  > card says *"record schema N — this page reads schema 2"* with the record's own
  > ts, and it sits in its own **Not read** group outside the cap: whether it
  > would have been actionable is precisely what cannot be said, so it must not
  > cost a real card its slot. Dropping it was the wrong answer for the same
  > reason `did-not-run` and `none-reported` are kept apart.
  >
  > The record also gained **`consensusSource`** (`pre-banked` | `live-pass`) and
  > **`consensusBankedTs`**, and the footer asks both questions. A `live-pass`
  > record carries a caveat that is not decoration: Yahoo's `earningsTrend.0q`
  > rolls forward once the actual is ingested — measured by the Worker at 48
  > minutes on MDB — and the reported quarter's revenue consensus survives that
  > roll in no module at all, so **a refusal on a live-pass record may be the roll
  > rather than a number Yahoo never published.** Those are different facts about
  > the same blank.
  >
  > **AMENDED 2026-09-03 — schema 3, and the verdict became a STAGE.** The
  > original design said this card fires on one direction: EPS beat AND revenue
  > beat AND the tape sold it by ≥3%. That is still the test. What changed is
  > that the Worker stopped asking it as ONE five-input question, and the reason
  > is a measurement rather than a preference: **Yahoo does not publish a revenue
  > actual inside this feature's window at all.** AVGO reported AMC on
  > 2026-09-02; its EPS actual (3.32 vs 3.238) and both tape windows were
  > readable by the 14:30 PT pass, and the revenue actual was still absent
  > fourteen hours later at the next morning's carry-over — NVDA's was absent six
  > days after its own print. Asked as one test, that name could only ever answer
  > `null`. A refusal that is correct, on a report whose EPS and tape were both
  > fully read, and which tells a reader nothing.
  >
  > So the test is two gates and `stage` says which one a record is between.
  > **Gate 1 is free and structured** — the EPS beat and the tape's reaction,
  > both already in the response the pass fetched. **Gate 2 is the revenue beat.**
  > Five stages: `not-run` · `refused` · `agree` · `candidate` · `divergent`,
  > with `divergent` (the old boolean) DERIVED from it. Two things follow, and
  > both matter more than the mechanism:
  >
  > **A negative gate 1 is now an ANSWER where it used to be a refusal.** The
  > test is an AND, so when gate 1 comes back negative no revenue figure could
  > change it — and that is the common case. AVGO's own record turns from
  > `divergent: null` into `stage: 'agree'` on exactly that line, because its
  > pre-market sold 2.9871% against a 3.00% gate: **0.0129 of a percentage point
  > short.** The page says so, in the record's own words.
  >
  > **And a `candidate` CARDS.** This is the one place the design's original
  > "only `true` cards" rule is amended, and deliberately: a candidate is an EPS
  > beat that the tape sold, with the revenue half still open — the same setup as
  > a divergent, minus a figure that arrives days after the trade it would have
  > informed. Waiting for it means the card appears after the reaction is over,
  > which is the failure the whole two-pass, carry-over schedule exists to avoid.
  > So it cards, in amber, chipped **"candidate — revenue pending from release"**,
  > and it is never called a divergence. `agree`, `refused` and `not-run` still
  > take no card and still render in full on the ticker page, which is where the
  > question was asked about that one name — now by stage NAME, with the record's
  > own `stageReason`, instead of collapsing three unlike states into "not
  > answered".
  >
  > **The revenue number now has provenance on its face, because it has two
  > possible parents.** The Worker reads the release coverage with ONE Claude
  > call (the same call that classifies guidance) and validates the figure three
  > ways before believing it; Yahoo's own actual, when it eventually lands, is
  > kept as a CROSS-CHECK and never as an overwrite — the company's own quoted
  > words are the primary source and the aggregator is derived. So the line reads
  > *"Rev $15.95B vs est $15.83B +0.76% · from release via Claude, Sep 03,
  > 07:02 PT"*, and when the two disagree past 1% it renders **both figures and
  > the delta, in amber, saying "Yahoo later disagrees"**. It does not pick one.
  > Which source is describing a different quarter, a restatement or a different
  > revenue line is not decidable from this page, and a silently-chosen figure
  > looks exactly like an agreed one. The agreeing cross-check renders too, dim —
  > otherwise a silent screen would mean "not checked" and "checked and fine" at
  > the same time.
  >
  > **The scan-failure banner was saying the opposite of the screen beneath it.**
  > A pass whose eligibility scan fails checked no watchlist name, which the page
  > rendered in amber as *"no print-vs-tape records exist for ‹date›"*. On
  > 2026-09-02 both morning passes failed on a Yahoo crumb outage and AVGO's
  > record was written the next morning by the carry-over — so that amber
  > sentence sat directly above the record it denied. The failure is still a fact
  > and still renders; its SEVERITY is now computed from the outcome. Zero records
  > for the date keeps the warning; records written anyway becomes a neutral info
  > line naming both halves: *"bmo-pass1 / bmo-pass2 on 2026-09-02 failed (crumb)
  > · 2 records written later by bmo-pass1-carryover (ran 2026-09-03)"*. **A
  > warning is a claim about an outcome, so it has to be computed from the
  > outcome.**

- **Levels watch**: watchlist names within ~3% of their key level (the Worker already computes levelPct — this is just a filter).
- **Session brief**: the day's narrative record, 6:00 briefing → 7:15 post-open read → 11:30 pulse → 1:15 close. *(7:15 added in phase 17: the 6:00 brief is written before the open, so until 11:30 the only morning record described a session that had not started. The post-open read is the morning's second reading, rendered beneath the 6:00 card rather than replacing it, because the comparison is the point.)* Three sentences visible per brief, detail expands. This replaces three separate narrative blocks (brief + pre-market + stance prose) and the entire Midday tab. **Revised in phase 8 — this originally read "ONE narrative card that updates through the day", and as built the card never updated: it rendered the 6:00 brief and nothing else, with the other two slots reduced to existence ticks on the timeline. "Updates" was the wrong model anyway. The 11:30 pulse does not supersede the 6:00 plan, it is the day's second reading of it, and at 2pm you want to see what you were told at 6am beside what you were told at 11:30. So: every slot published for the current trading day renders, stacked in session order, each with its own as-of; a slot that has not run renders as a state on the timeline and never as content. The timeline stays — it is the one place a slot's state is reported.**
- **Calendar**: next 5 events that touch your names (FOMC, CPI/PCE, your earnings). Not a card per event — a strip.
- **Your movers**: watchlist names moving ±3%, instead of market-wide ≥10% junk.
- **Sector heat**: 11 chips, one line (XLK +0.2 …). Click a chip → the existing prose + opportunity/avoid on demand.

### 2. NAMES (rebuilt Watchlist)

14 columns → **6**: Ticker+price/Δ · Verdict (badge + the one-line call — this column is the point of the row) · Key level (distance, sup/res) · Trend (SMA-cross glyph + gap) · Earnings (countdown, ⚠ inside 7d) · Options chip (vol cheap/rich + best structure's E[R], read from the long: KV row already fetched by the batch).

Default sort: **attention** — triggered > within 3% of level > earnings ≤7d > rest. Everything cut from the row (RSI, SWING σ, FWD P/E, SHORT %, UPSIDE, 52W bar, SECTOR, driver chips) moves to the expander, which also picks up the golden-cross setup detail. Nothing is deleted from the payload — it just stops costing a column.

> **AS BUILT — phase 19 (amendments approved by Amber, 2026-11-27).**
>
> **Watchlist editing.** Until phase 19 the Radar adopt was the only write path,
> so the list could grow from this page but never shrink, and a name could only
> join if the screeners happened to surface it. Names now has an **add** in its
> header and a **remove** inside each row's expander — never on the collapsed
> row, where a stray click would cost a name. Both share one read-modify-save
> with the Radar adopt, because the save endpoint replaces the whole list and
> three copies of that logic are three chances to clobber it. The add says what
> the click will do before it is made: the list is shared by both dashboards,
> the crons and the Radar's exclusions, and loading the new row generates a
> verdict. That is the only place this page spends on a write, and the click is
> the consent. The remove confirm says what removal does NOT do: stored records
> stay and age out, and a Diversify entry for the same ticker is a different
> list.
>
> **Seven columns, with Swing back on the row.** The cut above moved Swing σ into
> the expander with everything else that "stops costing a column". That was
> right for RSI, short % and the 52-week bar, which change nothing about whether
> to act today; it was wrong for Swing, which is a mechanical BUY/SELL signal the
> Worker decides against a stated gate — an action, not context, and invisible
> unless you opened every row. It now sits between Trend and Earnings and keeps
> its three states apart on the face: a σ reading with its signal, a σ reading
> whose gate declined (`no signal`, dim, because a declined signal is a finding
> about the reading), and no reading at all, naming why.
>
> **Swing became Channel (phase 21, amended by Amber 2026-12-17).** The column
> now renders the Worker's channel detector over the same z — the call and its
> confidence word on a confirmed turn, the rail and *waiting* at one, *breaking*,
> *mid*, or the gate's first reason dim — so the row says whether the σ reading
> sits in a range at all. A conflict with the stored rating is written in the
> cell, never resolved. A Worker that does not publish channel still renders the
> Swing cell, saying that is what it is. It still sorts on σ.
>
> **Verdict filters** sit above the table — All, BUY, HOLD, SELL, no record,
> each with its count — and they filter *inside* the attention groups rather than
> replacing them, so "what are my BUYs near a level" still reads top-down. HOLD
> and "no record" are separate chips because they are separate facts: one is a
> verdict the model published, the other is the absence of one. A filter states
> how many rows it hides; a filtered table that looked complete would be the
> batch-truncation failure again.
>
> **Column sorting** answers the question the attention order does not ask:
> "which names are deepest into a swing signal", "what reports soonest". A click
> flattens the groups into one list sorted by that column; a second click
> reverses it; one link restores attention order, which stays the default
> because it is the decision order. Every key is the value the cell already
> shows. Nothing new is measured for sorting, and a cell showing a dash sorts
> as missing in both directions, never as zero. Options does not sort, because
> its content depends on which rows happen to be loaded; a table whose order
> changed when you opened an Options row would be ranking the cache, not the
> names.

### 2b. CHANNELS (phase 21)

> **AS BUILT — phase 24, the card board (Amber, 2026-12-31).** This replaces the layout described
> below. The tab answers three questions in order: where does every stock sit (the strip), which ones are
> at an edge and what are the levels (the cards), and what about the rest (three compact tables). Words
> are plain: floor, ceiling, middle, *wrong if close below*. Indicator names, and any date or source that
> differs from the one at the top of the tab, wait behind
> Details. Reward to risk is back for now, and the backtest shows beside its base rate in a collapsed
> section, because a planned ratio without the measured result would flatter the setup. The Worker still
> decides everything. Layout reference: `mockup-cards.html`; as-built: docs/reference.md, "Channels
> board facts (phase 24)".

> **AS BUILT — the fifth tab (contract #1 amended by Amber, 2026-12-17).** The
> Worker began shipping a channel detector on every watchlist row: is this name
> in a range, where in it is the price, and has it turned. It is a second reading
> of the same regression line as the Swing column, with one thing Swing cannot do
> — a gate that says *this is not a channel*. The tab renders it and decides
> nothing: every state, call, confidence word and conflict is the Worker's, and
> the thresholds are named only in the `?` legend, which also says that the
> turn test is mostly one fact and that news is never checked. *(Its sentence
> calling the thresholds initial values not scored against forward returns was
> removed by Amber on 2026-12-18, and the page no longer renders reward:risk;
> see docs/reference.md, "Channel facts (phase 21)".)*
>
> The groups follow the question's order of urgency — turn confirmed, at a rail
> and waiting, breaking, mid-channel, not a channel, no reading — and only the
> first two, where a plan exists, are full rows: the call with every condition
> that kept it from High, a position bar, the channel's shape, the Worker's
> levels, and how the options row would express it (direction read from the
> structure, so a bull put spread counts as bullish). The other four are lists,
> because a mid-channel name or a refused gate is a fact to see, not a row to
> work. "No channel published", "the Worker could not read one" and "the gate
> said no" are three different facts and never share a render. There is no base
> rate, no Radar channel list and no chart on the tab.
>
> **AS BUILT — the off-watchlist scan (phase 22, 2026-12-19).** Under the
> watchlist's Turn confirmed group sits the Worker's once-a-day scan of liquid,
> large US names off the watchlist: confirmed turns only, because that is all it
> publishes. Its header states the scan's own date, how many it read of how many,
> whether it was capped (so a capped scan never reads as a full one) and the
> universe's floors as the Worker ships them. The rows carry no verdict, so none
> can grade High, and they feed nothing else: not the queue, not Names, not a
> count above. *+ watch* is the Names add, with its statement that the new row
> spends one verdict. Every absence is its own sentence: a Worker without the
> route, no record, a refused scan, an incomplete one, an older one, a complete
> one that found nothing.
>
> **On the ticker page** the same record is one hero line and the five stages in
> Technicals, and the chart draws the Worker's line, rails and band edges from the
> shipped numbers — anchored where the Worker read them, with the rebuilt rails
> printed beside the shipped ones. An off-watchlist ticker says it has no batch
> row, which is not the same as a Worker that does not publish channel.
>
> **Follow-up.** The position dot takes the Worker's state and call as its colour
> (green BUY turn, red SELL turn, amber at a rail, a hollow red ring breaking,
> cyan otherwise), with the state in words beside it. Breaking and Mid-channel
> lines open into the same five stages. A name the Worker refused as a channel
> but whose swing signal fired sits in its own **Extended in a trend** group:
> stretched from its line in a trend, shown so it is not hidden behind the
> refusal, and deliberately unscored — no call, no grade, no plan, no Today card,
> a dashed regression line on its chart.
>
> **Stage 4, "Reasons not to"** now shows what was checked and what is known, as
> labelled lines: **Earnings** (the Worker's veto, or the date it cleared, with the
> session tag), **News** (never checked, said so), **From today's verdict** (the
> analysis record's drivers and summary, with its as-of) and **Market** (the macro
> chip). Only the earnings line is a channel veto and can touch the grade; the
> verdict and market lines are context from other records and read that way.
> On a wide screen the Channels tab alone widens to 2000px, Plan taking the
> largest share of the extra room.
>
> **AS BUILT — rebuilt bars (phase 23, 2026-12-26).** On 2026-12-22 Yahoo published
> an all-null daily bar for every name while its hourly bars were complete, and
> the Worker (trading_dash BARFIX) now rebuilds such a session from those hourly
> bars instead of dropping it, after checking the same hourly data reproduces
> nearby intact days. Wherever the dropped-bar note shows, a rebuilt bar shows a
> calmer note — the reading is complete, so it is grey, not amber — naming the
> date, where its close came from and that it has no volume. Stage 5 lists each
> rebuilt bar's provenance in full, the header counts readings that include one,
> and the scan header counts the names rebuilt and the names that could not be. A
> dropped bar now says why it was not rebuilt, when the Worker says. None of it
> changes a state, a group, a count or a card.
>
> **The plan line (phase 23.2)** says the same things about stops: an unknown
> plan names the last date its stop was tested; a stop tested clear on a rebuilt
> session says so in grey; a stop-out decided on a rebuilt bar, or found past a
> session nobody could test, says that in amber beside the stop-out. The hover
> carries the rebuild's provenance. A stopped plan stays stopped and an unknown
> plan stays unknown; nothing about the queue moves.

### 3. OPTIONS (rebuilt Long)

- **Legend → a “?” modal.** All of it. The screen keeps zero words of methodology above the data.
- **Collapsed row = a verdict, not a coordinate line**: ticker · vol state chip (cheap/rich/collecting) · **best candidate across all six lanes** (structure + strike + expiry) · its E[R] · BE/EM · cov vs P(BE) · next catalyst. One line answers "is there a trade here."
- **Expand → lanes, each with a one-line lane verdict** ("Lane E: gated — no catalyst inside expiry" / "Lane A: refuses coverage at this horizon — see why"), then the candidate table cut to 8 decision columns: contract · debit · breakeven (% move) · BE/EM · P(BE) | cov · E[R] · liquidity health (one dot summarizing spread/OI) · read. The other ~11 columns (extr%, lev, carry, θ, vega, E[$], gap, drift, Sharpe, ¼-Kelly, episodes…) live one level deeper, per candidate.
> **AS BUILT — and one thing this document did not anticipate.** The Worker now
> publishes a **daily top-3 ranking** of its own (`top3:{PT-date}`, a 1:15pm PT
> cron, riding on the `/api/long/batch` envelope beside `macro`), and phase 11
> renders it as a **Top plays strip above the table**. It is the closest thing on
> the platform to the "here are the 3 things worth acting on" the diagnosis
> section opens by saying nothing ever says — except that it says it about
> *option expressions*, gated hard, with its own base named beside it: the strip
> renders the pool counts and every exclusion with the Worker's reason intact.
> The score is a weighted composite over fixed anchors and **never renders as a
> bare number** — it decomposes into its six subscores with their weights, which
> is the same rule that killed the patterns card's "confidence 87%". Zero
> qualifying names is a published finding, not an empty module. It feeds Today
> as ONE informational line that takes no card slot, because the queue's tiers
> 1–4 are clock-driven and a ranking must never evict a deadline.
>
> **The record is banked at 1:15pm PT and is served for days after** (Worker,
> 2026-08-31): retained 7 days, and the newest one still present within 5
> calendar days is served under its own as-of. So on a trading morning, on a
> Monday and after a holiday, the strip's ordinary content is the *previous*
> session's ranking — rendered with its own PT date and a **stale** badge, never
> relabelled as today's and never suppressed, because an aged ranking is still a
> finding. The Today queue line takes the opposite rule and refuses anything but
> the current trading day's record: a strip carries its as-of beside it, while
> one line under the day's cards would read as today's news. `top3: null`
> correspondingly stopped meaning "not 1:15pm PT yet" and now means nothing
> survives anywhere in that window — the strip says the stronger thing.

- Load-state honesty stays; stale/refusal states stay — refusals render as findings, exactly as your rules require, just at lane level once instead of 19 columns wide.

### 4. TICKER PAGE (index.html: 14 cards → hero + plan + 4 groups)

- **Hero = the decision**: verdict badge · the one-line call with add/trim/stop levels rendered as a level ladder against current price · best option structure (from the long: row) · next catalyst + countdown · confidence (ordinal, as now).
- **4 collapsed evidence groups** replace 14 scrolling cards:
  - *Technicals* — chart, indicators, S/R, swing/EMA (current cards 01, 07, 11)
  - *Positioning* — short interest + insider + 13F merged (03, 04, 10). One verdict line each ("Shorts falling 6 settlements", "No Form 4s in 90d", "19/20 managers, as-of Jun 30 — 49d stale"), detail inside.
  - *Street & story* — analyst actions + sentiment + news (09, 12, News)
  - *Record* — recommendation history + calibration **with base rate beside every rate** (15; closes the known outstanding item)

  > **AS BUILT — FIVE groups since phase 18 (contract amended by Amber,
  > 2026-11-27): *Fundamentals* sits between Technicals and Positioning.** The
  > original four left company fundamentals with no home on this page — the old
  > terminal's cards were cut, the Names expander carries three chips, and the
  > Earnings block's one Profile line sits behind a button. Meanwhile the verdict
  > the hero renders was generated FROM fundamentals that no payload publishes, so
  > the reader could see the conclusion and none of that half of its evidence.
  > The group closes the second gap only partly, and says so: it renders Yahoo's
  > figures from the `/api/quote` payload the page already holds (zero new
  > requests), in five blocks — growth, profitability, balance sheet, cash flow,
  > valuation — and its foot states that the verdict was prompted from figures
  > read at the VERDICT's as-of, that these were read at the QUOTE's, and that
  > the verdict's own inputs are published nowhere.
  >
  > Two design choices are deliberate. **Nothing in it is scored**: no
  > thresholds, no "cheap", no "strong", and the header is a mechanical line of
  > four figures — a fundamentals verdict would be a fifth verdict stream, the
  > failure diagnosis #5 names. **The comparison is not a peer set**: the only
  > related-symbol source is Yahoo's `recommendationsbysymbol`, which for NVDA
  > returns TSLA, AMZN, AAPL, AMD, META and for KO returns PG, JNJ, DIS, VZ, JPM.
  > It is behind a button (1 + 3 requests, once per session), labelled for what
  > it is — *"Yahoo recommended symbols (the API's recommendedSymbols), not an
  > industry peer set"*; the first label said "co-viewed by Yahoo users", which
  > nothing in the response says, and was corrected in phase 19 — and carries no
  > median, no rank and no "vs peers" sentence, because a handful of
  > API-recommended names would make any such statement a measurement of
  > nothing. A fund (`quoteType` ETF) renders one sentence instead of a grid of
  > dashes, and the Worker's price-only fallback is named rather than painted as
  > twenty missing fields.
- Catalysts move into the hero; the earnings-analysis panel stays button-triggered inside it.

  > **AS BUILT — the Earnings block (button-only), phase 12.** For four phases
  > the panel existed only as a button: the renderer knew `headline` / `summary`,
  > the payload carries neither at top level, and every response fell through to
  > `JSON.stringify(e).slice(0, 240)` — 240 characters of raw JSON under the
  > Earnings line. The block that replaced it has four parts, and the whole
  > payload shape is recorded in docs/reference.md so it never has to be rediscovered by
  > spending a Claude call.
  >
  > 1. **Header** — the report date with `facts.dateSource` beside it. Yahoo's
  >    price-gap fallback is the only non-published date and it is tagged
  >    `inferred`, carrying the Worker's own sentence on hover. This payload has
  >    **no BMO/AMC field and no `isEstimate` flag at all**, so it renders
  >    *timing not published* rather than borrowing `reaction.timing`, which
  >    answers a different question (which session *traded* the print).
  > 2. **Facts** — `history[]` as a compact table, newest first, sorted on the
  >    quarter rather than on array order; the Worker ships four. Beneath it the
  >    base rate, **beats N of M**, where M counts only quarters carrying *both*
  >    an actual and an estimate, labelled *computed here* and deliberately a
  >    count rather than a percentage — four draws do not make a rate. Then the
  >    measured price reaction, forward consensus, revisions, profile and
  >    reported revenue (which carries no consensus anywhere and is therefore
  >    labelled *reported, unscored*: it can never be a beat or a miss).
  > 3. **Model read** — `headline`, `scorecard`, `highlights`, `callCommentary`,
  >    `priceAction`, `watchNext`, each rendered as the handler returns it and
  >    never paraphrased or re-scored. An analysis field this renderer predates
  >    is **named**, not dumped and not dropped.
  > 4. **Provenance** — source · cache hit/miss/facts-only · `_meta.asOf` (which
  >    is the report *date*, not a fetch time) · when it was generated · when the
  >    Worker built it · and *model n/p*, because no field on this endpoint names
  >    the model. An absent `_meta` renders as itself.
  >
  > Every field is guarded: absent renders `n/p` **with the field named**, never
  > blank and never a JSON dump. The button-only rule is unchanged — nothing here
  > runs on load, verified at 0 `/api/earnings` requests on a cold ticker-page
  > load, and the button stays disabled while busy.

## Cut list (removed outright)

| Cut | Why |
|---|---|
| Midday tab | One daily generation ≠ a tab. Folds into the Today session brief. |
| Scanner presets: Momentum/HOD, Pre-Market Gappers, All Movers | Population mismatch — surfaces $2–12 small caps you don't trade. Golden Cross survives as a setups module in Names. |
| Sectors as a tab (the 11 prose paragraphs) | ~1,100 words/day for near-zero decision yield. Becomes a one-line heat strip; prose on click. |
| IPO calendar | SPACs. No decision you make touches it. |
| Market movers ≥10% + post-market movers | Same junk population as the scanner; replaced by watchlist movers. |
| News cards beyond 3 | 8 cards → top 3 with a one-clause "so what" for your names; rest behind "more". |
| Index strip beyond 6 instruments | ES, NQ, 10Y, VIX, WTI, Gold. Russell/Dow/Silver on expand. |
| Long-tab on-screen legend | → modal. |
| Watchlist columns: RSI, SWING, FWD P/E, SHORT %, UPSIDE, 52W bar, SECTOR, driver chips | → row expander. **Amended phase 19: SWING is a main Names column again** (Amber, 2026-11-27) — see the §2 AS BUILT note. |
| index.html patterns card ("confidence 87%") | A self-reported pattern confidence rendered as a percentage is exactly what honesty rule 6 bans elsewhere. Reinstate only with a measured hit rate beside it; until then it's decoration that reads as measurement. |
| Options V/OI card as a full table | → summary chips (P/C ratio, top 2 strikes by V/OI) inside the hero's options line; table on demand. |
| Watchlist signals + sector picks as separate verdict surfaces | Become *inputs* to the Today action queue — one verdict stream, one place. |

## What is deliberately kept

- **All honesty machinery** — provenance badges (collapsed to one as-of dot per card, expandable), stale/amber aging, refusal-with-reason states, base-rate-beside-rate, ordinal confidence, the deliberate card-08 scar. Simplification must not delete the epistemics; it consolidates where they render.
- **The six-lane structure** of Long — it's load-bearing analysis; it just stops being the default view.
- **The watchlist one-line calls** ("Buy dips toward $460–480; add above $561, stop $424") — these are the single most decision-shaped strings on the platform and become the spine of both the queue and the Names rows.
- **Worker, crons, KV, all data collection** — untouched. This is a presentation-layer rebuild.

## Round 2 decisions (2026-08-18, after Amber's review)

1. **Earnings timing (BMO/AMC) is a first-class input.** A BMO print means the hold/exit decision deadline is the *prior* session's close and the report day is reaction-only; AMC means the deadline is that day's close. Source: Yahoo `earningsTimestamp` / `earningsTimestampStart` carries the datetime — a time in the 04:00–09:30 ET window classifies BMO, post-16:00 AMC, else "timing unknown → assume the earlier deadline and label the assumption." This folds into the already-open confirmed-vs-estimated-dates item (ARCHITECTURE.md not-yet-done #2): the queue renders `BMO`/`AMC` and `est.` tags, and a gate working from an estimate says so.
2. **Scanner → Radar.** Same engine, new population: universe = S&P 500 + Nasdaq 100 (not "most active"); gates = cap > $10B, price > $20, listed options with real OI, average dollar-volume floor. Sources feeding it: golden-cross sweep over the universe, sector opportunity picks (already produce off-watchlist names), relative-strength-on-red-tape, analyst upgrade stream. Cap: 5 candidates/day, each with a one-line why + one-click add-to-watchlist. Discovery outputs into the same verdict pipeline — a Radar name gets the same one-line-call treatment once adopted.

   > **AS BUILT.** The gates, the 5/day cap and the one-click adopt all shipped as written (3 mover + 2 sector slots, ranked by rvol). **The universe did not**: `/api/radar` sources the Yahoo screeners (`day_gainers`, `most_actives`) plus the banked sector picks, not an S&P 500 + Nasdaq 100 sweep — so the population is "what moved, gated hard" rather than "the index, swept". The `why` is mechanical and rendered verbatim; adoption is read-then-append against the live server list, and grows the sweep universe both dashboards share.
3. **Income sleeve = new quiet tab.** Dividend stocks/ETFs fold in cleanly — same Yahoo stack (dividendYield, exDividendDate, trailing distributions, all free), same verdict format, different cadence. It deliberately does NOT feed the daily action queue except on events: ex-div inside 7d, a cut, payout > 90%, or price entering a stated add zone. Covered-call ETFs (JEPI/JEPQ type) belong here — they answer the "premium selling ROI doesn't justify my time" problem structurally. Tax character flagged per name (qualified vs ordinary) given the tax-minimization goal.

   > **AS BUILT — this one changed the most.** It shipped as **Diversify**, not Income: categorized sleeves (`income` / `cyclical` / `value` / `defensive`), with the category **assigned by the user** on each `income:tickers` entry and never inferred. Income rows carry the full detail; the other three are compact because their detail already lives on the ticker page. The quiet-by-default rule held exactly as written — ex-div ≤ 7d joins Today's calendar, and cut / payoutHigh / inAddZone render a compact events line that is **absent** (empty HTML, not an empty shell) when there is nothing. It never feeds the queue. **Two parts did not ship:** the "same verdict format" — v1 has no verdicts, because no AI touches that path — and the qualified-vs-ordinary tax flag, which is not derivable from anything available and is omitted with its reason on screen rather than estimated. A coverage strip of **counts** was added, labelled *"list coverage, not portfolio weights — position sizes unknown"*, because the app has no position sizes and a percentage would measure nothing.
4. **One verdict store — the freshness bug is a design rule now.** Current behavior: the watchlist renders a cached nightly `analysis:` record while the ticker page runs a fresh `synthesize()` on load, so the two can disagree on the same day. New rule: **one ticker = one verdict record per trading day, one KV key, every surface renders that record with its as-of.** The ticker page revalidates and writes back to the same key; Names re-reads on tab focus and on the existing 30-second staleness timer, so a refresh anywhere propagates everywhere. Two surfaces disagreeing is treated as a rule-5-class provenance bug, not cosmetics.
   > **AS BUILT, and amended in phase 9.** The one-record-per-trading-day rule holds and every surface renders the stored record. Two things changed. **First, "the ticker page revalidates" was specced but never wired**: the `↻ refresh verdict` button existed and worked, but rendered ONLY in the branch where a record already existed — so the "no verdict record" state told the reader to use a button that state did not draw. It now renders in every branch. **Second, revalidation now happens on load**: if the store holds no record for the current trading day, the ticker page generates one (`POST /api/ai/synthesis`), which is a deliberate amendment to "nothing spends on load" — see CLAUDE.md for the rule and its four guardrails. Freshness is measured as **"is this the current trading day's record"** against the shared PT clock, not as a TTL: synthesis stamps a 48h TTL, so an unexpired record can still be yesterday's.
5. **Click-through navigation.** Names ticker → ticker page; the option-rec cell → Options tab with that name's row expanded (hash deep-links already exist; reuse them: `#ticker/NVDA`, `#options/NVDA`).

   > **AS BUILT, and finished.** Every internal ticker click — Names, the queue, the Today modules, Radar rows, Diversify rows, Options rows — routes to `#ticker/X`. The interim links out to the old terminal, which phases 1–4 used while our own ticker page did not exist, were all retired in phase 5. **One deliberate escape hatch remains**, on the ticker page itself: *"open X in the old terminal ↗"*, for the cards phase 5 did not carry over (chart patterns, the V/OI table, the projection overlay).

## New build = new folder, new repo, shared Worker

Build this as a sibling project and leave trading_dash untouched:

- **New folder + repo**: `C:\dev\decision_dash`, its own git repo and its own GitHub Pages site. No shared files with trading_dash — copy nothing except a seeded CLAUDE.md carrying over the honesty rules, verified constants (CIKs, thresholds), and the working-pattern rules (manual deploy, PowerShell 5.1).
- **Share the existing Worker.** All the data the new frontend needs already comes out of `stock-research-worker` endpoints. The new page is just another consumer. The **only** touch to the existing project is one line: add the new Pages origin to `ALLOWED_ORIGINS` in worker.js (+ the usual manual `npx wrangler deploy`). Both dashboards then run side by side against the same KV/crons — same data, zero duplication, and the old dashboard keeps working as the fallback while the new one matures.
- Cap-budget note: a second frontend adds page-load KV reads against the same 10,000/invocation pool — request-path, per-invocation, so no interaction with the cron `_instr` rule; the per-request numbers in ARCHITECTURE.md stay valid.
- New endpoints (e.g. `/api/queue`, `/api/radar`, `/api/income/batch`) go into the same Worker when they're pure KV assembly; if the Worker file's growth becomes a problem, a second Worker sharing the KV namespace is the later escape hatch — not needed to start.

## Implementation reality check

Nearly everything above is frontend-only: the Worker already computes verdicts, key levels (levelPct/levelKind), cross state, best-candidate expectancy, macro state, and the econ calendar. The action queue is a client-side join over payloads the page already fetches (analysis:, long batch, econ-calendar, movers). Optional later: a `/api/queue` endpoint assembling it from KV (~N+3 binding ops, no new fetches, fits rule #1 trivially). Cutting Scanner/IPO/movers also removes their page-load requests — primeTabs() gets cheaper, not more expensive.

> **AS BUILT — this held.** The action queue is a pure client-side function of
> the shared store plus a PT clock, with no fetching of its own; `/api/queue` was
> never needed and is not built. Three Worker changes *were* required and were
> done as trading_dash tasks: earnings session timing on the watchlist batch
> (`earningsTs` / `earningsSession` / `earningsIsEstimate`), `/api/radar`, and the
> `/api/income/*` endpoints. The Pages origin needed no `ALLOWED_ORIGINS` edit
> after all — `https://ambermlysak.github.io` was already allowlisted, because the
> entry is per-origin and trading_dash shares it.
>
> One structural decision that is not in this document and should be: **the two
> surfaces share ONE data store.** The watchlist sweep (the list, the batch
> chunked at 15, one long batch) runs once per load, and Today, Names, Options and
> the ticker page all render from those same objects. Two tabs disagreeing about a
> verdict is impossible by construction rather than by discipline — which is what
> round-2 decision #4 was actually asking for. Measured: four tab switches cost
> zero fetches.
>
> **A FOURTH Worker change landed 2026-09-01: `GET /api/calendar/holidays`, and
> it closed the oldest gap on this page.** Everything time-aware here — the
> session phase, the earnings deadline tiers, the print-tape date pair, the
> session brief's no-session state — walks trading days, and until now it walked
> them by WEEKDAY. That is right four days in five and silently wrong on the
> fifth: over Labor Day 2026-09-07 the session before Tuesday 2026-09-08 is FRIDAY
> 2026-09-04, and a weekday walk asks for the Monday the exchange was shut, gets
> "no record for that date", and reports it as a quiet day. The endpoint publishes
> the Worker's own `NYSE_HOLIDAY_TABLE` — the same Set its cron gate reads — so
> there is ONE copy of the calendar rather than two that can drift, which is the
> reason it is a Worker endpoint and not a table typed into this file. It is
> fetched once per page load (a pure computation over a hardcoded list cannot
> return a different answer on a re-read) and a FAILURE is not cached, so one
> blip does not strand the session on the weekday rule.
>
> **The fallback is the old behaviour and it says so on screen.** When the fetch
> fails, or when a date is past the table's runway, the walkers fall back to the
> weekday rule and the phase line reads *holidays not modelled* in amber while
> the queue footnote names the failure verbatim. "Holidays modelled" and
> "holidays assumed away" are different derivations and must never render as the
> same sentence. Verified against the live Worker on 8 dates spanning the
> holiday, the weekend and the runway: 0 disagreements.
