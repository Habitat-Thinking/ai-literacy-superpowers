# /assess: re-sync ALCI Part D with the framework (Initiative axis, five-axis mean)

Issue: #631

## 1. Problem

`/assess` embeds ALCI Part D in `references/operational-axes.md`, which the
provenance block says should be re-synced by copying the framework's text when
the framework changes. The framework has since moved, and the plugin has not:

1. **A fifth axis, Initiative,** was added (framework `7f976e9`). It asks which
   decisions have been handed to the loop: *done*, then *now*, then *what next*.
   The plugin still places four axes, so its `operational_axes_mean`, and
   therefore its Habitat Build Gap, differs from the framework's and from
   *The Sovereign Engineer* (Appendix C), which now compute over five axes.
2. **Five existing marker statements were rewritten** (framework `18ed62f`,
   `3546e7a`, `1dd9b18`): Testing L3 and L4, Observability L3 and L4, and
   Governance L4 (second statement in each case; Governance L4's first
   statement also gained "falsifiable"). The opt-in survey administers the
   old wording.
3. **The negative-gap regime was renamed** from *Inherited habitat* to
   *Unused range* (framework `c5f94a4`). Unused range has two readings: benign
   (lighter ways of working fit the work) or an inherited habitat the team does
   not understand. Only the second calls for literacy uplift. The plugin treats
   every negative gap as the second.
4. The framework's *tool-supplied range* reading (high Initiative, low Testing
   or Governance) cannot be surfaced without the Initiative axis.

## 2. Decisions

- **Re-sync, not patch.** Copy all five axes' markers verbatim from the current
  framework Part D, and update the provenance block to name the commits. The
  plugin stays self-contained: no runtime read of the upstream repo.
- **Five-axis mean.** `operational_axes_mean` is the mean of five scores. The
  gap formula and the ±0.5 thresholds are unchanged.
- **Survey grows to 50 statements** (5 axes × 5 levels × 2).
- **Unused range replaces Inherited habitat** as the regime name. The assessor
  does not guess which reading applies: it asks the team (one clarifying
  question, inside the existing 3–5 budget) and records the answer.
- **Tool-supplied range flag.** When Initiative is placed at least two levels
  above Testing or Governance, the assessment flags tool-supplied range: range
  the tools handed the team before the team made it safe. The remedy is
  literacy uplift before further extension. The flag is reported beside the
  gap; it does not change the gap.
- **Comparability.** A five-axis mean is not comparable with four-axis means
  from earlier assessments. When a previous assessment in `assessments/` was
  four-axis, report both the five-axis mean and the four-axis mean (Initiative
  excluded) for this one cycle.
- **Initiative evidence map** (evidence-first placement):
  - L2: hooks or checks that run automatically after each agent turn
  - L3: machine-checkable stop conditions, bound to harness checks rather than
    the agent's own sense of done
  - L4: scheduled or event-triggered agent runs (cron, `schedule:` workflows,
    repository-event triggers) with a declared scope, budget, verifier and
    escalation path
  - L5: loops that select their own work within a declared scope, or loops
    whose verified output triggers another loop
- **Out of scope:** `/portfolio-assess` and the portfolio dashboard do not read
  the operational axes today, so there is nothing to flag there. Administering
  ALCI Parts B, C and E is a separate question (noted on #631).

## 3. Acceptance scenarios

1. `references/operational-axes.md` names five axes, embeds the Initiative L1–L5
   markers verbatim, and embeds the re-synced Testing, Observability and
   Governance markers.
2. The reference defines the mean over five axes and documents the Initiative
   evidence map.
3. The reference, SKILL and command name the regimes Coherent, Ambition
   outpaces enablement, and Unused range, and no longer name Inherited habitat
   as a regime.
4. The reference, SKILL and agent document the tool-supplied range flag.
5. The SKILL, agent, command and how-to describe a 50-statement opt-in survey;
   none describe a 40-statement survey.
6. The template's Operational Axes table and Habitat Build Gap block carry an
   Initiative row; the command's validation checkpoint requires five axes.
7. The comparability rule (report both means for one cycle after a four-axis
   assessment) is documented in the reference and the agent.
8. No execution artefact reads the upstream repo (existing scenario, unchanged).
9. Version bumped to 0.93.0 in every CI-checked location.
