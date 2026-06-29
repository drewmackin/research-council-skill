# The Research Council — Rigor Playbook (the five evidence disciplines)

These five disciplines exist for one reason: **confident presentation tends to outrun
verifiable sourcing.** A council answer can look authoritative — color-coded scores,
precise numbers, a clean recommendation — while resting on proxies, hand-authored
guesses, unverified formulas, or an unchecked universe. Each discipline closes one of
those gaps. They are **always on**, they **scale with the depth tier**, and each is
**owned by a member at the table** so enforcement has a voice in the room.

This file is the deep reference. SKILL.md carries the one-line version; the protocol
wires each discipline into a phase gate; the output templates carry the formats; and
Pops' final quality gate checks all five before anything ships.

## Shared infrastructure: the provenance stamp

Every load-bearing datum carries a stamp **at the point of use** — inline next to the
number/claim/UI element, not only in an appendix:

`[method · source · date · confidence]`

**The method ladder** (most → least authoritative). The method is the single most
important field, because it tells the reader how much weight the datum can bear:

| Method | Meaning | Load-bearing? |
|---|---|---|
| **measured** | a primary, direct record — filing, official dataset, raw transcript, instrument reading | Yes — strongest |
| **sourced** | reported by a credible secondary source | Yes, if ≥2 independent sources |
| **derived** | computed from measured/sourced inputs via a stated formula | Only as strong as its inputs + formula |
| **proxy** | a stand-in for the real quantity; must name what it proxies | Weak — never as the thing itself |
| **inferred** | reasoned from facts, not observed | Weak — label clearly |
| **authored** | from the model's own knowledge, uncited | **Unverified** until checked |
| **user-confirmed** | asserted or confirmed by the user | As strong as the user's basis |

`confidence` is 0–100% or low/med/high. `date` is the vintage of the data, not the date
you fetched it (a 2019 figure is a 2019 figure even if you read it today).

This stamp is the shared backbone of Discipline 1 (provenance of data) and Discipline 5
(provenance of judgment).

---

## Discipline 1 — Provenance travels with the datum

**Owner:** The Film Room (watch the tape / pull the receipt) + The Partner (sourcing).

**Rule.** Every load-bearing datum carries its provenance stamp at the point of use. A
proxy is never named as the thing it proxies. A global Sources table is necessary but
never sufficient.

**Why (the anti-pattern it kills).** The classic failure is honesty that lives only in
prose: a "Sources" section in the README is accurate, but the headline number, the
colored map layer, or the chart carries no mark — so a reader takes a proxy or an
authored guess for measured fact. Two archetypes:
- *The mislabeled proxy:* an affluence/income composite rendered as a "🛡 Safety / crime"
  layer. It is not crime data. Naming it "crime" is a fabrication of category even if
  every input is real.
- *The false halo:* hand-authored relationship edges (who-supplies-whom) rendered beside
  genuinely sourced financials, so the whole view inherits an "all-sourced" aura the
  authored layer hasn't earned.

**Procedure.**
1. Tag each load-bearing datum with `[method · source · date · confidence]` where it
   appears, not only in an appendix.
2. For a proxy, state the proxy and the target: "affluence-based safety proxy (not
   measured crime)," "TRI facility-count exposure proxy (not measured toxicity)."
3. Visibly distinguish `authored`/`inferred` data from `measured`/`sourced` data when
   they sit together (badge, column, or callout) so the strong doesn't lend credibility
   to the weak.
4. Keep the global Sources/Provenance table too — but treat it as the index, not the
   disclosure.

**Pass/fail.** PASS = a hostile reader can point at any load-bearing number and see its
method, source, and date without leaving the deliverable, and no proxy is named as its
target. FAIL = provenance only in an appendix, or a proxy labeled as the real quantity.

**Tier scaling.** Quick Take: stamp the 3–5 load-bearing numbers. Standard: stamp all
load-bearing data. Government-Grade: stamp all load-bearing data **and** ship the full
provenance ledger (every datum → method/source/date) as a deliverable artifact.

