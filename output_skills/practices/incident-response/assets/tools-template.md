# Investigation tools

How to reach this project's systems during an incident. The `incident-response` skill reads this file before it gathers evidence, and adds to it after each postmortem.

Record the invocation that worked, not the one the documentation promises. Name where a credential lives (an environment variable, a secret manager entry); never write its value here.

## Where incidents and tasks live

- Incident documents: `incidents/`
- Task tracker: <tool, and how to create a task in it>
- Environments that count as production: <list>

## Sources

For each source: the read-only invocation, the credential it needs, and the query shapes that are known to work.

### Alerts and monitors

- Read a monitor's definition and state: `<command>`
- Firing history of a monitor: `<command>`

### Logs

- Search in a time window: `<command>`
- Count by service or status (for volume, before reading lines): `<command>`
- Retention: <how far back each store goes>

### Metrics

- Query a series over an explicit window: `<command>`
- Retention and scrape interval: <values>

### Deploys and changes

- What was deployed to an environment, and when: `<command>`
- Pipeline and job logs: `<command>`
- Infrastructure and configuration changes: `<repository or command>`

### Runtime

- Read-only access to the cluster or hosts: `<command>`

### People and ownership

- Who owns a service: `<file, catalogue or command>`
- Where each team receives alerts and requests: <channels>

### Messages

- Read an alert message with its full body: `<command>`
- Send a message, and as which identity: `<command>`

## Recipes

Query shapes that earned their place: each appeared in two incidents, or cost several attempts once. One line per recipe, with the incident that produced it.

## Known traps

Facts about these systems that mislead an investigation, such as logs that are not shipped, metrics that are not collected in one environment, or a rate limit. One line each, with the incident that found it.
