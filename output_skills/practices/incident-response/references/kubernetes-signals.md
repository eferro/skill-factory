# Kubernetes signals

How to read common Kubernetes alarms without taking the first plausible explanation. Metric names differ between monitoring systems; the project's tool inventory holds the exact queries.

## Crash loops

- **Check for a probe kill before anything else.** The signs: the container ends with exit code 143 and not with an out-of-memory reason, and its logs show a clean shutdown on SIGTERM in every cycle. Read the probe specification. Without a startup probe, the liveness probe gives the application a boot budget of `initialDelaySeconds + failureThreshold × periodSeconds`. Measure the real boot time against it. A firing of this kind can end by itself with nothing fixed.
- **Compare a killed boot with a surviving one.** A boot that is slower everywhere points to CPU; one slow phase points to a dependency or to work that grows with the data loaded at startup.
- **Count crash loops by the waiting reason and by distinct pod.** A count of terminated containers with reason "error" also includes the normal exits of a rollout.
- **For a crash loop that already recovered,** compare the image versions and creation times of the crashing and the healthy replica sets before you say the application is fine. An unpinned dependency that drifted into a broken combination and out again is a real cause.

## Out-of-memory kills

- **Split resident memory from working set.** A small, flat resident size with a working set near the limit is page cache charged to the container, not a leak. A higher limit then only buys time.
- **Trust the terminated reason over the sampled usage.** A spike can fall between two samples, so usage far below the limit does not rule out the kill.
- **For a JVM, do three checks:** the heap percentage flag times the limit, plus off-heap memory, against the container limit; whether that flag is the norm across the fleet; and the request rate against a baseline. A kill under normal traffic with a fast ramp points to a code regression.
- **Look at real usage before you size anything,** over at least a day. Memory at the limit often means data loaded at startup; CPU far below the request means over-provisioning.

## Rollouts and replicas

- **A replica gap with no data before the firing is a first deployment,** not an outage. Query a day back.
- **Failed pods during stacked rollouts can be bookkeeping.** If no container has a terminated reason, restarts are zero and available replicas never drop below the desired number, the fix belongs in the monitor.
- **More replicas do not silence an absolute gap.** Read the monitor's query and its window before you propose a change.

## Events and nodes

- **Read the first time, the last time and the count of an event** before you compute a rate from it.
- **Events expire.** For an old firing, rebuild the timeline from the creation times of replica sets and the revision of the deployment.
- **Find out what manages the nodes** before you name a mechanism for node churn: an autoscaler that consolidates nodes behaves differently from a rolling node group.
- **A sum over a node or a deployment counts a crash-looping pod several times.** Use node-level metrics for node load.
