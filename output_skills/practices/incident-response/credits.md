# Credits

Written by Eduardo Ferro (https://www.eferro.net/) as a generic version of an incident response process used in daily platform work. The process was rewritten for this repository; it contains no content from the internal one beyond its structure and its lessons.

## Ideas from others

- **Generic mitigations** (`references/mitigations.md`): Jennifer Mace, "Generic Mitigations", Google SRE, https://sre.google/classroom/generic-mitigations/ . The catalogue here is a summary in our own words.
- **Timeline fields** (`started`, `detected`, `mitigated`, `ended`, `root_cause_class`): the idea of recording them per incident, so that time to detect and time to mitigate can be computed later, comes from the `postmortem-aggregator` skill of https://github.com/GoogleCloudPlatform/sre-plugin .
- **Blameless incident reports**: the practice described in https://www.eferro.net/2024/12/using-blameless-incident-management-to.html .
