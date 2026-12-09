# Asana capabilities

The skill describes actions by capability, so any AI assistant can follow it. Use whichever route this assistant has, in this order:

1. **An Asana connector or MCP tools.** Map each capability to the matching tool. The example tool names come from the connector the skill was written against; other connectors name them differently.
2. **The Asana REST API.** If the assistant can make HTTP requests with the person's own Asana access, use the endpoints below. Base URL: `https://app.asana.com/api/1.0`. Workspace GID: `workspace_gid` in [config.json](config.json). Never put an access token in the skill, a task or the chat.
3. **No Asana access.** Work in draft-only mode. See the last section.

| Capability | What it must do | Example connector tool | REST API |
|---|---|---|---|
| Read a task | Name, notes, assignee, memberships, custom fields, parent, dependencies, subtasks and comments on request | get_task | `GET /tasks/{task_gid}?opt_fields=...`, `GET /tasks/{task_gid}/subtasks`, `GET /tasks/{task_gid}/stories` |
| Search tasks | Filter by text, project and completion status, with a result limit | search_tasks | `GET /workspaces/{workspace_gid}/tasks/search?text=...&projects.any=...&completed=false` |
| Read project fields and sections | Custom field names, GIDs and enum options; section names and GIDs | get_project | `GET /projects/{project_gid}/custom_field_settings?opt_fields=custom_field.name,custom_field.resource_subtype,custom_field.enum_options.name,custom_field.enum_options.enabled`, `GET /projects/{project_gid}/sections` |
| Create tasks | Up to 3 per call, with project, section, assignee, parent, HTML notes and custom fields | create_tasks | `POST /tasks`, or `POST /tasks/{parent_gid}/subtasks` for a subtask (one task per request) |
| Update tasks | Change name, notes, fields, assignee or parent | update_tasks | `PUT /tasks/{task_gid}` (not PATCH, which returns a misleading 404) |
| Set dependencies | Make a task wait on others | update_tasks (add_dependencies) | `POST /tasks/{task_gid}/addDependencies` |
| Find a project | Look up projects by name, to suggest extra projects such as the client's own project | search_objects (resource_type project) | `GET /workspaces/{workspace_gid}/typeahead?resource_type=project&query=...` |
| Add to project | Add an existing task to a project and section without removing its other projects | update_tasks (add_projects) | `POST /tasks/{task_gid}/addProject` |
| Move to a section | Put a task in the right section of a project it is already in | update_tasks or add_projects | `POST /sections/{section_gid}/addTask` |
| Comment | Add a comment | add_comment | `POST /tasks/{task_gid}/stories` |
| Find a user | Look up a person's user GID by name or email, to tag them | search_objects (resource_type user) or get_users | `GET /workspaces/{workspace_gid}/typeahead?resource_type=user&query=...` |

Avoid preview or dry-run variants of these tools, such as `*_preview` names. Create and update the real task.

## Rules for every route

- **Custom fields format.** Some connectors take custom fields as a JSON string on create and as an object on update. If a call is rejected for the type, switch to the other format. The REST API takes an object. Always send option GIDs, and numbers for number fields.
- **DX membership.** Custom fields apply only to tasks that are members of the DX project. For a new task, send the project and section in the same create call. For an existing task, add it to the project first, then set the fields in a second call.
- **Sections can be ignored on create.** On some routes a new task lands in the project's first section even when a section was sent. With the Asana connector, the section was kept in the 2026-12-08 live test. Always read the membership back and move the task to Backlog if needed.
- **Subtasks.** A subtask joins the DX board only if it is created in the DX project and section. Parent membership does not carry over. To create a subtask of a subtask, set the parent to that subtask's GID. A parent's fields do not expand to its subtasks: read each subtask separately to check its fields.
- **Titles after description edits.** On some routes, editing a description strips bracketed text, such as the client prefix, from the task name. With the Asana connector, the prefix survived in the 2026-12-08 live test. Always read the name back after a description change and fix it if needed.
- **HTML.** `html_notes` must be well-formed XML with one `<body>` root. Allowed tags: strong, em, u, s, code, ol, ul, li, a, blockquote, pre, h1, h2, hr, img, table, tr, td. Rejected or broken: `<p>`, `<br>`, `<h3>` and smaller, `<div>`, `<span>`, `<thead>`, `<th>`, and attributes on anything except `<a>` (`href`, `data-asana-gid`) and `<td>`. Escape `&`, `<` and `>` in pasted text. If Asana answers only "XML is invalid", check in this order: `<br>`, `<p>`, `<h3>`, an unescaped `&`, then stray attributes.
- **Links to tasks and people.** Link a task with `<a href="https://app.asana.com/0/0/{task_gid}/f" data-asana-gid="{task_gid}">name</a>`. A mention (`<a data-asana-gid="{user_gid}"/>`) notifies that person, so include it only in an approved draft.
- **Comments.** Comments allow fewer tags than descriptions: no h1, h2, hr or img. Some connectors store comment HTML as literal text, which shows up as raw tags (the response returns them escaped, such as `&lt;body&gt;`). If you are not sure how your route behaves, send plain text: a one-line bottom line first, blank lines between sections, and `-` bullets.
- **Comments are permanent.** Comments usually cannot be edited or deleted through these tools. If one is wrong, post a new comment that says it replaces the earlier one.
- **Dependencies.** Set them after the tasks exist, using real GIDs. "Waits for" means the task depends on the other.
- **Batching and retries.** Create at most 3 tasks per call. An error or timeout can still have created tasks. Before retrying, read the parent's subtasks or search the project and retry only what is missing. A blind retry creates duplicates.
- **Search filters.** A section filter was ignored in one live check and worked in the 2026-12-08 test. Verify each result's project and section membership before relying on the results.
- **Cross-listing.** Asana automations may add a task to other workspace projects; many DX tasks also appear in a Dev team project. That is expected. Do not remove it, and do not add it yourself.
- **Limits.** These tools may be unable to change project fields, native templates, saved views, recurrence, the project overview or automation rules. If the work needs one of these, say so in the report and leave it to a person.

