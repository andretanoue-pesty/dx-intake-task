---
name: dx-asana-intake
description: Create or update tasks in the DX Operations project in Asana (DX Operations - Website Maintenance & Improvements). Routes a request to a Simple Request (including bug, incident and recurring QA variants), a Delivery Workstream with its stages, or a release QA task, then drafts, gets approval, creates it with the right fields and dependencies, and asks the executor for an estimate. Use only when the request is for the DX Operations board, such as "add this to DX Operations" or "log a DX request". For tasks in a client's own Asana project, or other Asana work, use the general Pesty Asana tasks skill instead.
---

# DX Asana intake

Create or update one task (or one parent with its stages) in the DX Operations project in Asana. Works with any AI assistant: it uses capability names rather than one vendor's tool names, supports an Asana connector or the Asana REST API, and falls back to a draft for manual entry when the assistant has no Asana access.

## Scope

This skill is an addition to the general Pesty Asana tasks skill, not a replacement. It covers only the DX Operations project (`project.gid` in config.json).

- **Use this skill** when the user names the DX Operations project or board, or asks for a DX request, workstream or QA task.
- **Do not use it** for tasks in a client's own Asana project (including the DX section inside a client project), Dev Team Backlog, or other boards. Hand those to the general Pesty Asana tasks skill if it is installed, or tell the user this skill only covers DX Operations.
- **If it is unclear**, for example "file an incident" with no board named, ask: "Should this go on the DX Operations board, or in the client's own project?"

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

## Step 3: search for an existing task

Search by the main keywords, the client prefix or any Gmail thread ID, open tasks only, limit 10. Search the DX project too. Do not rely on a section filter: it has been ignored. Check each result's project and section membership yourself, and count only tasks in DX. If a match exists, use "Existing tasks" in the chosen reference and do not create anything.

## Step 4: collect what is missing

You need: client, the exact change or check, affected URLs, acceptance criteria, and who checks the result. Ask every missing question in one message.

## Step 5: draft, then get approval

Show the draft in the chat, then wait (see "Approval gate").

- **New task:** title, template, project and section, assignee, every custom field value, and the full description. For a workstream, every stage with its Team and what it waits for. Include the estimate request comment (step 7) and who it tags, so one approval covers both.
- **Update:** each changed value as before and after.
- **Comment:** the full text.

Write the description to the writing standard in [field-rules.md](references/field-rules.md), inside the template's headings. Write relative dates such as "next Friday" as an exact date with the weekday. [example.md](references/example.md) shows a complete draft.

## Before you write

Check each item. If one fails, fix it or go back to the user.

- [ ] The user approved this exact draft.
- [ ] You searched for an existing task, and there is no duplicate.
- [ ] The title starts with the client prefix from config.json, starts with a verb, and has no P1 to P4 prefix.
- [ ] Every field uses the live GIDs from step 2. Estimated time is empty. Sprint and the due date are empty unless the user gave them.
- [ ] The draft shows the estimate request comment and who it tags.
- [ ] The description keeps the template's headings and order, leads with the main point and is safe for the client to read.
- [ ] Every link opens for any teammate. Nothing links to the user's email, private messages, unshared files or local paths.
- [ ] No bracket placeholders are left.
- [ ] The HTML follows [asana-capabilities.md](references/asana-capabilities.md).

## Step 6: create or update

Create the task (or parent, then stages) with the capabilities in [asana-capabilities.md](references/asana-capabilities.md). Every new task gets:

- Assignee and section from `assignee` and `project.backlog_section_gid` in config.json.
- Project `project.gid`.
- Client, Team, Task Type and Priority with option GIDs.
- No Estimated time: the executor sets it (step 7). No Sprint or due date unless the user gave the value.

Create in small batches and check for duplicates after each batch.

**One summary comment.** After multi-step work on an existing task, post one comment at the end that says what was done and what happens next. Do not post one comment per step. The comment goes through the approval gate too.

## Step 7: ask the executor for an estimate

The person who will do the work sets Estimated time. Never fill it in yourself. After each new task is created and verified, post one comment on it that tags the executor and asks for the estimate.

- **Who to tag:** the person on the Owner line (Simple Request), the stage's owner (workstream stage), or the proposed validator (QA task). Find their Asana user GID by name or email. If no owner is known, or you can't find the user, tag the assignee and ask them to name the owner.
- **Which tasks:** every new task that someone will execute. Not a workstream parent: each executor estimates their own stage, and the parent never carries the total.
- **Text:** use the comment in [asana-capabilities.md](references/asana-capabilities.md), "Estimate request comment", with its mention markup.
- **Check it:** read the comment back. If the mention shows as raw tags or plain text instead of a tag, the person was not notified. Say so in the report so the user can tag them by hand.

## Step 8: verify and report

Read each task back and compare it with what you intended. Fix any mismatch before reporting. Then report, in this order:

1. Task links and the template used, with one sentence on why.
2. Fields you set.
3. Fields you left empty on purpose (Estimated time, Sprint, due date) and why, and who was asked for the estimate.
4. Anything you assumed (a proposed Priority, a guessed Team, a missing prefix), so the user can correct it.
5. Dependencies you set, or could not set.
6. A reminder that the creator follows up until the assignee confirms the receiving owner.

## Do not

- Do not create, update or comment before the user approves that exact draft.
- Do not link to sources only the user can open.
- Do not create a duplicate. Search first.
- Do not create tasks in any other project, and do not add new tasks to other team backlogs. Existing tasks keep their current projects.
- Do not edit, complete or assign the source template tasks.
- Do not set Estimated time. The executor sets it. Do not set Sprint or the due date unless the user gave the value.
- Do not put Dev corrections under a QA task.
- Do not leave bracket placeholders in a created task. Ask for the missing detail first.
- Do not write em dashes, en dashes, emojis or filler into task text.
