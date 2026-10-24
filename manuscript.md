<!-- /qompassai/tko — TKO manuscript draft                 -->
<!-- Transforming Knowledge Ontology: The Model Context     -->
<!-- Protocol. Target: NEJM AI. Repository drafts carry     -->
<!-- no personal names by policy.                           -->
<!------------------------------------------------------------>

# Transforming Knowledge Ontology: The Model Context Protocol and the Governance of Self-Improving Agent Harnesses in Clinical Artificial Intelligence

**Authors:** [withheld in repository drafts]
**Affiliation:** Qompass AI
**Article type:** Datasets, Benchmarks, and Protocols (structured format)
**Draft status:** v1, 2026-10-20. Word counts and references pending preflight verification.

## Abstract

**Background.** The Model Context Protocol (MCP) has standardized how
artificial intelligence (AI) systems connect to tools and data, and
the Agent2Agent (A2A) protocol how agents delegate to one another.
Neither governs the *harness*: the system around a model — prompts,
guardrails, memory, tool guidance, subagents, skills, scripts, and
middleware — that determines model behavior. Harnesses can be
optimized automatically and recursively, without changing model
weights, raising a governance question clinical AI has not absorbed:
what happens when the layer that decides behavior rewrites itself?

**Objective.** To specify a protocol for improving clinical agent
harnesses that captures the measured benefits of automated
optimization while preserving verification, audit, and human
authorization clinical deployment requires.

**Methods.** We analyzed the reference implementation of recursive
agent harnessing (Harness²) against a production runtime (Phlow)
designed for bounded, evidence-based change. We mapped the eight
editable harness components to their clinical governance analogues,
marking which must never be editable by an optimizer.

**Results.** All eight components map to identifiable owners and
clinical governance analogues. The reported gains (up to 11.8
percentage points on a legal-work benchmark in a single optimization
step) derive from a compose step using no ground-truth feedback and
from executor postures (sandbox disabled, network unrestricted)
unacceptable in clinical systems. We specify a five-stage protocol —
propose, probe, compose, adopt, record — in which candidates are
scored by deterministic checks, not behavioral contrast;
safety-critical components are structurally inexpressible in the
change grammar; adoption requires a human-signed decision; and every
lesson carries its probe evidence.

**Conclusions.** Protocols transformed how AI systems exchange
knowledge; harnesses determine what they do with it. As optimization
matures, clinical AI governance must extend from models and data to
the harness layer, with formulary discipline: bounded change,
verified effect, signed adoption, and an audit trail.

## Introduction

The convergence of generative artificial intelligence (genAI) and
standardized context protocols presents transformative opportunities
in healthcare and education. The Model Context Protocol represents the
progression of genAI toward agentic behavior: a universal standard for
connecting AI models to diverse tools and datasets, preserving context
across tools, and enabling modular applications that adapt to new use
cases without retraining. In medical education, MCP-connected systems
can link virtual patient simulations to clinical databases, curriculum
repositories, and assessment tools, adapting scenarios to learner
performance; in clinical operations, the same pattern connects models
to records, references, and workflow systems.

Two years of consolidation have settled the protocol layer. MCP was
donated to the Linux Foundation's Agentic AI Foundation in December
2025; the Agent2Agent protocol, Google's standard for agent-to-agent
delegation, formally joined the same foundation in August 2026. The
MCP specification's 2026-07-28 revision made the protocol stateless,
simplifying deployment at scale. More than ten thousand MCP servers
have been published. The ontology question of this paper's title —
how knowledge is represented, addressed, and exchanged between AI
systems and the world — has, at the protocol layer, a working answer.

It is no longer the binding constraint. Two systems can implement the
same protocols, call the same tools, and present the same model, yet
behave entirely differently, because behavior is decided one layer
up: in the harness. The harness assembles the model's context,
phrases its instructions, describes its tools, constrains its actions,
remembers across steps, delegates to subagents, and decides what
counts as done. Hospitals evaluating an "AI product" are, in large
part, evaluating a harness — yet harness behavior has no standard, no
specification, and until recently no science of improvement. It was
tuned by intuition and folklore.

