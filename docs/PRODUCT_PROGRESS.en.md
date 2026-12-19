# ITHERLA Product Concept and Development Progress

Updated: 2026-12-20
Current phase: cognitive-core integration
Latest privately retained source commit recorded in this ledger: [`c2a93ba09d9cd1fe77b20b598e26d639ac5dd7c8`](../evidence/2026-12-20_c2a93ba09d9c.md)

[Traditional Chinese version](PRODUCT_PROGRESS.zh-TW.md)

## What ITHERLA Is

ITHERLA is a local-first AI companion for everyday life, designed to let you keep talking and working with the same Agent in the same chat even when you switch models.

The same Agent is intended to retain its identity, governed memory, skills, and collaboration
context across replaceable local, cloud, and hybrid models. You can still open, review, and continue
the chats you already use; switching models does not change existing data access permissions.
Everyday conversation, learning,
creative work, and play illustrate the product direction rather than a list of shipped features.
Game validation remains planned; any game interaction depends on applicable rules, verified
capabilities, and user authorization.

Models are replaceable reasoning engines. They do not own the Agent's memory, identity, or tool
authority. The user retains the ability to start, pause, correct, revoke, and stop Agent activity.

## Problems We Intend to Solve

### 1. Changing Models Should Not Mean Starting the Relationship Over

Cloud and local models have different strengths, but switching models often discards context,
preferences, and long-term collaboration experience. ITHERLA keeps Agent identity and governed
memory outside the model so the engine can change without resetting the Agent.

### 2. Remembering More Must Not Grant More Authority

Memory, emotion, familiarity, model confidence, and repeated interaction cannot create tool or
action authority. Observation, interpretation, memory, authorization, and execution are handled
as separate concerns. Knowing more about a user must not become permission to decide for them.

### 3. Multiple Agents Need Cooperation and Fair Resource Governance

Users may eventually work with several Agents. Private memory, competence, and experience remain
separate, while only suitable procedures enter shared skill spaces. A more assertive Agent, a
stronger model, or a closer relationship must not let one Agent silently displace another Agent's
protected memory. Final resource governance remains with the user.

### 4. Long-Term Memory Needs a Lifecycle, Not Endless Accumulation

Short-term context, durable memory, skills, evidence, and large media are planned as separate
data planes. Duplicate material can be consolidated and experience can become reusable concepts,
without erasing provenance, counterexamples, revision history, or rollback paths.

### 5. Learning from External Material Must Not Become Commercial Copying

An Agent may read, discuss, compare, and extract general concepts, but lawful access does not
automatically grant adaptation, redistribution, or commercial-use rights. ITHERLA plans to retain
source and rights state while distinguishing discussion, quotation, concept abstraction, private
experimentation, derivative creation, and commercial release. Unknown rights do not silently
become commercially usable.

### 6. Safety Cannot Depend Only on Model Self-Restraint

Model output is a candidate, not authority. Real capabilities must still pass identity, current
intent, user authorization, capability scope, managed execution, and pre-action validation.
Component failures should degrade locally. When a critical boundary cannot be proven, the related
capability should stop instead of silently bypassing governance.

## Public Design Principles

- **Local-first**: private memory and core data remain under user-controlled storage by default.
- **Replaceable models**: local, cloud, and hybrid inference should not bind an Agent to one provider.
- **Human-led operation**: consequential, irreversible, or cross-boundary actions require explicit,
  revocable user authorization.
- **Memory does not grant authority**: continuity, intimacy, capability, and confidence cannot
  bootstrap control.
- **Misalignment remains repairable**: mistaken interpretation retains correction and re-anchoring
  paths instead of hiding inconsistency by deleting history.
- **Portable without crossing boundaries**: users can carry legally portable memory and skills;
  organizational secrets, third-party restrictions, and private data retain their own boundaries.
- **Stoppable, recoverable, and reviewable**: the system must support safe pause, rollback,
  diagnosis, and clear disclosure of current limits.
