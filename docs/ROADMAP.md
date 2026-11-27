# Roadmap

*Rewritten 2026-08-19. The previous roadmap planned new shard families and is archived as
[declined](internal/declined_emergent_risk_scenarios.md) — it failed the
[ADR-0009](adr/0009-what-riskshard-is-and-is-not.md) test. This one has an end. Every milestone
is a number you can check without asking us, and the last one has a date that
[ADR-0017](adr/0017-the-kill-criterion-gets-a-clock.md) already committed to in writing.*

## Two tracks, and one of them is now closed

**Track A — the audit.** Reading every public cyber-loss source we cite, one at a time, and
recording what each one actually publishes. Not more sources — *these* sources, finished.
[ADR-0016](adr/0016-the-audit-is-the-product.md) makes it the only growth surface, and M1–M5 below
are unchanged.

**Track B — usability. 🔴 CLOSED 2026-09-27 by
[ADR-0021](adr/0021-track-b-is-closed.md).** It existed because of a defect measured here: **the
corpus answers a reader who tells it nothing and refuses one who describes themselves**. U1 shipped,
U2 was declined on its own measurement, and every remaining item in the sequence depended on U2 — so
the track had no scheduled work and no end state. An empty track invites drift back into engine
work, which [ADR-0016](adr/0016-the-audit-is-the-product.md) froze. **The defect it existed for is
still real and now has no scheduled remedy, which is stated rather than implied.** Reopening takes a
defect measured in our own data and its own ADR.

> **The tracks are not equal.** Track A finishes. Track B has no end state and is therefore capped
> rather than planned: one item at a time, each needing its own decision before it starts. That
> asymmetry is the point — it is what stops a second axis quietly becoming a second project.

---

## Track A · M1 — Finish the audit · ✅ **done 2026-09-27**, of the obtainable corpus

Every registered source read on all four properties: does it publish a **mode**, a
**distribution**, an **exceedance statement**, and can you **name the population** it measured.

| | |
| --- | ---: |
| sources read on all four properties | **66 of 76** |
| answers verified against a stored artifact | **264 of 304** |
| sources held only as a pointer, needing a person | **10** |
| sources unread but readable | **0** |

**Updated 2026-08-23 (second pass) — "needs a person" was tested, and it was largely wrong.**
Every remaining URL was re-fetched rather than assumed. What came back:

- **The Australia 2025 country cut is not gated and never was.** The registered URL returns a file
  byte-identical to the one held, and there is no longer document — **the whitepaper *is* the
  country cut**, exactly as its 2026 sibling is. It is now read (**64 → 65**), and it publishes an
  exceedance: *"47% of ransom demands were for $250,000 or more."* It sat recorded as owed for three
  weeks on an assumption nobody had tested by trying.
- **The 2024 Sophos sector cuts are not gated either — they are withdrawn.** Both whitepaper pages
  serve their asset PDF with no registration form, and both have rolled to the 2025 edition this
  corpus already holds. **No person can obtain the 2024 editions. They never clear.**
- **CESIN** returns a file byte-identical to the press release held. The barometer is not published
  openly at that address.
- **EPSS returns HTTP 404 — and on 2026-09-27 that read was corrected.** The page did not move: the
  *EPSS Data and Statistics* page was **retired**, and nothing replaces it. `/epss/data` offers the
  API, the daily CSV and the historical archive — access, not aggregate statistics — and
  `/epss/why-epss` carries one gain curve and no breakdowns. So this is not a URL a person can fix,
  and **none of the ten is fixable by a person.** It was recorded as the one fixable case for five
  weeks on an assumption nobody had tested by looking.

**So the honest count is not "10 sources need a person."** It is: several are press releases that
are all the publisher issues, several are withdrawn editions that no effort will recover, and the
last one — EPSS — was retired at source, measured 2026-09-27. **Not one of the ten clears by
effort.** The table keeps the phrase *needing a person* because that is what the count measures;
what a person would actually have to find is a document the publisher no longer issues. **`riskshard_doctor.py` printing 72 of 72 is therefore not reachable**, and M1's
definition of done was rewritten against that on 2026-09-27 — see *Done means* below. It is
recorded here rather than quietly dropped.

