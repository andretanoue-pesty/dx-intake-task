# Field rules for every task

Values come from [config.json](config.json). Use option GIDs, never display names.

| Field | Rule |
|---|---|
| Assignee | `assignee` in config.json, always, for new tasks and every subtask. Name the proposed executor in the description (Owner line). The assignee reassigns after confirming the receiving owner. |
| Section | `project.backlog_section_gid`, always. |
| Client | Take it from `clients`. If a prefix is shared or unclear, ask. See `client_rules`. Never guess. |
| Task Type | Incident = active service disruption or risk. Bug = behavior fails the agreed expectation. Enhancement / New Request = new capability or improvement. Content Update = bounded copy or asset change. Routine Maintenance = preventive or recurring upkeep or check. |
| Team | The team that executes the work. Copy/CRO exists, but it is not the default routing or QA owner. Dev: WordPress, ACF, forms, plugins, hosting, integrations, code. SEO/pSEO: copy, schema, internal links, Airtable, Whalesync, programmatic pages. Design: UX, visual design, images. QA: testing and verification. Account Management: client follow-up, approvals, scope. |
| Priority | Use what the requester states. A P1 incident is Critical. If nothing is stated, ask. If the user cannot say, set Medium and mark it as proposed in the report. |
| Estimated time | Number field, confirmed 2026-12-03. Leave empty unless the requester gives an estimate in hours and minutes. The executor confirms hours before work starts. Never invent hours or convert effort ranges into hours. The unit (hours or minutes) must be confirmed by the DX owner before the first write; until then, do not write this field. |
| Sprint | Shared field. Leave empty at intake. Set it only when the requester names a sprint that exists in the field. |
| Due date | Leave empty at intake. Put any requested deadline in CHANGES. The date is confirmed when the task moves to To Do. |
| Followers | None by default. |

**Estimates and feedback.** Before planned work starts, the executor confirms scope, inputs, estimated hours and delivery date. The initial estimate covers execution, the assignee's own checks and expected feedback within the agreed scope. Record assumed review rounds where relevant. Normal feedback is handled on the same task inside that estimate. If the forecast goes over the estimate or threatens a committed date, the executor flags the reason and the revised forecast to the assignee early, and Account Management communicates any agreed date change. An overrun is not automatically new scope.

## Writing standard

Keep the template structure exactly: the same headings, in the same order (OUTCOME, CHANGES, REFERENCES, DONE WHEN), and the same labeled lines the template reference gives. Do not add, rename or reorder sections. Apply the points below inside that structure.

- **Main point first.** OUTCOME opens with the bottom line: what must change and why it matters, in two sentences at most. In CHANGES, put the most important line first.
- **Observable, not blaming.** Clients and the whole team may read the task. Describe what anyone can see or check, in the title too: "Quote form submits but no lead reaches the office", not "Dev broke the form". No blame, no internal jargon, no guesses about causes. Write "The current setup needs to be updated", not "the site is a mess".
- **Matched to the executor.** Dev: exact URLs, element names, and expected versus actual behavior, with no backstory. Design: the visual goal, references and brand constraints. SEO/pSEO: target keywords, URLs and current performance. Account Management: plain language, focused on the client and what they need to do.
- **Define unfamiliar terms** briefly where they first appear, inside the line that uses them.
- **Easy to scan.** Short list items. Use a table inside a section for items with several attributes. A teammate with no background should understand the task in 30 seconds.
- **DONE WHEN** holds conditions a reader can check, not judgments.
- **Plain sentences.** No em dashes, en dashes, emojis, filler, or bracket placeholders left in the text. Quote client text exactly when it is evidence. Use exact URLs.

## Links

Link only to sources any teammate can open. Do not link to the user's email, private messages, a file that isn't shared, a local file path or an AI conversation. If the information came from a source like that, write the facts the reader needs into the task: who said it, when, and the key words. Or ask the user to move the source to a shared place, such as a shared Drive folder or a team Slack channel. If you don't know whether a source is shared, ask.

This doesn't change the email rules in [simple-request.md](simple-request.md): quote the client's message in REFERENCES and keep the Gmail thread ID. The thread ID is a reference for duplicate checks, not a link.

**HTML body.** Task descriptions use `html_notes` with one `<body>` root. Escape `&`, `<` and `>` in anything pasted from an email or page. See [asana-capabilities.md](asana-capabilities.md) for allowed tags.
