---
name: dx-asana-intake
description: Create or update tasks in the DX Operations project in Asana (DX Operations - Website Maintenance & Improvements). Routes a request to a Simple Request (including bug, incident and recurring QA variants), a Delivery Workstream with its stages, or a release QA task, then drafts, gets approval, creates it from the live template with the right fields and dependencies, assigns it to the TPM, adds it to the Dev Team Backlog with its Dev fields, and comments tagging the TPM for the estimate. Use only when the request is for the DX Operations board, such as "add this to DX Operations" or "log a DX request". For tasks in a client's own Asana project, or other Asana work, use the general Pesty Asana tasks skill instead.
---

# DX Asana intake

Create or update one task (or one parent with its stages) in the DX Operations project in Asana, and add it to the Dev Team Backlog with its Dev fields. Works with any AI assistant: it uses capability names rather than one vendor's tool names, supports an Asana connector or the Asana REST API, and falls back to a draft for manual entry when the assistant has no Asana access.

## Scope

This skill is an addition to the general Pesty Asana tasks skill, not a replacement. It covers only the DX Operations project (`project.gid` in config.json).

- **Use this skill** when the user names the DX Operations project or board, or asks for a DX request, workstream or QA task.
- **Do not use it** for tasks that belong only to a client's own Asana project (including the DX section inside a client project), only to the Dev Team Backlog, or to other boards. Hand those to the general Pesty Asana tasks skill if it is installed, or tell the user this skill only covers DX Operations.
- **If it is unclear**, for example "file an incident" with no board named, ask: "Should this go on the DX Operations board, or in the client's own project?"
- **One skill per task.** Once a task is for DX Operations, follow only this skill for it, even if another Asana skill is installed. Do not mix in another skill's fields (such as incident fields), sections, projects, description format or comment rules.

## Before you start

1. Read [config.json](references/config.json). It holds every project, section, assignee, custom field, option, client and template ID. Never guess an ID.
2. Read [field rules](references/field-rules.md). It applies to every task.
3. Read [Asana capabilities](references/asana-capabilities.md). Use an Asana connector if you have one, otherwise the Asana REST API with the person's own access. If you have neither, work in draft-only mode as that file describes, and never claim a task was created.
4. Load only the template reference you need (step 1 below).

## Approval gate

Nothing is written to Asana until the user has approved that exact change. This covers:

- **Creating** a task or subtask.
- **Updating** a task: title, description, custom fields, assignee, due date, section, projects, dependencies, followers or completion.
- **Commenting.**

Approval covers only the draft it was given for. If the user changes the draft, show it again and wait again. If the user said "create it now" before seeing a draft, that counts for that request only, not for later changes.

**Shared material without a request.** If the user shares a Slack thread, an email or notes without asking for a task, do not draft one. List what could become a task and let the user choose.

## Step 1: choose the template

Pick one, then follow only that reference.

| The request is | Use | Reference |
|---|---|---|
| One bounded change or check, one owner, verified by a self-check, one reviewer or one QA pass | Simple Request | [simple-request.md](references/simple-request.md) |
| A bug or an incident, including P1 | Simple Request, incident variant | [simple-request.md](references/simple-request.md) |
| A recurring health check | Simple Request, recurring QA variant | [simple-request.md](references/simple-request.md) |
| Work that passes between teams: scope, then content and/or design, then client approval, then build, QA and launch. Two dependent builds (for example Dev first, then pSEO) also count | Delivery Workstream | [delivery-workstream.md](references/delivery-workstream.md) |
| Release QA for a Simple Request or a Delivery Workstream | QA task | [qa-task.md](references/qa-task.md) |
| A new site, or a major build phase of one | Not covered here. Tell the user to create it from the Website Build Project Template in Asana (see the Delivery Workstream reference, "Full website builds") | [delivery-workstream.md](references/delivery-workstream.md) |
| The work already exists as a task in Asana | Do not create a new task. Update it and add it to DX (see "Existing tasks" in the reference you chose) | Section "Existing tasks" in the chosen reference |

Decide in this order:

1. Search Asana first (step 3). If the task exists, use "Existing tasks".
2. A new site, or a major build phase of one, is a full website build. Do not use these templates.
3. If the work needs sign-off on content or design before anything is built, or one team must hand a piece to another before it can be built or released, use Delivery Workstream.
4. Otherwise use Simple Request.
5. If you cannot choose between 3 and 4, ask: "Does anyone besides the person doing the work need to deliver something first, or approve something, before this can be built or released?" A yes means Delivery Workstream.

Simple Request and Delivery Workstream are formats. They do not replace Task Type. QA is a Team, never a Task Type.

## Step 2: live lookup and pre-flight check

Run once per session, before creating or changing anything. Follow `live_lookup` in [config.json](references/config.json).

1. Read the DX project (`project.gid`) with its custom field settings and enum options, including the section list.
2. For each field in `custom_fields`, find it by its exact `name` (Team, Task Type, Client, Priority, Estimated time, Sprint). For each option, find it by its exact name. Use the live GIDs for every write.
3. Find the Backlog section by exact name. Do not use the TEMPLATES section.
4. If a field or option name is missing, stop and tell the user. Do not guess a GID.
5. If a live GID differs from config.json, use the live value and tell the user config.json needs updating.
6. If the live read fails, stop and tell the user. Only if the user explicitly agrees, use the GIDs in config.json, and say in the report that they were not checked live.
7. If the user names a client not in `clients`, check the live Client options before saying it does not exist.
8. Read the Dev Team Backlog (`dev_backlog.gid`) the same way: find the 📥 Backlog section and each field in `dev_backlog.fields` by exact name, with its options. Same rules for missing names and drift.

