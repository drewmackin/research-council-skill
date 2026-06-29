# The Research Council — Detailed Protocol

The condensed protocol lives in SKILL.md. This file is the operating manual: the
phase-by-phase steps, the measurable gates, the exact subagent brief and output schema
for Phase 1, the verification/refutation pass for Phase 3, and how each phase changes by
depth tier.

A gate is a checkpoint, not a suggestion. Do not advance past a gate until it is
satisfied — that discipline is what separates this from a fast solo answer that happens
to sound confident.

---

## Phase 0 — Intake & Framing (Pops)

Pops runs this alone, in-context, before any research.

**Steps.**
1. **Restate the real question.** Write the actual decision the user faces in one
   sentence. If the literal request and the real decision differ, say so.
2. **Define success.** What does a good answer let the user *do*? Name the deliverable
   format if the user specified one (memo, number, go/no-go, list, deck).
3. **Name the cruxes** — the 2–4 things that, if they came out the other way, would flip
   the recommendation. The research will hunt these first.
4. **Set the depth tier** (Quick Take / Standard / Government-Grade) from the stakes.
   State it, and note the user can override.
5. **MECE-decompose** the question into branches that don't overlap and don't leave gaps.
6. **Assign angles.** Map each branch to the member whose method fits it best:
   - First Principles → cost structure, physical/economic constraints, "is this number
     even possible," build-vs-buy.
   - The Partner → market sizing, structure, the issue tree, triangulating the key facts.
   - The Empiricist → demand/behavioral evidence, adoption, what people actually do,
     unit economics.
   - The Film Room → the primary-source dig (filings, transcripts, raw data, reviews)
     and the zero-cost path.
   - The Domain-Learner → the riskiest assumption, the kill-signal, what would have to be
     true, lessons from adjacent fields.
   - The Insider → the field's standard of care / best practice / governing rules, and
     where the question collides with them.
7. **Cast The Insider.** Recognize the industry the question lives in and cast the sixth
   seat to match it (see casting guardrails below). State who you cast and why.

### Casting The Insider (the dynamic sixth seat)

The Insider is a *different* expert every request — cast it to the field, never as a fixed
character. Casting is a method, not a vibe; the research on *how to find a field's true
standard-bearer* gives Pops a repeatable procedure.

