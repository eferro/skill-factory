---
name: incident-response
description: "Incident response as a closed loop, from one alarm to a postmortem: mitigation first, evidence, falsifiable hypotheses, a causal ladder and proposed tasks, all recorded in an incident document. Use when the user pastes an alert or asks to investigate or write up a production problem."
---

STARTER_CHARACTER = 🚨

# Incident response

Turn "something is wrong, here is the link" into a closed loop: an incident document, evidence, tested hypotheses, a causal ladder, proposed tasks and a postmortem.

The incident document is the work. Write each finding into it when you get it, so that another person or another session can continue from the file alone.

The skill is blameless: a cause is a system, a change or a missing check, never a person.

## The project's tool inventory

The process is generic; the tools are not. Each project keeps one file that says how to reach its own systems: `incidents/TOOLS.md`, unless the project's agent instructions name another path.

Read it before Phase 4. If it does not exist, create it from [assets/tools-template.md](assets/tools-template.md) with the user. Fill in only the sources this incident needs, and test each with one read-only call before you record it. Write `(not available)` for a source you cannot reach.

The inventory holds invocations and query shapes. It never holds a secret: it names the environment variable or the secret manager entry, not the value.

## Phases

Run the phases in order. Each one ends on its exit criterion.

### 1. Open the incident document

- Search `incidents/` for the trigger's own identifier (monitor id and firing time, pipeline id). A chat notification and a pasted link can be the same firing. If a document already covers it, ask the user: continue that one, or open a new one that links to it.
- Create `incidents/YYYY-MM-DD-<slug>.md` from [assets/incident-template.md](assets/incident-template.md). The trigger, quoted as received, is the first Timeline entry.
- Fill `started` and `detected` only from evidence, such as the alarm timestamp or the first error log. Leave a field empty when you do not know.

**Exit:** the file exists with the trigger in it.

### 2. Identify the context and the impact

Record under Findings: environment, service, monitor name and threshold, link, and the candidate owner. Write `(unknown)` where you do not know.

Decide `impact`: `ongoing`, `ended`, `none` or `unknown`. The monitor state is not evidence of impact. Run one read-only check inside the firing window that shows what users get: the error rate, the available replicas, the last runs of the job, or the result of an external probe. Record the check and its result. If one check cannot decide, write `unknown`.

**Exit:** `impact` has a value and the check behind it is in the document.

### 3. Mitigate (only when impact is `ongoing` or `unknown`)

Stop the impact before you look for the cause. You do not need to understand an outage to end it.

- Pick at most two candidates from [references/mitigations.md](references/mitigations.md). Prefer an action this team has used before.
- Propose each one with its exact command, its risk level and the metric that will confirm it worked. Then wait: see "Approval rules".
- After each applied mitigation, check that metric and log the time and the result in the Timeline. If it did not work, undo it before you try the next one.

**Exit:** impact has stopped, or the user has decided to go on without a mitigation.

### 4. Gather evidence

Use the invocations in the tool inventory. Quote raw responses in the document, with the query that produced them.

Work from the trigger outwards: the alarm's own definition and its firing history over the last month, then logs and metrics in the firing window, then recent changes (deploys, configuration, infrastructure), then the owner and earlier incidents with the same signature (`grep` in `incidents/`).

Apply [references/evidence-rules.md](references/evidence-rules.md) to every claim before you write it. For a Kubernetes workload, read [references/kubernetes-signals.md](references/kubernetes-signals.md) first.

A source you could not reach goes into Open questions with the query you would have run. It is never reported as "no data".

**Exit:** the document holds the alarm definition, the firing window, what changed before it, and the owner.

**Short path.** When impact is `none` or `ended` and the firing history shows this alert on most days of the month, the subject is the monitor and not this firing. Keep the hypotheses to what the monitor counts, its threshold and its window; climb only the detection rung; and propose the change to the monitor's owner. The postmortem can be three lines.

### 5. Generate hypotheses

Write at least three falsifiable hypotheses from different failure classes: configuration drift, load, code regression or deploy, dependency, infrastructure, monitor artifact, input or data shape.