In October 2026 that changed. Xu and colleagues published Harness², a
framework for *recursive agent harnessing*: with model weights frozen,
an automated loop proposes edits to the harness, probes candidate
harnesses on the current task, and composes a refined harness from the
contrasts between executions, while a persistent improvement process
carries lessons from each task to the next. The reported gains are
material. The governance implications for clinical AI are larger, and
they are the subject of this paper.

## The Harness Layer

Harness² exposes eight editable components around a model, which group
naturally into four functions. Context construction: the **system
prompt**, **guardrails**, **memory**, and **skills**. The tool
interface: **tool guidance** (the descriptions and instructions through
which tools are presented) and **scripts**. Delegation: **subagents**.
Middleware: **plugins**.

Each component has a clinical governance analogue, and the mapping is
more than a metaphor — it predicts where failures will occur and who
must own them:

| Harness component | Clinical analogue | Failure mode if unowned |
|---|---|---|
| System prompt | Standing orders; the service's charter | Silent drift in scope of practice |
| Guardrails | Hard stops; contraindication checks | Unsafe actions reach execution |
| Memory | The chart: what is carried between encounters | Stale or fabricated context treated as fact |
| Skills | Credentialed procedures | Unvetted technique applied to patients |
| Tool guidance | Order sets; device labeling | Correct tools used incorrectly |
| Scripts | Automated orderables; standing protocols | Unreviewed automation at scale |
| Subagents | Delegated tasks; consults | Unaccountable diffusion of responsibility |
| Plugins | Integrated devices and modules | Unvalidated components in the chain |

Protocols standardize the rows' connections to the outside world.
Nothing standardizes the rows themselves, and no regulator currently
asks after them. That is the gap this protocol addresses.

## What the Evidence Shows — and What It Does Not

Harness² was evaluated on three professional benchmarks (JobBench;
LAB, a legal-work benchmark; and WorkBuddy-Bench, covering office, web,
and coding tasks) across four model–harness configurations. A single
task-level optimization step improved GLM-5 and Gemini 3.5 Flash over
their base harnesses by up to 11.5 points on WorkBuddy-Bench, 4.5
points on JobBench, and 11.8 percentage points on LAB's partial pass
rate; increasing the recursion budget produced further gains. The
framework's executors are general-purpose coding agents (OpenCode and
Codex), and the effect appears to be a property of the method rather
than of any single model.

Three qualifications matter before any clinical interpretation.

First, **the compose step uses no ground-truth feedback.** Candidate
harnesses are compared by behavioral contrast and judged by a model,
not scored against verified answers. On rubric-graded professional
tasks this is defensible; it selects for executions that look better,
which correlates imperfectly with executions that are correct. In
clinical work, where a fluent, well-formatted, wrong answer is the
canonical failure mode, contrast-only selection is not an acceptable
oracle.

Second, **the evaluation posture is a research posture.** The
reference implementation runs its Codex executor with its sandbox
disabled and executor network access unrestricted, and its own
documentation warns that public benchmark rubrics may be reachable
online. Any effect size produced under those conditions requires
replication under deployment conditions before it informs procurement
or policy.

Third, **the domains are office and legal work, not clinical work.**
No patient-facing task, no clinical text task, and no safety-critical
endpoint has yet been evaluated. The honest claim is narrow and still
important: the harness layer is optimizable, the gains from optimizing
it are of the same order as gains clinicians are accustomed to
attributing to model upgrades, and the optimization can now proceed
automatically. Governance that ignores the harness layer will
increasingly be governing the wrong artifact.

## A Gated Protocol for Harness Improvement

