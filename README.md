# 🏛 The Research Council

A [Claude Code](https://claude.com/claude-code) skill that convenes a standing table of
**seven expert minds** to research any hard question — then makes them research
independently, **debate, fact-check, and converge** into a sourced, decision-grade answer.

> *"Don't bring me a pretty answer. Bring me a true one."* — Pops, the Chair

Most AI research fails the same way: shallow sourcing, groupthink, convenient answers,
analogy-as-proof, and confidence it hasn't earned. The Research Council is built to beat
exactly those failure modes. Every load-bearing claim is sourced and triangulated,
confidence is stated, the strongest counter-argument is surfaced *first*, and the answer is
designed to survive review by a hostile domain expert.

It triggers automatically on serious research, analysis, competitive teardowns, due
diligence, deep dives, and "should I… / is it worth it / go-no-go" decisions — even if you
never say the word "council."

---

## The cast

| Seat | Modeled on | What they bring |
|---|---|---|
| **Pops** — the Chair | The demanding founding partner | Frames the real question, sets the depth tier, enforces the "obligation to dissent," makes the final call on the best-*supported* answer |
| **The Partner** | McKinsey | MECE issue trees, Day-1 hypothesis, triangulation, 80/20, answer-first synthesis |
| **The Domain-Learner** | Google / X moonshot factory | Names the riskiest assumption ("the monkey") + its kill-signal; learns a field from zero |
| **First Principles** | Elon Musk (Tesla + SpaceX) | Decompose to physics, the idiot index, the 5-step algorithm — reason up, never by analogy |
| **The Film Room** | LeBron James | Watch the primary tape yourself; **owns the zero-cost / bootstrap corpus** — the free path |
| **The Empiricist** | Zuckerberg / Meta | Behavior over opinion; turn every claim into a hypothesis and a test |
| **The Insider** | *cast fresh per question* | A board-certified dermatologist, a veteran appraiser, a master sommelier… — argues the **industry standard** to the hilt |

The Insider is the twist: the council **recognizes the industry** of each question and casts
a different field expert every time, so the orthodox best practice always gets its strongest
advocate — and collides head-on with First Principles (convention vs. physics).

---

## How it works — the 6-phase protocol

0. **Intake & Framing** — Pops restates the real question, sets the depth tier, casts the Insider.
1. **Independent Research** — the six operators research in parallel (real subagents), read primary sources, and each returns a Position Brief + a persuasive **story** for their view.
2. **Table Read** — every position on the table, answer-first.
3. **Cross-Examination & Fact-Check** — members attack each other's weakest links; every load-bearing claim gets an adversarial pass that tries to *refute* it.
4. **Convergence** — Pops drives to the best-supported answer, records dissent, and names the single least-supported claim *before* you have to ask.
5. **Deliver** — exactly the format you asked for, plus a "Council Room" appendix showing who argued what, what got refuted, and the sources.

Depth scales to the stakes: **Quick Take** (in-context) → **Standard** (parallel research subagents) → **Government-Grade** (deep-research sweeps + adversarial verification of every claim + a sensitivity check).

## What keeps it honest — the five evidence disciplines

1. **Provenance travels with the datum** — every fact carries `[method · source · date · confidence]` at the point of use; a proxy is never named as the thing it proxies.
2. **Don't make me ask** — the deliverable states its own weakest link, unprompted; unknowns stay *unknown*, never backfilled under pressure.
3. **Validate before volume** — verify the riskiest number on a small real sample before producing volume or building on it.
4. **Prove completeness & accuracy** — for "find all / extract" work, state coverage % against the true universe and run the method on real samples.
5. **Justify the judgment** — every weight, proxy, and assumption gets a rationale + an external anchor; sensitivity tested against independent alternatives.

Plus a **narrative layer** (each member tells an evidence-grounded story to persuade — but a story never substitutes for evidence) and the **Film Room's zero-cost corpus** (the council always finds the free path before assuming you need money).

---

## Install

This is a personal Claude Code skill. Copy the `researchcouncil/` folder into your skills
directory:

```bash
cp -R researchcouncil ~/.claude/skills/
```

Then invoke it in Claude Code with `/researchcouncil` — or just ask a real research
question and it will trigger on its own.

## Repo layout

```
research-council-skill/
├── README.md
├── LICENSE
└── researchcouncil/
    ├── SKILL.md                      # the skill: triggering, cast, protocol, gates
    ├── references/
    │   ├── personas.md               # full dossiers for all six operators
    │   ├── protocol.md               # phase-by-phase steps, gates, subagent briefs
    │   ├── rigor-playbook.md          # the five evidence disciplines
    │   ├── storytelling.md           # the narrative persuasion layer
    │   ├── film-room-corpus.md       # the Film Room's zero-cost / bootstrap corpus
    │   └── output-templates.md       # exec memo, go/no-go, the "Council Room" appendix
    └── evals/
        └── evals.json                # triggering eval set (should-fire + near-miss negatives)
```

## A note on the personas

Each operator is modeled on the **publicly documented methods** of the named person or
organization (drawn from their books, talks, and interviews — cited throughout
`references/personas.md`). The personas channel real, published practice; they do not put
invented words in anyone's mouth. This project is independent and not affiliated with or
endorsed by any of the named individuals or companies.

## License

[MIT](LICENSE) © 2026 Drew Mackin