- **Validation before claims**: support is claimed only after the relevant capability is tested.

## How We Approach AI Safety

Perception data, tool results, memories, and model outputs carry no authority by default.
Evidence can support or revise a judgment within its applicable scope, but it remains open
to correction. It is neither final truth nor authorization.

ITHERLA does not allow a single model to simultaneously control reasoning, Agent identity,
memory, authorization, execution, and the final review of its own behavior.

Explainability, event records, authorization validation, and review capability therefore do not
depend on one reasoning model. A model may be replaced, fail, or degrade while governance and
review boundaries remain effective.

This design is not based on assumptions about the motives of any particular model or provider.
It is intended to prevent any single component from forming a closed loop of authority that
cannot be independently verified by another component. ITHERLA also does not assume that any
model will always be correct or rely on model self-restraint as the primary safety boundary.

Observation, interpretation, memory, skills, authorization, and execution are handled as separate
layers. Model output begins as a candidate. Memory, familiarity, confidence, historical success,
and procedural knowledge cannot create tool or action authority. Before an external effect is
allowed, the system must re-evaluate Agent identity, current user intent, valid authorization,
capability scope, and execution boundaries.

The safety approach follows several principles:

- **Models do not own authority**: a model may reason and propose, but it cannot create or expand
  authorization.
- **Memory is separate from capability**: knowing how to perform an action does not mean the
  action is currently permitted.
- **Consequential actions require renewed validation**: irreversible, sensitive, or
  cross-boundary actions require matching user authorization.
- **Failures should degrade locally**: when one component becomes unreliable, the affected
  capability should stop without silently weakening the rest of the system.
- **The system must remain stoppable and recoverable**: diagnosis, pause, revocation, rollback,
  and human takeover are part of the design.
- **Safety is not treated as zero risk**: it is an ongoing engineering process involving
  validation, adversarial testing, review, and correction.

The goal is not to create an Agent that can never be wrong. The goal is to prevent an error from
automatically becoming authority, and to make drift visible, bounded, repairable, and safely
stoppable.

## How We Approach Employment Anxiety in the AI Era

Rapid improvements in AI have also created understandable concern that human experience,
employment, and learning speed may be left behind. ITHERLA does not promise to eliminate
unemployment, and it does not present AI as a complete answer to social or economic problems.

Our direction is to make AI understandable, governable, replaceable, and capable of long-term
collaboration without requiring users to surrender judgment.

Within the ITHERLA concept:

- Humans retain responsibility for goals, values, authorization, and consequential decisions.
- Agents help organize information, preserve experience, learn procedures, and reduce repetitive
  work.
- Model engines can be replaced without forcing legally portable memory and skills to disappear
  with one provider.
- Collaboration supports correction in both directions instead of training users to accept every
  AI conclusion.
- Play is one way to introduce AI through interest, cooperation, and low-pressure experimentation
  without requiring everyone to become a prompt engineer. It is a validation scenario, not the
  product's only intended use.

We believe the more sustainable response to AI-driven change is not to frame humans and AI only
as replacements for one another. It is to help more people combine their judgment and experience
with governed Agents as small, capable human-AI teams.

This cannot guarantee that anyone's work will remain unchanged. It aims to preserve something
more fundamental: after adopting AI, a person should still be able to think, choose, refuse, and
carry learned capabilities into the next stage of life and work.

## Development Progress

