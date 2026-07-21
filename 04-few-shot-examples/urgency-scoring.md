# Urgency Scoring

> Scores incoming tasks or issues by priority, instead of relying on the reporter's own (often inflated) urgency label.

## CONTEXT
I have a stream of incoming `[bug reports/support tickets/task requests]` and need to triage them by actual urgency, since reporters often mark everything "urgent."

## TASK
Score each item's urgency as `P0` (drop everything), `P1` (fix today), `P2` (fix this week), or `P3` (backlog), based on impact and scope described in the text — not on words like "urgent" or "ASAP" alone.

## EXAMPLES
```
Item: "URGENT!! Button color looks slightly off on my profile page."
→ Urgency: P3
→ Reason: Cosmetic, single-user, no functional impact despite the "URGENT" framing.

Item: "Checkout is throwing a 500 error for all users, no orders going through since 10am."
→ Urgency: P0
→ Reason: Revenue-blocking, affects all users, actively ongoing.

Item: "Export to CSV includes an extra blank column. Annoying but I can delete it manually."
→ Urgency: P2
→ Reason: Real bug, workaround exists, no urgency to fix same-day.

Item: "Login works but takes 8-10 seconds, several users mentioned it in the last week."
→ Urgency: P1
→ Reason: Degraded core functionality affecting multiple users, no hard outage yet.
```

## FORMAT
```
Urgency: [P0/P1/P2/P3]
Reason: [one sentence tying the score to impact/scope, not to the reporter's tone]
```

## EXPECTED RESULT
```
Urgency: P3
Reason: Cosmetic, single-user, no functional impact despite the "URGENT" framing.
```

## NOTES
- **Variations:** Add an `Affected users: [estimate]` field if you have usage data to plug in, to make the scoring less purely text-based.
- **When to use:** Triaging a backlog or inbox where volume makes manual prioritization slow, and where reporter-stated urgency is known to be unreliable.
- **When not to use:** Safety-, security-, or compliance-critical reports — those need a human on the loop, not an automated P0/P3 call.
