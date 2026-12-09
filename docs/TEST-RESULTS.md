# Live test results

Run on 2026-12-08 against the live DX Operations project, through the Asana connector, signed in as the configured assignee. Test tasks used the All / Multi Clients client and say in the title that they are tests.

| # | What was tested | Result |
|---|---|---|
| 1 | Signed-in user and workspace match `assignee` and `workspace_gid` in config.json | Pass |
| 2 | Live lookup: all six fields (Team, Task Type, Client, Priority, Estimated time, Sprint) and the Backlog section found by exact name, with the same GIDs as config.json | Pass |
| 3 | Duplicate search in the DX project, and a search filtered by the Backlog section | Pass. The section filter worked; results were all in DX Backlog |
| 4 | Create a Simple Request with project, section, assignee, Client, Team, Task Type and Priority in one call, then read it back | Pass. Landed in Backlog; all four fields set; Estimated time and Sprint empty; title prefix intact |
| 5 | Estimate request comment with mention markup | Pass. The mention rendered as a real user tag; bold and list formatting kept |
| 6 | Find a user by name to get their user GID | Pass |
| 7 | Edit the description, then read the title back | Pass. The `[Multi-Client]` prefix survived |
| 8 | Delivery Workstream: parent, two stage subtasks in the DX project and Backlog, and a dependency (QA waits for Implement), read back one by one | Pass. Both stages on the DX board with their own Team; dependency visible from both sides; exactly two subtasks |

## Not tested yet

- The Asana REST API route and draft-only mode. These need an assistant without the connector.
- Tagging a teammate other than the assignee, to avoid notifying people during the test.
- Updating an existing task from another project (the "Existing tasks" path).
- Other AI assistants loading the skill.

## Test tasks

The test created four tasks in DX Backlog. Their titles say to delete them after review.

## Run 2: template fidelity and the estimate comment (2026-12-08)

Changes tested: descriptions are the live template with only the placeholders filled; the assignee is the person doing the work; the estimate comment is part of creating each task and tags the assignee.

| # | Check | Result |
|---|---|---|
| 1 | Create a Simple Request whose description keeps every template heading and bold label, with the variant lines removed and a nested list inside one placeholder | Pass. The description read back exactly as sent, nested list included |
| 2 | Post the estimate comment in the new wording, tagging the assignee | Pass. The mention rendered as "@André Tanoue"; bold kept |
| 3 | Fields, section and title prefix after create | Pass. Backlog; Client, Team, Priority set; Estimated time and Sprint empty |

The test task was deleted after the check. Tagging someone other than André was not tested, to avoid notifying teammates.

## Run 3: Dev Team Backlog (2026-12-08)

| # | Check | Result |
|---|---|---|
| 1 | Add a new DX task to Dev Team Backlog › 📥 Backlog and set the Dev fields in the same update | Fail, as expected: "Custom field ... is not on given object". The skill now uses two calls |
| 2 | Add the project in one call, then set TPM, Original Request Date, Pesty Site, Incident Severity and QA Reported By in a second call | Pass. Both memberships kept; all five fields read back correctly; shared fields (Client, Team, Task Type, Priority) carried over |

The test task was deleted after the check.