## Adding a task to the Dev Team Backlog

Two calls per task, in this order. Setting a Dev-only field in the same call that adds the project fails with "Custom field ... is not on given object" (tested 2026-12-08).

1. Connector `update_tasks` with `add_projects: [{"project_id": "<dev_backlog.gid>", "section_id": "<dev_backlog.backlog_section.gid>"}]`. REST: `POST /tasks/{task_gid}/addProject` with `{"data": {"project": "...", "section": "..."}}`.
2. Connector `update_tasks` with the Dev fields. REST: `PUT /tasks/{task_gid}`. Value shapes: people field, a list of user GIDs (`["1213804605282484"]`); date field, `{"date": "YYYY-MM-DD"}`; enum field, the option GID.

```json
{
  "1214715424749999": ["1213804605282484"],
  "1212929687672063": { "date": "2026-12-08" },
  "1216186233465466": "1216186233465468",
  "1212739714087118": "1212739714087122",
  "1218143285256525": "1218143285256527"
}
```

## Example create payload

One task: client EcoForce, Team Dev, Task Type Content Update, Priority Medium. Use the live GIDs from the session's lookup; these come from [config.json](config.json).

Connector (`create_tasks`):

```json
{
  "name": "[EF] Replace the homepage hero image",
  "assignee": "1213804605282484",
  "project_id": "1219828023221466",
  "section_id": "1219828023221491",
  "html_notes": "<body>...</body>",
  "custom_fields": "{\"1213128780071580\":\"1215492738937221\",\"1219827917639837\":\"1219827917639840\",\"1219828023230235\":\"1219828023230239\",\"1213352158608619\":\"1213352158608621\"}"
}
```

REST API (`POST /tasks`):

```json
{
  "data": {
    "name": "[EF] Replace the homepage hero image",
    "assignee": "1213804605282484",
    "projects": ["1219828023221466"],
    "memberships": [{ "project": "1219828023221466", "section": "1219828023221491" }],
    "html_notes": "<body>...</body>",
    "custom_fields": {
      "1213128780071580": "1215492738937221",
      "1219827917639837": "1219827917639840",
      "1219828023230235": "1219828023230239",
      "1213352158608619": "1213352158608621"
    }
  }
}
```

## Estimate request comment

Post this on every new task that someone will execute, right after creating it (SKILL.md step 6). Send it as rich text (`html_text`), because only the mention markup tags and notifies the person. Replace `{assignee_gid}` with `assignee.gid` in config.json (the TPM). Use the text exactly as written.

```xml
<body><a data-asana-gid="{assignee_gid}"/>, please review this task and fill in the <strong>Estimated time</strong> field with your estimate, including implementation, your own checks and expected feedback within scope. Let us know if any part of the scope needs clarification. Thanks!</body>
```

Read the comment back. If it shows raw tags, or the name as plain text instead of a tag, the route stored it as literal text and nobody was notified. Do not post it again. Tell the user so they can tag the person by hand.

## Verify after writing

Read each task back and check: name (including the client prefix), assignee, DX and Dev Team Backlog memberships and sections, Dev fields, custom field values, parent, and dependencies. Read subtasks one by one. Compare with what you intended. Fix any mismatch before reporting.

## Draft-only mode (no Asana access)

If the assistant has no Asana connector and cannot call the REST API, it still does the useful part:

1. Choose the template, collect missing information and write the full draft (SKILL.md steps 1, 4 and 5).
2. Give the person everything needed to create the task by hand: title, project and section, assignee, each custom field by name and value, the description as plain text with the same headings, and for a workstream, every stage with its Team and what it waits for.
3. Say clearly that nothing was created or checked in Asana, and that field values come from config.json (dated `verified`), not a live lookup.

Never claim a task was created, updated or verified in draft-only mode.
