# Task workflow

How this project does each step of a task. The `do-task` skill reads this file before it starts, and proposes changes to it after each postmortem.

Record the command that worked, not the one the documentation promises.

## Tasks

- Where tasks live: `<folder, board or tracker>`
- How a task is referred to: `<id or slug>`
- Find a task: `<command or search>`
- Mark it in progress and mine: `<command, or the fields to edit>`
- Close it: `<command, or the fields to edit>`
- What a task file contains: see the template the skill ships, or `<path to yours>`

## Build and test

- Run the tests: `<command>`
- Run every check the commit or the CI enforces (format, lint, types, build): `<command>`
- Coverage, and the thresholds that must hold: `<command and numbers>`
- Mutation testing on the files that changed: `<command>`, or `(not available)`

## Architecture and conventions

- Rules on architecture the designs must respect: `<file or section>`
- Where tests go, and what kind: `<rule>`
- Commit message convention: `<rule>`

## Delivery

- How this repository delivers: `<straight to the main branch | a branch and a review>`
- What a push triggers: `<for example: deploys to production through CI>`
- Follow the pipeline of a commit: `<command>`
- Environments: `<list, and which one a task validates against>`

## Validating in the running system

- See what is deployed, and since when: `<command>`
- Logs: `<command>`
- Metrics or monitors: `<command>`
- Run the changed path by hand: `<how>`

## Known traps

Facts about this project that have misled a task before. One line each, with the task that found it.
