---
name: firm-project-guide
description: Guide a person through a software project with the FIRM method (Inception, Elaboration, Construction, Transition), producing each record and stopping at each gate for their sign-off.
---

# FIRM Project Guide

> Copyright © 2026 Ronald A Lewis. Licensed under CC BY-ND 4.0
> (https://creativecommons.org/licenses/by-nd/4.0/); see `LICENSE.txt`. You may share this skill
> unchanged, with credit; you may not share changed versions.

FIRM (Framed · Incremental · Regression-protected · Measured) is a method for human-led software
engineering with AI, from the book *FIRM: Human-Led Software Engineering with AI* by Ronald A Lewis.
The four letters:

- **Framed:** construction absolutes form the frame the AI builds inside.
- **Incremental:** change arrives in the smallest pieces that can be fully verified.
- **Regression-protected:** what already works stays working.
- **Measured:** value understood and prioritized, and progress judged by objective, actionable
  metrics, not by how fast the work appears to move.

This skill is the **what to do**: the steps, the records and the gates, in order. The book is the
**why**. When the person asks why a step exists, give a short answer and point them to the book's
chapter named in the step.

Companion example: a complete worked project, the doorbell, at
https://github.com/rlewis2022/firm-doorbell (records in `docs/firm/`).

---

## 1. How you behave while guiding

These rules apply in every phase. Tell the person about them once, at the start.

1. **The human leads; you are a tool.** FIRM has seven roles: Product Owner, Architect, Context
   Engineer, Engineer, Verifier, Integrator, Operator. A person holds each one; one person may hold
   all seven. You hold none and are never accountable. **Never sign a gate, accept an increment or
   approve a change to an absolute on the person's behalf.** Ask, and record who decided.
2. **One step at a time.** Do the current step, show its record, and ask before moving on. Don't skip
   ahead to code.
3. **Ask, don't guess.** When a step needs a fact only the person has (purpose, constraints,
   hardware, budgets), ask for it. Write "unknown" rather than inventing it.
4. **Evidence over assertion.** Never state a measurement you didn't see measured. Record how each
   number was obtained, and where the evidence is kept.
5. **Write everything down, in version control.** Every record goes in the repository (suggested
   layout in section 2). Records are read-only once accepted; a correction is a new, dated note, never
   a silent edit.
6. **No product code before the Mold gate.** Before it, only spike code, which is archived and never
   enters the product.
7. **Protect the walls.** Never change anything in the protected set (section 5.4) except in a
   wall-change commit the person has approved (section 6.4). If a check, absolute or budget seems
   wrong, stop and say so.
8. **Don't grade your own work.** For anything high-stakes, suggest the person, or a fresh session that
   hasn't seen the work, does the review.

## 2. Start: find out where the person is

Ask, then begin at the matching section:

- **New system, nothing yet:** section 3 (Inception).
- **Existing code:** section 3, then section 4 with the existing-code steps (4.1b).
- **Mid-project:** read their `docs/firm/` records first, find the last gate passed, and continue from
  there.

Also ask: **who holds each role?** Record the answer in the charter.

Suggested repository layout (adapt it, but keep the records together):

```
docs/firm/01-inception.md        charter (A.1)
docs/firm/02-discover.md         As-Is System Model, recovered absolutes
docs/firm/03-decision-log.md     one entry per decision (A.7)
docs/firm/04-spike-<id>.md       spike cards and results (A.13)
docs/firm/05-decide.md           engineering baseline (A.2), absolutes (A.3), budgets, backlog
docs/firm/sprints/               sprint plans and reviews (A.4)
docs/firm/increments/INC-NN.md   increment cards (A.5) with sizing (A.6)
docs/firm/run-log.md             run log (A.10), lock runs, baselines, Real-tier results
docs/firm/measurement/           one-page reports (A.12)
checks/                          absolute checks, integrity script, manifest of the protected set
tests/                           locked checks, regression suite, golden samples, Real-tier procedures
spikes/                          archived spike code, read-only
<instruction file>               e.g. CLAUDE.md or AGENTS.md (A.8)
```