| Stage | Status | Public summary |
| --- | --- | --- |
| Cognitive-core baseline | Isolated validation complete | Domain-neutral context, fact, memory, affect, reasoning, and governance contracts exist; this does not mean the product Runtime is complete |
| Core integration path | In progress | Governed memory review now defers when the system is busy or its activity state is uncertain, as verified in isolation. Product integration is still in progress |
| Multimodal perception and context separation | Isolated data foundation complete | Source, event, context-revision, and action-feedback records support judgments based on the best available evidence. New evidence can change those judgments. If the next step is still covered by valid authorization and its prerequisites are met, the system checks this in the background and continues without asking again. Live perception is not yet integrated into the product. |
| Memory and skill lifecycle | Partial prototype | Tested scoped recall with isolated data. The full lifecycle and portability remain under development. |
| Rights and provenance governance | Planned / not implemented | Separate treatment for reading, abstraction, private experiments, adaptation, commercial use, and redistribution |
| Real models and managed runtime | Local tests in progress | Verified local generation and saved replies in isolated desktop chats. Cloud, hybrid and full runtime validation remain ahead. |
| Desktop interface | Local Windows prototype | Open message excerpts or local previews alongside chat, and detach or dock tabs. Live Agent integration, voice, and game control are not connected |
| Game adapters and control | Not enabled | Deterministic harnesses and simulated games come before legally supported real-game scenarios |
| Public testing and commercial release | Not started | Installation, update, rollback, licensing, privacy, compatibility, security, and long-duration validation remain required |

## Public Technical Concepts

See [Public Technical Concepts](TECHNICAL_CONCEPTS.en.md) for multimodal perception,
local-first inference, memory and skill boundaries, and age-context updates within the same chat.
This page tracks product direction, maturity, and dated progress.

For a concrete example, read [Bidirectional Feedback and Continuous Improvement](BIDIRECTIONAL_FEEDBACK.md). It shows how user corrections and real-world results can change what an Agent does next without expanding its permissions.

## Next Steps

- Complete the formal memory-write and capability-entry integration path.
- Implement machine-readable lifecycle contracts for memory, skills, source rights, and capacity.
- Expand model compatibility testing. Check delivery of the complete request separately from how well the reply addresses each part.
- Complete stoppable, recoverable, and diagnosable foundations before product UI, game control,
  or public testing begins.

## Public Update History

Beginning on `2026-11-17`, material changes to product direction, maturity, or validation status
will be recorded here with explicit dates. Earlier development history will not be reconstructed
from guesswork; verifiable earlier milestones remain represented by Git and evidence records.

- **2026-11-17**: Published the bilingual product concept and progress pages; recorded the current
  cognitive-core integration phase and the public directions for fair memory capacity, Rights &
  Provenance, replaceable models, and later product qualification.
- **2026-11-17 22:43:53 UTC+08:00**: Added the public AI-safety approach and position on
  employment anxiety, including layered authority, stoppability and rollback, explicit rejection
  of zero-risk claims, and the direction of human judgment working with governed Agents as small
  collaborative teams.
- **2026-11-18 17:42:11 UTC+08:00**: Added an isolated multimodal-perception and context-separation
  data foundation. Sources, events, context revisions, and action feedback can inform context and
  fact-checking. The design uses evidence to make and revise decisions without expanding authorization
  or asking again when the next step remains covered. Perception, safety,
  affect, facts, memory, skills, source archives, and media retain
  separate write domains. This checkpoint passed `544` isolated tests; it does not claim real
  perception models, cross-store recall, game control, or a completed product Runtime.
- **2026-11-18**: Clarified the public boundary that no single model may simultaneously control
  reasoning, Agent identity, memory, authorization, execution, and self-review; governance and
  review capability do not depend on any one reasoning model.
- **2026-11-24**: Added design notes on zero authority by default, multimodal scene
  interpretation, and local-first inference. Capability eligibility is now connected to an
  isolated data store; incomplete records and records that change during a read block
  eligibility. This private source commit corresponds to **564 passing tests and 70 passing
  subtests**. Tool execution, real models, live perception, and game control were not enabled.
- **2026-11-25**: Core integration added isolated validation for governed memory disposition records
  and read-only context packets. The latest confirmed isolated regression passed **571 tests and 75 subtests**.
  Technical concepts moved to a separate page covering perception model comparisons, cloud request and
  use boundaries, and in-chat age-context updates. These product directions still await implementation or validation.
