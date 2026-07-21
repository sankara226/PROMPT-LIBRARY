# Email Classification

> Classifies incoming customer emails into predefined categories for routing and prioritization, instead of manual triage.

## CONTEXT
I'm building an email routing system for `[company/product name]`. Incoming emails need to reach the right team automatically, without a human reading every message first.

## TASK
Classify each email into exactly one category: `Support`, `Sales`, `Product Feedback`, or `Billing`. If an email could fit more than one category, pick the one matching its primary intent.

## EXAMPLES
```
Email: "I can't log into my account. Error says 'Invalid credentials'"
→ Category: Support

Email: "How much does the enterprise plan cost for 50 seats?"
→ Category: Sales

Email: "Would love a dark mode option in the dashboard"
→ Category: Product Feedback

Email: "I was charged twice for my subscription this month"
→ Category: Billing

Email: "Your product is great but the invoice PDF won't download"
→ Category: Billing
```
*(Last example disambiguates a mixed-intent email: praise + a billing-adjacent request → routed on the actionable part.)*

## FORMAT
Return only: `Category: [Support/Sales/Product Feedback/Billing]` — one line per email, no explanation unless asked.

## EXPECTED RESULT
```
Category: Support
```

## NOTES
- **Variations:** Add a `Confidence: [high/medium/low]` field to the FORMAT if you want to flag borderline cases for human review instead of auto-routing everything.
- **When to use:** Batch-classifying inbound support/sales inboxes, or any queue where category determines the next automated step (routing, tagging, SLA timer).
- **When not to use:** Free-form emails needing a nuanced human reply — classification alone won't produce the response, only the routing decision.
