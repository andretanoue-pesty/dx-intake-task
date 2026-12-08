# Delivery Workstream

A Delivery Workstream is one parent task with the stages a coordinated delivery needs, from scope to verified launch. The parent stays open until the final delivery is verified in production. IDs and the stage list come from [config.json](config.json). Field rules are in [field-rules.md](field-rules.md).

## Parent

Title: `[PREFIX] Launch [specific deliverable]`. Example: `[RP] Launch the assigned office map on every service area page`.

Fields: Client, Task Type (the real request type, never "workstream"), Priority, Team. For Team use the team of the coordinating owner. If none is named, use Dev for website deliveries and say so in the report. Assignee: the TPM (see field-rules.md). Section: Backlog.

The description is the live Delivery Workstream template (`source_templates.delivery_workstream`) with its placeholders filled in. Follow "Filling in a template" in [field-rules.md](field-rules.md): keep the headings, every list line, each bold label as written and the order; replace only the `[bracketed]` placeholders; delete the USE and FULL WEBSITE BUILDS sections, which are instructions for people. The unlabeled lines in CHANGES (coordinating owner, estimates, AM ownership) stay as they are.

Copy of the live template as of 2026-12-08, for when the live read fails. Live Asana wins if they differ.

```html
<body><strong>OUTCOME</strong>
[Specific website delivery and why it matters; maximum two sentences.]

<strong>CHANGES</strong>
<ul><li><strong>Affected pages/URLs:</strong> [list].</li><li><strong>Included changes:</strong> [scope]. Exclusions: [boundaries].</li><li><strong>Editing source and delivery constraints:</strong> [details].</li><li>One coordinating owner tracks the final delivery. Keep only the needed stages and reconnect their dependencies.</li><li>Each executor estimates their stage through Done When, including own checks and expected in-scope feedback. Do not enter the subtask total again on the parent.</li><li>AM owns client follow-up and required client approval; assign execution and QA to the relevant owners.</li><li><strong>Task Type:</strong> select for the actual request and set consistently on its delivery subtasks; workstream is a format, not a classification.</li></ul>
<strong>REFERENCES</strong>
<ul><li><strong>Client brief/evidence:</strong> [link]</li><li><strong>Approved content/design:</strong> [links]</li><li><strong>CRO case/hypothesis, only if applicable:</strong> [link]</li></ul>
<strong>DONE WHEN</strong>
<ul><li>[Observable acceptance criteria].</li><li>Required approvals and pre-release QA are recorded.</li><li>The delivery is live and verified by [production verifier], with evidence.</li><li>The parent stays open until the complete outcome is verified.</li></ul></body>
```

Each executor estimates their own stage. Never put the sum of the stages on the parent. Native time rollups already include subtasks.

## Stages

Create the stages the request needs, with the template's dependencies. The template says to keep only the needed stages and reconnect the rest. Show the full stage list in the draft, mark each stage you leave out with its reason, and let the user confirm. If a stage is dropped, reconnect around it: each task that waited on the dropped stage now waits on whatever that stage waited on. Account Management owns client follow-up and required client approval. Confirm the final delivery owner and date separately from each stage's owner and date.

Read the live template before creating. The stage list in config.json is a dated copy.

1. Search the DX project for the deliverable and keep tasks whose parent is the workstream source template or one of its stages. If the search misses any, read the source template with its subtasks, then each stage.
2. From each template stage, take the wording, the Team and the dependencies. Keep a map from each template stage key to the new task GID as you create them.
3. Name each new stage from its `title` in config.json, replacing [deliverable] with the deliverable.

Stages, in config.json order:

| Key | Stage | Team | Waits for |
|---|---|---|---|
| scope | Confirm scope | Account Management | nothing |
| content | Prepare content | SEO/pSEO | scope |
| design | Design | Design | scope |
| feedback_1 | Client feedback round #1 (child of design) | Design | nothing |
| feedback_2 | Client feedback round #2 (child of design) | Design | nothing |
| approval | Obtain approval | Account Management | content, design |
| implement | Implement | Dev | approval |
| qa | QA (see [qa-task.md](qa-task.md)) | QA | implement |
| launch | Launch and verify | Dev | qa |

Rules for stages:

- Copy the dependencies exactly as the live template has them, whatever this table says. If the template has none for a task, set none.
- Team: use the template's Team. Override only when the user says who will do the work.
- Every stage gets the same Client, Task Type and Priority as the parent, the Backlog section, and no estimate, due date or Sprint. Its assignee is the TPM (see field-rules.md). The feedback rounds get the same.
- The feedback rounds are children of the new Design stage. Create them with parent set to the new Design task's GID.
- Each stage's description is that stage's live template `html_notes`, filled in the same way: keep its headings, lines and bold labels exactly, and replace only the `[bracketed]` placeholders. Each stage has its own lines, so read each one; do not reuse the parent's.
- Create "Obtain approval" as an approval task (`resource_subtype: approval`), as the template has it. The other stages are normal tasks.
- When Dev and pSEO have separate deliverables, create "Implement [deliverable] (Dev)" and "Implement [deliverable] (pSEO)", both waiting on approval, and make QA wait for both. Say in each handoff which one the other waits for. Mention the split in the draft.
- The QA stage is created here, so do not create another. Fill it in following [qa-task.md](qa-task.md).
- Dev corrections never go inside the QA task. In-scope failures reopen the implementation stage.

## Procedure

1. Choose the template (SKILL.md step 1).
2. Pre-flight check and search for an existing task (SKILL.md steps 2 and 3).
3. Collect missing information, including the exact deliverable and who checks the result (SKILL.md step 4).
4. Draft and confirm (SKILL.md step 5). The draft lists every stage with its Team and what it waits for.
5. Create the parent first in the DX project and Backlog, assigned to the TPM. Note its GID. Add it to the Dev Team Backlog with its Dev fields (SKILL.md step 6). The parent gets no estimate request comment.
6. Create the stage subtasks in batches of at most 3, in this order: scope, content, design, approval, implement, qa, launch. Each has the parent set, the DX project and Backlog section, the TPM as assignee and its fields. Add each stage to the Dev Team Backlog with its Dev fields (SKILL.md step 6). After each batch, read the parent's subtasks and confirm there are no duplicates. Record each new GID against its stage key.
7. Create the two feedback rounds with parent set to the new Design task's GID. Read the Design task's subtasks to confirm there are exactly two.
8. Set dependencies in one update call, using the new GIDs that match the template. Then read each stage back and compare with the template.
9. Post the estimate request comment on every stage, tagging the TPM (SKILL.md step 6), and read each comment back.
10. Report (SKILL.md step 7). List every stage with its Team and what it waits for, say that the dependencies match the template, and link each estimate comment.

## Existing tasks

Follow the "Existing tasks" section in [simple-request.md](simple-request.md).

## Full website builds

Do not use this template for a whole site. Use the Website Build Project Template (`build_template` in config.json). The connector cannot instantiate native templates, so tell the user to create the build from the template in Asana.

When team queues need build tasks, add the same execution and QA tasks to the DX project. Keep their original project, parent and dependencies. Do not copy the whole build into a workstream. On each task added to DX, set Team to the executing team and Task Type to the real request (normally Enhancement / New Request for new build deliverables). The build QA source is `build_qa_source_url` in config.json. A build QA handoff includes the URLs, the approved scope, access, and the lead-delivery checks.

## Example shape

Dev adds a field, pSEO loads data from a spreadsheet into it, QA verifies, then the change goes live. Stages: Confirm scope (skip if the scope is already recorded), Implement (Dev), Implement (pSEO, waits for the Dev field), QA (waits for both), Launch and verify.
