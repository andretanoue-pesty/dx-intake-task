# Example draft

A complete Simple Request draft, incident variant (P2, so the `P1 only:` line is deleted). The client, people, prefix, numbers and links are made up. Copy the **method**, not the content: the live template's lines and bold labels are kept exactly, only the placeholders are filled, and the lines for variants that do not apply are deleted.

## The draft as shown to the user for approval

- **DX scope:** in scope. A broken form on the client's website is DX work.
- **Title:** `[EX] Fix quote form leads not reaching the office from two location pages`
- **Template:** Simple Request, incident variant. Leads are being lost now, and one Dev owner can fix and check it.
- **Projects and sections:** defaults: DX Operations › Backlog, and Dev Team Backlog › 📥 Backlog. Extra: none yet (see the question below).
- **Assignee:** the TPM (`assignee` in config.json). Sam Rivera, the developer, is named in the Validation and Incident only lines.
- **Fields:** Client: Example Pest Co. Team: Dev. Task Type: Incident. Priority: High (proposed, because leads are lost but phone leads still work; please confirm).
- **Dev fields:** TPM: the TPM. Original Request Date: Wednesday, March 11, 2026 (the client's email). Pesty Site: the client's production site. Incident Severity: P2 – High. QA Reported By: Client.
- **Left empty on purpose:** Estimated time, because the TPM enters Sam's estimate. Sprint and due date, because none were given. Phase and Website Launch Date, because this is not a build.
- **Estimate request comment, posted right after creating:** `@TPM, please review this task and fill in the Estimated time field with your estimate, including implementation, your own checks and expected feedback within scope. Let us know if any part of the scope needs clarification. Thanks!`

Ends with:

> Should this task also go in any other project? Suggestions: [EX] Example Pest Co › DX (the client's project). I found no other related project.
>
> Please review the draft above. Should I create it in Asana as shown, or change anything?

## Description (`html_notes` source)

```xml
<body><strong>OUTCOME</strong>
Quote form leads from the Northside and Lakeview location pages go to an old inbox, so the office has not received them since Tuesday, March 3, 2026. Both forms must send to the office inbox, and the missed leads must reach the client.

<strong>CHANGES</strong>
<ul><li><strong>Exact change/check, affected URLs and scope boundaries:</strong> update the notification settings (the form setting that decides which address receives each submission) on the quote forms at https://example.com/northside and https://example.com/lakeview to the office inbox. The other three location forms already send to the office inbox and are out of scope.</li><li><strong>Bug/incident:</strong> expected: each submission reaches the office inbox. Actual: Northside and Lakeview submissions go to the address used before the client changed email providers. First noticed Tuesday, March 3, 2026. Two of five location pages are affected; quote form leads from them are lost, phone leads are not affected.</li><li><strong>Requested deadline:</strong> none requested.</li><li><strong>Estimated time:</strong> Entered in the Estimated time field from the executor's estimate, including own checks and expected in-scope feedback.</li><li><strong>Validation:</strong> self-check by Sam Rivera, then the account manager confirms with the client.</li><li><strong>Incident only:</strong> P2 High, because leads from two pages are lost but the site, calls and other forms work; incident owner: Jordan Lee (AM); technical responder: Sam Rivera; AM: Jordan Lee; next update: when both forms are changed. Keep severity separate from working Priority; P1 defaults to Critical.</li></ul>
<strong>REFERENCES</strong>
<ul><li><strong>Approved copy/design or evidence:</strong> client office manager, Wednesday, March 11, 2026, subject "Missing quotes": "We haven't had a single web quote from Northside or Lakeview since last week." Gmail thread ID: 18e0a1b2c3d4e5f6</li><li><strong>Existing request/workstream:</strong> none.</li><li><strong>Incident policy, when applicable:</strong> <a href="https://www.notion.so/bananasmarketing/Incident-Severity-Response-Policy-2e64c23a2157805ab6f7ef6545782440?source=copy_link">https://www.notion.so/bananasmarketing/Incident-Severity-Response-Policy-2e64c23a2157805ab6f7ef6545782440?source=copy_link</a></li></ul>
<strong>DONE WHEN</strong>
<ul><li>A test submission on each of the five location pages arrives in the office inbox, and leads sent to the old inbox since Tuesday, March 3, 2026 have been forwarded to the client.</li><li>Sam Rivera verifies the agreed delivery in production, with evidence.</li><li>If separate QA is needed, reuse an existing QA or add one QA subtask. Keep this parent open through validation. QA depends on the implementation handoff, never on completion of this parent.</li></ul></body>
```

## What changed from the template

- Every bold label is the template's own, word for word. No line was added.
- `[bracketed]` placeholders, and the descriptive text after `Bug/incident:`, were replaced with facts.
- The `Recurring QA only:` and `P1 only:` lines were deleted because this is a P2 incident. The USE section was deleted.
- The client's email is quoted inside the evidence line, with the Gmail thread ID, so nobody needs access to the user's inbox.
- The fixed lines (the severity note, the QA line in DONE WHEN) stay as the template has them.