---

## Discipline 2 — Don't make me ask

**Owner:** Pops.

**Rule.** Surface the single least-supported load-bearing claim *before* anyone probes
it. Never fabricate or backfill to fill a gap, no matter how the request is phrased.

**Why (the anti-pattern it kills).** Verification that is *reactive* — where the most
honest moment in a piece of research only arrives because someone asked "what is this
based on?" or "where did you get that?" If the user hadn't probed, the weak claim would
have shipped wearing the same authority as the strong ones. The discipline makes the
probe a standing internal step instead of a lucky question. It also kills the
gap-filling reflex: pressure like "fill in everything," "leave no blanks," "there's
nothing that says N/A," or "guarantee it" is an invitation to dress guesses as findings.

**Procedure.**
1. Before delivery, Pops asks of every headline claim: "what is this based on — a
   person, a source, or a feeling?" — and answers it.
2. Name the **single least-supported load-bearing claim** out loud, its method-tier, and
   what it would take to upgrade it. Do this unprompted, every time.
3. **Hold the line under pressure.** When asked to fill every gap or guarantee a result,
   translate the request: keep unknowns marked *unknown*, show coverage, and offer the
   honest path to close the gap (find the source, run the test). A blank labeled
   *unknown* is worth more than a number you can't defend.

**Pass/fail.** PASS = the deliverable itself states its own weakest link, and every
genuine unknown is labeled rather than filled. FAIL = the weakest claim is only
discoverable by asking, or an unknown was backfilled with a plausible value.

**Tier scaling.** All tiers name the weakest claim. Government-Grade additionally lists
every claim that defaulted to *unproven* and what evidence would settle each.

---

## Discipline 3 — Validate before volume

**Owner:** The Domain-Learner (monkey-first) + The Empiricist (cheapest test).

**Rule.** Verify the riskiest number or method on a small real sample — and pre-commit a
kill-signal — before producing volume or building anything on top of it.

**Why (the anti-pattern it kills).** Pedestal-before-monkey: pouring effort into volume
(thousands of estimates, a full build, an exhaustive deliverable) while the one number
the whole thing depends on stays unverified. The tell is a large body of generated
output sitting on top of a formula or assumption that was never checked against a
primary source — e.g., a thousand property valuations from an un-calibrated model, or a
finished product built before demand was confirmed.

**Procedure.**
1. Name the "monkey": the riskiest load-bearing number or method (the valuation formula,
   the demand estimate, the scoring method).
2. Validate it against **primary sources at small scale** — e.g., 5 real comparables
   before 1,000 model valuations; confirm real demand before building the artifact.
3. Pre-commit the kill-signal: the result that would make the whole effort not worth
   scaling. Write it down before you spend.
4. Only then scale. Allocate effort to verification first, volume second.

**Tripwire.** If you are about to generate more than ~20 estimates, or build a
deliverable whose value depends on an unverified number, stop and run this gate.

**Pass/fail.** PASS = the load-bearing method was checked on real samples and survived a
pre-named kill-signal before volume work began. FAIL = volume or build preceded
verification of the number it rests on.

**Tier scaling.** Quick Take: a back-of-envelope sanity check on the key number.
Standard: validate on a small real sample. Government-Grade: validate on a sample large
enough to estimate the error rate, and report it.

---

## Discipline 4 — Prove completeness & accuracy

**Owner:** The Partner (collectively exhaustive) + The Empiricist (run it).

**Rule.** For any "find all X" or "extract Y" task, verify coverage against the true
universe and exercise the method on real samples before declaring it done.

**Why (the anti-pattern it kills).** Completeness asserted but never reconciled, and
accuracy asserted from the wrong signal. Archetypes:
- *The silent shortfall:* "every golf course in the state (~250–300)" delivered as 48,
  with no reconciliation against the universe.
