# Go/No-Go Decision-Making with CoT

> Uses chain-of-thought to work through a binary decision with explicit trade-offs, instead of a gut-call yes/no.

## When to Use
- A single go/no-go call: ship it, take the offer, sign the contract, adopt the tool
- The decision is hard to reverse once made
- You want the trade-offs on record, not just the final answer

## Full CoT Prompt

CONTEXT:
I need to decide whether to `[the decision]`. Key facts: `[constraints, deadline, stakeholders, budget]`. What I'm optimizing for: `[goal]`.

TASK:
Reason through whether to go ahead, and give a clear go/no-go call.

REASONING STEPS:
1. State the case *for* going ahead, using only the given facts.
2. State the case *against*, using only the given facts.
3. Identify what would have to be true for "no-go" to be the wrong call, and vice versa.
4. Check which of those conditions actually hold given the facts provided.
5. Make the call, and state what would change your mind.

FORMAT:
Case for: [bullets]
Case against: [bullets]
Deciding factor: `[the fact that tips the balance]`

Decision: `[Go/No-Go]`
Confidence: `[1-10]`
Would change my mind if: `[condition]`

## Expected Output
Both sides argued from the actual given facts (not generic pros/cons), a single named deciding factor, and one explicit Go/No-Go call with a stated condition that would flip it — not a hedge that avoids committing.

## Example

**Input:**
```
CONTEXT: I need to decide whether to accept a job offer that pays 15% less than my current role but is fully remote and in the industry I want to transition into. I have 3 months of runway saved.
TASK: Reason through whether to accept, and give a clear go/no-go call.
```

**Output:**
```
Case for:
- Gets you into the target industry, which is the stated career goal
- Fully remote removes a constraint you didn't ask about but likely value
- 3 months runway means the pay cut is survivable short-term

Case against:
- 15% pay cut is permanent unless renegotiated, not just a one-time hit
- No information given on growth trajectory or team stability at the new role

Deciding factor: The stated goal is industry transition, and this offer is the only path given toward that goal — the pay cut is the direct cost of that transition, not an unrelated downside.

Decision: Go
Confidence: 7
Would change my mind if: There's a second offer in the same target industry at comparable or better pay — worth confirming none exists before finalizing.
```

## Pro Tip
- Always ask for "Would change my mind if" — it turns a one-off decision into a check you can re-run if new information shows up.
- Common pitfall: leaving out real constraints (runway, deadline, other offers) makes the reasoning generic — feed in the actual numbers, not vague descriptions.
- For reversible decisions, lower the bar for "Go" — this template is best reserved for calls that are costly to undo.