- **2026-11-25**: Added a [public architecture overview and permission boundaries](TECHNICAL_CONCEPTS.en.md#conceptual-architecture),
  with written game and work-chat examples distinguishing context interpretation from action eligibility. Documentation update only.
- **2026-11-25**: Expanded [memory, skills, and authority](TECHNICAL_CONCEPTS.en.md#memory-skills-and-authority), explaining how experience guides new observations, how procedures can be shared, and how risk shapes checking and action. Documentation update only.
- **2026-11-27**: Updated the Windows desktop UI prototype. Players can keep message excerpts, images, and text beside the conversation, or detach a tab into its own window and dock it again. Chat history now shows date markers. This update validates desktop interactions, not live model integration or game control.
- **2026-11-29**: Clarified the public positioning as a local-first AI companion for everyday life. Games remain a planned validation scenario. Documentation update only; no new capabilities or changes to the validation plan.

- **2026-12-05**: Verified in isolation that memory review defers when the system is busy or when current activity cannot be confirmed. The regression suite passed **705 tests and 155 subtests**. Live activity sources, production candidate selection, and end-to-end delivery remain unconnected. This is not a product acceptance milestone.

- **2026-12-07**: Verified in isolated testing that permission to preview an item cannot be reused to permanently delete it. Live desktop execution has not been validated.

- **2026-12-12**: Tested local inference through the desktop backend with isolated data. The backend can retain the visible reply and keep uncertain context cues separate from observed task state. Automatic replies in the regular chat and end-to-end memory recall have not been enabled or validated. [Evidence checkpoint](../evidence/2026-12-12_330c65b94845.md).
- **2026-12-13**: Fixed a case where an earlier request affected memory selection on the next turn. In an isolated desktop test with a local model, direct requests in English and Chinese retrieved the same test memory. Quoting someone else's request did not. We tested selection and context capacity, not whether the model could use that memory in its reply. [Evidence checkpoint](../evidence/2026-12-13_1b45599cc4c2.md).

<a id="from-remembering-to-responding"></a>
### 2026-12-15 | From Remembering to Responding

Last time, we checked whether ITHERLA could find a relevant memory. This time, a local model received that memory alongside the current request. We then read the saved reply back from desktop chat. We used isolated test data, not real private conversations.

The system treats a memory as a reference, distinguishes the model’s prior knowledge from information supplied this turn, and adjusts the reply limit to the space left in the context window.

We asked the model to explain a physics formula and give an example, then reversed the order of the two requests. Both reached the model intact in each run, and the saved replies matched the outputs. One reply illustrated the formula with a box. The other used a shopping cart but explained less of the formula. Receiving both requests does not guarantee answering both equally well. The prototype is not yet available for download.

[Evidence checkpoint](../evidence/2026-12-15_41d6dcad6d6b.md)

<a id="task-continuity"></a>
### 2026-12-20 | Picking Up Where We Left Off

Imagine asking an Agent to compare three sections of a document. If it needs to make room in its working context, should you have to type “continue” after each section?

In an isolated desktop test, a controlled test harness guided the same local task through two rounds of context reorganization. The second and third steps each ran once, with no new user message. A memory still awaiting review stayed on the list while unrelated work continued.

We also tested an interruption after a memory proposal was submitted. ITHERLA could locate the original proposal without submitting it again or claiming the write had succeeded. Urgency alone did not grant extra permissions.

These tests cover local task handoffs. They do not demonstrate autonomous scheduling by a live model or automatic resumption of external actions.

[Evidence checkpoint](../evidence/2026-12-20_c2a93ba09d9c.md)

## Maturity Notice

ITHERLA remains an active research and product-engineering project. It is not a finished download,
and real game control is not enabled. This document describes product direction, isolated baseline
work, and planned validation. It is not a guarantee of safety, legal compliance, commercial
readiness, or release timing.

