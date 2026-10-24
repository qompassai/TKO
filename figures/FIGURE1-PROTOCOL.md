# Figure 1 — The gated five-stage protocol for harness improvement

Draft prepared 2026-10-22 from manuscript.md §"A Gated Protocol for
Harness Improvement" (lines 175–262). Every label below is taken from
the manuscript text; no new claims are introduced. This file is the
figure package only — placement into qompassai/tko still awaits the
author's word, with the rest of preflight.

## Caption (for the manuscript)

**Figure 1. A gated protocol for harness improvement.** A proposer
emits a typed, bounded change-set addressed to named harness
components (Stage 1, Propose). Each candidate executes a frozen probe
battery with known-correct outcomes inside a contained worktree and
is scored by deterministic checks; behavioral contrast is advisory
only (Stage 2, Probe). A review process may keep, revise, reject, or
compose candidates, with lineage recorded for every candidate
(Stage 3, Compose). Nothing promotes itself: adoption occurs only
through a human-signed gate and lands as a versioned, reviewable
change (Stage 4, Adopt). Each adoption, and each instructive
rejection, is appended with its evidence to a hash-chained,
append-only ledger (Stage 5, Record), whose lessons inform future
proposals. The fenced set — the guardrail and authorization layer,
the checks registry, containment boundaries, the probe battery, and
the ledger itself — cannot be named by the change grammar at any
stage.

## Diagram (Mermaid source)

```mermaid
flowchart LR
    P["1 · PROPOSE<br/>Typed, bounded change-set<br/>named components only"]
    Q["2 · PROBE<br/>Frozen battery, known outcomes<br/>Deterministic scoring<br/>Contrast = advisory only"]
    C["3 · COMPOSE<br/>Keep · revise · reject · compose<br/>Lineage recorded"]
    A["4 · ADOPT<br/>Human-signed gate<br/>Versioned change<br/>Nothing promotes itself"]
    R["5 · RECORD<br/>Hash-chained, append-only ledger<br/>Lesson + evidence attached"]
    F[["FENCED SET — inexpressible as edits<br/>Guardrails &amp; authorization · Checks registry<br/>Containment · Probe battery · Ledger"]]

    P --> Q --> C --> A --> R
    R -. "lessons inform<br/>future proposals" .-> P
    C -. "composed candidate<br/>re-enters at Probe" .-> Q
    F -. "bounds every stage" .-> P
    F -.-> Q
    F -.-> C
    F -.-> A
    F -.-> R
```

## Reading notes for production

- Layout: left-to-right single row for the five stages, so the figure
  stays legible at phone width; the fenced set sits as one rail
  beneath/above the row in the journal rendering, not as a sixth stage.
- The two return arrows are the only loops: Record → Propose (lessons
  inform future proposals) and Compose → Probe (a composed candidate
  earns its own evidence). There is deliberately no arrow bypassing
  the Adopt gate.
- If the journal requires a raster/vector file, render this Mermaid
  source unchanged; do not re-letter the stages — Stage names and the
  "Nothing promotes itself" line are manuscript wording.
- Alt text: use the caption above verbatim.

## Preflight status this closes

- Abstract: trimmed 348 → 292 words (limit 300) — done 2026-10-22.
- References 3–5: verified — done 2026-10-22.
- Protocol figure: this package — drafted, awaiting author approval
  and placement with the manuscript.
