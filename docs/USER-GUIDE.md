# DX Asana intake: user guide

This guide explains how to install the `dx-asana-intake` skill and use it to create or update DX Operations website tasks in Asana.

## What the skill does

You describe a website request in plain language. The assistant:

1. Checks the request is DX scope (website maintenance and improvements). If part or all of it isn't, it tells you which part and why, suggests where that part could go, and waits for you to decide.
2. Picks the right template: Simple Request, Delivery Workstream, or release QA task.
3. Checks Asana for an existing task, so nothing gets duplicated.
4. Asks for anything missing, in one message.
5. Shows you a draft: title, template, projects, assignee, fields and description. The description is the live Asana template with only its placeholders filled in, so every heading and bold label matches the template. For a change to an existing task, it shows each value before and after. For a comment, it shows the full text.
6. Asks whether the task should go in any project besides the defaults (DX Operations and Dev Team Backlog), with suggestions such as the client's own project and its DX section.
7. Asks for your final review. It writes nothing to Asana until you say yes to that exact draft, every time, even if you told it earlier to go ahead. If you change anything, it shows the draft again.
8. Creates the task in DX Operations › Backlog and Dev Team Backlog › 📥 Backlog, plus any extra projects you confirmed, and fills the Dev fields: TPM, Original Request Date, Pesty Site, and for bugs and incidents, Incident Severity and QA Reported By.
9. Posts a comment on each new task that tags André (the TPM) and asks for the Estimated time.
10. Reads the task and comment back and reports what it set and what it left empty.

Every task is assigned to André as TPM. It never sets Estimated time: André fills it in with the estimate from the person doing the work, after the comment tags André. It does not set Sprint or due dates unless you give those values.

This skill covers only the **DX Operations** board. It works alongside the general Pesty Asana tasks skill, which handles tasks in each client's own project. If your request doesn't name a board, the assistant asks which one you mean. If you have both skills installed, start DX requests with "Use the DX Asana intake skill" so the assistant doesn't mix in the other skill's fields or sections.

If you share a Slack thread, an email or notes without asking for a task, it lists what could become a task and lets you choose. It doesn't draft anything until you do.

## Before you start

You need:

- An AI assistant. The skill works best in one that loads skill folders (for example Claude or Codex), and Option C below covers the others.
- Asana access with rights to the DX Operations project (Website Maintenance & Improvements), through an Asana connector or the Asana API. Without Asana access, the assistant still writes the full draft, and you create the task by hand.
- Access to this GitHub repository (`andretanoue-pesty/dx-intake-task`).

## Install

You don't need to use a terminal or write any code. Pick the path that matches your situation.

### Option A: from the plugin library (once it is published)

1. Open your AI assistant's plugin or library page (on claude.ai, look for **Plugins**).
2. Search for **dx-asana-intake** and click **Install**.
3. If the page says the plugin is waiting for approval, ask your DX owner to approve it.
4. Start a new chat. The skill is now available.

### Option B: for the test group, before it is published

Your DX owner will send you a ZIP file of the skill. Then:

1. Save the file `dx-asana-intake.zip` somewhere you can find it, such as your Downloads folder. Do not unzip it.
2. Upload the ZIP to your assistant's skill upload page, the place where it adds skills. If you can't find it, ask your DX owner where it is. Choose the ZIP file.
3. If the page reports an error, check that you uploaded `dx-asana-intake.zip` and not a different file, then ask your DX owner for a fresh copy.
4. Start a new chat, so the assistant loads the skill.

If you use Codex, you can also ask it to install the skill for you:

```text
Use $skill-installer to install skills/dx-asana-intake from andretanoue-pesty/dx-intake-task.
```

Codex may ask you to sign in to GitHub the first time. Sign in with your own GitHub account, which needs access to this repository.

### Option C: AI tools that don't load skill folders

Some assistants can't install a skill, but they can read files you give them, for example in a project, a custom assistant, or a chat with attachments.

1. Unzip `dx-asana-intake.zip`.
2. Add `SKILL.md` and every file in the `references` folder to the assistant's knowledge or files.
3. Paste this as its instructions, or at the start of the chat:

   ```text
   Follow SKILL.md for every DX Operations Asana request. Read the files it links to in the references folder before acting.
   ```

