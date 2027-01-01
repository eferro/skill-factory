# Evidence rules

Checks to run on a claim before it goes into the incident document. Each one comes from an investigation that reached a wrong conclusion without it.

## Empty and missing results

- **Zero results is a claim about your query.** Before you conclude that nothing happened, check that the source holds this data at all: count by service or by source over a wider window, then retry with the tag you find. Only then call it an observability gap.
- **An empty result with an error exit is a broken call**, not evidence. Run a control query that must return something.
- **An unset credential looks like a permissions error.** Check that the variable is set, without printing it, before you interpret a refusal.
- **A source you did not check is unknown**, not healthy. Before you say a neighbouring system was unaffected, look at one of its own metrics against a baseline of several days.

## Time

- **Evidence must fall inside the firing window.** An event from before or after explains another moment.
- **A monitor's triggered and recovered times measure the monitor.** Take the start, the end and the depth of the impact from the underlying metric over an explicit window.
- **Check every number against the limits of its store:** how far back retention goes, the scrape or sample interval, and the maximum number of results a query returns. A spike can fall between two samples, and a count can stop at the result limit.
- **A range query's step must be shorter than the event.** A firing that lasts ten minutes disappears at a one-hour step.
- **Print the raw timestamps of a series once.** A metric that is reported in bursts leaves a window function with one sample, and a monitor on it can fire on that sample alone.
- **Print the whole series before you describe a trend.**

## Samples and rates

- **Samples taken during an alarm are not random.** A probe can stop rotating locations while it is down, and a retry loop concentrates load. When every in-alarm sample shares one attribute, suspect the sampler and compare with data from before the failure.
- **Check the denominator.** Every entity counted in a rate must be able to hit the mechanism: the same code path, configuration and volume.
- **Sums over restarting instances count twice.** Each restart can create a new series.
- **Never read the shape of a flood from the newest N lines.** Build a timeseries first, then read lines inside the burst.

## Names and history

- **Match the name in the trigger exactly** to the workload, and look for near-namesakes.
- **A word in a name or path is not a fact.** "temporary", "deprecated" and "manual" are labels. Read the definition and the usage.
- **A recurrence does not inherit the earlier cause, and neither does a sibling.** Two firings of the same alert, even in one message, can have different causes. Derive each firing's trigger with its own tests.
- **A closed task is not proof that its fix held.** Compare the window used to validate it with the rate of the problem. A problem that happens once in five days needs weeks of quiet, not one day.
- **A check that a ticket asks for and nobody recorded is a check to run now.**

## Before you report

- **Read the version off the failing event itself**, not off a neighbouring one, and check that the suspected change is in that version.
- **A stack trace in an alert message is often cut.** Fetch the full one before you pick a frame.
- **Call a monitor noise only after** you re-ran its query up to now and ran the inverse query, to see what it would miss.
- **Tag what you inferred.** A link between an upstream fix and your symptom is an inference until you show it.
- **State today's state** when the configuration changed more than once: a short before and after, with the current values.
