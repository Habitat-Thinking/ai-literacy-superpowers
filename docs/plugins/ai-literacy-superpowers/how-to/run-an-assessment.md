---
title: Run an Assessment
---
# Run an Assessment

Run an AI literacy assessment to determine where your team sits on the ALCI framework,
get a timestamped evidence document, and apply immediate habitat improvements.

---

## 1. Start the assessment

```text
/assess
```

The agent scans the repository for observable evidence, then asks 3-5 clarifying questions
to fill gaps that file inspection cannot answer.

---

## 2. Answer the clarifying questions

The agent asks one question at a time. Questions focus on:

- Whether you write specs before code or after
- How systematically you verify AI output
- Whether your team has shared AI conventions or each developer works independently
- Whether you track what AI tools cost per month
- Whether you capture lessons from AI sessions

Answer honestly — the assessment is most useful when it reflects actual practice,
not aspirations.

---

## 3. Review the assessment document

The agent creates `assessments/YYYY-MM-DD-assessment.md` with:

1. Team name, date, and assessed level
2. Observable evidence found (with file paths)
3. Summary of your answers
4. Level assessment with rationale
5. Discipline maturity ratings (context engineering, constraints, guardrail design)
6. Operational axes (ALCI Part D) and the Habitat Build Gap (see below)
7. Strengths at your current level
8. Gaps preventing the next level
9. 3-5 specific recommendations

The assessed level is the highest level where you have substantial evidence across all
three disciplines. The weakest discipline is the ceiling.

| Level | Minimum evidence required |
| ----- | ------------------------- |
| L0 | Repo exists, team is aware of AI tools |
| L1 | Some AI tool usage, basic prompting |
| L2 | Automated tests in CI, systematic verification of AI output |
| L3 | CLAUDE.md + 3 or more enforced harness constraints + custom agents or skills |
| L4 | Specifications before code + agent pipeline with safety gates |
| L5 | Platform-level governance + cross-team standards + observability |

### Operational axes and the Habitat Build Gap

The cognitive level above measures *what your team can think and do*. The
**operational axes** (ALCI Part D) measure *what your habitat actually
delivers*, across five axes — **Composition** (agent topology), **Testing**
(verification rigour), **Observability** (agent-activity visibility),
**Governance** (enforceability of AI-use rules), and **Initiative** (which
decisions are handed to the loop: *done*, then *now*, then *what next*) —
each placed L1–L5.

By default the agent places the axes **evidence-first** from the repo
scan; you can opt into the full 50-statement ALCI Part D survey for a
rigorous per-axis score.

The **Habitat Build Gap** combines the two views:

```text
Habitat Build Gap = cognitive level − operational axes mean
```

- **Coherent** (`abs(gap) < 0.5`) — team and habitat at the same level.
- **Ambition outpaces enablement** (`gap ≥ +0.5`) — build the habitat your
  team's thinking already implies.
- **Unused range** (`gap ≤ −0.5`) — the habitat supports more than the team
  uses. That is benign where lighter ways of working fit the work. It is an
  *inherited habitat* where the team does not understand the range, and then
  literacy uplift comes before further harness extension. The agent asks you
  which it is.

If Initiative sits two or more levels above Testing or Governance, the
assessment also flags **tool-supplied range**: your tools have handed you
range you have not yet made safe.

If your previous assessment was made with four axes, this one reports both
the five-axis mean and the four-axis mean, so you can read the trend across
the change.

The signal is **coherence**, not the size of the level: a coherent L2/L2
team is healthier than an incoherent L4/L1 team. The Governance axis is
the one-line operational summary of the deeper **Governance Dimension**
section in the same document.

---

## 4. Accept or decline immediate adjustments

The agent identifies habitat hygiene fixes that can be applied without team discussion:

- Stale constraint counts in HARNESS.md
- Outdated README badges
- Missing entries in AGENTS.md GOTCHAS
- Mechanism map gaps

For each adjustment, the agent describes the change and asks before applying it.
Accepted changes are applied immediately and recorded in the assessment document.

---

## 5. Accept or decline workflow recommendations

Based on the gaps found, the agent recommends changes to how existing artifacts are
operated (not what to build next). For each recommendation:

- The agent explains what to change and why
- You respond yes or no
- Accepted recommendations are applied immediately — cadences added to CLAUDE.md,
  constraints promoted in HARNESS.md, notes added to AGENTS.md

---

## 6. Check the README badge

After the assessment, the agent adds or updates a badge in the README:

```text
[![AI Literacy](https://img.shields.io/badge/AI_Literacy-Level_N-COLOUR?style=flat-square)](assessments/YYYY-MM-DD-assessment.md)
```

The badge links to the assessment document. Anyone who clicks it sees the full
evidence and rationale.

---

## 7. Re-assess quarterly

AI literacy changes as the team's practices evolve. Run `/assess` quarterly to track
progress and catch practices that have drifted from what the harness declares.

Add this to your `CLAUDE.md` operating cadence:

```markdown
## Operating Cadence

- Quarterly: run `/assess` to re-assess AI literacy level
```

---

## Large repositories: deep-research mode

On a repository above the deep-research threshold (file count `> 300`,
configurable via the optional `fan-out-threshold` field in `HARNESS.md`) and on
the Claude Code runtime, the assessor elects a **workflow mode**: it adapts
`deep-assessment.workflow.js` to fan out by area, verify each finding in a
separate agent, and synthesise a cited report — robust against the agentic
laziness that truncates long single-context scans. The output stays the same
timestamped `assessments/YYYY-MM-DD-assessment.md`. Where the workflow runtime is
absent, the assessor falls back to its single-context scan and never errors.