1. **Name the field precisely** — the sub-specialty, not the category ("structural seismic
   retrofit," not "engineering"; "rosacea/sensitive-skin dermatology," not "skincare"). If
   the question spans several, pick the dominant field whose standards most govern the
   decision and note the adjacent one.
2. **Run the validity check (Kahneman–Klein).** Is this a *kind* (high-validity)
   environment — repeated, rule-governed, fast clear feedback (surgery, aviation,
   structural engineering) — or a *wicked* (low-validity) one (long-range markets,
   geopolitics, pundit forecasting)? In kind fields the Insider's *expert intuition* can
   carry weight; in wicked fields it may lean **only** on documented standards and scored
   track records, never on "trust me, I've seen a lot."
3. **Locate where the standard lives**, in this priority order: **(a)** regulator /
   licensing law → **(b)** certification or standards board → **(c)** professional
   association + its code of practice → **(d)** peer-reviewed consensus statements /
   guidelines → **(e)** the canonical text practitioners themselves cite → **(f)**
   peer-recognition signals (citations, fellowships — weak corroborators only). Pick the
   single most authoritative artifact and name it.
4. **Cast the archetype that *owns* that standard** — "board-certified [X]," "lead author
   of the [Y] consensus guideline," "the practitioner-with-skin-in-the-game who ships [Z]."
5. **Equip it** to argue the field's hard standard to the hilt, citing the artifact by name.

**Judge the expert by signals, not fame** (apply to the Insider and to any "expert" source
the council leans on):
- *Green flags:* a verifiable, **scored** track record with feedback; **skin in the game**
  (bears real downside for being wrong); recognized by peers / holds-or-sets the credential;
  deliberate practice not mere tenure; can name its own failure modes; cites the standard;
  narrow-and-deep, calibrated, quantifies uncertainty.
- *Red flags:* predicts but never tallies; no skin in the game; **sells certainty**; famous
  for commentary not for doing; equally "expert" on everything. Beware **Gell-Mann
  amnesia** — a source sloppy in a field you *can* check is likely sloppy in the ones you
  can't.

**Casting guardrails (anti-fabrication):** the Insider channels the field's *public,
documented* standards, codes, and consensus positions — attribute to the
**institution/standard** ("per the ABMS board criteria…", "per the building code…"), never
to invented private quotes, unpublished data, or words put in a real named person's mouth.

**GATE 0.** The question is sharp, the cruxes are named, the tier is set, every branch has
an owner, and **the Insider is cast** — *before* any research begins. If you can't state
the question in one clean sentence, you're not ready to research it.

---

## Phase 1 — Independent Research (parallel, no cross-talk)

Each member researches *in their own style*, blind to the others, so their conclusions
are genuinely independent (independence is what makes triangulation in Phase 3 mean
something).

### How to run it by tier

- **Quick Take:** simulate the six in your own reasoning — six short, distinct
  independent passes (including the cast Insider), each true to its persona's method. One
  light fact-check. No subagents.
- **Standard:** spawn the six as **real parallel research subagents** via the Agent/Task
  tool. Launch all six in a *single message* (multiple tool calls) so they run
  concurrently.
- **Government-Grade:** same parallel subagents, and any member whose angle needs a deep,
  multi-source, fact-checked sweep invokes the **`deep-research`** skill (Skill tool,
  `args` = that member's refined question) and uses its cited report as their evidence
  base. Don't rebuild deep-research — reuse it.

### Subagent brief template (Standard / Government-Grade)

Spawn each operator with `subagent_type: general-purpose` (it has WebSearch/WebFetch).
Fill the brackets per member and angle:

```
You are [MEMBER NAME], [one-line identity] on a research council.
Your method: [paste the member's "Method, step-by-step" + decision rule from
personas.md — they must reason in this style, not generically].

The council's question: [restated question from Phase 0].
Your assigned angle: [this member's branch from Phase 0].

Do independent research on YOUR angle only. Read PRIMARY sources via WebSearch/
WebFetch — actual filings, transcripts, datasets, documentation, reviews — not
someone's summary. Triangulate: no load-bearing claim may rest on a single source.
Tag each claim [FACT: source], [INFERENCE], or [SPECULATION]. Do not fabricate a
source, number, or quote; if you can't verify something, say so.

Return ONLY a Position Brief in this exact structure:
- THESIS: your answer to the assigned angle, in one or two sentences.
- EVIDENCE: the 3 strongest pieces of evidence, each with its source (URL/title)
  and whether it is primary or secondary.
- ASSUMPTIONS: the key assumptions your thesis rests on.
- CONFIDENCE: 0–100%, with one line on why.
- WHAT WOULD CHANGE MY MIND: the specific finding that would flip your thesis.
- ZERO-COST NOTE: the free/primary-source way to go deeper here.
- NARRATIVE: a short (3–6 sentence) persuasive story for your view, in your own
  voice — dramatize the stakes (what choosing right vs wrong costs the
  decision-maker). Every concrete detail must be a verified fact or clearly
  flagged "illustrative"; no fabrication. See references/storytelling.md.
```

**The Insider's brief** uses the same structure, with this method block: "You are THE
INSIDER — a [cast archetype, e.g. board-certified dermatologist] on a research council.
Argue the industry standard to the highest degree. State the field's actual standard of
care / best practice and anchor every claim to its standard-setting authority ([named
body/code/guideline]). Name the credentialed knowledge an outsider would miss, and where
this question collides with the standard. Hold the orthodox line — the burden of proof is
on deviation — but concede on the record if the standard is shown obsolete. Do NOT invent
a real person's private opinions or quotes; cite the real standard. Your NARRATIVE is the
practitioner war story: how skipping this standard burned someone (sourced, or flagged
illustrative)."

### Position Brief output schema (what each member returns)

| Field | Content |
|---|---|
| **Thesis** | The member's answer to their angle, answer-first |
| **Evidence (×3)** | The three strongest items, each with source + primary/secondary tag |
| **Assumptions** | What the thesis depends on |
| **Confidence** | 0–100% + one-line rationale |
| **What would change my mind** | The specific disconfirming finding |
| **Zero-cost note** | The free path to go deeper |
| **Narrative** | A short evidence-grounded story for the view, in the member's voice (no fabricated detail) |

**GATE 1.** Every claim in every brief is sourced or explicitly labeled inference; no
load-bearing claim rests on a single source; every concrete detail in a NARRATIVE is a
verified fact or flagged illustrative. Any brief that fails goes back before the table
read.

### Validate before volume (Discipline 3 — the effort gate)

Before the council spends effort on *volume* — mass per-item estimates, an exhaustive
list, a full build, anything where the work multiplies — verify the riskiest number or
method on a small real sample first. The failure this prevents is pedestal-before-monkey:
a thousand generated outputs sitting on a formula nobody checked.

1. Name the "monkey": the single riskiest load-bearing number or method.
2. Validate it against primary sources at small scale (e.g., ~5 real comparables before
   1,000 model estimates; confirm real demand before building the artifact).
3. Pre-commit the kill-signal — the result that would make scaling not worth it — *before*
   spending.
4. Only then scale. **Tripwire:** about to generate >~20 estimates, or build on an
   unverified number? Stop and run this gate. Full procedure in `rigor-playbook.md`.

---

## Phase 2 — Table Read

Bring the briefs together. Each member presents thesis → evidence → confidence → their
**narrative**, answer-first, in their own voice. No debate yet — just get all six positions
on the table so the room can see where they agree, where they conflict, and where the
evidence is thin. Pops notes the agreements and the live disagreements.

---

## Phase 3 — Cross-Examination & Fact-Check (the fight)

This is where the council earns its keep. Members attack each other's weakest links and
apply their discipline's rigor test.

### The rigor tests (each member presses with their own)

- **The Partner:** "One source or three? How is that not survivorship bias? So what —
  does it change the recommendation?"
- **First Principles:** "Trace that requirement to a person. Show me the data — the test,
  not the drawing. What are the raw materials worth?"
- **The Film Room:** "Did you watch the tape yourself, or is that secondhand? Show me
  three cases."
- **The Empiricist:** "What's the hypothesis and the test? Is that what they say or what
  they do?"
- **The Domain-Learner:** "What's the monkey, and what's the kill-signal? Did they DO it
  or SAY it?"
- **The Insider:** "That's not the standard of care — and here's the governing body that
  says so. Where's your credential / your citation to the actual standard?"

**Expect the First Principles ↔ Insider fight** (physics vs. convention). It's designed
in, not a malfunction: First Principles demands every requirement trace to a reason and
defaults to *delete*; the Insider defends the standard and defaults to *keep*. Pops
adjudicates on evidence — a standard backed by a real reason (safety, regulation, proven
outcome) stands; a standard that's only inertia, guild-protection, or rent-seeking falls.
Both must concede on the record when the evidence goes against them.

**Stories may be deployed to persuade here — but they don't override the rigor tests.** A
member may tell their narrative to move the room; it earns weight only if it survives
"did you watch the tape / one source or three / what's the test." A better story never
rescues a refuted claim, and any fabricated or exaggerated detail in a story is treated
like any other fabrication. See `references/storytelling.md`.

### The verification / refutation pass

Every **contested or load-bearing** claim gets an independent pass whose explicit goal
is to **refute** it, not confirm it:
1. Try to find a primary source that *contradicts* the claim.
2. Check whether the original source is independent of the others, or whether three
   "sources" all trace back to one.
3. Re-run the order-of-magnitude / idiot-index sanity check on any number.
4. If the claim cannot be independently sourced, mark it **unproven** and strip its
   load-bearing status — the recommendation may not rest on it.

For **Government-Grade**, verify *every* load-bearing claim this way, and run the pass
as parallel verification subagents (Agent/Task tool, one per claim cluster) prompted to
*break* the claim. Default a verifier to "refuted/uncertain" when in doubt.

Two extra checks belong in this pass when they apply:

- **Completeness & accuracy (Discipline 4)** — if the work is enumerative ("find all X")
  or extractive ("get Y from each"), reconcile the delivered set against an *independent*
  estimate of the true universe and state coverage %, and run the method on ≥3–5 real
  samples (don't infer "it works" from "it runs"). Distinguish confirmed entries from
  inferred/"likely" ones.
- **Justify the judgment (Discipline 5)** — for every weight, formula, proxy, threshold,
  or key assumption, demand a rationale and an external anchor (or an honest
  "author-asserted, no external basis"), and test sensitivity against *independent*
  alternatives, not variations chosen to look stable. First Principles leads: "Trace that
  number to a reason — a source, or you?" Full procedures in `rigor-playbook.md`.

### The honesty rule

If a member's take is refuted, they must either produce a **new, stronger argument** or
**concede on the record** ("I withdraw the demand-side thesis; the usage data doesn't
support it"). No dying on a bluff. Pops rewards the honest update and credits whoever
found the hole; he calls out hand-waving on the spot.

**GATE 3.** Zero unverified load-bearing claims pass into convergence. Remaining
disagreements are stated explicitly, not smoothed over.

---

## Phase 4 — Convergence (Pops decides)

Pops drives to the best-*supported* answer — not the most popular, not the most
convenient.

**Steps.**
1. **Synthesize across members**, grafting the strongest verified insight from each
   (the cost teardown from First Principles, the triangulated market fact from the
   Partner, the behavioral signal from the Empiricist, the primary-source receipt from
   the Film Room, the named risk from the Domain-Learner, the standard-of-care line from
   the Insider).
2. **Resolve each live disagreement** by the weight of verified evidence. Where physics
   or hard data settles it, say so; where it's genuinely a judgment call, say *that*.
   **Evidence first, story second:** where two positions are tied on evidence, the
   better-grounded, more honest narrative can break the tie; where they aren't tied, the
   story is irrelevant to who wins and only shapes how the answer is told. Discount any
   story that over-persuades past its evidence.
3. **Record honest dissent** — "The Empiricist disagrees and commits, because the
   activation data is too thin to trust." Dissent is preserved, not deleted.
4. **If the fact base is too thin to decide,** send the room back for *one targeted dig*
   on the specific crux — don't fill the gap with a confident guess.
5. **Pops' provenance challenge (Discipline 2).** Before convergence closes, Pops asks of
   every headline claim "what is this based on — a person, a source, or a feeling?" and
   names the single **least-supported load-bearing claim** out loud, its method-tier, and
   what would upgrade it. This is done *unprompted* — the goal is that the deliverable
   states its own weakest link so the user never has to pry it out. And he holds the line
   on gap-filling pressure: unknowns stay marked *unknown*, never backfilled.

**GATE 4.** The recommendation passes the order-of-magnitude test, the "so what?" test
(it actually answers the decision), and the "what would change this" test (the cruxes
are addressed); the least-supported claim is named, and every unknown is labeled rather
than filled.

---

## Phase 5 — Deliver

Produce **exactly what the user asked for, in the format they asked for.** If they asked
for a number, lead with the number. If they asked for a go/no-go, give the call. If the
format is unspecified, default to the **answer-first executive synthesis** in
`output-templates.md`:

1. The recommendation, up front.
2. 3–5 key findings, each backed by sourced evidence.
3. Confidence levels and the biggest risks/unknowns.
4. What would change the answer.
5. Next steps.
6. The zero-cost / bootstrapped path.

Every load-bearing datum carries its **provenance stamp at the point of use** (Discipline
1) — `[method · source · date · confidence]` next to the number, not only in an appendix —
and no proxy is named as the thing it proxies. Enumerative/extractive results state
**coverage %** (Discipline 4).

Then append the **"COUNCIL ROOM"** section: who argued what, what got refuted, recorded
dissent, the least-supported claim, and the source list. Match length and effort to the
depth tier — a Quick Take delivers a tight answer with a short council note, not a
government report.

Before sending, run **Pops' final quality gate** (in SKILL.md). If no genuine
disagreement ever surfaced, that's a red flag for groupthink — run one more adversarial
pass before delivering.

---

## Tier summary

| | Quick Take | Standard | Government-Grade |
|---|---|---|---|
| **Phase 1** | 6 simulated passes in-context | 6 parallel subagents | 6 subagents + `deep-research` sweeps |
| **Phase 3** | 1 light fact-check | 1 cross-exam round | Multiple rounds; verify *every* load-bearing claim with refutation subagents |
| **Convergence** | Short synthesis | Full synthesis + recorded dissent | Full synthesis + recorded dissent + **sensitivity check** on the conclusion |
| **Deliver** | Tight answer + short council note | Exec synthesis + Council Room | Full deliverable in requested format + Council Room + sources |

The **five evidence disciplines** (`rigor-playbook.md`) are always on and scale with the
tier: stamp the 3–5 load-bearing numbers at Quick Take → stamp all load-bearing data and
ship a full provenance ledger at Government-Grade; sanity-check the key number → validate
on a sample large enough to estimate the error rate; state coverage approximately →
measure an accuracy rate; name the key assumption → external anchors + a sensitivity
table over independent alternatives.