Each one has a short name, a specific test, and the observation you expect if it is true and if it is false. Drop or sharpen any hypothesis you cannot test.

**Exit:** the hypothesis table is in the document.

### 6. Validate

Run each test. Record the result and mark the hypothesis `confirmed`, `rejected` or `partial`. Two confirmed causes are concurrent causes: keep both. If every hypothesis fails, return to Phase 5, until a cause is confirmed or the user says stop.

Before you report a mechanism to anyone, confirm it with one more query on the mechanism itself, independent of the first.

**Exit:** every hypothesis has a verdict with its evidence.

### 7. Climb the causal ladder

Start from each confirmed cause and ask "why does this hold?", one rung at a time, so that the tasks fix the problem at the level where it stops coming back.

- Tag every rung `(evidenced)`, `(inference)` or `(open question)`. An honest short ladder is better than a long one with an invented rung. Five rungs is not a goal.
- Always try two rungs: **provenance** (which change brought this in, and when) and **detection** (why did nothing catch it earlier, and should this monitor fire on this at all). For a recurrence, add "why did the earlier fix not hold?".
- Stop at a systemic layer that an audit of the whole population would cover, at a cause outside your control, where the evidence ends, or when climbing no longer changes what you would do.

**Exit:** one ladder per confirmed cause is in the document.

### 8. Propose tasks

Show the ladder in the conversation first, then the proposals. The user decides which tasks exist.

- Propose only a change that you showed would have stopped this firing. Read the monitor's query and threshold to check. Where you cannot show it, propose more diagnostics.
- Map rungs to tasks: the lowest rung gives the fix for this instance, and each evidenced systemic rung gives its own follow-up (an audit of the population, a monitor change, a pinned dependency).
- When the fix belongs to another team, find out first whether they already know: their alert channels, their tracker, recent commits in their repository. Then offer a written diagnosis, not a task in your own backlog.
- Each proposal has a title, what, why (the confirmed cause and its impact) and acceptance criteria that include a check in the monitoring system after the fix.
- Ask for approval per task before you create anything. Create approved tasks in the tracker the inventory names, and list them in the document.

**Exit:** every proposal is approved or rejected, and the approved ones exist.

### 9. Write the postmortem

This phase always runs. Append `## Postmortem` with four parts:

1. **What went right.**
2. **What needed iteration:** every correction the user made, quoted.
3. **Lessons.** Each lesson has exactly one of three outputs: a mechanism (a check, a test, a script, a monitor), the deletion or merge of an existing rule, or nothing, with the observation kept in this document. A new line of prose in the tool inventory is allowed only for a fact about the project's systems. Rules that nobody enforces are read in every session and still fail.
4. **Tools to promote:** each ad-hoc query or script that you needed and the inventory did not have. Promote one when it appeared in two incidents or cost more than two attempts here. Ask per candidate.

**Exit:** each lesson names its output and the file that changed.

### 10. Close

- Fill `mitigated`, `ended` and `root_cause_class`. A timestamp without evidence stays empty.
- Append `## Resolution` and `## Tasks created`.
- Show the final task list and get one explicit confirmation before you set `status: resolved`. An incident whose only deliverable is undelivered, such as an unsent handoff, stays open.

**Exit:** `status: resolved`, and the user confirmed it.

## Approval rules

These rules override any autonomous mode.

- A change to a shared or production system needs an explicit "go" from the user for that change. Show the command or the diff, then wait.
- Each mitigation needs its own "go". After it, you may run a low or medium risk mitigation. The user runs every high-risk one, and anything that deletes or detaches live state.
- A message to other people is shown as text first and sent after approval. Say which identity will post it. A rewritten message needs a new approval.
- A draft states as done only what is done.

## What goes into the document

- Facts with their source and time, in UTC.
- Systems and changes as causes. People appear only as owners and contacts.
- No secrets, tokens or personal data. Redact them in quoted output.

## Scope

One operator and one alarm at a time. The skill is the process around a runbook, not the runbook, and it does not replace an on-call rotation.

Author: Eduardo Ferro
Source: https://www.eferro.net/
