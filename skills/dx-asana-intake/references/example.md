# Example draft

A complete Simple Request draft, incident variant, written to the writing standard in [field-rules.md](field-rules.md). The client, people, prefix, numbers and links are made up. Copy the **shape**, not the content: the template's headings and labeled lines, the main point first, observable wording, and conditions a reader can check under DONE WHEN.

## The draft as shown to the user for approval

- **Title:** `[EX] Fix quote form leads not reaching the office from two location pages`
- **Template:** Simple Request, incident variant. Leads are being lost now, and one Dev owner can fix and check it.
- **Project and section:** DX Operations, Backlog.
- **Assignee:** the configured assignee. **Owner line:** the developer named by the user.
- **Fields:** Client: Example Pest Co. Team: Dev. Task Type: Incident. Priority: High (proposed, because leads are lost but phone leads still work; please confirm).
- **Left empty on purpose:** Estimated time, because the developer sets it. Sprint and due date, because none were given.
- **Estimate request comment:** after the task is created, one comment tagging the developer, asking them to set Estimated time (text in asana-capabilities.md).

## Description (`html_notes` source)

```xml
<body>
<strong>OUTCOME</strong>
Quote form leads from the Northside and Lakeview location pages are going to an old inbox, so the office has not seen them since Tuesday, March 3, 2026. Both forms must send to the office inbox, and the missed leads must reach the client.

<strong>CHANGES</strong>
<ul>
<li><strong>Exact change or check, affected URLs and scope boundaries:</strong> update the <strong>notification settings</strong> (the form builder setting that decides which address receives each submission) on the quote forms at https://example.com/northside and https://example.com/lakeview to the office inbox. The other three location forms already send to the office inbox and are out of scope.</li>
<li><strong>Bug or incident:</strong> expected: each submission reaches the office inbox. Actual: Northside and Lakeview submissions go to the address used before the client changed email providers. First noticed Tuesday, March 3, 2026. Two of five location pages are affected. Quote form leads from those pages are lost; phone leads are not affected.</li>
<li><strong>Requested deadline:</strong> None requested.</li>
<li><strong>Estimated time:</strong> The executor confirms.</li>
<li><strong>Validation:</strong> self-check by the developer, then the account manager confirms with the client.</li>
<li><strong>Owner:</strong> the developer named by the user.</li>
<li><strong>Incident only:</strong> severity P2 High, because leads from two pages are lost but the site, phone calls and the other forms work. Incident owner and Account Management contact: the account manager. Technical responder: the developer. Next update: when both forms are changed.</li>
</ul>
<strong>REFERENCES</strong>
<ul>
<li><strong>Approved copy, design or evidence:</strong> the client's report, quoted below.</li>
<li><strong>Existing request or workstream:</strong> none.</li>
<li><strong>Gmail thread ID:</strong> 18e0a1b2c3d4e5f6</li>
</ul>
<blockquote>From the client office manager, Wednesday, March 11, 2026, subject "Missing quotes": "We haven't had a single web quote from Northside or Lakeview since last week."</blockquote>
<strong>DONE WHEN</strong>
<ul>
<li>A test submission on each of the five location pages arrives in the office inbox.</li>
<li>Leads sent to the old inbox since Tuesday, March 3, 2026 have been forwarded to the client, and the account manager has told the client.</li>
<li>The developer records the test submissions as evidence on this task.</li>
</ul>
</body>
```

## Why it works

- OUTCOME answers the first questions straight away: what is wrong, who is affected, and what done means.
- Every line sits under the template's own headings and labels. Nothing is added or reordered.
- The title and the bug line describe what anyone can observe, with no blame or guessed cause.
- The term a reader may not know, notification settings, is defined where it first appears.
- The evidence is quoted in the task, so nobody needs access to the user's email.
- DONE WHEN turns closing the task into a checklist instead of a judgment call.
