# Field rules for every task

Values come from [config.json](config.json). Use option GIDs, never display names.

| Field | Rule |
|---|---|
| Assignee | The person who will do the work: the executor of a Simple Request, the owner of each workstream stage, the coordinating owner of a workstream parent, the validator of a QA task. Find their user GID by name or email in the workspace. If the requester names nobody, or the name matches no one or several people, use `assignee` in config.json (the fallback) and say so in the report. Do not add an Owner line to the description; the template has none. |
| Section | `project.backlog_section_gid`, always. |
| Client | Take it from `clients`. If a prefix is shared or unclear, ask. See `client_rules`. Never guess. |
| Task Type | Incident = active service disruption or risk. Bug = behavior fails the agreed expectation. Enhancement / New Request = new capability or improvement. Content Update = bounded copy or asset change. Routine Maintenance = preventive or recurring upkeep or check. |
| Team | The team that executes the work. Copy/CRO exists, but it is not the default routing or QA owner. Dev: WordPress, ACF, forms, plugins, hosting, integrations, code. SEO/pSEO: copy, schema, internal links, Airtable, Whalesync, programmatic pages. Design: UX, visual design, images. QA: testing and verification. Account Management: client follow-up, approvals, scope. |
| Priority | Use what the requester states. A P1 incident is Critical. If nothing is stated, ask. If the user cannot say, set Medium and mark it as proposed in the report. |
| Estimated time | Set by the person who will do the work. Never fill it in, even if the requester gives an estimate: put a requested estimate in CHANGES instead. After creating the task, ask the assignee with the estimate request comment (SKILL.md step 6). |
| Sprint | Shared field. Leave empty at intake. Set it only when the requester names a sprint that exists in the field. |
| Due date | Leave empty at intake. Put any requested deadline in CHANGES. The date is confirmed when the task moves to To Do. |
| Followers | None by default. |

**Estimates and feedback.** Before planned work starts, the executor confirms scope, inputs, estimated hours and delivery date. The initial estimate covers execution, the assignee's own checks and expected feedback within the agreed scope. Record assumed review rounds where relevant. Normal feedback is handled on the same task inside that estimate. If the forecast goes over the estimate or threatens a committed date, the executor flags the reason and the revised forecast to the assignee early, and Account Management communicates any agreed date change. An overrun is not automatically new scope.

## Filling in a template

Every description is the chosen template's live `html_notes`, read from Asana at run time, with its placeholders filled in. The copies in the reference files are fallbacks for when the live read fails.

1. Start from the template's `html_notes` exactly as Asana returns it. Keep the `<body>` root, the headings (OUTCOME, CHANGES, REFERENCES, DONE WHEN), each list line, each `<strong>` label with its exact wording and punctuation, and the order.
2. Replace each `[bracketed]` placeholder with the facts. Keep the text around it. When a label ends in a colon followed by a description of what to write, such as `<strong>Bug/incident:</strong> expected versus actual...`, replace that description with the facts.
3. Keep fixed lines with no placeholder as they are. They are part of the template.
4. Delete only what the template reference tells you to delete: variant lines that do not apply, and instruction sections for people (USE, FULL WEBSITE BUILDS, ROUTINE CHECKS AND INCIDENTS).
5. Do not add lines, labels, headings, paragraphs or tables. If a fact has no placeholder, put it in the closest placeholder (usually a CHANGES scope line or a REFERENCES link line). Several facts in one placeholder can go in a nested `<ul>` inside that `<li>`.
6. If a placeholder has no answer yet, ask. If the user cannot answer, write `TBC` and list it in the report. Never leave a `[bracket]` in the task.
7. Escape `&`, `<` and `>` in the text you insert. The result must be well-formed XML with one `<body>` root.

## Writing standard

Follow "Filling in a template" below first. The points here apply only to the text you put in place of a placeholder.

- **Main point first.** OUTCOME opens with the bottom line: what must change and why it matters, in two sentences at most. In CHANGES, put the most important line first.
- **Observable, not blaming.** Clients and the whole team may read the task. Describe what anyone can see or check, in the title too: "Quote form submits but no lead reaches the office", not "Dev broke the form". No blame, no internal jargon, no guesses about causes. Write "The current setup needs to be updated", not "the site is a mess".
- **Matched to the executor.** Dev: exact URLs, element names, and expected versus actual behavior, with no backstory. Design: the visual goal, references and brand constraints. SEO/pSEO: target keywords, URLs and current performance. Account Management: plain language, focused on the client and what they need to do.
- **Define unfamiliar terms** briefly where they first appear, inside the line that uses them.
- **Easy to scan.** Short, concrete fill-ins. A teammate with no background should understand the task in 30 seconds.
- **DONE WHEN** holds conditions a reader can check, not judgments.
- **Plain sentences.** No em dashes, en dashes, emojis, filler, or bracket placeholders left in the text. Quote client text exactly when it is evidence. Use exact URLs.

## Links

Link only to sources any teammate can open. Do not link to the user's email, private messages, a file that isn't shared, a local file path or an AI conversation. If the information came from a source like that, write the facts the reader needs into the task: who said it, when, and the key words. Or ask the user to move the source to a shared place, such as a shared Drive folder or a team Slack channel. If you don't know whether a source is shared, ask.

This doesn't change the email rules in [simple-request.md](simple-request.md): quote the client's message in the evidence line of REFERENCES and keep the Gmail thread ID. The thread ID is a reference for duplicate checks, not a link.

**HTML body.** Task descriptions use `html_notes` with one `<body>` root. Escape `&`, `<` and `>` in anything pasted from an email or page. See [asana-capabilities.md](asana-capabilities.md) for allowed tags.