If that assistant has no Asana connection, it works in draft-only mode: it gives you the finished draft and field values, and you create the task in Asana yourself.

## Confirm your Asana setup

The skill's first step checks the Asana templates and fields it depends on. You can run that check yourself by asking:

```text
Use $dx-asana-intake to check the Asana setup for DX Operations.
```

You don't need to change anything in your setup. At the start of each session, the skill looks up the current Asana fields by name, so changes to fields and options are picked up automatically. If it reports a missing field or option, tell your DX owner.

## Use it

Ask in plain language. Examples:

```text
Use $dx-asana-intake to file this as a DX request: the EcoForce homepage hero image needs replacing. Owner is Dina.
```

```text
Use $dx-asana-intake to log a bug: the Directions map on Rowland service area pages is broken on mobile.
```

```text
Use $dx-asana-intake to set up the Launch of the office map for all Rowland service area pages. It needs client approval and Dev, then pSEO, then QA.
```

```text
Use $dx-asana-intake to add a QA task for the Rowland office map release.
```

The assistant will then:

- Ask for missing details, such as the client, the exact change, the affected URLs, the acceptance criteria and who checks the result.
- Show you the draft.
- Wait for your confirmation. Reply "yes", "create it", or correct the draft first.

## Which template it picks

| If the request is | The assistant uses |
|---|---|
| One bounded change or check with one owner | Simple Request |
| A bug, or an incident (including P1) | Simple Request, bug or incident variant |
| A recurring health check | Simple Request, recurring QA variant |
| Work that passes between teams: scope, then content or design, then approval, then build, QA and launch | Delivery Workstream |
| Release QA for a Simple Request or a workstream | QA task |
| A new website, or a major build phase of one | Not created by this skill. Create it from the Website Build Project Template in Asana |
| Work that already exists as a task in Asana | Updates the existing task and adds it to DX |

If the assistant can't tell between a Simple Request and a Delivery Workstream, it asks:

> Does anyone besides the person doing the work need to deliver something first, or approve something, before this can be built or released?

A yes means Delivery Workstream.

## What you should expect in the report

After it creates or updates tasks, the assistant reports, in order:

1. The task links and the template used, with one sentence on why.
2. The projects (DX, Dev Team Backlog and any extras), the assignee and the fields it set.
3. The estimate comment: who it tagged, with a link, or why it couldn't post it.
4. The fields it left empty on purpose (Estimated time, Sprint, due date) and why.
5. Anything it assumed, such as a proposed Priority, a guessed Team or a missing client prefix. Correct these if they're wrong.
6. Dependencies it set, or couldn't set.
7. Any part of your request it flagged as outside DX scope, and where it suggested that part go.

## Tips

- Give the client name or prefix. If the client has no prefix in the list, the assistant asks you before naming the task.
- For work across several clients, say so. The assistant uses the All / Multi Clients option and the `[Multi-Client]` prefix.
- Give Priority if you know it. Otherwise the assistant proposes one and marks it in the report.
- Name who will do the work. The assistant puts them in the template line that asks for them, such as Validation.
- Say when the client first asked, if it wasn't today. That date goes in Original Request Date.
- Paste the Gmail thread ID or the client's original email when you have it. The assistant keeps the thread ID in the task.
- If an incident is active, alert the assignee directly as well. Creating the task doesn't start the response.

## Troubleshooting

| Problem | What to do |
|---|---|
| The assistant can't reach Asana | Check that your Asana connection is active and has access to the DX Operations project. |
| "Config is out of date" | A field or option has changed in Asana. Ask the DX owner to update `references/config.json`. |
| A client isn't recognised | The assistant reads the live client options before saying it doesn't exist. If it still can't find the client, check the spelling or ask the DX owner to add it to the config. |
| A task was created twice | Check the DX board for duplicates, and archive the extra one. The skill searches for duplicates before creating, so tell the DX owner what happened. |
| A call timed out and the assistant didn't report back | Ask it to check what was created. It should read the parent's subtasks or search the project before retrying. |

## Maintaining the skill

- Live Asana templates win over the written rules. The skill checks them before writing.
- The IDs in `references/config.json` are dated (verified 2026-10-27). Update that file when DX fields, clients or templates change.
- To use another Asana project, copy `config.json`, replace the values, and keep the same keys.
- Keep changes to the skill in a branch, and open a pull request for review.
