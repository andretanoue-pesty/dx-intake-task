# Simple Request

A Simple Request is one bounded change or check with one owner. Bugs, incidents and recurring QA are variants. IDs come from [config.json](config.json). Field rules are in [field-rules.md](field-rules.md).

## Title

`[PREFIX] Action + specific deliverable`. Start with a verb. Use the client prefix from `clients`. No priority prefix such as P1 or P2, because Priority has its own field.

Examples: `[EF] Replace the homepage hero image`, `[RP] Fix the Directions map on service area pages`.

## Variants

| Variant | Task Type | Team | Extra |
|---|---|---|---|
| Standard change | Enhancement / New Request or Content Update | The executing team | None |
| Bug | Bug | The executing team | Keep the `Bug/incident:` line |
| Incident | Incident | The executing team | Keep the `Bug/incident:`, `Incident only:` and `Incident policy, when applicable:` lines, and `P1 only:` for a P1. P1 is Critical |
| Recurring QA | Routine Maintenance | QA | Keep the `Recurring QA only:` lines. A person must set the recurrence on the real task, because the connector cannot |

Incidents start the response under the incident policy without waiting for a full brief or sprint. The task does not page anyone by itself, so also tell the user to alert the assignee directly.

## Description

The description is the live Simple Request template with its placeholders filled in. Follow "Filling in a template" in [field-rules.md](field-rules.md).

1. Read the live template's `html_notes` (`source_templates.simple_request` in config.json) and use it as the skeleton.
2. Keep the four headings and every list line in the template's order, with each bold label written exactly as the template has it, such as `Exact change/check, affected URLs and scope boundaries:` and `Approved copy/design or evidence:`.
3. Replace each `[bracketed]` placeholder with the facts. On a line that describes what to write instead of using brackets, such as `Bug/incident:`, replace that description with the facts.
4. `Estimated time:` reads: Entered in the Estimated time field from the executor's estimate, including own checks and expected in-scope feedback.
5. Delete the lines for variants that do not apply: `Bug/incident:` for a standard change, `Incident only:` unless it is an incident, `P1 only:` unless it is a P1 incident, `Recurring QA only:` unless it is recurring QA, and `Incident policy, when applicable:` unless it is an incident.
6. Delete the USE section. It is instructions for people, not task content.

**Client email.** If the request came from a client email, put the evidence inside the `Approved copy/design or evidence:` line: sender, date and subject, the client's words in quotes (trimmed of signature and quoted history), then `Gmail thread ID:` and the ID. Downstream tools search for the thread ID to avoid duplicates, so never drop it.

Copy of the live template as of 2026-12-08, for when the live read fails. Live Asana wins if they differ.

```html
<body><strong>OUTCOME</strong>
[What must change or be checked and why it matters; maximum two sentences.]

<strong>CHANGES</strong>
<ul><li><strong>Exact change/check, affected URLs and scope boundaries:</strong> [details].</li><li><strong>Bug/incident:</strong> expected vs. actual behavior, reproduction steps, first noticed, extent and current lead/business impact.</li><li><strong>Requested deadline:</strong> [request, not a delivery commitment].</li><li><strong>Estimated time:</strong> [hours/minutes to reach Done When, including own checks and expected in-scope feedback; executor confirms].</li><li><strong>Validation:</strong> [self-check / named reviewer / separate QA if needed].</li><li><strong>Incident only:</strong> [severity + rationale], [incident owner], [technical responder], [AM], [next update]. Keep severity separate from working Priority; P1 defaults to Critical.</li><li><strong>Recurring QA only:</strong> [validator], [cadence], [next due date], [URL/device/check scope]. Team = QA; Task Type = Routine Maintenance.</li></ul>
<strong>REFERENCES</strong>
<ul><li><strong>Approved copy/design or evidence:</strong> [links]</li><li><strong>Existing request/workstream:</strong> [link, if applicable]</li><li><strong>Incident policy, when applicable:</strong> <a href="https://www.notion.so/bananasmarketing/Incident-Severity-Response-Policy-2e64c23a2157805ab6f7ef6545782440?source=copy_link">https://www.notion.so/bananasmarketing/Incident-Severity-Response-Policy-2e64c23a2157805ab6f7ef6545782440?source=copy_link</a></li></ul>
<strong>DONE WHEN</strong>
<ul><li>[Observable acceptance criteria].</li><li>[Validator] verifies the agreed delivery in [review environment or production], with evidence.</li><li>If separate QA is needed, reuse an existing QA or add one QA subtask. Keep this parent open through validation. QA depends on the implementation handoff, never on completion of this parent.</li><li>P1 only: root cause fixed; original failure no longer reproducible in production; affected forms/calls/navigation and regression checks pass; named verifier records evidence and an appropriate stability check; AM records client notification. Temporary mitigation alone does not close the incident.</li><li>Recurring QA only: record dated PASS/FAIL evidence for scoped checks; verify relevant test leads reach the actual destination. Link existing findings or create one Bug/Incident per new issue with an owner; escalate urgent incidents. Confirm the next occurrence. Completing the check closes that cycle, not its unresolved fixes; do not nest Dev corrections under QA.</li></ul></body>
```

## Procedure

1. Choose the template (SKILL.md step 1). If it is not a Simple Request, stop and use the right reference.
2. Pre-flight check and search for an existing task (SKILL.md steps 2 and 3).
3. Collect missing information (SKILL.md step 4).
4. Draft and confirm (SKILL.md step 5).
5. Create the task, add it to the Dev Team Backlog with its Dev fields, post the estimate request comment and read it all back (SKILL.md step 6). The assignee is the TPM (see [field-rules.md](field-rules.md)).
6. Report (SKILL.md step 7).

## Existing tasks

If the work already exists as a task, do not create another. Update it and add it to DX and the Dev Team Backlog.

1. Read it, including notes and comments.
2. Add it to the DX project and Backlog section without removing its current projects. It keeps its parent, dependencies and discussion.
3. Set the DX fields in a second call, after it is a member. Then add it to the Dev Team Backlog if it is not there, and fill any empty Dev field (SKILL.md step 6). Do not overwrite Dev fields that already have a value.
4. Rewrite the title, and rewrite the description from the live template as above. Keep embedded images and attachments exactly as the read returned them. Keep any Gmail thread ID. Move useful history to a comment and keep the original evidence under REFERENCES.
5. Assignee: if the task is unassigned or work has not started, assign the TPM (`assignee` in config.json). If someone is already working on it, keep that person, say so in the report and let the TPM decide.
6. Leave existing due dates alone. Mention in the report if a date is past or conflicts with the plan.
7. Do not change fields that belong to other projects.
