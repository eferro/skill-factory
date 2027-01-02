---
name: do-task
description: "Task flow that takes a tracked task to a change proven in the running system: premises checked, a design chosen by the user, TDD, hardened tests, push on approval, validation and a postmortem, recorded in the task file. Use when the user asks to do, fix or implement a task they name."
---

STARTER_CHARACTER = 🧭

# Task flow

Turn "do this task" into a closed loop: the problem checked, a design the user chose, code built test-first, tests that were tested, a change seen working where it runs, and a lesson kept.

The task file is the work record. Write each decision, each piece of evidence and the postmortem into it, so that another person or another session can continue from the file alone.

The skill proposes and the user decides. It is a gated flow, not an autonomous loop: phases 3, 4, 7, 8, 10 and 14 end only on an answer from the user.

## The project's workflow file

The flow is generic; the commands are not. Each project keeps one file that says how it does things: `tasks/WORKFLOW.md`, unless the project's agent instructions name another path.

Read it before Phase 1. If it does not exist, read the task first, then stop and ask the user what the repository cannot tell you (how a task is taken, how the repository delivers, the commit convention), and write the file from [assets/workflow-template.md](assets/workflow-template.md) with the answers. Run each read-only command once before you record it; record a command that changes something as written, unrun. Write `(not available)` for a step a later phase will look for and the project cannot do yet, such as mutation testing or CI, and say so in the Phase 8 report. Delete the lines that do not apply.

## Companion skills

Phases 5, 6 and 7 are each a skill of their own in this repository: `tdd`, `mutation-testing` and `test-desiderata`. When one is installed, invoke it for its phase and follow it; this file only says where the phase starts and when it ends. When it is not installed, do the phase from the lines below.

## Task types

The phases are the same for every type. What Phase 12 proves changes:

- **Bug:** the original failure is gone.
- **Cleanup or refactor:** what was removed is gone and everything else behaves as before.
- **Feature:** the new behaviour can be seen end to end.
- **Investigation:** Phase 5 is the investigation, written as findings and a decision. Phases 6 and 7 do not apply; say why in one line. Phase 12 checks that the decision holds against live evidence.

## Phases

Run the phases in order. Each one ends on its exit criterion. Do not collapse phases: the gating is the value.

### 1. Identify the task and check its premises

- Find the task and read it end to end. If the reference matches none or several, ask; never pick.
- Check that its stated type fits what it asks for, and surface any pointer to other work ("do X first", "blocked by Y") before you go on.
- Every checkable claim in the task is a premise. Verify the ones the work depends on against the live system, not against the text: [references/premises.md](references/premises.md) lists the checks that earn their place.
- A false premise goes back to the user as a question about the task's value: park it, cancel it or change its scope.

**Exit:** the task is read in full, its type is confirmed, and each load-bearing premise is verified or its falsity is in front of the user.

### 2. Take ownership

Mark the task as in progress and yours, in the way the workflow file says, before any investigation that would be expensive to lose. If someone else already holds it, stop and hand the decision back.

**Exit:** the task shows as taken, as visibly as the workflow file asks: for a team, where the others can see it; alone, a local edit is enough.

### 3. Clarify (gated)

Find everything that is unclear before design starts: a question now is cheap, and a redesign after Phase 6 is not. Open what the task links to instead of asking the user to summarise it. Ask every open question in one message, as options, and mark one as recommended only when you can say why.

Write the answers into the task under `## Clarifications`. A question that only shows up during design goes into the Phase 4 options.

**Exit:** zero open questions, and one sentence in the task that says what is being done, what is not, and what success looks like.

### 4. Design (gated)

- Propose two or three alternatives that fit this codebase: read the project's rules on architecture and the patterns the surrounding code already uses, and shape the options with them.
- Give each one its pros, its cons, how it would be tested and its risk. Measure a cost before you state it, and prove a mechanism before an option rests on it; say so when you could do neither.
- If the task already prescribes the approach, present that one to confirm, with its gaps.
- If the user is convinced by none, take their direction and propose again.

**Exit:** the user picked one alternative, and the choice is written in the task under `## Design (selected)`.

### 5. Implement under TDD

Companion skill: `tdd`.

- Baseline first: the project's tests and checks are green before any edit. A red baseline is fixed or surfaced, not worked around.
- For each acceptance criterion: a failing test, the least code that passes it, a tidy-up. A new test does not count until you have seen it fail for the right reason. A test that pins behaviour that must not change passes at once: break the code on purpose and see it fail.
- Before calling a criterion done, make an edge-case pass: empty, one, many; missing and malformed input; boundaries; the unhappy paths.
- Check in with the user every two or three cycles: one line saying where you are. It is a stop only before a design decision Phase 4 did not cover.
- Keep what you did, and what you could not see failing, in the task under `## Test hardening`.