We specify a five-stage protocol that retains the recursive structure
of harness optimization while replacing its two unacceptable elements —
contrast-only selection and self-adoption — with deterministic
verification and human authorization. The protocol is implemented in
the Phlow agent runtime, whose improvement machinery was designed
under these constraints; we describe the protocol generically, as its
requirements apply to any harness-bearing clinical system.

**Stage 1 — Propose.** A proposer emits a typed change-set: edits
addressed to named harness components, each carrying its rationale
and the failure evidence that motivated it. Free-form self-modification
is not permitted; a change that cannot be expressed in the grammar
cannot be made. Every change-set is bounded (component count, edit
size, iteration budget) before it is evaluated.

**Stage 2 — Probe.** Each candidate harness executes a frozen battery
of tasks with known-correct outcomes inside a contained worktree,
under the deploying organization's ordinary permission discipline —
sandboxed, network-restricted, and time-bounded. Candidates are
scored by deterministic checks: task graders, validators, and
calibration instruments whose own integrity is verified before the
run. Behavioral contrasts between candidates are recorded as advisory
signal for Stage 3 but cannot advance a candidate by themselves.

**Stage 3 — Compose.** A review process examines the per-candidate
evidence records and may keep, revise, or reject each candidate. It
may also commission a composed candidate from the surviving parts of
two parents; a composed candidate re-enters at Stage 2 and earns its
own evidence. Lineage — which parents, which edits, which evidence —
is recorded for every candidate, kept or not.

**Stage 4 — Adopt.** Nothing promotes itself. Adoption is a recorded
selection promoted through a human-signed gate, landing as a
versioned, reviewable change to the harness artifacts (which are
files, not runtime state). A run of the system always names the exact
harness version it executed; an unversioned harness state is a failed
run. This is the formulary principle: a therapy enters practice
through a committee decision with evidence attached, not because it
performed well in an unattended experiment.

**Stage 5 — Record.** Each adoption, and each instructive rejection,
produces a lesson entry: the trigger, the change, the probe evidence,
and the verdict, appended to a hash-chained, append-only ledger. A
lesson persists only with its evidence attached, enters curated
organizational memory only after human review, and is treated as
untrusted data until promoted — because a stored lesson is, in
effect, an instruction to every future run, and an unverified one is
a stored prompt injection.

### The fenced set

The protocol's central safety property is a set of components that
the change grammar cannot name — not protected by policy, but
inexpressible as edits:

- The guardrail and authorization layer itself, including label-based
  access decisions and any signed-authority machinery.
- The checks registry: the named verification procedures and their
  exact invocations. An optimizer that can edit the checks can edit
  what "passing" means.
- Containment and sandboxing boundaries.
- **The probe battery**: task definitions, graders, and calibration
  scorers. Whoever edits the test edits the truth.
- The ledger. It is written by the protocol, never edited by it.

The editable set for initial deployment is deliberately narrow:
role prompts, tool guidance text, skill documents, subagent
configuration within operator-set ceilings, and memory formatting
rules. Widening it is a governance decision, taken explicitly, never
a side effect of the loop's operation.

### Reference implementation properties

The Phlow runtime instantiates the protocol's preconditions, verified
by code inspection for this analysis: its autoresearch loop applies
typed change-sets inside a single experiment worktree with canonical
containment, verifies its hash-chained ledger in full before the
first iteration, enforces iteration, wall-clock, and
consecutive-failure budgets, structurally forbids edits to the fixed
harness, build manifests, and ledger, and contains no promotion code —
promotion exists only behind a separate human-signed experimental
gate. Its prompt-evolution surface is disabled by default, and its
candidate-review component promotes only candidates carrying verified
evidence. A 130-task evaluation gauntlet and a calibration harness
provide the frozen probe battery the protocol requires. These
properties do not demonstrate clinical benefit; they demonstrate that
the protocol's safety preconditions are implementable in a production
runtime today, without new standards or new infrastructure.

