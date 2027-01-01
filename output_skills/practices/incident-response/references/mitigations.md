# Generic mitigations

Broad actions that stop user impact before the cause is known. The idea is from Google SRE: "Generic Mitigations" by Jennifer Mace, https://sre.google/classroom/generic-mitigations/ .

## Principles

1. **Mitigate first, diagnose later.** While users are affected, time to mitigate matters more than time to understand.
2. **Prefer a practised action.** A mitigation the team has never run is a hazard of its own. Do not build a new kill switch during the incident.
3. **Watch the signal after each action.** Confirm with the same metric that showed the impact. If the action did not work, undo it before you try another.

## Catalogue

Risk levels: HIGH can cause an outage or data loss; MEDIUM can cause short unavailability or degraded service; LOW is reversible with small impact.

- **Restart** (MEDIUM). Use when instances are up but stuck: lost connections, a hung worker, a leak. Needs more than one replica, or an acceptable short outage. It hides the defect, so the next occurrence looks new: capture logs and state first.
- **Rollback** (MEDIUM). Use when impact began with a deploy or a configuration change. Needs a known-good earlier version. Check for state that the earlier version cannot read, such as a schema migration.
- **Upsize** (LOW). Use for a traffic spike or for CPU or memory starvation. Needs capacity to scale into. The bottleneck can move downstream, and the cost rises.
- **Degrade** (MEDIUM). Use for saturation or a cascading failure. Needs an existing switch that turns off an expensive or optional path. Users get less functionality.
- **Block** (MEDIUM). Use when one client, tenant or query causes the load. Needs a filter at the gateway or proxy. A filter that is too wide blocks legitimate users.
- **Quarantine** (MEDIUM). Use for a poisoned message, a hot row or one bad job. Needs a way to isolate that stream: pause, dead-letter, separate queue. The side effects are delayed, not removed.
- **Drain** (HIGH). Use when one node, zone or replica set is bad. Needs healthy capacity that can take the traffic, or the healthy part overloads.
- **Data rollback** (HIGH). Use for bad data or a bad pipeline output. Needs a tested backup or an earlier good version. Good writes made after the bad change are lost.

## The project's own mapping

How each action is done in a given stack (the rollback job, the flag that degrades, who may drain a node) belongs in the project's tool inventory, with the incidents where the team used it.