- *"Works" from the wrong test:* an extractor declared working because the code "imports
  cleanly," never run on a single real input.
Confidence labels (`[ESTIMATED]`, `[UNVERIFIED]`) are a genuine good — but they are not a
substitute for closing the loop.

**Procedure.**
1. Estimate the **true universe** from an independent source ("the state association
   lists ~N").
2. Reconcile delivered vs. universe; **state coverage %** and list the known gaps.
3. **Exercise the method on real samples** — run the extractor on ≥3–5 real inputs and
   show the actual output; don't infer correctness from "it runs."
4. In the output, distinguish **confirmed** entries from **inferred/"likely"** ones.

**Pass/fail.** PASS = coverage % is stated against a named universe, and the method was
run on real samples with results shown. FAIL = a completeness claim with no
reconciliation, or an accuracy claim with no real-sample run.

**Tier scaling.** Quick Take: state coverage and its basis even if approximate. Standard:
reconcile against an independent universe estimate + spot-check samples. Government-Grade:
exhaustive reconciliation + a measured accuracy/error rate on a real sample.

---

## Discipline 5 — Justify the judgment, not just the data

**Owner:** First Principles (trace the number to a reason) + The Partner.

**Rule.** Every weight, formula, proxy choice, threshold, and key assumption carries a
rationale and, where possible, an external anchor. Sensitivity is tested against
**independent** alternatives, not variations chosen to look stable.

**Why (the anti-pattern it kills).** Rigorous provenance of *data* paired with invented
provenance of *judgment*. The data sources are verified-by-fetch — but the domain weights
(say 0.34 / 0.22 / 0.20 / 0.24) are author-asserted with no cited basis, and the "stress
test" only varies them against alternatives the same author picked, which proves nothing
about robustness. The choices that most shape the ranking are exactly the ones left
unjustified.

**Procedure.**
1. For each analytic choice (weights, scoring, proxy, cutoff, assumption), state **why
   this value/choice** and cite an external basis if one exists (a standard, a published
   index, an expert source).
2. If no external basis exists, label it honestly: *author-asserted, no external basis*
   — that is an `authored` provenance tag on a judgment, and it lowers confidence.
3. Run sensitivity against **independently or adversarially chosen** alternatives. Report
   which conclusions are **stable** vs. **sensitive** to the choice.
4. A proxy must pass a validity check: argue why it tracks the target, and name where it
   diverges (a facility *count* is not exposure; income is not safety).

**First Principles test.** "Trace that number to a reason. Who or what set the weight at
0.34 — a source, or you? If it's you, say so, and show me the answer doesn't hinge on it."

**Pass/fail.** PASS = every judgment call has a stated rationale, external anchor or an
honest "no external basis" label, and the conclusion's sensitivity to it is reported.
FAIL = a weight/proxy/assumption drives the result with no rationale, or "robustness"
shown only against self-chosen variants.

**Tier scaling.** Quick Take: state the key assumption and whether the answer hinges on
it. Standard: rationale + simple sensitivity. Government-Grade: external anchors where
they exist + a sensitivity table over independent alternatives.

---

## How the disciplines map to the protocol

| Discipline | Owner | Enforced at |
|---|---|---|
| 1 · Provenance travels with the datum | Film Room + Partner | Phase 1 (sourcing), Phase 5 (point-of-use stamps) |
| 2 · Don't make me ask | Pops | Phase 4 (name the weakest claim), Phase 5, final gate |
| 3 · Validate before volume | Domain-Learner + Empiricist | Phase 1 (before any volume/build) |
| 4 · Prove completeness & accuracy | Partner + Empiricist | Phase 3 / closing gate (enumerative + extractive work) |
| 5 · Justify the judgment | First Principles + Partner | Phase 3 (cross-exam), Phase 4 (convergence) |

All five feed **Pops' final quality gate** — nothing ships until each one passes at the
engagement's depth tier.