## Discussion

The clinical significance of harness optimization is easiest to see
by contrast with the governance habits medicine already trusts. A new
medication does not enter a formulary because a trial — let alone an
unattended algorithm — found it promising; it enters through a
committee that reviews evidence, names contraindications, and records
its decision. A clinical protocol changes through versioned revision,
not through drift at the bedside. The protocol specified here asks
nothing exotic of clinical AI: it asks that changes to the layer which
decides system behavior be held to the standard already applied to
changes in a drug, a device setting, or a care pathway.

Three implications follow for institutions deploying agentic systems.

**Procurement and evaluation must interrogate the harness.** Two
offerings built on the same model can differ entirely in behavior.
Evaluation that reports only the model name and version is, from 2026
onward, incomplete: the harness version, its guardrail configuration,
and its change history are part of the artifact being bought, and
should be part of the record when an incident is reviewed.

**Change control must extend to machine-proposed changes.** The
question is not whether harnesses will be optimized automatically —
the published effect sizes ensure they will be — but whether
optimization will occur inside an auditable protocol or as silent
vendor-side drift. Institutions should require that any automated
harness change arrive with its probe evidence, its lineage, and a
human authorization they can inspect.

**Memory is a safety surface.** Systems that learn lessons across
encounters accumulate influence over future care. A lesson store is
therefore part of the safety case: lessons require evidence, review,
and revocation paths, exactly as the chart requires correction
procedures. The integrity of the record can be strengthened with the
same machinery used elsewhere in this protocol family — append-only,
hash-chained logs and signed adoption decisions — so that what the
system believed, and why, remains reconstructible after the fact.

### The device precedent and the cryptographic horizon

None of this is without regulatory precedent; it has simply been
applied to hardware. In January 2025, the Cybersecurity and
Infrastructure Security Agency (CISA) and the Food and Drug
Administration (FDA) warned that Contec CMS8000 patient monitors —
also sold relabeled as the Epsimed MN-120 — contain firmware that
reaches out to a hardcoded external IP address, can download and
overwrite device files, and can thereby permit remote code execution
and device modification, with a companion vulnerability exposing
patient data in plaintext (CVE-2025-0626; CVE-2025-0683). No patch
was available that removed the functionality; the federal mitigation
was to disconnect the devices' remote functionality. Read
structurally, the case is not about one monitor. It is about a
clinical software component with undocumented network egress, the
ability to replace its own executable content without authorization
or verification, and access to patient data — discovered years after
deployment, in a device class nobody had inventoried as an attack
surface.

An MCP server in a clinical deployment is that component class, one
layer up. It holds network egress, executes tools, and sees clinical
context — frequently protected health information — by design. The
protocol's base specification historically left authentication,
authorization, and audit to the deployment, and the ecosystem's
known attack classes (malicious or compromised servers, instructions
embedded in tool descriptions, silent context exfiltration) are the
Contec failure modes re-expressed at the agent layer: egress without
visibility, influence without provenance, modification without a
gate. The regulatory response pattern is already written — component
inventory, interface disclosure, deny-by-default authorization,
monitored egress, patchability, and disconnection when none of those
can be assured, per the FDA's premarket cybersecurity guidance and
Section 524B of the FD&C Act — and the protocol in this paper is that
pattern applied to the harness and its servers, before the incident
rather than after it.

