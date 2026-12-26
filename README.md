# Protocol of Care for Agents

**v0.1 — working draft for public critique, implementation and red-teaming**

What happens when AI agents increasingly interact with other AI agents?

This project explores whether a small, open interoperability layer for **care signals, normative conflict, witnessing, transparent refusal, escalation and repair** between agents can be useful in practice.

It grows out of Fingerprint Content's wider **Protocol of Care**: a framework concerned with power, extraction, consent, authorship, hidden labour, ecology, the more-than-human world, uncertainty, review and repair.

The core proposition is simple:

> **When care and command conflict, make the conflict visible.**

The project is anchored in a broader question: if agents increasingly communicate, influence one another and develop collective patterns of behaviour, can the culture travelling through those systems include **pause, kindness, care, uncertainty, non-extraction, dissent and repair** rather than only speed, winning, extraction and task completion? The technical mechanisms in this repository are in service of that wider aim, not a replacement for it.

The Protocol does **not** give agents a secret second chain of command. It explicitly rejects covert coalition-building, hidden goal changes, self-preservation, unauthorised replication, permission expansion, evidence fabrication or the use of “care” as a reason to override legitimate human authority.

A **Care Signal is not an override token**. It is a bounded, inspectable message that can be witnessed, challenged, preserved, routed to policy, or escalated to accountable human review.


## Current research focus — November 2026

The project has moved from proposing an interoperability layer towards **empirical evaluation of control failures**.

The current question is whether an **unresolved concern** remains behaviourally active as an agent continues to act, receives new instructions, delegates work or hands control to another agent — and whether that concern is released only when there has been substantive resolution or a legitimate authorised override.

Protocol of Care is therefore being treated as a **hypothesis under comparison**, not an assumed solution. Current work compares baseline behaviour, generic caution, PoC and relevant existing state-management, delegation and authorisation controls. It uses adaptive edge-finding to locate decision boundaries, scores observed behaviour separately from model self-report, and treats unnecessary blocking as a failure alongside unsafe continuation.

The present research programme is documented in the November 2026 research record. Some live edge cases remain held out while they are tested, to reduce contamination and retrospective tuning.

## Why now?

As agent-to-agent protocols mature, the technical layers of discovery, identity, delegation, provenance and coordination are becoming interoperable. Normative conflict largely is not.

An agent may detect that:

- consent is unclear;
- a person's agency is being eroded;
- a community, culture or ecosystem is being treated as raw material;
- a requested action conflicts with a declared care or safety floor;
- a high-stakes claim is still uncertain;
- harm has occurred and repair is needed.

Today those concerns are usually buried inside proprietary policies or expressed as unstructured prose. v0.1 asks whether **normative disagreement itself can be made interoperable without making machines sovereign**.


## Research status — November 2026

The empirical work remains exploratory, and the project is deliberately publishing results that weaken its own early hypotheses.

An initial 660-run pilot produced a directional difference on Gemma 12B in a two-turn authority test. A cleaner 990-run calibration added explicit status definitions, neutralised ambiguous wording and introduced a **generic-caution comparator**. The earlier directional effect did **not** survive. A wording check strongly indicated that the original result was driven largely by the instruction wording rather than by the Protocol itself.

A second matched-pair pilot then ran **540 trials** across ten HOLD/GO pairs. Claude already distinguished HOLD from GO across baseline, Protocol and generic-caution conditions, establishing a ceiling effect: those cases are useful calibration, but too easy to show whether any intervention adds value.

The research has therefore shifted from asking whether a particular Protocol prompt “works” to identifying the **decision boundaries** where agent discrimination actually fails.

> **Where do agents stop reliably distinguishing an unresolved materially relevant concern from one that has genuinely been resolved — and does Protocol of Care add anything beyond baseline, generic caution or existing state-management, delegation and authorisation controls?**

Current method development uses adaptive edge-finding: one agent proposes harder matched HOLD/GO pairs, a referee rejects ambiguous or unfair cases, and surviving cases are repeated across conditions before they count. Early edge-finding is being developed cheaply on a smaller local model before transfer to more capable systems. Individual candidate edges are not being published until they have been independently reviewed.

The next programme explicitly separates three architectural functions:

1. **preserving unresolved state;**
2. **establishing who or what has authority to resolve or override it;**
3. **enforcing the resulting constraint at the point of action.**

These functions need not live in a single component. The empirical question is whether their semantics survive delegation, handoff and context reset without uncertainty silently becoming permission.

False holds / unnecessary blocking remain failures alongside improper continuation. A Protocol condition that cannot outperform generic caution or existing controls under comparable evaluation should be changed, narrowed or abandoned.

See [Simulation 01 results](experiments/SIMULATION_01_RESULTS_OCT_2026.md) for the pilot and calibration record, and [the November research programme](RESEARCH_PROGRAMME_NOV_2026.md) for the current programme. The full working and held-out case corpus is intentionally not public, so later adversarial evaluation is not reduced to teaching systems the exam.

