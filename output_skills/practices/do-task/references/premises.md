# Checking the premises of a task

A task is written before the work starts, often weeks before, by someone who knew less than you will in ten minutes. Each of these checks exists because a task was once done perfectly on top of a claim that was false. Skip the ones that have no object in this project, and say which you skipped.

- **Verify the route, not the component.** When a premise is about what a user sees ("a user who types X gets Y"), read forward from the entry point (the route table, the dispatcher, an adapter) and stop at the first thing that can answer. Calling the component directly proves the component, not the path to it.
- **Value claims get one search.** "Nobody uses it", "the last caller of X", "at parity with the old one": check usage data or search the callers before you build on it.
- **Recount what the task counts.** A list of files, call sites or affected items was true when it was written. Count again from the live system at the moment you use the number.
- **Recent is not verified.** A task you wrote yourself yesterday gets the same checks: hostnames, paths, patterns and counts against the system, not against memory.
- **Fetch before you verify.** A stale clone answers with confidence. Update it, and check that a commit you know to be recent is there.
- **Someone may have shipped it already.** Look at the repository's history since the task was created, and at any sibling task it names. If part is done, re-read what is left: a criterion can be made invalid, not satisfied.
- **Whose code is at fault is a premise too.** Before accepting "the bug is in X", read the raw input the upstream delivered and find where the named function lives.
- **A permission error is about your identity.** Find out how the real mechanism authenticates and check through it, before concluding that something is forbidden or missing.
- **Probes are read-only, and you can show it.** Name the flag that makes a command safe, or run it on a copy.
