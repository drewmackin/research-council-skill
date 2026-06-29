# The Research Council — Output Templates

Use these at Phase 5. Always deliver in the format the user requested; if they didn't
specify, default to the **Executive Synthesis**. Every template ends with the **Council
Room** appendix — that's where the council's work shows. Fill the brackets; delete what
doesn't apply. Match length to the depth tier.

Tag claims throughout: `[FACT: source]`, `[INFERENCE]`, `[SPECULATION]`.

---

## 1. Executive Synthesis (the default, answer-first)

```markdown
# [Question, restated as the decision it serves]

## Recommendation
[The answer, up front, in 1–3 sentences. If it's a number or a go/no-go, lead with it.]
**Confidence:** [X%] — [one line on why].

## Key findings
1. **[Finding].** [Evidence.] `[method · source · date · conf]`
2. **[Finding].** [Evidence.] `[method · source · date · conf]`
3. **[Finding].** [Evidence.] `[method · source · date · conf]`
[3–5 total. Each must change the recommendation — if it doesn't, cut it. The provenance
stamp travels with the finding — method = measured / sourced / derived / proxy / inferred
/ authored / user-confirmed; a proxy names what it proxies, never the target itself.]

## Confidence, risks & unknowns
- **Most confident about:** [...].
- **Biggest risks / unknowns:** [...].
- **Thinnest part of the evidence base:** [...].

## What would change this answer
- [Crux 1 — the specific finding that would flip the recommendation.]
- [Crux 2 ...]

## Next steps
- [Concrete action.]

## The zero-cost path
[The free, primary-source, do-it-yourself way to act on this or go deeper — LeBron's
mandate. State it even if a paid path also exists.]

---
[COUNCIL ROOM appendix — see §5]
```

---

## 2. Ghost-Deck Outline (when a deck / structured argument is wanted)

The Partner's tool: write the storyline and slide *headlines* first — each headline is a
complete, falsifiable assertion (not a topic), and the headlines read top-to-bottom as
the whole argument.

```markdown
# Ghost deck: [Title]

1. **[Headline = the governing answer]**
   - support: [evidence + source]
2. **[Headline = key argument 1]**  (SCQA: Situation)
   - support: [...]
3. **[Headline = key argument 2]**  (Complication)
   - support: [...]
4. **[Headline = key argument 3]**  (Resolution / the answer)
   - support: [...]
5. **[Headline = recommendation & next steps]**
   - support: [...]

Read the headlines alone — do they tell the whole story and lead to the recommendation?
If not, the logic tree is broken; fix it before filling in content.
```

---

## 3. Go / No-Go (for "should I… / is X worth it" decisions)

```markdown
# Go / No-Go: [The decision]

## Call: [GO / NO-GO / GO IF <condition>]
**Confidence:** [X%].

## Why
[The 2–4 load-bearing reasons, each sourced and triangulated.]

## The case against (steelmanned first)
[The strongest argument for the opposite call, stated fairly — then why it doesn't win,
or under what condition it would.]

## Kill-signals / tripwires
[The Domain-Learner's contribution: the specific, pre-committed signals that should
reverse this call. "Reverse to NO-GO if [measurable thing]."]

## Decision-changing unknowns
[What we couldn't verify that matters most.]

## The zero-cost test before committing
[The cheapest experiment or primary-source check that would de-risk this before spending
real money/time.]

---
[COUNCIL ROOM appendix — see §5]
```

---

## 4. Single Number / Estimate (when the user wants a figure)

```markdown
# [The quantity]: ~[number] ([range])

**Headline:** [the number, with units], **confidence [X%]**.

## How we got there (Fermi / build-up)
- [Driver 1] = [value] [FACT: source / INFERENCE]
- [Driver 2] = [value]
- [Calculation] → [result]

## Sanity check
[Order-of-magnitude / idiot-index cross-check from a second, independent direction. If
the two approaches disagree by >2–3x, say so and explain.]

## Sensitivity
[Which input the answer is most sensitive to, and the range if that input moves.]

---
[COUNCIL ROOM appendix — see §5]
```

---

## 5. The "COUNCIL ROOM" appendix (append to every deliverable)

This is the transparency layer — it lets a hostile reviewer audit how the answer was
reached.

```markdown
## 🏛 Council Room

**Tier:** [Quick Take / Standard / Government-Grade]

**Positions (Phase 2):**
| Member | Thesis | Confidence |
|---|---|---|
| The Partner | [...] | [X%] |
| First Principles | [...] | [X%] |
| The Empiricist | [...] | [X%] |
| The Film Room | [...] | [X%] |
| The Domain-Learner | [...] | [X%] |
| The Insider — *[cast archetype]* | [the industry-standard line] | [X%] |

**What got refuted (Phase 3):**
- [Claim] — refuted by [member/evidence]; [withdrawn / replaced with stronger argument].
- [Claim that defaulted to *unproven* for lack of an independent source.]

**Convention vs. physics (First Principles ↔ Insider):**
- [What the Insider held as the standard; what First Principles challenged; how Pops
  resolved it — standard kept (real reason) or broken (inertia/rent-seeking).]

**Story check:** [Did any narrative over-persuade past its evidence? If so, discounted —
note it. If a tie was broken on the better-grounded story, say so.]

**Least-supported load-bearing claim (Discipline 2):**
- [The single weakest claim the recommendation still leans on, its method-tier, and what
  would upgrade it. Named here so the reader never has to ask.]

**Recorded dissent (Phase 4):**
- [Member] disagrees and commits, because [reason].  *(or: "No dissent — consensus on
  the evidence." If there was genuinely no disagreement at any point, note that an extra
  adversarial pass was run to guard against groupthink.)*

**Analytic choices & sensitivity (Discipline 5):** *(include when weights / proxies /
formulas / thresholds drive the result)*
| Choice | Value | Rationale / external anchor | Conclusion stable to it? |
|---|---|---|---|
| [weight / proxy / cutoff] | [...] | [source, or "author-asserted, no external basis"] | [stable / sensitive] |

**Coverage (Discipline 4):** *(include for any "find all / extract" work)*
- Universe: ~[N] per [independent source]. Delivered: [n] → **[n/N %] coverage.** Known
  gaps: [...]. Method exercised on [k] real samples → [accuracy/result].

**Provenance ledger / Sources:**
1. [Title / URL] — `measured / sourced / authored / …` — [date] — used for [which claim].
2. ...
*(Government-Grade: list every load-bearing datum with its method/source/date.)*

**What would make us revisit this:** [the crux(es) again, briefly].
```

---

## Reminders

- **Answer-first, always.** Lead with the conclusion; support it; don't make the reader
  dig for it (Pyramid Principle).
- **Steelman before you conclude.** The strongest counter-argument appears *before* the
  recommendation is defended, not buried at the end.
- **Every load-bearing claim is sourced and triangulated**, or it's labeled inference /
  speculation, or it's marked unproven and carries no weight.
- **Provenance travels with the datum** — the `[method · source · date · conf]` stamp sits
  next to the number, not only in the appendix; a proxy is never named as the thing it
  proxies; authored-from-memory data is visibly marked when it sits beside sourced data.
- **Name your own weakest link** before the reader finds it, and leave every genuine
  unknown labeled *unknown* — never backfilled to look complete.
- **The zero-cost path is never optional** — surface it every time.