## Step 3: search for an existing task

Search by the main keywords, the client prefix or any Gmail thread ID, open tasks only, limit 10. Search the DX project too. Do not rely on a section filter: it has been ignored. Check each result's project and section membership yourself, and count only tasks in DX. If a match exists, use "Existing tasks" in the chosen reference and do not create anything.

## Step 4: collect what is missing

You need: client, the exact change or check, affected URLs, acceptance criteria, and who checks the result. Ask every missing question in one message.

## Step 5: draft, then get approval

Show the draft in the chat, then wait (see "Approval gate").

- **New task:** title, template, projects and sections (DX Backlog and Dev Team Backlog › 📥 Backlog), assignee, every custom field value including the Dev fields, and the full description. For a workstream, every stage with its Team and what it waits for. Include the estimate request comment (step 6) and who it tags, so one approval covers both.
- **Update:** each changed value as before and after.
- **Comment:** the full text.

Build the description from the template's live `html_notes`, as "Filling in a template" in [field-rules.md](references/field-rules.md) describes: same headings, lines and bold labels, only the placeholders filled. Write the fill-ins to the writing standard in the same file. Write relative dates such as "next Friday" as an exact date with the weekday. [example.md](references/example.md) shows a complete draft.

## Before you write

Check each item. If one fails, fix it or go back to the user.

- [ ] The user approved this exact draft.
- [ ] You searched for an existing task, and there is no duplicate.
- [ ] The title starts with the client prefix from config.json, starts with a verb, and has no P1 to P4 prefix.
- [ ] Every field uses the live GIDs from step 2. Estimated time is empty. Sprint and the due date are empty unless the user gave them.
- [ ] The assignee is the TPM (`assignee` in config.json).
- [ ] The Dev fields follow `dev_backlog.fields`: TPM, Original Request Date and Pesty Site on every task; Incident Severity and QA Reported By on Incidents and Bugs; Phase and Website Launch Date empty.
- [ ] The draft shows the estimate request comment, tagging the TPM.
- [ ] The description is the live template's `html_notes` with only the placeholders filled: same headings, same lines, same bold labels, nothing added. It is safe for the client to read.
- [ ] Every link opens for any teammate. Nothing links to the user's email, private messages, unshared files or local paths.
- [ ] No bracket placeholders are left.
- [ ] The HTML follows [asana-capabilities.md](references/asana-capabilities.md).

## Step 6: create, comment, read back

Create the task (or parent, then stages) with the capabilities in [asana-capabilities.md](references/asana-capabilities.md). Every new task gets:

- Project `project.gid` and the Backlog section.
- Assignee: the TPM, `assignee` in config.json, on every task and subtask.
- Client, Team, Task Type and Priority with option GIDs.
- No Estimated time, Sprint or due date unless the user gave the Sprint or date.

Create in small batches and check for duplicates after each batch.

**Then add every new task and subtask to the Dev Team Backlog**, in two calls per task, in this order (Asana rejects a field that is not yet on the task):

1. Add the project `dev_backlog.gid` with the section `dev_backlog.backlog_section.gid`. Keep the DX membership.
2. Set the Dev fields from `dev_backlog.fields`: TPM, Original Request Date, Pesty Site, and for Incidents and Bugs, Incident Severity and QA Reported By. Client, Team, Task Type and Priority are shared and already set.

**Then, for every new task, before you report, post the estimate request comment.** This is part of creating the task, not optional and not a later step:

- **Who:** tag the assignee, the TPM. The TPM gets the estimate from the person doing the work and fills in the field. Not a workstream parent: each stage is estimated on its own, and the parent never carries the total.
- **Text:** the comment in [asana-capabilities.md](references/asana-capabilities.md), "Estimate request comment", with the mention markup for the assignee's user GID. Use it as written.
- **If commenting fails,** say so in the report and give the user the comment text to post by hand.

**Read back.** Read each task and each comment. Compare the title, assignee, both project memberships and sections, all fields (DX and Dev) and description with the approved draft; fix any mismatch. Check the description still has every heading and bold label of the template and no `[bracket]`. If the mention shows as raw tags or plain text, the TPM was not notified: say so in the report.

**One summary comment.** After multi-step work on an existing task, post one comment at the end that says what was done and what happens next. Do not post one comment per step. The comment goes through the approval gate too.

## Step 7: report

Report, in this order:

1. Task links and the template used, with one sentence on why.
2. Projects and sections (DX and Dev Team Backlog), assignee, and the fields you set, Dev fields included.
3. The estimate comment: posted and tagging whom, with its link, or why not.
4. Fields you left empty on purpose (Estimated time, Sprint, due date) and why.
5. Anything you assumed (a proposed Priority, the Pesty Site match, an Original Request Date of today because the request date was unknown, a guessed Team, a `TBC` fill-in), so the user can correct it.
6. Dependencies you set, or could not set.

## Do not

- Do not create, update or comment before the user approves that exact draft.
- Do not link to sources only the user can open.
- Do not create a duplicate. Search first.
- Do not create tasks in any project other than DX Operations, and add them to no project other than the Dev Team Backlog. Existing tasks keep their current projects.
- Do not edit, complete or assign the source template tasks.
- Do not set Estimated time. The TPM fills it in from the executor's estimate after the comment. Do not set Sprint or the due date unless the user gave the value.
- Do not put Dev corrections under a QA task.
- Do not leave bracket placeholders in a created task. Ask for the missing detail first.
- Do not add, rename or drop template lines, labels or headings. Fill in the placeholders only.
- Do not finish without the estimate request comment on every new task that someone will execute.
- Do not write em dashes, en dashes, emojis or filler into task text.