**Updated 2026-08-23 — a seventh source recorded as owed turned out to be held.** The *Cost of
Insider Risks Global Report 2023* was blocked behind a 1,902-word announcement page. The real
9,852-word study was in `sources/raw/` the whole time, under the filename it was downloaded with
rather than its source id, so nothing connected the two. Found by listing every raw file **not
attached to any audit row** — a check that now has no remaining candidates. Registered as
`manual_download`, recorded through `record_manual_artifacts.py`, and read: **all averages, no
mode, no distribution of cost, no exceedance, and a population stated to 309 organisations and
1,075 interviews.**

**Updated 2026-08-22 — the last readable source was read, and one of the 13 was never blocked.**

- **CSA Singapore Cybersecurity Health Report 2023** was the only row left as `unverified`: an
  image-based PDF whose text extraction returned 791 words of headings. Read by rendering all ten
  pages and reading them. It publishes **no monetary loss figure at all** — business impact is
  reported entirely as the incidence of impact *types* (48% business disruption, 31% financial
  loss), never magnitude — so mode, distribution and exceedance are all *no*, and population is
  *yes* and unusually specific. **The unread category is now empty**: every remaining gap is a
  document nobody holds.
- **The 2025 manufacturing sector report had two audit rows that contradicted each other.** One
  said the report was gated and we held a 1,648-word web page; the other recorded the 7.1 MB PDF
  read on 2026-08-16, from which comes *"extreme demands of $5 million or more — accounting for a
  fifth (20%) of demands"* — the most directly usable exceedance in the corpus. The stale row is
  removed and `audit_defects` now fails on a duplicate `source_id`, which nothing checked. **This
  is the sixth time a source recorded as owed turned out to be held.**

**10 sources are the rest of M1**, and most of them will never clear. Progress on 2026-08-20/21 came from three places at once, and
only one of them was a fetch:

- **The Japan workbook was never unreadable, only unread.** Its 88 sheets resolve fine with a
  library that handles shared strings, and it turns out to publish a **banded cost distribution**
  (n=89) and a **stated exceedance** — 5 of 89 investigations above ¥100M. It had been sitting as
  `unverified` because the first reader returned 461 words and no CJK text.
- **Sophos State of Ransomware 2026 global** arrived and answers all four: no mode, a banded
  payment distribution, an exceedance at USD 1M, and a named population of n=2,158.
- **Two Singapore Cyber Landscape editions** registered, which supersede the CSA Health Report
  2023 the corpus had been stuck on.

**Four of the seven documents supplied were already held** — the same lesson as the v0.9.0 arc.
Before hunting for a source, check what the corpus thinks it has.

What remains needs a person: IBM regional cuts, AFP (**declined 2026-08-21**), CESIN, MYOB, and
the older Sophos sector cuts. **Cyentia IRIS was already fully read** — an earlier version of this
list said otherwise and was wrong.

**Done means — decided 2026-09-27, and met on the same day.** The old bar was
`riskshard_doctor.py` prints 72 of 72. #188 measured that as unreachable and the denominator is 75,
so it was stale twice over, and the 2026-09-15 target passed against it.

**The definition: every registered source is either read on all four properties, or classified
unobtainable with the reason recorded.** Nothing may sit outside those two states. On that
definition **M1 is complete** — the table above is the proof, and a test fails if any source ever
falls into a third state.

*"The audit is complete, of the obtainable corpus"* is publishable on that basis, and it is a
headline exactly once. **What it does not mean:** the ten unobtainable sources are not read, and
every count on every surface says so beside itself. A complete audit of an obtainable corpus is a
smaller claim than a complete audit, and the smaller claim is the true one.

