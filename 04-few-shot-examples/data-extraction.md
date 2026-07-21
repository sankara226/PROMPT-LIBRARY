# Structured Data Extraction

> Pulls structured fields out of unstructured text (emails, notes, listings), instead of manual copy-paste into a spreadsheet.

## CONTEXT
I have unstructured text — `[e.g. job postings, meeting notes, order confirmations]` — that contains the same handful of fields every time, just phrased differently, and I need it in a consistent structured shape.

## TASK
Extract these fields from the text: `[e.g. company, role, salary_range, location, remote_policy]`. If a field isn't mentioned, return `null` for it — don't guess or omit the key.

## EXAMPLES
```
Text: "Senior Backend Engineer at Acme Corp, NYC. $140k-$180k. Hybrid, 3 days in office."
→ {"company": "Acme Corp", "role": "Senior Backend Engineer", "salary_range": "$140k-$180k", "location": "NYC", "remote_policy": "Hybrid (3 days in office)"}

Text: "We're hiring a Product Designer, fully remote, US timezones only. Comp DOE."
→ {"company": null, "role": "Product Designer", "salary_range": null, "location": null, "remote_policy": "Remote (US timezones)"}

Text: "Data Analyst role at Northwind. On-site in Austin, TX."
→ {"company": "Northwind", "role": "Data Analyst", "salary_range": null, "location": "Austin, TX", "remote_policy": "On-site"}
```
*(Second example shows the null-not-guessed rule: company name and salary genuinely aren't in the text.)*

## FORMAT
One JSON object per input, valid JSON only — no surrounding prose, no trailing commentary.

## EXPECTED RESULT
```json
{"company": "Acme Corp", "role": "Senior Backend Engineer", "salary_range": "$140k-$180k", "location": "NYC", "remote_policy": "Hybrid (3 days in office)"}
```

## NOTES
- **Variations:** For a batch of inputs, ask for a JSON array of objects instead of one object at a time — keeps output parseable in one pass.
- **When to use:** Feeding a downstream script or database from free-text sources with a stable, known field set.
- **When not to use:** Text where the fields themselves vary per item (no fixed schema) — that's closer to open-ended summarization than extraction.
