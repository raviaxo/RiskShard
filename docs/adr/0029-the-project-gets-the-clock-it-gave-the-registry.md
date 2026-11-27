# ADR-0029 — The project gets the clock it gave the registry

- **Status:** **Proposed** (2026-11-27) — records intent and a recommendation; only the repo
  owner moves it to Accepted
- **Date:** 2026-11-27
- **Deciders:** repo owner
- **Extends:** [`0016-the-audit-is-the-product.md`](0016-the-audit-is-the-product.md) — this
  answers its open question 2 by giving it a date instead of leaving it to judgment
- **Models itself on:** [`0017-the-kill-criterion-gets-a-clock.md`](0017-the-kill-criterion-gets-a-clock.md)
  (metrics unchanged, a date, one amendment only, the uninformative case settled in advance) and
  [`0022-the-second-kill-metric-gets-a-meter.md`](0022-the-second-kill-metric-gets-a-meter.md)
  (a metric without a meter is a number nothing generates)
- **Related:** [`0025-the-registry-trial-is-retired.md`](0025-the-registry-trial-is-retired.md)
  (the retirement *shape* this ADR borrows), [`0009-what-riskshard-is-and-is-not.md`](0009-what-riskshard-is-and-is-not.md)
  (scope gate), [`0021-track-b-is-closed.md`](0021-track-b-is-closed.md) (what closing a track
  looks like)

## Context

**The roadmap is finished.** Track A: M1 done (the audit is complete, of the obtainable corpus),
M2 done, M3b retired with the registry, M4 done. Track B closed by ADR-0021. Of the five Track A
milestones, **the two that remain — M3 and M5 — are the only two this repository cannot execute.**
M3 needs one person outside the project to produce one audit row. M5 asks whether anyone has cited,
disputed, or applied the standard.

ADR-0016 made the audit the only growth surface on the argument that it was *finishable by one
person*. It was, and it got finished. That ADR rejected "stop the project" on three grounds:

| ADR-0016's ground for continuing | status 2026-11-27 |
| --- | --- |
| the audit is finishable by one person | **resolved — it was, and it is finished** |
| two independent practitioners said the gap is real, unprompted | standing, n=2, both in 2026-09 |
| the audit is a genuinely unfilled gap worth filling | **never tested** |

**The third is the whole bet, and it has no clock.** ADR-0017 gave the registry a dated
pre-commitment and executed it on schedule with no sunk-cost argument, which is the most credible
governance act in this repository. The project itself was never held to the same standard.

### What was measured on 2026-11-27, and the date matters because the window rolls

The audit-complete claim — the first adoption lever pulled since both ADR-0012 kill metrics read
zero — was published to LinkedIn on **2026-11-14**. Thirteen days later:

