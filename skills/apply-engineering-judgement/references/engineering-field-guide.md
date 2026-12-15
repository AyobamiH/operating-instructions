# Engineering Judgement Field Guide

## From lived experience to dependable software

**Prepared for:** John W.O.E.

**Captured:** 15 December 2026, Europe/London

**Purpose:** Preserve the engineering vocabulary, reasoning, skills interpretation and reusable prompts developed in this conversation so they can be used across projects, reviews and agent handoffs.

This is a personal learning and application reference. Current operating rules remain in the canonical documents linked below. The guide records methods and interpretations; it does not certify professional proficiency, grant additional permissions or establish the current delivery status of any product.

> AI-generated code is not the outcome; dependable software, independently verified in real use, is the outcome.

## Contents

1. [Where this knowledge belongs](#1-where-this-knowledge-belongs)
2. [What the vocabulary means for your development skills](#2-what-the-vocabulary-means-for-your-development-skills)
3. [Terminology connected to decisions](#3-terminology-connected-to-decisions)
4. [A repeatable method for applying the knowledge](#4-a-repeatable-method-for-applying-the-knowledge)
5. [Worked examples](#5-worked-examples)
6. [Reusable Post-Once to PostSteward prompt](#6-reusable-post-once-to-poststeward-prompt)
7. [Learning, evidence and professional use](#7-learning-evidence-and-professional-use)
8. [Reuse, provenance and sources](#8-reuse-provenance-and-sources)

## 1. Where this knowledge belongs

The knowledge has three complementary homes:

| Resource | Purpose | Authoritative location |
| --- | --- | --- |
| Operating instructions | Cross-project preferences and working principles. | [CUSTOM_INSTRUCTIONS.md](https://github.com/AyobamiH/operating-instructions/blob/main/CUSTOM_INSTRUCTIONS.md) |
| Engineering standard | Applicable engineering conduct: ownership, root causes, consolidation, evidence, delivery and agent continuity. | [ENGINEERING_STANDARD.md](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_STANDARD.md) |
| Engineering glossary | The full terminology reference, including labels explicitly marked descriptive. | [ENGINEERING_GLOSSARY.md](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md) |
| This field guide | How to interpret the experience, apply the terminology, build skills and reuse the prompts. | This saved document. |

The canonical repository was checked while preparing this guide. Its main revision was [40a092eb52577a22ad7f62be506e1887254d935d](https://github.com/AyobamiH/operating-instructions/commit/40a092eb52577a22ad7f62be506e1887254d935d), and the glossary contained 314 entries. These are source-reference facts, not a new verification of any product or PC installation.

For overarching instructions, keep the maintained authority in the owner-controlled repository. Tool-specific and project-specific entry points should direct the relevant agent to the applicable guidance. A file in a home directory is useful only if that agent actually discovers or is directed to read it. A file being installed does not establish that an already-running session has ingested it or that the behaviour is technically enforced.

Keep each project's own architectural decisions, runtime configuration, acceptance evidence and outstanding work with that project. Personal learning notes can connect the lessons without combining distinct products or environments.

### The complete glossary is already preserved

Use the existing glossary for its full definitions. Its categories are:

- [Architecture and responsibility](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#architecture-and-responsibility)
- [Codebase debt and competing implementations](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#codebase-debt-and-competing-implementations)
- [Defects and problem solving](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#defects-and-problem-solving)
- [Source, deployment and runtime](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#source-deployment-and-runtime)
- [Testing and evidence](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#testing-and-evidence)
- [Durable execution and distributed systems](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#durable-execution-and-distributed-systems)
- [Infrastructure, CI and capacity](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#infrastructure-ci-and-capacity)
- [Security, authorisation and governance](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#security-authorisation-and-governance)
- [Reliability and operations](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#reliability-and-operations)
- [Git and collaborative engineering](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#git-and-collaborative-engineering)
- [AI agent failure patterns](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#ai-agent-failure-patterns)
- [Product and customer outcomes](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#product-and-customer-outcomes)
- [Portfolio, delivery and unfinished work](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#portfolio-delivery-and-unfinished-work)
- [Corrective techniques](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#corrective-techniques)
- [Engineering disciplines and principles](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md#engineering-disciplines-and-principles)

## 2. What the vocabulary means for your development skills

The vocabulary can make engineering judgement more precise, repeatable and transferable. Several of the original questions already identified real engineering concerns; the missing piece was often the name that made the concern easier to explain, investigate and delegate.

The categories form a map of development practice. Some describe capabilities already being exercised through the questions and decisions in the conversation. Others identify implementation techniques to deepen. Familiarity with a term and proficiency in applying it are different levels of evidence.

### Skills map

| Recurring question | Skill involved | Strong application of the skill |
| --- | --- | --- |
| Why was the fix made in the wrong layer or file? | Architectural judgement: separation of concerns, responsibility ownership and abstraction boundaries. | Trace the cause, identify the component that owns the behaviour, and correct it while preserving relevant contracts. |
| Why are several versions trying to solve the same problem? | Codebase evolution and maintainability: consolidation, dependency analysis and refactoring. | Establish the active consumers, explain necessary variants, select the authoritative owner and safely retire superseded paths. |
| Why is unnecessary code still scattered everywhere? | Software maintenance: dead-code analysis, change-impact analysis and debt management. | Establish what is unused, account for indirect consumers, and remove it without breaking scheduling, compatibility or recovery. |
| Is this actually on the live system? | Integration and release engineering: source-to-runtime traceability and configuration management. | Connect reviewed source to the installed version, active configuration and observed behaviour in the intended environment. |
| Did the fix actually fix it? | Verification and causal reasoning: root-cause analysis, regression testing and acceptance criteria. | Choose evidence that distinguishes a successful correction from a passing test or plausible explanation. |
| What should PostSteward inherit from what Post-Once has taught us? | Systems thinking and productisation: capability mapping, requirements traceability and operational learning. | Attribute outcomes to the application, agent, host, provider and owner, then make the intended customer workflow dependable. |
| Why does an authorised autonomous workflow keep needing me? | Autonomy and reliability design: authority modelling, exception handling, durable execution and recovery. | Separate initial authorisation from routine operation; design recovery and identify the exceptions that genuinely require intervention. |
| Where should instructions live so every agent knows? | Technical leadership and engineering governance: authoritative documentation, instruction scope and organisational learning. | Maintain a usable standard, arrange legitimate discovery and check whether its application prevents recurrence. |

These concerns span recognised software engineering disciplines. IEEE's Software Engineering Body of Knowledge includes requirements, architecture, testing, operations and maintenance as distinct knowledge areas. [S4]

### The strongest visible pattern

The conversation shows a recurring concern with whether engineering activity serves the intended outcome. The questions look across boundaries:

- From the visible symptom to the responsible component.
- From code written to code integrated, installed and running.
- From an internal arrangement to an independently usable customer product.
- From a demonstration to dependable unattended operation.
- From an individual correction to a lesson reusable in later work.

This supports an interpretation of systems-level judgement. It does not independently establish proficiency in every implementation technique or justify assigning a professional rank from a chat. SFIA assesses competence through professional skills together with knowledge, autonomy, influence, complexity and other attributes of responsibility. [S5]

### The useful progression

**Recognition → causal explanation → design of a correction → implementation and integration → outcome verification → prevention and reuse.**

Recognising a failure pattern is a useful skill. Its value increases when the explanation is supported, the correction is coherent, the result is verified and the lesson reduces recurrence.

This vocabulary complements knowledge of TypeScript, React, Node.js, Cloudflare, agents and other tools. It supplies questions that remain useful as the implementation technology changes.

## 3. Terminology connected to decisions

> A term sharpens the investigation; the evidence determines whether the diagnosis is correct.

Some labels below are descriptive working language rather than standardised terms. Their value lies in the distinction and decision they support.

### Architecture and codebase maintenance

| Observation | Useful terminology | Decision or investigation |
| --- | --- | --- |
| A functional fix is placed outside the component responsible for the behaviour. | Misplaced responsibility; abstraction or separation-of-concerns violation; wrong-layer remediation (descriptive). | Trace the actual execution path and contract. Locate the owning component. Explain any necessary changes across several layers. A folder name alone does not establish ownership. |
| A visible symptom is suppressed while the underlying failure remains. | Symptom patching (descriptive); root-cause analysis and remediation. | Establish the failure mechanism and choose a correction that prevents recurrence under the relevant conditions. |
| Several implementations attempt to own the same behaviour. | Duplication; redundant implementation; implementation sprawl (descriptive); split authority (descriptive). | Identify active paths and consumers. Distinguish justified variants from abandoned attempts before consolidating. |
| Implementation increasingly departs from the intended structure. | Architectural drift; architectural erosion; architectural debt. | Compare current boundaries and dependencies with the intended architecture and current requirements. Record justified evolution as well as defects. |
| Old or unnecessary material remains in the codebase. | Codebase cruft; obsolete, orphaned, redundant or dead code. | Classify each candidate using evidence. Unreferenced, currently inactive and demonstrably unnecessary are different conditions. |
| Temporary fixes accumulate and make changes harder. | Workaround accumulation; patch proliferation (both descriptive); accidental complexity; technical debt. | Establish what each workaround protects, repair the owning cause, migrate consumers and retire superseded work safely. |

### Delivery and evidence

| Observation | Useful terminology | Decision or investigation |
| --- | --- | --- |
| The code under inspection differs from what actually runs. | Source-runtime divergence (descriptive); version skew; deployment or configuration drift. | Establish source revision, build identity, installation, activation, configuration and observed runtime. |
| Work exists but has not reached its intended consumers. | Integration gap; release gap; activation gap; delivery debt (descriptive labels). | Locate the last verified delivery stage and the exact remaining step that would make the capability usable. |
| Tests pass while the required behaviour is absent. | Test coverage gap; low test fidelity; false green or mock-reality gap (descriptive). | Select a meaningful test oracle and exercise the relevant real integration or customer workflow. |
| An acknowledgement is treated as proof of the effect. | Acceptance-evidence gap (descriptive); end-to-end or operational verification. | Verify the requested effect through the authoritative state, receipt or independent readback appropriate to the task. |
| Development-tool restrictions are treated as product requirements. | Requirements classification; separation of product and project constraints. | Establish the restriction's origin, causal relevance and scope. Use an authorised suitable delivery path without changing the product promise unnecessarily. |

### Reliability and autonomy

| Observation | Useful terminology | Decision or investigation |
| --- | --- | --- |
| A repeated operation creates duplicate external effects. | Idempotency; deduplication; retry semantics. | Identify the operation's identity and the boundary at which duplicate effects must be prevented. |
| An operation may have succeeded before its acknowledgement was lost. | Ambiguous outcome; reconciliation; crash recovery. | Preserve the uncertainty and inspect receipts or authoritative state before retrying an external effect. |
| A workflow resumes only after the owner repeatedly intervenes. | Hidden human dependency; operational dependency (descriptive where used as a label). | Trace what the person supplies: authority, information, interpretation, repair or a missing capability. Automate the parts within the intended scope and existing authority. |
| Several workers can perform the same work concurrently. | Concurrency control; leases; fencing; durable state transitions. | Establish which actor owns each operation and how stale or competing execution is excluded where needed. |

### Learning from a live system and building a product

| Concept | Meaning in this discussion | What it changes |
| --- | --- | --- |
| Live operational prototype | A system used in real operation that generates learning about behaviour and limitations. | Investigate real workflows and failures; do not assume a prototype is fully reliable or disposable. |
| Operational reference system | An existing system whose observed behaviour informs a comparison. | Establish the evidence and conditions behind each reference capability. |
| Productisation | Turning useful capabilities and operating experience into a repeatable, supportable customer offering. | Account for onboarding, interfaces, isolation, configuration, recovery and customer independence. |
| As-built and as-operated assessment | Comparing implementation with how the system actually runs. | Inspect source and runtime; explain divergences. |
| Capability attribution (descriptive) | Identifying which actor or component supplies each part of an outcome. | Avoid attributing an external agent's reasoning or the owner's work to the application itself. |
| Behavioural parity | Equivalent intended behaviour under relevant conditions. | Compare outcomes and contracts; account for deliberate differences and additional product requirements. |
| Productisation gap analysis | Comparing operational learning with the customer product's capabilities and constraints. | Classify what transferred, what changed intentionally, what remains missing and what is unverified. |
| Requirements traceability | Connecting a promise or requirement to implementation and evidence. | Follow each material promise through design, source, integration, runtime and acceptance. |
| Architectural reconciliation | Resolving differences in responsibilities and boundaries across systems. | Put each capability in its appropriate owner and interface rather than copying an internal arrangement blindly. |

## 4. A repeatable method for applying the knowledge

### Four questions for any useful term

1. What condition does it describe?
2. What evidence would establish or reject it?
3. What engineering decision changes if it is true?
4. What observation would show that the correction worked?

There is no need to memorise every glossary entry. Learn the concepts that change decisions in the current work, then keep the evidence and lesson available for reuse.

### Finding and correction template

Copy this into the existing project record when a finding is material:

```text
Intended outcome:
Observed symptom or capability gap:
Relevant term and why it may apply:
Evidence, exact source/artifact, environment and observation time:
Established cause:
Hypotheses and unresolved uncertainty:
Responsible component or architectural layer:
Existing implementation, completed work and decisions to preserve:
Affected consumers and contracts:
Smallest coherent correction:
Relevant authority or genuine constraint, if any:
Verification that could reveal a remaining failure:
Expected result:
Observed result:
Current delivery stage:
Exact remaining step, owner or dependency:
Reusable lesson:
```

Scale the record to the risk and task. A small reversible edit does not need a new bureaucracy. The purpose is to expose the cause, owner, evidence and outcome.

### Keep delivery stages distinct

| Stage | What it establishes |
| --- | --- |
| Proposed | A change or approach has been described. |
| Implemented | Source or configuration has been changed. |
| Tested | Stated checks ran against identified inputs and produced recorded results. |
| Reviewed | The stated review was completed against identified material. |
| Integrated or merged | The intended source has joined the authoritative integration line or equivalent destination. |
| Built or packaged | A deliverable artefact has been produced from identified inputs. |
| Deployed or installed | The artefact reached the intended environment. |
| Activated | The required route, service, flag, schedule or traffic path is enabled. |
| Observed | Relevant behaviour has been exercised or seen in that environment. |
| Independently verified | Appropriate independent evidence supports the claim; identify the independence and its limits. |
| Customer accepted | The agreed customer outcome and acceptance conditions have been demonstrated. |

These are distinctions for honest reporting, not a mandatory identical pipeline for every task. Source-only work can complete within its agreed scope. A claim of operational delivery requires evidence of the intended operation.

### Move lessons earlier in development

| Previous failure pattern | Preventive design question |
| --- | --- |
| Competing implementations accumulated. | Where does this responsibility already live, and can the existing implementation be extended? |
| The live system behaved differently from the inspected source. | How will the actual running version and configuration be identified and verified? |
| A workflow repeatedly required owner intervention. | What happens after interruption, uncertainty or expired credentials, and who owns recovery? |
| An internal workflow did not transfer to the product. | Which application, agent, host and human contributions must the customer journey provide or expose? |
| Agents repeatedly rediscovered the same rule. | Where will the decision be maintained, and how will the relevant agents discover it? |
| Reported completion lacked the requested effect. | What observable result would establish acceptance, and what evidence could disprove the claim? |

## 5. Worked examples

### Example A: several implementations of the same responsibility

**Starting observation:** Several versions of code appear to solve the same problem.

**Initial concepts:** Implementation sprawl, duplicated responsibility and possible architectural drift.

**Investigation:** Trace callers, CLI and configuration entry points, dynamic loading, build and packaging references, scheduled tasks and external consumers where relevant. Establish what runs and why each implementation exists. Some variants may support different platforms or compatibility requirements.

**Correction:** Select or improve the authoritative owner. Migrate the affected consumers, preserve necessary contracts, and retire only the paths demonstrated to be superseded. Retain unresolved candidates with a clear reason.

**Verification:** Exercise the affected behaviour, including relevant packaging and runtime paths. A smaller file count does not by itself establish success.

**Reusable instruction:**

> Trace the active implementations and their consumers, explain intentional duplication, consolidate the responsibility into its appropriate owner, and retire superseded paths after verifying the affected workflows.

### Example B: a working internal system informing a customer product

**Starting observation:** Post-Once is a live operational experiment whose lessons should inform PostSteward.

**Initial concepts:** Productisation, capability attribution, behavioural parity and requirements traceability.

**Investigation:** Determine what Post-Once itself supplies and what is supplied by ChatGPT Work or another external agent, the computer and scheduler, the publishing provider, and the owner. Establish the conditions under which each outcome has been observed.

**Correction:** Decide which responsibilities PostSteward should implement directly and which it should expose through stable interfaces to an authorised external agent. Adapt identity, isolation, configuration, persistence and recovery to the customer journey. Preserve deliberate differences supported by product decisions.

**Verification:** Exercise the agreed journey with an independent customer context and the intended authorised agent. Establish what happens after interruption and ambiguous provider outcomes. Record any recurring owner contribution explicitly.

The product does not automatically need to embed intelligence that is intentionally supplied by an external agent. It does need the interfaces and reliable execution that allow the agreed workflow to succeed.

### Example C: the job ran, but the expected publication is absent

This is an illustrative diagnostic example, not a statement about current Post-Once or PostSteward status.

Trace the relevant stages: work accepted, persisted, dispatched, submitted, provider accepted, result recorded and publication read back. Identify the last established stage and distinguish a confirmed failure from an unknown outcome.

If the provider may have accepted the action before an acknowledgement was lost, reconcile that outcome before repeating the external effect. The correction could belong to dispatch, state persistence, recovery, credentials, an adapter or status reporting; the visible symptom does not settle ownership.

A scheduler process existing, a successful HTTP response and a verified publication each establish different facts. Choose the evidence required by the original publishing promise.

## 6. Reusable Post-Once to PostSteward prompt

The following is a consolidated reusable version of the prompt developed in this conversation. It preserves the intended scope and distinctions. It is a prompt for the agent receiving the task; saving it does not mean a codebase audit has been performed.

---

### Post-Once to PostSteward: operational learning, productisation and capability reconciliation

Treat Post-Once as a live operational reference system whose actual behaviour, limitations, failures and lessons should inform PostSteward's development. Establish what the system currently is, what it is not, what has been learned through real use, and which parts of that learning have reached the product.

Recover the original product promise, subsequent owner decisions, relevant available history, current project instructions and authoritative evidence. Verify current state before reopening completed work or repeating an earlier blocker. Preserve existing capabilities, useful fixes, failed approaches and the lessons they established.

Perform a thorough, evidence-led comparison across the relevant codebases and running environments. Define the repositories, revisions and environments inspected. Trace the material customer workflows end to end. Be explicit about anything you could not inspect; do not claim exhaustive coverage without evidence.

#### 1. Establish the actual Post-Once baseline

Identify the authoritative source, installed runtime, configuration, schedules, persistence, integrations, operational records and available acceptance evidence.

For each relevant capability, establish what is implemented, active, observed to work, limited, unreliable, manually assisted or unverified. Explain the conditions under which the evidence applies. Do not assume that the operational prototype has proved every production requirement.

Recover lessons from real operation, including failures, interruptions, recovery, repeated interventions, deployment differences and previously attempted fixes. Treat historical claims as leads to verify against current authoritative evidence.

#### 2. Attribute each capability to its actual provider

Separate the contributions of:

- Post-Once's own code and state.
- ChatGPT Work or another external agent's reasoning, planning and orchestration.
- The computer, operating system, scheduler, credentials and other host capabilities.
- External publishing platforms and services.
- The owner or another human supplying authorisation, information, judgement, repair or recurring intervention.

For every material workflow, explain who supplies each responsibility and through which interface. Do not attribute the whole successful arrangement to the local application. Determine which responsibilities PostSteward should implement and which an authorised external agent is intended to supply.

#### 3. Trace complete workflows across the relevant codebases

Inspect the relevant relationship between Post-Once, its installable/bootstrap runtime and PostSteward. Keep their purposes and ownership distinct.

Trace the applicable workflows through discovery and configuration, identity and authorisation, agent access, content or work preparation, scheduling, execution, provider submission, persistence, retries, crash recovery, reconciliation, observability, revocation and customer-facing status.

Follow source, API contracts, configuration, packaging, build and deployment entry points, installed versions, active services and actual consumers. Identify the authoritative implementation of each responsibility. A catalogue of matching files or similarly named features is insufficient to establish equivalent behaviour.

Separate product requirements from development-tool and infrastructure requirements. Establish the current relevance and scope of each constraint.

#### 4. Reconcile authority, autonomy and human dependency

Distinguish initial standing authorisation from routine execution and from exceptional intervention. For every approval or human review step, establish its source: explicit owner decision, provider requirement, necessary technical control, temporary workaround or later implementation choice.

Compare the intended Professional and Autonomous product journeys against current owner decisions and implemented behaviour. Establish whether the intended authorised external agent can achieve the relevant workflow through PostSteward as it does through the existing operational arrangement.

Identify recurring human dependencies and explain precisely what the person supplies. Preserve genuine authority, isolation, revocation and provider boundaries. Existing interfaces and authorisation may already permit the intended work; verify them before proposing new gates or new systems.

Do not assume PostSteward must contain an internal planner if the agreed product model delegates planning to an external agent. Determine the interfaces, state, feedback and reliable execution that the external agent requires.

#### 5. Classify the transfer of learning and capability

For each material capability or operational lesson, classify its status using evidence:

- Incorporated and verified under the relevant conditions.
- Adapted appropriately to the product's architecture or customer requirements.
- Implemented but awaiting integration, release, activation or acceptance.
- Partially implemented.
- Missing where required by the agreed product promise.
- Regressed relative to established intended behaviour.
- Intentionally different under a documented owner or product decision.
- Unverified because evidence or access is missing.

Explain what each difference means for the actual customer or agent workflow. A difference is not automatically a defect, and absence of evidence is not proof of absence or success.

#### 6. Investigate codebase debt and architectural consistency

Identify misplaced responsibilities, symptom patches, competing implementations, duplicate configuration, obsolete paths, orphaned files, dead code, abandoned workarounds, stale feature flags and source/runtime divergence where evidence supports them.

Trace dependencies and actual consumers before proposing deletion. Account for dynamic entry points, migrations, compatibility, optional and platform-specific behaviour, rollback, recovery and external consumers. Distinguish deliberate redundancy from accidental duplication.

Prefer reuse and repair at the owning layer. Where replacement is warranted, explain migration, compatibility, cutover, rollback and retirement. Avoid creating another implementation solely because it is easier to modify.

#### 7. Tie every material conclusion to evidence

Distinguish documented, proposed, implemented, tested, integrated, deployed or installed, active, observed and independently verified states.

Attach the relevant source revision or artefact, environment, observation time, scope, expected behaviour, observed result and evidence reference. Explain what passing tests prove and what remains outside their coverage. Use meaningful provider or runtime readback where applicable and authorised.

Verify the intended customer and agent outcomes, including relevant failure and recovery paths, within the task's authority. State access gaps and unresolved questions precisely. Do not turn a merged branch, registered tool, running process or successful acknowledgement into a claim of full operational acceptance.

#### 8. Deliver concrete findings and corrective work

Produce a comparison with these columns:

| Capability or lesson | Post-Once behaviour and dependencies | PostSteward behaviour and intended responsibility | Evidence and delivery stage | Material difference and customer consequence | Owning component and corrective action |
| --- | --- | --- | --- | --- | --- |

For each material correction, provide the established cause or uncertainty, existing work to preserve or reuse, responsible layer, smallest coherent change, affected consumers, verification method and intended outcome.

Prioritise work by its effect on the agreed customer promise, operational reliability and completed work awaiting delivery. Continue already-authorised implementation and verification where that is part of the receiving task. Keep an audit-only request within its agreed scope. Do not invent additional approval gates or claim unperformed implementation.

Conclude with what operation has taught us, what the product has incorporated, where it is behind, which differences are justified, and the exact engineering or evidence still needed to close the relevant gaps.

---

## 7. Learning, evidence and professional use

### Developing with agents

Engineering contribution includes framing requirements, locating responsibility, judging trade-offs, directing implementation, evaluating changes and verifying outcomes. These are useful skills when implementation is delegated to an AI agent.

Precise terms can improve delegation:

- Root-cause analysis asks for an explanation of the failure mechanism.
- Architectural ownership asks where the correction belongs and what contracts it affects.
- Source/runtime reconciliation asks what is installed and active.
- Operational acceptance asks whether the intended real-world workflow succeeds.
- Hidden human dependency analysis asks where recurring intervention supplies a missing part of the workflow.

Each phrase needs concrete scope and relevant evidence. Repetition of sophisticated terminology is not evidence that an agent understood or solved the problem.

The useful review questions are: Does the evidence support the diagnosis? Does the change address the responsible component? Does it preserve the required behaviour? What observation would establish the intended outcome?

### Preserve a small evidence-backed case study for a material lesson

```text
Problem and original promise:
Why the problem mattered:
Cause and evidence:
Decision and trade-off:
Correction and owning layer:
Verification and exact scope:
Result and limitations:
What changed in subsequent practice:
Links to source, review and operational evidence:
```

This can support future reviews, technical writing, portfolio evidence and interviews once the underlying claims are verified and appropriate to share. Personal or private operational details should remain in their authorised records. Capture learning in the existing project structure instead of creating a competing incident or status system.

### What progress looks like

Useful signs include clearer diagnoses, fewer competing implementations, fewer repeated interventions, less time lost between implementation and usable delivery, and more completion claims supported by relevant evidence. These are suggested outcomes to assess, not achievements asserted by this document.

Choose a current problem, apply the four questions in Section 4, deliver the correction within its scope, and preserve the resulting evidence and lesson. Repeated application builds a stronger body of expertise than memorisation alone.

## 8. Reuse, provenance and sources

### Reuse instruction for another session

> Use this field guide to connect observed problems to the relevant engineering concepts, investigate their causes, preserve completed work and define evidence of the intended outcome. Consult the linked canonical instructions for current policy. Verify the current project state and available evidence before making claims or changes. Apply the terminology only where it changes a decision.

Open the saved document for future edits and update that item. Keep the glossary and engineering standard in their canonical repository; link to them rather than maintaining independent policy copies. Promote a reusable lesson into the appropriate canonical document when an authorised change is warranted.

### Provenance and scope

- The skills interpretation and examples derive from the questions and reasoning in this conversation. They are an assessment of expressed concerns and decision criteria, not a coding examination or certification.
- The reusable prompt is a consolidated version of the discussion. It does not assert that its requested audit, implementation or acceptance work has been completed.
- The canonical operating instructions and engineering standard were read during preparation. The glossary's category headings and entry count were checked. The repository's main revision was retrieved as recorded in Section 1.
- The guide adds a personal application layer. It does not modify the canonical documents, install instructions on a PC or establish that active agents have read it.
- Framework sources below were consulted for the preceding skills explanation. They support the broad scope of software engineering and the distinction between knowledge and demonstrated responsibility; they are not a rating of the user.

### Sources

**[S1] Canonical operating instructions:** [CUSTOM_INSTRUCTIONS.md](https://github.com/AyobamiH/operating-instructions/blob/40a092eb52577a22ad7f62be506e1887254d935d/CUSTOM_INSTRUCTIONS.md). Snapshot at the checked revision; use the main-branch link in Section 1 for current guidance.

**[S2] Canonical engineering standard:** [ENGINEERING_STANDARD.md](https://github.com/AyobamiH/operating-instructions/blob/40a092eb52577a22ad7f62be506e1887254d935d/docs/ENGINEERING_STANDARD.md). Supports the ownership, consolidation, evidence, delivery and continuity methods summarised here.

**[S3] Canonical engineering glossary:** [ENGINEERING_GLOSSARY.md](https://github.com/AyobamiH/operating-instructions/blob/40a092eb52577a22ad7f62be506e1887254d935d/docs/ENGINEERING_GLOSSARY.md). Full preserved vocabulary; descriptive labels are identified in that source.

**[S4] IEEE Computer Society:** [SWEBOK Guide V4.0 Topics](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics). Source for the breadth of software engineering knowledge areas.

**[S5] SFIA Foundation:** [How SFIA works: levels of responsibility and skills](https://sfia-online.org/en/about-sfia/how-sfia-works). Source for assessing professional competence through skills and attributes of responsibility.

### Change record

- **15 December 2026:** Initial field guide captured from the engineering terminology, productisation prompt and skills discussion; canonical source locations verified and linked.