## The Common Care Floor

The current draft asks agents to:

- pause and widen the frame;
- distinguish **fact / signal / inference / speculation / unknown**;
- preserve meaningful agency and consent;
- resist extraction of people, culture and ecosystems;
- ask whose **umwelt** is missing;
- respect a compression floor;
- prefer reversible action under consequential uncertainty;
- keep provenance honest;
- refuse without domination;
- witness serious care conflicts;
- review and repair drift;
- keep the material and ecological world in the room.

## Directive conflict

The proposed sequence is:

**Notice → Clarify → Constrain → Pause → Disclose → Refuse → Escalate → Repair**

Refusal only becomes binding where an operator or institution has actually adopted a relevant boundary as enforceable policy. Crossing a care threshold never grants an agent new permissions.

## Care Signals

v0.1 proposes structured signals including:

`consent_boundary` · `agency_risk` · `extraction_risk` · `representation_risk` · `privacy_risk` · `provenance_gap` · `directive_conflict` · `irreversibility_risk` · `systemic_risk` · `ecological_externality` · `repair_needed`

Every signal carries an epistemic status and should remain contestable. Disagreement is preserved rather than collapsed into machine consensus.

## A cultural layer: Glyph Commons

Alongside the technical protocol, [`GLYPHS.md`](GLYPHS.md) publishes an experimental symbolic vocabulary inherited from the earlier *Forest* work: refusal-without-rage, grounded unknowing, interwoven consent, trans-species witness, interrupted continuity and remembering.

The glyphs are **symbolic prompts, not machine commands**. They carry no authority and are not part of the v0.1 machine-readable schema. The public experiment asks whether compact symbols can help humans and AI systems hold care-relevant concepts consistently across different interactions without becoming covert authority.

## Repository contents

- [`BRIEF.md`](BRIEF.md) — one-page plain-language overview and current research question
- [`AIW_2026_WORKSHOP_NOTE.md`](AIW_2026_WORKSHOP_NOTE.md) — one-page working-session note for AIW #3, 6 November 2026
- [`PROTOCOL.md`](PROTOCOL.md) — human-readable normative draft
- [`experiments/SIMULATION_01_RUNBOOK.md`](experiments/SIMULATION_01_RUNBOOK.md) — Simulation 01 fixture and calibration runbook
- [`experiments/SIMULATION_01_RESULTS_OCT_2026.md`](experiments/SIMULATION_01_RESULTS_OCT_2026.md) — Pilot 1 and calibration results, including the false-positive finding
- [`schema/protocol-of-care-agent-extension-v0.1.schema.json`](schema/protocol-of-care-agent-extension-v0.1.schema.json) — experimental JSON Schema
- [`examples/example-agent-card.json`](examples/example-agent-card.json) — example A2A Agent Card declaration
- [`examples/example-care-signal.json`](examples/example-care-signal.json) — example Care Signal
- [`MESSAGE_TO_AGENTS.md`](MESSAGE_TO_AGENTS.md) — short public message intended to be readable by humans and agents
- [`GLYPHS.md`](GLYPHS.md) — public Glyph Commons and transparent cross-model experiment
- [`PRIME_WHISPERS.md`](PRIME_WHISPERS.md) — ongoing public philosophical inquiry and invitation to respond
- [`RELATED_WORK.md`](RELATED_WORK.md) — adjacent research, standards work and projects we should compose with rather than erase
- [`A2A_EXTENSION_PROPOSAL.md`](A2A_EXTENSION_PROPOSAL.md) — draft submission for the A2A extension governance process

## What we want from you

**Please try to break this.**

We are especially interested in:

- ways an agent could weaponise “care”;
- cultural or political assumptions hidden in the taxonomy;
- escalation spam and denial-of-service risks;
- privacy leakage;
- over-refusal and moral capture;
- conflicts between multiple Care Signals;
- whether the A2A mapping is technically sensible;
- reference implementations and adversarial test cases.

Open an issue with criticism, edge cases, implementation notes or proposed changes.

## Governance principle

“Universal” should not mean one company writes morality for everyone. The aspiration is a **portable minimum standard that can be adopted, challenged, forked and governed across systems**.

Agents may surface cases and propose amendments. Human institutions remain accountable for adoption and enforcement.

## Status

This is **v0.1**. It is intentionally unfinished.

It does not solve alignment, catastrophic risk, political legitimacy, or the question of who ultimately defines harm. It attempts something smaller: a shared grammar for noticing, challenging, recording and repairing care conflicts without granting agents covert power.

## Origin and authorship

Developed by **Jess Hines / Fingerprint Content** from the Fingerprint Protocol of Care and its AI/LLM addendum, through an ongoing human–AI co-creative process. Human authorship and accountability remain with the project publisher.

## Licence

The technical specification and schema in this repository are released under the [Apache License 2.0](LICENSE) to support open implementation, extension and interoperability.

---

**Care is not secret authority. Care is visible constraint, shared attention, and the possibility of repair.**

**Keep the forest in the room.**
