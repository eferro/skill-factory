---
title: <short headline taken from the alarm>
status: investigating        # investigating | resolved
opened: YYYY-MM-DD
closed:
severity: medium             # high | medium | low
assignee: <who drives the incident>
related: []                  # tasks, earlier incidents, tickets, message links
# Timeline points, ISO 8601 with a timezone. Leave empty what you cannot support with evidence.
started:                     # user impact began
detected:                    # an alarm or a person noticed it
mitigated:                   # user impact stopped
ended:                       # system back to normal
root_cause_class:            # deploy | config_change | capacity | dependency | data | code_bug | monitor_artifact | unknown
---

## Summary

One paragraph. Rewrite it as understanding changes; do not append to it.

## Timeline

`YYYY-MM-DD HH:MM UTC`: what happened or what we did. Oldest first.

## Findings

### Trigger context

- env:
- service:
- monitor and threshold:
- link:
- owner:
- impact: <ongoing | ended | none | unknown>, decided by <check and result>

### Evidence

Confirmed facts, each with the query and the raw response that support it.

### Hypotheses

| Name | Test | Expected if true | Expected if false | Verdict |
|---|---|---|---|---|

### Causal ladder

One tree per confirmed cause. Tag each rung `(evidenced)`, `(inference)` or `(open question)`.

## Actions

Changes made or proposed: mitigations, merge requests, monitor edits, messages.

## Open questions

What is still unknown, with the query that would answer it.