The same lifecycle logic extends to cryptography, on a longer clock.
Section 524B and the FDA's guidance require reasonable assurance that
a device's protections remain effective across its total product life
cycle, with the ability to update them as threats evolve — for
equipment that may remain in service for a decade or more. Clinical
data's confidentiality horizon is longer still: information recorded
today may require protection for the patient's lifetime. Traffic
encrypted with quantum-vulnerable algorithms can be harvested now and
decrypted later, which converts post-quantum migration from a future
upgrade into a present design requirement for any new clinical data
plumbing. MCP and A2A traffic increasingly moves clinical context
over network transports protected by TLS; the signed adoption
decisions and hash-chained lesson records specified in this protocol
are integrity artifacts that must remain verifiable on the same
multi-decade horizon. Both therefore require cryptographic agility
now and migration to the standardized post-quantum algorithms —
ML-KEM for key establishment and ML-DSA for signatures (FIPS 203 and
FIPS 204, 2024) — on the federal deprecation timelines for
quantum-vulnerable cryptography. A harness protocol that cannot
replace its own cryptography will eventually fail its own audit
trail: the record of what the system believed must outlive the
algorithms that signed it.

## Limitations

This is a protocol and analysis paper; it reports no prospective
clinical evaluation. The effect sizes motivating it come from office
and legal benchmarks under research conditions, and their transfer to
clinical tasks is a hypothesis the field has not yet tested. The
gated protocol's costs are real: deterministic probe batteries must
be built and maintained for each deployment domain, human adoption
gates consume expert time, and both costs scale with the rate of
proposed change. Whether the protocol preserves the upstream effect
sizes while adding its safety properties is an empirical question,
answerable by a controlled comparison on graded clinical text and
workflow tasks; that study is the necessary next step and is in
preparation. Finally, the protocol governs harness change within one
organization's runtime; it does not address vendor harnesses that
cannot be inspected, for which procurement terms, not protocols, are
the available instrument.

## Conclusions

The Model Context Protocol transformed the ontology of clinical AI:
knowledge became addressable — tools, records, and references that any
compliant system can reach through a standard interface. The harness
is the next layer to be transformed, from folklore to an optimizable,
auditable artifact. Recursive harness optimization demonstrates that
this layer, not only the model, determines performance. The protocol
specified here — bounded proposals, gate-scored probes, evidence-based
composition, human-signed adoption, and lessons that persist only
with their evidence — offers a path to those gains that a clinical
institution can defend: to its clinicians, to its patients, and after
an incident, to itself.

## References

1. Xu R, Chen Y, CuiZhu Z, Dalvi Mishra B, Ming Y, Yu H, Han R,
   Lee CY, Pfister T. Harness²: Recursive Agent Harnessing for an Open
   World. arXiv:2610.14224 (2026).
2. google-research. Harness² reference implementation. GitHub
   repository, Apache License 2.0. github.com/google-research/harness2.
3. Model Context Protocol. Specification, revision 2026-07-28.
   modelcontextprotocol.io.
4. Agent2Agent (A2A) Protocol, version 1.0. Linux Foundation,
   Agentic AI Foundation (2026).
5. Anthropic. Introducing the Model Context Protocol (2024).
   anthropic.com.
6. Qompass AI. Phlow: a bounded agent runtime with gated
   self-improvement. GitHub repository. github.com/qompassai/phlow.
7. Cybersecurity and Infrastructure Security Agency; US Food and Drug
   Administration. Backdoor in Contec CMS8000 and Epsimed MN-120
   patient monitors: CVE-2025-0626 (hidden functionality) and
   CVE-2025-0683 (exposure of patient data). Fact sheet and safety
   communication, January 30, 2025.
8. US Food and Drug Administration. Cybersecurity in Medical Devices:
   Quality System Considerations and Content of Premarket
   Submissions. Final guidance, September 2023; and Federal Food,
   Drug, and Cosmetic Act Section 524B (2023).
9. National Institute of Standards and Technology. Module-Lattice-Based
   Key-Encapsulation Mechanism Standard (FIPS 203) and
   Module-Lattice-Based Digital Signature Standard (FIPS 204).
   August 2024.

## Data and Code Availability

The reference runtime analyzed in this work is publicly available
(reference 6). The evaluation gauntlet, calibration instruments, and
improvement ledger described are components of that repository. The
upstream harnessing framework is publicly available under the Apache
License 2.0 (reference 2). No patient data were used in this work.