| | measured 2026-11-27 | instrument |
| --- | --- | --- |
| M5 · cited by anyone who is not us | **0** | hand-checked |
| M5 · a row disputed | **0** | hand-checked |
| M5 · the standard applied to a source we did not read | **0** | hand-checked |
| stars / forks / watchers | **4 / 0 / 0** | GitHub API |
| external pull requests | **0** of 206 — 200 the owner's, 6 Dependabot | GitHub API |
| issues or discussions from anyone but the owner | **0** of 15 | GitHub API (both authoring handles are the owner's) |
| repo page views, 14-day window | **12 views, 7 uniques** | GitHub traffic API |
| repo page views on the day of the post | **3 views, 3 uniques** | GitHub traffic API |
| referrers, 14-day window | a Teams link-unfurl CDN (4/3) and `github.com` (3/2) — **LinkedIn absent** | GitHub traffic API |

**The 14-day traffic window is not reconstructable later**, so this reading carries its
measurement date rather than being treated as current, per `AGENTS.md`.

### The clone count is not adoption, and saying so is the point

The same API reports **747 clones from 219 unique cloners** in the window — thirty times the
unique *viewers*. Read as adoption it would be the best news this project has ever had. It is our
own CI.

Clones track workflow runs at roughly six per run: 27 runs → 162 clones (2026-11-20), 16 → 153
(11-21), 18 → 115 (11-22), 10 → 55 (11-26), 4 → 20 (11-24); and on the two days with no runs at
all, 2 clones each. **One chunk is unexplained** — 42 clones on 2026-11-23 against zero workflow
runs — and is recorded as unexplained rather than attributed.

This is logged because a clone count is exactly the shape of number this project keeps catching:
large, flattering, and measuring something other than what it appears to measure.

## The problem this ADR has to be honest about

**"Nobody has read it" and "it was read and ignored" are the same zero, and this repository cannot
currently tell them apart.** That is not a conclusion about the audit. It is a missing instrument,
and it is the reason this ADR cannot simply apply ADR-0017 §4 and retire the project today.

Three surfaces could have received a reader, and **none of the three can answer**:

| surface | what it is | instrumented? |
| --- | --- | --- |
| `audit.html` on Pages | **the product** — the README's first link, the thing ADR-0016 says RiskShard *is* | **no counter at all** |
| the explorer (`docs/index.html`) | the demonstration, which ADR-0016 demoted | GoatCounter since 2026-08-05 — **never once read** |
| the LinkedIn post | the only lever pulled | reach never recorded; `snapshots/` is empty |

**The counter is on the surface ADR-0016 demoted and absent from the surface it promoted, and the
gap is ten days wide.** [#109](https://github.com/raviaxo/RiskShard/pull/109) installed the counter
on **2026-08-05** for a reason it stated plainly — *"the explorer is the landing page for all launch
traffic, and GitHub Pages has no analytics; the funnel from post to page was invisible."*
**ADR-0016 moved the product to the audit on 2026-08-15.** The instrument stayed where it was. The
funnel it was built to watch now runs to a different page, and in the three and a half months
since — including the 2026-11-14 post, which is precisely the post-to-page funnel it was installed
for — **nobody has read it once.**

The
GitHub figures above cover `github.com` only; the audit lives on `github.io` and is **not** in
them, so the 7 uniques bound the repo page and say nothing about readers of the audit itself.

**Reader contact is unmeasured, not zero.** Every prior reading of M5 — including ADR-0016's own
shape diagnosis, which used zero adoption as corroboration — has treated an uninstrumented zero as
informative. It is not, and the project that generates its restart point, pins its README figures
to the tools behind them, and proves its guards with a mutation probe has **zero instrumentation on
the only axis that decides whether it should continue.**

ADR-0017 §4 pre-settled that an uninformative metric is not grounds for extension. Applied here it
would retire the project on a bet never tested — which ADR-0017 itself called *"a result we would
not believe … the worst outcome of the three, because it looks like evidence and is not."*

## Recommended decision

**The project keeps M5's three metrics unchanged, builds their meters first, and then gets one
dated measurement that can retire it.**

### 1. The metrics do not change

M5's three questions stand exactly as published: **cited, disputed, applied.** They are the right
test and lowering the bar is not on the table — as in ADR-0017, the complaint is about the clock
and the instruments, not the test.

### 2. The meters come before the clock, and the clock does not start without them

ADR-0022's lesson, one level up: a criterion whose meter does not exist measures nothing, and
ADR-0017 spent eleven weeks printing one of two metrics while believing it printed both. Required
before the clock starts:

- **a counter on `audit.html`** and on the report pages — the same GoatCounter already on the
  explorer, so no new dependency and no new third party;
- **the explorer's existing counter actually read**, with the reading recorded and dated;
- **the reach of any post recorded in `snapshots/`** at the time it is posted, since it cannot be
  recovered afterwards.

**The privacy question is already decided for this exact tracker, which makes this cheap.**
[#109](https://github.com/raviaxo/RiskShard/pull/109) cleared GoatCounter on 2026-08-05 on recorded
grounds — no cookies, no fingerprinting, no personal data, open source, fails silently if
unreachable, local previews excluded, one script tag, no visual change — on the same Pages site.
Extending it to `audit.html` applies an existing decision to the page that inherited the role it
was made for; it is **not** a new third party and **not** a new category of processing.

⚠️ It is still a change to a public surface, so it is recorded and takes the gates rather than
being treated as housekeeping — but the bar it has to clear has already been cleared once, with
reasons, by the owner.

### 3. The measurement point is a date: the first release cut on or after 2026-03-01

A date, for ADR-0017's reason — a count of releases is under our own control and a criterion an
author can satisfy by tagging is not a criterion. **2026-03-01** gives roughly one full quarter of
*instrumented* reader contact from today, and it is the first window in this project's life in
which the audit is complete, published, announced and measurable at the same time. The eleven weeks
ADR-0017 allowed were for an audit that was not yet finished.

### 4. The outcomes are pre-decided now, not on the day

This is where this ADR must differ from ADR-0017 §4, because by the measurement point the
uninformative case will have been removed:

- **Reader contact is material and M5 still reads zero** → that is a genuine negative on the bet.
  The project retires in ADR-0025's shape: the audit is frozen as a complete, citable, pinned
  artifact with no queue, the citations keep resolving, the maintenance treadmill stops. Nothing is
  deleted.
- **Reader contact is near nil** → the bet failed on *distribution*, not on the artifact, and that
  is a different finding. The recorded outcome is **not** a further extension of this clock: it is
  to convert RiskShard to the standing it already de facto has — a finished reference and a
  demonstrated governance practice — and to stop scheduling product work against an adoption
  hypothesis nobody is testing.
- **Any one of the three metrics moves** → the bet is live, ADR-0016's freeze is re-decided on
  real reader evidence for the first time, and its open question 2 gets answered rather than dated
  again.

### 5. One amendment only

As ADR-0017 §3: this does not move twice. A pre-commitment amended twice is a preference with
paperwork.

### 6. The window requires outbound work, or it measures nothing

A quarter of instrumented silence proves nothing if nothing is put in front of anyone. **This is
in tension with the operator's own standing rule that an empty queue is audited internally and
never resolved by reaching for external engagement** — a rule that has held for the last three
empty-queue sessions and is the reason three of the last four work items were governance over
governance. The rule is the operator's, not this repo's, so this ADR does not amend it; it records
that **the clock is void if the rule holds for the whole window**, and leaves the choice where it
belongs.

## Consequences

- **The project acquires the thing it has required of every sub-component since ADR-0012:** a
  dated, pre-committed end condition it did not choose after seeing the result.
- **One new instrument, no new growth surface.** A page counter adds no row to the audit and no
  parameter to the engine, so ADR-0016 part 1's test is not engaged. It exists to make an existing
  published zero *mean* something — ADR-0009's first category, applied to a claim about the
  project rather than about a loss figure.
- **The dated-commitment class gets a reader.** Two pre-commitments have now fired with nobody
  watching: M3b (eleven days) and ADR-0016's breadth fork (six days, recorded today). This ADR adds
  a third dated commitment and would repeat the defect without one, so the watcher is queued as its
  own objective in [`NEXT_STEPS.md`](../internal/NEXT_STEPS.md). **Six classes of fact in this repo
  have an automated owner; dated decisions have none.**
- **A retirement is a publishable result, and an unflattering one this project can state** — the
  same posture ADR-0017 §4 took and ADR-0025 executed.
- **This is the second framing correction of the project's own shape**, after ADR-0016. The rate is
  what publishing your reasoning looks like; both were argued from measurement.

## Alternatives considered

- **Retire now, applying ADR-0017 §4 literally.** Defensible on the letter: seven and a half
  months, every adoption metric zero, and §4 already refused "nobody knew" as grounds for
  extension. **Rejected** because §4 was written about one component inside a project that was
  still building its product; the product is now finished and has never been instrumented for a
  single day. Retiring here produces the result ADR-0017 named as the worst available — one that
  looks like evidence and is not.
- **Leave it open with no clock.** The status quo, and the honest description of it is that the
  project would decide its own continuation by drift. **Rejected**: it is precisely what ADR-0012's
  kill criterion existed to prevent one level down, and the last three sessions show the failure
  mode — an empty queue reliably produces governance-over-governance rather than a decision.
- **Set the clock but skip the meters.** Cheaper and faster. **Rejected outright**: it reproduces
  ADR-0017's own documented failure, where the consequence "the doctor keeps printing both counts"
  was aspirational for six weeks. A clock over an uninstrumented metric fires on noise.
- **New metrics — traffic, stars, impressions.** **Rejected.** Those are reader *contact*, which
  §2 makes a precondition, not a measure of whether the standard was adopted. Promoting them to
  metrics would be moving the bar, which ADR-0017 called the indefensible version of its own
  amendment.
- **Declare RiskShard a portfolio asset now and close it as a product.** Possibly the truest
  reading already: the realised value is a finished reference plus a demonstrated governance
  practice, and the operator's own comparison is stark — a community-venue announcement measured
  2.1k impressions against single digits for product posts. **Not rejected, deferred to §4**, which
  reaches it on a measurement instead of an impression. Recorded because it deserves to be, as
  ADR-0016 recorded "stop the project."

## Open questions

1. **Is there any reason the #109 clearance should not extend to `audit.html`?** On the record
   there is not — same tracker, same site, same stated purpose, and the audit is the page that
   inherited the role #109 was written for. Asked anyway rather than assumed, because a page whose
   entire claim is evidence discipline carrying *any* tracker is a fair objection and it is the
   owner's to make. **If the answer is no, the honest consequence is that reader contact stays
   unmeasurable and §4's second branch is reached by default** — which should be recorded as a
   choice, not arrived at silently.
2. **Do the shards retire?** ADR-0016's open question 2, still open, now routed to a date rather
   than to judgment. §4's first branch would retire them with the project; its third would reopen
   the question on evidence.
3. **What is the explorer's existing GoatCounter reading?** Unknown at the time of writing: the
   dashboard requires the owner's session and two browser attempts failed to attach. It is the only
   reader-contact data this project has ever collected, it has been collecting since **2026-08-05**,
   and **nobody has read it once in the three and a half months since.** It may answer §4 on its
   own, and it is a thirty-second check rather than a work item.