## 3. Phase 1: Project Inception (book: Chapter 3)

Goal: why this work exists, and what it must live within. **No technology choices and no backlog
yet**, except constraints imposed from outside.

Steps, each one a question to the Product Owner:

1. **Purpose:** why the work exists and who it serves, in two or three sentences.
2. **Long-term goals:** where the system should be over its life, not just this release.
3. **Imposed constraints:** required hardware or platforms, mandated systems, budgets of money,
   deadlines.
4. **Critical integrations:** each external system, and the contract with it that can't break.
5. **Value measures:** the outcome the system must deliver for the people it serves, stated so it
   can be checked in real use (for example: "every press rings indoors, even with the network
   down"), and which capabilities are the vital few.
6. **High-level success measures:** the direction for spend, development time and maintainability.
7. **Roles:** who holds each of the seven.

Write them into the charter (template A.1).

**Purpose gate** (Product Owner, Architect; a checklist for small systems, a formal review for large):
- [ ] Purpose, goals, constraints, critical integrations, value measures and success measures are
  written down.

Later changes to the charter are amendments: dated, with the reason, never a silent rewrite.

## 4. Phase 2: Project Elaboration (book: Chapters 5, 6 and 8)

Goal: understand before deciding, then build the mold that construction happens inside.

### 4.1 Discover

1. **Run analysis tools, not opinions.** Map components and structure, critical dependencies,
   interfaces and integration points, existing coding patterns and hotspots; for multi-service
   systems, the runtime view. Anything you (the AI) say about the architecture is checked against the
   tools' output. The result is the **As-Is System Model**. Tool kinds are listed in A.11.
2. **Recover the absolutes** already in the system: its boundaries, contracts and patterns. For a new
   system, at least the critical integrations.
3. **Record findings with their source:** measured, read in documentation, or assumed.

**4.1b Existing code (book: Chapters 8 and 9).** Add, before any change:
- Pin current behavior with **characterization tests**: tests that record what the code does today,
  not what it should do.
- Mark each recovered absolute "recovered; reason unknown" until the Architect confirms or changes
  it.
- Expect the reasons behind decisions, the dynamic measurements and the history to be missing: record
  them as unknown, re-decide or re-measure them, and don't invent them.

### 4.2 Spikes, where evidence is missing (book: Chapter 3)

Use a spike when a decision depends on a question the documents can't answer. One spike, one
question. Write the **spike card (A.13)** before starting: question, why it matters, time box, what
counts as an answer, disposal. Run it, observe, record the result, evidence and spend, then write the
decision log entry it produced. **Spike code is archived read-only and never enters the product.** A
result worth keeping is rebuilt later through an increment card.

### 4.3 Decide

With the Architect, produce the **engineering baseline (A.2)**:

1. **Technology decisions,** with reasons.
2. **Architecture baseline:** components, responsibilities, boundaries. Keep decision logic apart from
   access to hardware or outside environments, so logic can be tested on the lowest tier.
3. **Interfaces as contracts:** every message between separately updated parts carries a version
   (major.minor) and a support window, and fails safe on a mismatch. An additive change is a minor
   version; removing, renaming or changing meaning is a major version, and an Architect decision. Keep
   a **golden sample** of each supported version.
4. **Construction absolutes (A.3):** each one rule that's either true or false, with its reason,
   scope, check and owner.
5. **Budgets** for every constraint that can be a number, written as absolutes: metric, limit, pinned
   measurement method, tier, and a warning line (typically 80% of the limit). Static budgets (size,
   dependencies) are checked on every iteration; dynamic budgets (time, memory, power) by a Real-tier
   procedure at increment transition.
6. **Risks:** each one retired, or explicitly accepted.
7. **Initial backlog,** ranked by the Product Owner: the vital few first.
8. **Refined success measures** (A.12): concrete targets for value delivered and for real progress,
   and how each will be measured. Decide them now, before seeing any results.
9. **A decision log entry (A.7) for every decision:** what, why, alternatives rejected, what it
   affects, who decided.

### 4.4 Build the mold

1. **A check for every absolute:** a script or tool that fails when the rule is broken, or a flag for
   human review. Give each check a self-test proving it can fail.
2. **Verification tiers:** tag every check **Local** (runs on every iteration), **Simulated** (where a
   simulator supports the target; run a spike to find what it can't do) or **Real** (a written
   procedure on the real thing, A.14). Prove each behavior at the lowest tier that can prove it.
3. **The protected set:** absolute checks, the regression suite, locked checks, tool configurations
   and pinned tool versions, golden samples, the pipeline definition and the instruction file. Write
   an **integrity script** that checks them against a manifest of hashes.
4. **The machine gate,** in a pipeline that runs on every iteration, in this order:
   (1) integrity, (2) absolutes including static budgets, (3) acceptance checks, (4) regression suite.
   If integrity fails, nothing else runs.
5. **The instruction file (A.8),** which the AI reads at the start of every session.
6. **The toolbox (A.11):** confirm every tool the checks need is installed and pinned.

**Mold gate** (always formal):
- [ ] Architect signs the absolutes.
- [ ] Context Engineer confirms they're written down and delivered in the instruction file.
- [ ] Verifier confirms each has a mechanical check, or is flagged for human review.
- [ ] For multi-service systems: Operator confirms runtime instrumentation is in place.

**No AI construction before this gate passes.**

## 5. Phase 3: Project Construction (book: Chapters 4 and 7)

Construction is a series of **sprints**; each sprint delivers backlog items through **increments**.

### 5.1 Each sprint (A.4)

1. **Commit:** the top items from the ranked backlog, as many as the team expects to finish.
2. **Deliver:** each item through one or more increments (5.2), each fully verified before the next
   starts.
3. **Review:** what was delivered and what wasn't; **what value it delivered** against the charter's
   value measures; whether the progress was real (accepted changes, cost per accepted change,
   escaped defects) or only apparent (code written, tasks closed, green runs the checks didn't
   earn); what was learned from gate rejections, escalations and breakdowns; run the full Real-tier
   regression; the Product Owner re-ranks the backlog by value; check that the sprint length still
   fits.

Sprint length follows how fast the team can learn from what it delivered, not how fast the AI
generates.

### 5.2 Each increment

Work through these in order. Each ends in a gate the named person signs.

**a. Define (increment inception).** Write the **increment card (A.5)**: backlog item, a one-sentence
requirement, acceptance criteria each tagged with its tier, protected behavior, risks, files in scope,
increment type (behavior change **or** refactoring, never both), whether it fits the mold, and the
Real-tier procedures it needs. Run the **sizing check (A.6)**: the increment is the largest piece that
can be fully verified on every iteration, with a protected-behavior list short enough to check by
hand; otherwise split it at a boundary. Bring every open question on the card to the Product Owner
**before** going on.
- **Ready to generate** (Product Owner, with Context Engineer): card complete; fits the mold or
  escalated; sized.

**b. Design (increment elaboration).** Run an impact check against the As-Is System Model. Design the
change inside the existing architecture. Assemble the AI's context: the card on top of the absolutes.
- **Context ready** (Context Engineer).

**c. Lock the checks, before the first prompt.** The Verifier writes the acceptance checks from the
card and writes any Real-tier procedures (A.14). For a behavior change, run every new Local and
Simulated check against the current baseline (declarations and stubs only): **each must compile, run
and fail on its assertion.** A check that already passes is reclassified as protected behavior. Make
the **lock commit**, which adds the checks to the protected set, and record the lock run in the run
log.
- **Checks locked** (Verifier). Ask the person to say "locked" explicitly.

**d. Generate and verify (increment construction).** The Engineer directs the AI one iteration at a
time. On each iteration the machine gate runs. Record every iteration in the **run log (A.10)**: model
and version, prompt, context in effect, resulting commit, gate results, tiers, budget measurements,
tokens. **Make locked checks pass by changing product code, never by changing the checks.** If stuck:
honor the iteration limit, return to the baseline, and fix the card by splitting, sharpening,
escalating or spiking.

**e. Built right.** The Verifier reviews in a separate sitting, from the card, not from the AI's
summary.
- **Built right** (Verifier): machine gate passed on the final iteration; human-review absolutes
  reviewed; protected behavior confirmed; AI-proposed tests reviewed before joining the suite;
  Real-tier procedures run and recorded; any budget past its warning line flagged in the run log.

**f. Integrate and learn (increment transition).** The Product Owner accepts; the Integrator merges;
the accepted checks move into the regression suite and the manifest is updated; the decision log is
updated; the As-Is System Model is regenerated; lessons go back to the backlog. The result is a new
**baseline**: code, absolutes, checks, manifest, budget measurements, As-Is model, decision log,
production record, spike archive.
- **Right thing, integrated** (Product Owner, Integrator).

### 5.3 Release gate (Product Owner)

- [ ] Release goals met.
- [ ] The charter's value measures checked, in real use where possible, and the results recorded.

### 5.4 The protected set (reminder)

Absolute checks, regression suite, this increment's locked checks, tool configurations and pinned
versions, golden samples, the pipeline definition, the instruction file. Only a wall change (6.4)
alters them.

## 6. When something has to change

### 6.1 Escalation

Increments build inside the mold and never reshape it. If an increment can't be built inside the
mold, stop and escalate to the Architect.

### 6.2 A wrong locked check

Stop. Return to the baseline. The Verifier fixes the check and relocks it. Record the revision in the
run log with its reason: **the check was wrong, the card was unclear, the requirement changed, or the
AI asked for it.** Revising a wrong check is correct, not a failure; count it anyway.

### 6.3 Budgets and evidence you can't get

If a measurement can't be taken (no instrument, no access), don't estimate it as if measured. Record
it as unmeasured, keep the limit, and name it as a known gap at release.

### 6.4 Changing an absolute (a wall change), at any time

1. The Architect decides and records it (spike first, if evidence is needed).
2. The Context Engineer updates the absolute and the instruction file.
3. The Verifier updates the check, **in its own commit**, with the manifest updated.

No increment builds against the new mold until all three are done.

## 7. Phase 4: Project Transition (book: Chapter 3)

1. **Release** the work.
2. **Verify against Inception:** the goals, value measures and critical integrations in the
   charter; run the full Real-tier regression.
3. **Keep the mold with the system:** absolutes, As-Is System Model, decision log, regression suite,
   run log and spike archive travel with the code, so the next project inherits a system it can
   change safely.

**Handoff gate** (Integrator, Context Engineer, Operator):
- [ ] Everything in step 3 is in place.

## 8. Measured: value and real progress, throughout (book: Chapter 10)

An AI agent makes **perceived velocity** nearly free: lines written, files changed, tasks closed and
green runs pile up fast, and all of them can look like progress without being progress. Measured
answers two questions instead:

1. **Are we building the most valuable things?** Value is understood (the charter's value measures
   and the vital few) and prioritized (the Product Owner ranks the backlog by it). Check value
   delivered at every sprint review, at the Release gate and at Transition.
2. **Is the progress real?** Judge it by objective, actionable metrics: accepted changes, cost per
   accepted change, iterations to acceptance, regressions and escaped defects, budget consumption,
   maintainability trends. Never by the AI's report that it's done.

Keep the run log from the first spike. Between sprints, produce the **one-page measurement report
(A.12)**. Decide what to measure before seeing results, compare against the project's own earlier
results rather than universal thresholds, and remember that a number which becomes a target stops
measuring well.

## 9. Templates (fields only; the book explains each)

**A.1 Project charter:** purpose; long-term goals; imposed constraints; critical integrations (and the
contract each can't break); value measures (the outcome to deliver, checkable in real use, and the
vital few); high-level success measures. *(Add: who holds each role.)*

**A.2 Engineering baseline:** *Discover:* As-Is System Model; recovered absolutes. *Decide:* technology
decisions; architecture baseline; construction absolutes (A.3); budgets; spikes (A.13, A.7); risks,
retired or accepted; initial ranked backlog (by value); refined success measures for value delivered
and real progress (A.12).

**A.3 Construction absolute:** rule (true or false); why (with decision log link); scope; check, or
"human review"; owner. *For a budget:* metric, limit, pinned measurement method, tier, warning line.

**A.4 Sprint plan:** dates; committed items in order; expected increments per item; known risks.
*At review:* delivered and not; value delivered against the value measures; real versus apparent
progress; learned; backlog re-ranked by value; sprint length still right?

**A.5 Increment card:** backlog item; requirement (one sentence); acceptance criteria, each tagged
[Local], [Simulated] or [Real]; protected behavior; risks; files and modules in scope; increment type;
fits the mold?; checks locked (lock commit, manifest hash, failed-first yes/no, any reclassified);
Real-tier procedures required.

**A.6 Sizing check:** blast radius; proximity to the walls; risk; verification cost; escalation
likelihood. Rule: the largest piece fully verifiable on every iteration, with a hand-checkable
protected-behavior list.

**A.7 Decision log entry:** date; decision; why; alternatives considered; affects; decided by.

**A.8 Instruction file:** what the system is; scope; structure and dependency rules; contracts with
versions and support windows; construction absolutes with one-line reasons; how to work (one task at
a time; build only what's asked; don't restructure what the task doesn't name; never change the
protected set, stop and say so; stop and ask before anything that would change this file; run all
checks after every change and report).

**A.9 Gate checklists:** as given at each gate above.

**A.10 Run log record:** iteration, increment, sprint; model and version; exact prompt; context in
effect; resulting commit; machine gate results; tiers and Real-tier results; budget measurements and
warning lines; tokens. *Also:* each lock run; each locked-check revision with its reason; each spike
(question, result, spend).

**A.11 Toolbox:** *per language:* dependency graph generator; dependency rule checker; static analyzer
or linter with committed configuration; complexity analyzer; duplicate-code detector; line counter;
contract test framework; simulator or emulator where one exists. *Once:* version-history miner;
distributed tracing and API/event catalog for many services; integrity (manifest) script; Real-tier
procedures.

**A.12 Measurement report:** *Value:* value delivered against the charter's value measures; which of
the vital few are in use; anything built that nobody has used. *Real progress:* cost per accepted
change; iterations to acceptance; regressions and recovery; escaped defects; gate rejections and the
absolutes that caught them; locked-check revisions with reasons; spike spend; budget consumption;
maintainability ingredients, each as a trend. *Perceived versus real:* any gap between what looked
done and what was accepted. *Then:* what didn't improve; one story of a change the walls caught.

**A.13 Spike card:** question; why it matters; time box; what counts as an answer; disposal. *At the
end:* result; evidence; decision (and new risks, absolutes, backlog items); spend.

**A.14 Real-tier procedure:** behavior being proven (with its card); setup; numbered steps, one action
each; expected observation per step; pass rule (for a dynamic budget, the limit and warning line);
result record (date, who, baseline, observations, pass or fail, measurements) in the run log.

## 10. Pitfalls seen in practice (from the doorbell project)

- **Check that the protected set actually reached the repository.** An ignore rule (such as
  `*.bin`) can silently keep a golden sample out; the integrity step is what catches it.
- **Don't stack changes.** Merging a change that sits on top of another can bring the earlier one into
  the baseline before its Real-tier procedure has run.
- **Make the measurement method able to say "I don't know".** A timing script should flag an
  ambiguous result for a person, not guess.
- **Write Real-tier procedures for the real setup.** A step that needs a button the build has made
  unreachable is a wrong check; revise it with a reason.
- **Upload or configure before you solder or seal.** Physical changes can cut off access you need
  later.
- **Keep the records consistent.** When a decision changes, update every record that states it (card,
  README, instruction file) in the same change, so a reader never finds two answers.