## Track A · M2 — Publish the audit as its own artifact · ✅ **done 2026-08-19**, ahead of target

[**raviaxo.github.io/RiskShard/audit.html**](https://raviaxo.github.io/RiskShard/audit.html)

All 76 registered sources, four questions each. Every answer states what it was checked against,
carries the document's SHA-256 and the date it was read, and can be disputed from its own row.

The four-questions table is the finding in one place, counted against what has actually been read:

| property | publishes | of sources read |
| --- | ---: | ---: |
| mode | **0** | 66 |
| distribution | 15 | 66 |
| exceedance | 21 | 66 |
| population | 53 | 66 |

Built by `scripts/build_audit_page.py` from `sources/audit.yaml` and deployed with the explorer.
Nothing on it is hand-written. Nine tests pin the things a table quietly gets wrong: a count
without its denominator, an unread source rendered as a source that publishes nothing, and a
blocked answer rendered as a backlog item.

## Track A · M3 — Make it possible to join in · **started 2026-08-20**

The four questions, in words someone who has never met this project can answer, and a route to
answer them in. [ADR-0016](adr/0016-the-audit-is-the-product.md) decided the ask a week ago — *read
one source, answer four questions, twenty minutes* — and nobody had been given a way to do it.

**Why this comes before the spec, and it is a correction to how this milestone was first written.**
The obvious reading of zero contributors is zero demand, and that reading is wrong. The questions
existed only in beta-PERT vocabulary, the front door ran one piece of jargon every 25 words, and
there was no form to answer anything in. **Nobody declined; nobody could tell what was being
asked.** A spec written before that is fixed is a second unread document, which is the way
[ADR-0012](adr/0012-loss-event-registry-bounded-trial.md)'s registry trial already failed once.

Shipped so far:

- **The four questions in plain words**, leading on every surface, with the precise wording kept
  underneath because that is what makes two people's answers comparable.
- **A form that is the four questions and nothing else**
  ([`read_a_source.md`](https://github.com/raviaxo/RiskShard/issues/new?template=read_a_source.md)),
  which says out loud that *"I could not tell"* is a real answer and that a question may be badly
  framed.
- **A name for the job**, because it has no category and a reader needs somewhere to file it:
  *cyber loss figures get quoted far past what they can support, and nobody checks.*

**Asked so far: two, measured 2026-09-27.** Tony Martin-Vegue, 2026-09-15 — one row, four
questions, the passage quoted; he offered help unprompted after reading the audit. John Flack,
2026-09-21 — the same ask, in the reply that answered his own question. A third reader is identified
and not yet asked. Neither ask has produced a row, so **M3's definition of done still reads zero**.

*This line said "one" and "a second ask is drafted and unsent" until 2026-09-27, having been written
on the day that second ask went out. It cannot be generated — who was asked lives outside this
repository — so it carries the date it was measured instead, which is the rule for a number no test
can hold (AGENTS.md).* A route nobody is pointed at is the same as no route, and that is the mistake
this milestone exists to not repeat.

**Done means:** one person outside the project produces one audit row. Then the spec gets written
from what confused them, rather than from what we imagine would.

## Track A · M3b — Amount shape and treatment · 🔴 **retired 2026-11-22 with the registry**

**Retired by the rule written into this section on 2026-09-27, not by a new decision.** That rule
is quoted below and it fired on 2026-11-11: the registry was retired on its own criterion
([ADR-0025](adr/0025-the-registry-trial-is-retired.md)), and M3b labels **loss records**, which
live in the registry. So M3b retires with it and the open question below **dissolves rather than
being answered**. Nothing migrates, no schema changes, and the `estimated / accrued / received`
axis is not built.

**It took eleven days to record, and the gap is the finding.** ADR-0025 reconciled the *other*
milestone that depended on the same measurement — its Consequences say *"M5 is not closed by M4"*,
correcting an earlier draft of itself that had closed M5 wrongly, and refreshed M5's date — and it
asked nothing about M3b, which that measurement did close. One dependent milestone was checked and
the other was not, so this heading published **"not started"** for eleven days after its own
pre-commitment had retired it. A pre-committed consequence needs a reader at the moment it fires;
this one had a rule and nobody watching. Recorded as an amendment to ADR-0025 rather than as a new
ADR, because no decision is taken here.

**What would reopen it:** a defect **measured in the 36 events** that a treatment axis would fix,
per [ADR-0009](adr/0009-what-riskshard-is-and-is-not.md) and
[ADR-0017](adr/0017-the-kill-criterion-gets-a-clock.md) §4 — not a good idea about labelling. A
retired dataset with no claim on any shard does not earn a schema change.

*The section as written before the retirement is kept below, including the rule that retired it.*

Split from M3 because it is a different specification of a different object: the four questions
audit **sources**, this labels **loss records**. Bundling them made the whole milestone wait on one
question with no route to its author.

**The `recovery` question was answered on 2026-08-21.** John Flack's answer: `insurance_recovery`
stays the amount **type**, because the type says what the amount *is*; accounting status is a
**separate** facet, and it is filled only where the filing states it; `shape` is cleanly separate
from both. So no record migration, and the 10 `insurance_recovery` amounts keep their type.
Background: [`amount_shape_design_input.md`](internal/amount_shape_design_input.md).

**One question is open before the ADR can be written:** we already carry
`provisional | final | not_stated`, and his answer implies that stays its own axis while
`estimated / accrued / received` is a second one — two fields, not a refactor of one.

**Not started on purpose.** A schema change needs its own ADR (Change Control), and building this
before the 2026-11-01 measurement invites the sunk-cost reasoning ADR-0017 exists to refuse.

**Re-gated 2026-09-27: this waits on M4, not on a reply.** M3b labels **loss records**, and loss
records live in the registry — so if the registry retires at the 2026-11-01 measurement, M3b retires
with it and the open question never needs answering. The design input that shaped it is an *input*,
not a gate; whether its author returns changes nothing about the schedule. Recording that here so
the milestone stops reading as blocked on a person.

## Track A · M4 — The registry decision · ✅ **DONE 2026-11-11 — the registry is retired**

**Measured 2026-11-11, at the first release cut on or after 2026-11-01, exactly as
[ADR-0017](adr/0017-the-kill-criterion-gets-a-clock.md) §2 required. Both metrics read zero and the
trial is retired on its own criterion — [ADR-0025](adr/0025-the-registry-trial-is-retired.md).**
The 36 events are kept as a published dataset with no claim on the shards; nothing is deleted.

*The date did not move. The release was cut ten days after the trigger rather than on it, which
satisfies "on or after" literally — and the numbers could not have changed in that window, because
no shard can begin citing an entry without a parameter change and no contribution route exists.
What slipped was the queue, not the criterion; ADR-0025 records the distinction.*

[ADR-0017](adr/0017-the-kill-criterion-gets-a-clock.md) pre-committed this date and states in
writing that **it does not move again**. At the first release on or after 2026-11-01, count:

1. shards whose `impact.max` cites a registry entry — **0 of 11**, generated by
   `engine.loss_events.trial_metrics` and pinned by a test
2. entries contributed by anyone outside the project — **0 of 36**, generated by
   `engine.loss_events.trial_metrics` and pinned by a test. Instrumented on 2026-09-28 by
   [ADR-0022](adr/0022-the-second-kill-metric-gets-a-meter.md): every loss-event record now
   declares `contribution.origin`, so this is counted rather than asserted. Until that date it
   could not be derived from the tree at all — a loss event recorded nothing about who supplied
   it — and the figure published here was the owner's assertion. **The number did not change; what
   changed is that something generates it.** It still counts accepted records, so it reads zero
   while nobody has contributed one *and* while nobody has been asked to — ADR-0017 section 4
   settled that case in advance and it is not grounds for another extension

If neither has moved, the registry retires. **No external readership at the date is not grounds
for another extension** — it is grounds for retiring it and publishing that the trial never got a
fair test. The doctor prints the date on every run.

**That is what happened.** Neither moved, the registry retired, and the doctor's loss-event line
now records the outcome instead of the pending date. Both zeros are true and neither is about
adoption: the registry was built on a corpus that structurally cannot serve the grid it was meant
to serve, and was forbidden from growing into a shape that could.

## Track A · M5 — The adoption test · measured at M4

Whether any of this is used, stated as numbers rather than impressions:

- has anyone **cited** a parameter or the audit?
- has anyone **disputed** a row?
- has anyone **applied the standard** to a source we did not read?

**All three read zero, re-measured 2026-11-27** (previously 2026-11-11 and 2026-09-27; the
reading has never changed). None of them can be generated from this repository — a citation, a
dispute and an outside application all happen elsewhere — so each carries the date it was last
checked rather than the word *today*. Published either way.

*What was checked on 2026-11-27, so the zero is a reading and not a shrug:* 4 stars, 0 forks,
0 watchers, **0 external pull requests of 206** (200 the owner's, 6 Dependabot), and **0 issues or
discussions opened by anyone but the owner** (the two authoring handles, `raviaxo` and
`salonso-r7`, are both his). **M5 is not closed by M4** — its three questions do not depend on the
registry, and it remains the project's only honest adoption reading.

**This is the first reading taken after a lever was pulled.** The audit-complete claim was
published on 2026-11-14; thirteen days later nothing has moved. Added to the reading on 2026-11-27,
from GitHub's rolling 14-day traffic window: **12 repo page views from 7 uniques**, of which **3
views / 3 uniques on the day of the post**, referrers a Teams link-unfurl CDN (4/3) and
`github.com` (3/2) — **LinkedIn absent entirely.** That window cannot be reconstructed later, so it
is recorded with its date and will not be refreshed in place.

⚠️ **The clone count in the same API is not adoption and must not be read as it.** It reports 747
clones from 219 uniques, thirty times the unique viewers, and it tracks our own CI at roughly six
clones per workflow run (27 runs → 162 clones on 2026-11-20; two days with no runs → 2 clones
each). One chunk is unexplained — 42 clones on 2026-11-23 against zero runs — and is recorded as
unexplained rather than attributed.

🔴 **The deciding caveat: this zero is uninstrumented, and that is a defect rather than a result.**
The figures above cover `github.com` only. **The audit lives on Pages and is not in them** —
`audit.html` carries no counter, the explorer's counter has never once been read since it was
installed on 2026-08-05, and no post's reach has ever been recorded. So M5's three zeros are
consistent with *nobody read it* and with *it was read and ignored*, and this repository cannot
tell those apart. [ADR-0029](adr/0029-the-project-gets-the-clock-it-gave-the-registry.md)
(**Proposed**) puts meters before a dated measurement that can retire the project, on the model
ADR-0017 used for the registry.

---

## Track B · U1 — Say what each published figure rests on · ✅ **done 2026-08-22**

Every shard is partly bridged and the page does not say by how much. The corpus total is published
(**7 of 66** parameters drawn from the population they are used for) but the per-shard split is
not, and it is concentrated rather than spread: **four shards hold all seven and seven hold none.**
No shard is complete on the cell it is named after.

The page publishes each parameter's bridge flag, and — for impact only, and only above 50% — the
maximum's share of the figure. **Nothing joins the two.** So a reader cannot learn how much of a
figure rests on anchors measured somewhere other than their cell, and the frequency side carries no
weighting at all. That join is [finding 10](FINDINGS.md): no shard is well anchored on both
families, and the strong sides never coincide.
[ADR-0016 part 3](adr/0016-the-audit-is-the-product.md) classifies correcting it as correctness, on
the narrow ground that a published count misdescribing the figure beside it is an inaccuracy in
something already shipped rather than a new surface.

**Done:** each of the eleven items states its own composition, per family and never blended, and
tests fail if the payload goes null, if the template stops reading it, or if it fails to serialise
into the page.

**And it travels.** Every anchor has had a `[cite]` since v0.4.0; the modeled average never did, so
the one number most likely to reach a slide was the only one that copied bare. `[cite figure]`
emits the figure with what it rests on, pinned to the release — and returns nothing at all when the
composition is missing, so there is no code path that copies the number alone. That is
`composition_direction.md`'s second decision (the unbacked portion is stated, never blended) applied
to the copy path, which is where a screenshot's honesty is actually decided.

**Deliberately not built:** an `RS:cell(...)` identifier and resolver. A cell identifier earns its
keep only when a reader can name a cell we have never published, which is **U2** and is gated. For
the eleven we do publish, the shard id plus the pinned release already identifies the figure and
`citeURL` already pins it.

## Track B · U2 — An answer for a cell we have never published · 🔴 **declined 2026-08-23**

**Recommended for closure by [ADR-0019](adr/0019-borrowing-cannot-answer-an-unpublished-cell.md),
on a measurement rather than an argument.** Nearest-shard borrowing would turn **456** unanswerable
cells into **456 relabelled copies of 11 numbers** — the ceiling is structural, because a borrowed
answer is some shard's answer and ADR-0016 part 2 freezes the shard count. Worse, **59%** of those
cells have no single nearest shard, so the figure a reader receives falls to a tiebreak with no
evidentiary meaning. Sector-weighting makes it worse.

**It was declined on what the answers would say, not on whether it was permitted.** The ADR-0009
amendment was available — the specificity inversion is a defect measured in our own data. The
failure condition ADR-0018's amendment required was stated first, and it fired before a line was
written. `engine/borrowing.py` keeps the measurement, with tests that fail if the numbers move.

**The defect it would have addressed is still real and now has no scheduled remedy:** a reader who
names one facet is answered 17 of 17 times, and one who names all four is answered 4 of 192. Of the
539 nameable cells, **84.6%** answer nothing at all, and that share is unchanged by this decision —
declining a remedy does not shrink the defect, it just stops pretending one is queued. What
would change it is in the ADR — more shards, a reader-chosen donor, or evidence declared per cell.

## What this roadmap declines

Recorded rather than left implicit, because every one of these is a good idea and good ideas are
how this project loses focus. [ADR-0009](adr/0009-what-riskshard-is-and-is-not.md): *a new declared
axis may only be born from a defect measured in our own data, never from a good idea about
measurement.*

- **More shards, countries, or threat families.** Coverage is not the constraint; the audit is.
- **New emergent scenario families** — AI-as-liability, systemic loss, regulatory loss.
  [Archived here](internal/declined_emergent_risk_scenarios.md) with the reasoning intact.
- **A better engine, or engine features.** It exists to expose defects in the anchors, and it does
  that already. [ADR-0016 part 3](adr/0016-the-audit-is-the-product.md) freezes it to bug fixes and
  correctness; its 2026-08-22 amendment draws the line at the **published cell** — repairing a
  disclosure the page already attempts is correctness, producing a figure for a cell we have never
  published is not.
- **A CRQ methodology.** ADR-0009 settled it.
- **Bringing back the reader-target selector.** [ADR-0018](adr/0018-the-target-selector-failed-measurement.md)
  retired it on a measurement and set two conditions for reconsidering, **both still false**: no two
  facet values may each answer alone and answer nothing together (60 pairs do), and a majority of
  targets must answer something (83 of 539 do, which is 15%). Neither moved in this arc.

  **The 2026-08-22 amendment scopes those two conditions to that control** — a selector whose answer
  can be empty — rather than to reader-supplied targets in general. A design that never returns
  nothing does not satisfy them (borrowing an anchor does not make a parameter measured on the
  reader's cell) and does not inherit them either; it owes its own failure condition instead, which
  is what gates U2 above. **Coverage still has to move for the selector, and coverage is not what
  this roadmap is buying.**
