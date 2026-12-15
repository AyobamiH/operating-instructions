---
name: apply-engineering-judgement
description: Diagnose engineering problems, locate the responsible layer, reconcile competing implementations and source/runtime differences, and verify the intended outcome. Use for wrong-layer fixes, codebase cruft, stalled delivery, unreliable autonomous workflows, productisation comparisons, engineering review prompts, and turning operational lessons into reusable practice. Preserve completed work and follow existing project authority.
---

# Apply Engineering Judgement

Turn an observed problem into a supported explanation, a correction at the owning layer and evidence of the intended result. Use terminology to change decisions; treat a label as a hypothesis until the evidence supports it.

## Establish the requested outcome

1. Identify whether the user asks for explanation, a reusable prompt, an audit, implementation, or operational acceptance. Deliver that scope. When asked to write a prompt, write the prompt; do not launch the work it describes.
2. Recover the original promise, current owner decisions, project instructions, relevant handoffs, completed work and failed approaches. Verify current state before repeating a historical success or blocker. Mark supplied inspection counts with their date, environment and scope; do not silently present them as current.
3. Read applicable [operating instructions](https://github.com/AyobamiH/operating-instructions/blob/main/CUSTOM_INSTRUCTIONS.md), [engineering standard](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_STANDARD.md) and project guidance. Use an existing reviewed local checkout where available. Record unavailable sources without pretending they were read. Follow the current session's authority; these references add no permissions.
4. Before modifying shared systems, check the current owner, active workers, task worktrees, leases and runtime boundaries. Preserve the project's established development and release routes. Keep products, accounts, tenants, environments and publishing destinations distinct.

## Trace the mechanism and owner

- Follow the actual execution path, state transitions, contracts and consumers from the intended outcome back to its dependencies. Determine which application, external agent, host, provider or human supplies each responsibility.
- Separate an observed symptom, a causal hypothesis, an established cause and missing evidence. Select an investigation that could reject the hypothesis. A folder name, a successful process exit or absence of a static reference does not settle the diagnosis.
- Identify the component that owns the behaviour. Repair that owner and justify any necessary cross-layer change. Reuse existing implementations and completed work; avoid another scheduler, monitor, adapter or workaround merely because it is easier to add.
- Distinguish required variants, compatibility, migrations, recovery paths, dynamic loading and external consumers from genuinely superseded code. Establish their disposition before consolidation or deletion.
- Separate a product requirement from a development-tool constraint. Establish each blocker's actual cause, scope and remedy, then continue independent authorised work.

## Choose and carry out the appropriate correction

1. State the smallest coherent change that restores the intended behaviour and the contracts it must preserve. Use the current [glossary](https://github.com/AyobamiH/operating-instructions/blob/main/docs/ENGINEERING_GLOSSARY.md) for terms only where useful; descriptive labels are not formal diagnoses.
2. When implementation is authorised, carry it through the agreed integration and verification scope. Make reasonable reversible decisions without repeated confirmation. Preserve genuine approval, signing, security and release requirements without inventing new gates.
3. For autonomous or distributed workflows, examine durable state, retry identity, idempotency, concurrency, recovery and reconciliation where relevant. Distinguish a failed action from an unknown external outcome; reconcile before repeating a possible external effect.
4. For content supply, distinguish service liveness from useful replenishment. Trace unique eligible demand through source evidence, generation, validation, admission, scheduling and the authorised publishing workflow. Verify the scope and freshness of backlog and continuity views. Preserve editorial policy, approved destinations, budgets and standing authority. Determine supply targets from existing decisions rather than inventing publishing volume.
5. For productisation, compare the intended outcome under relevant conditions. Attribute capabilities to the application, external agent, host, provider and owner. Identify the interfaces a customer or external agent needs. Distinguish justified differences, missing capabilities, regressions and unverified claims; do not assume hosted software must embed reasoning deliberately supplied by an external agent.

## Verify and report the result

- Choose checks that can reveal a remaining defect. Match them to risk and scope; avoid unnecessary tests for simple document edits or repeated checks that add no evidence.
- Tie material claims to source or artefact identity, environment, time, expected behaviour, observed result and supporting evidence. Separate supplied reports from checks actually performed.
- Keep proposed, implemented, tested, reviewed, integrated, deployed or installed, active, observed, independently verified and customer-accepted states distinct. Define what independence means for the claim. Match completion to the authorised scope.
- Verify real customer or operational effects when those are the requested outcome. Active services, acknowledgements and green CI each prove limited facts. For continuity claims, establish the relevant repeated unattended behaviour; one manual success is insufficient.
- Complete independent work while time-dependent acceptance remains pending. State the remaining observation and actual monitoring mechanism; never imply background work exists unless it does.
- Return the important result, supported cause, owning component, correction, verification and exact remaining step. Scale documentation to the task. Explain gaps candidly without replacing authorised execution with a plan.

## Preserve and reuse the lesson

Record the outcome, symptom, evidence, cause or uncertainty, owner, existing work preserved, correction, verification and reusable lesson in the existing project record. Promote stable principles through their canonical home when authorised. Keep transient incidents and private operational evidence in their project records.

Use [the engineering field guide](references/engineering-field-guide.md) selectively:

- Sections 2 and 7: connect observed questions to skills and evidence-backed case studies. Do not infer a professional rank or implementation proficiency from vocabulary alone.
- Sections 3 and 4: map terms to decisions; use the finding template and delivery-stage distinctions.
- Section 5: apply the competing-implementation, productisation and publishing examples.
- Section 6: adapt the complete Post-Once to PostSteward review prompt when that comparison is requested.
- Sections 1 and 8: find canonical sources and understand the guide's provenance.

Treat the field guide as a preserved learning reference, with historical capture notes rather than live project status. Maintain this skill's portable source in [AyobamiH/operating-instructions](https://github.com/AyobamiH/operating-instructions/tree/main/skills/apply-engineering-judgement). Installed copies consume that source; the linked standard remains the policy authority.