**Exit:** every acceptance criterion is implemented and covered by a test that was seen failing; tests and checks are green.

### 6. Mutation testing

Companion skill: `mutation-testing`. Run the project's mutation tool on the code this task changed. With no tool, mutate the changed lines by hand and say how many mutants you wrote. Triage every surviving mutant: a gap gets a test; an equivalent mutant gets one line saying why it cannot change behaviour. A deletion with no new logic skips this phase, with the reason written down.

**Exit:** every survivor is triaged, or the phase is skipped with its reason in the task.

### 7. Review the tests (gated)

Companion skill: `test-desiderata`. Review the tests from Phases 5 and 6 against Kent Beck's test desiderata: isolated, fast, readable, specific, behavioural. Propose fixes for what you find, and apply only the ones the user agrees to. With nothing to propose, say so and go on. Re-run the mutants whose killing tests changed; a new survivor goes into the Phase 8 report as a decision for the user.

**Exit:** the new tests are at least as readable and as fast as the suite around them, and the user signed off the changes.

### 8. Report (gated)

Before any commit, report in a few lines: what changed, what was validated and how, what still has to be checked after the push, which files the commit will hold (the task file and the workflow file included), and anything found that is out of scope. Do not create tasks for what you found; list it.

**Exit:** the user acknowledged the report and authorised the commit.

### 9. Commit

Stage the intended files by name and read the staged diff before committing. Follow the project's commit conventions, and never bypass its hooks.

**Exit:** the commit holds only the intended files.

### 10. Push (gated)

Check how this repository delivers, in the workflow file: straight to the main branch, or a branch with a review. Then wait: see "Approval rules".

**Exit:** the commit is on the remote in the right shape, with the user's approval for this push.

### 11. Watch CI

Follow the pipeline of the pushed commit to a terminal state. Red: read the failing job's log, form one hypothesis, and go back to Phase 5 if it is our code. Never push a speculative fix. A project with no pipeline skips this phase, with that written in the task.

**Exit:** the pipeline is green in the environment this change targets, or the phase is skipped with its reason.

### 12. Validate in the running system

A green pipeline says that the tests passed and the deploy did not fail. Now observe the change where it runs, with the cheapest check that could prove it wrong, and write what you saw into the task. First make sure of which code the check runs: what was delivered, not your working tree. When the check needs time (a schedule, a metric that takes days), give the task a date to come back to it.

**Exit:** the change is observably real in the running system, and the evidence is in the task.

### 13. Close

Resolve every acceptance criterion: checked, or dropped with a reason. Add `## Resolution` and move the task to done, in the way the workflow file says. Do not commit yet: the close travels with the postmortem.

**Exit:** the task is closed in the working tree, and it says how it was resolved.

### 14. Postmortem (gated)

This phase always runs, also after a run that went well. Append `## Postmortem` to the task:

1. **What went right.**
2. **What needed iteration:** every correction the user made, quoted.
3. **Lessons.** Each lesson has exactly one of three outputs: a mechanism that enforces it (a check, a test, a lint rule, a tool), the deletion or merge of an existing rule, or nothing, with the observation kept in the task. A new line of prose in the workflow file is allowed only for a fact about the project. Rules that nobody enforces are read in every session and still fail.

A fact about the project goes in the workflow file's known traps only when no mechanism can hold it. A lesson about this skill's own text is not yours to apply: tell the user.

Write the postmortem, propose the edits and ask for each one. Then commit the close, the postmortem and the approved edits together, and ask for that push.

**Exit:** each lesson names its output, the user approved what changed, and the closed task is on the remote.

## Approval rules

These rules override any autonomous mode.

- A push needs an explicit word from the user for that push: an answer that names it. A bare "yes" or "1" to a list of questions is not that word.
- A message to other people is shown as text first and sent after approval of that exact text.
- New tasks are proposed, not created.
- No destructive git commands (`reset --hard`, `push --force`, `--amend` of a pushed commit) unless the user asks.

## Scope

One task, or a few small related ones on the same repository, run one after another. It is the ceiling and not the norm: a one-line fix, a message or a decision does not need fourteen phases. It does not replace an incident process: for an alarm, investigate first.

Author: Eduardo Ferro
Source: https://www.eferro.net/
