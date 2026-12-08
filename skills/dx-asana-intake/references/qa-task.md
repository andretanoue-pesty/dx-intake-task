# QA task

A QA task is release QA: it verifies an implementation against the agreed acceptance criteria before launch. It is the QA stage of a Delivery Workstream, and it is also the one QA subtask a Simple Request may need. IDs come from [config.json](config.json). Field rules are in [field-rules.md](field-rules.md).

Do not use it for a recurring health check. That is a Simple Request, recurring QA variant ([simple-request.md](simple-request.md)).

## Where it goes

| Parent | What to do |
|---|---|
| A Delivery Workstream | The workstream already has its QA stage. Fill that one in. Add a QA task only to a workstream that has none, as a sibling of the Implement stages. |
| A Simple Request that needs separate QA | Add one QA subtask under it. |
| Either, and a QA task already exists | Reuse it. Search the parent's subtasks and the client's open tasks before creating another. |

## Fields

Client and Task Type are the same as the parent. Team is QA. Priority matches the parent unless the user says otherwise. Assignee: the validator, the person who will run the QA. If no validator is named, use the fallback assignee in field-rules.md and say so in the report. Section: Backlog. Leave Estimated time, Sprint and the due date empty. The validator sets Estimated time after the estimate request comment tags them (SKILL.md step 6).

## Title

`[PREFIX] QA [deliverable]`. Example: `[RP] QA the assigned office map on service area pages`.

## Description

The description is the live QA template (`delivery_template` QA stage in config.json) with its placeholders filled in. Follow "Filling in a template" in [field-rules.md](field-rules.md): keep the headings, every list line, each bold label as written and the order; replace only the `[bracketed]` placeholders; delete the ROUTINE CHECKS AND INCIDENTS section, which is instructions for people. Do not add lines such as a validator or estimate line; the assignee field and the estimate comment carry those.

Copy of the live template as of 2026-12-08, for when the live read fails. Live Asana wins if they differ.

```html
<body><strong>OUTCOME</strong>
Verify the implementation against the agreed acceptance criteria before release.

<strong>CHANGES</strong>
<ul><li>Test [URLs/page scope] in [review environment] on [relevant devices/browsers].</li><li>Check approved content/design and affected functionality, including forms, links, phone CTAs and tracking where relevant.</li><li>Check regression risks across the affected template/page scope.</li><li>For affected forms/integrations, verify that a test lead reaches the actual destination; a success message or hidden fields alone do not establish a pass.</li><li>For failures, record expected versus actual behavior, reproduction steps and evidence.</li><li><strong>Before handoff:</strong> add this same task to DX, set Team = QA and Client/Task Type, assign the validator and agree the QA date.</li><li>Start when the review URL, scope and required implementation handoffs are ready. Depend on separate implementation subtasks, never on completion of a parent that must stay open through QA.</li></ul>
<strong>REFERENCES</strong>
<ul><li><strong>Parent acceptance criteria:</strong> [parent task]</li><li><strong>Implementation handoff/review URLs:</strong> [links]</li><li><strong>Approved version:</strong> [link]</li></ul>
<strong>DONE WHEN</strong>
<ul><li>Each applicable acceptance criterion passes; tested URLs/environment and evidence are recorded.</li><li>No unresolved release-blocking defects remain.</li><li>Reuse this task for retesting. In-scope failures reopen the relevant implementation task; do not nest Dev fixes under QA. Unrelated findings need a separate scope decision.</li><li>While waiting for fixes, record the blocker, owner and follow-up date; resume testing when a new handoff is ready.</li><li>Review-environment PASS allows launch; production verification belongs to the launch step.</li></ul></body>
```

For an active production incident, also follow the incident policy (`incident_policy_url` in config.json).

## Dependencies

QA waits for the implementation subtasks, never for the parent, because the parent stays open through QA. If Dev and pSEO each have an Implement stage, QA waits for both. Launch and verify waits for QA. Under a Simple Request there is no implementation subtask, so set no dependency. The executor posts the handoff (review URL, scope, testing notes) as a comment on the QA task instead.

## Build QA

For a QA handoff on a full website build, include the URLs, the approved scope, access, and the lead-delivery checks. Source: `build_template.build_qa_source_url` in config.json.

## Retesting

Reuse the same QA task. If a defect is in scope, comment on the implementation task so it reopens, and record the blocker, owner and follow-up date on the QA task. A separate, unrelated issue becomes its own Bug or Incident ([simple-request.md](simple-request.md)).

## Procedure

1. Choose the template (SKILL.md step 1).
2. Pre-flight check and search for an existing task (SKILL.md steps 2 and 3).
3. Collect missing information (SKILL.md step 4).
4. Draft and confirm (SKILL.md step 5).
5. Create the QA task with the parent set, the DX project and Backlog section, the validator as assignee, Team QA, and the Client, Task Type and Priority options.
6. Set dependencies from the rules above.
7. Post the estimate request comment tagging the assignee, and read it back (SKILL.md step 6).
8. Report (SKILL.md step 7).

## Existing tasks

Follow the "Existing tasks" section in [simple-request.md](simple-request.md).
