# Data Interpretation with CoT

> Uses chain-of-thought to reason from raw metrics to a supported conclusion, instead of pattern-matching a headline number to a story.

## When to Use
- A metric moved and you need to know why before acting on it
- You have several numbers that could tell conflicting stories
- You want the conclusion traceable back to specific data points, not a vibe

## Full CoT Prompt

CONTEXT:
Here's the data: `[paste numbers/table/summary]`. This covers `[time period/segment]`. I want to know `[the question — e.g. why did signups drop, is this trend real]`.

TASK:
Interpret the data and answer the question, showing the reasoning that gets you there.

REASONING STEPS:
1. State what the raw numbers show, with no interpretation yet.
2. List possible explanations consistent with those numbers.
3. For each explanation, note what additional data would confirm or rule it out, and check it against what's given.
4. Flag any explanation that the data can't actually distinguish from the others.
5. State the best-supported conclusion and its confidence, separate from the unconfirmed alternatives.

FORMAT:
Observed: `[the numbers, stated plainly]`
Possible explanations:
- `[explanation]` — Supported/Ruled out/Unconfirmed by given data
- `[explanation]` — Supported/Ruled out/Unconfirmed by given data

Conclusion: `[best-supported explanation]`
Confidence: `[1-10]`
Would need to confirm: `[what data would raise confidence]`

## Expected Output
A conclusion that's explicitly traceable to which explanations the data ruled in or out — including naming the ones it couldn't distinguish — rather than a single confident story that ignores equally-plausible alternatives.

## Example

**Input:**
```
CONTEXT: Weekly signups dropped from 1,200 to 850 (-29%) the week after a pricing page redesign shipped. No other changes that week. Traffic to the pricing page was flat week-over-week.
TASK: Interpret the data and answer: is the redesign responsible for the drop?
```

**Output:**
```
Observed: Signups fell 29% (1,200 → 850) the week the pricing page redesign shipped; pricing page traffic was flat over the same period.

Possible explanations:
- Redesign hurt conversion on the pricing page — Supported by given data: traffic held flat while signups fell, pointing at the page itself rather than upstream traffic.
- Seasonal/external drop in demand — Unconfirmed by given data: no traffic-source or seasonal baseline was provided to check this against.
- Tracking/instrumentation broke after the redesign shipped — Unconfirmed by given data: can't rule out without checking whether the signup count itself is measured correctly post-redesign.

Conclusion: The redesign is the most likely cause, since flat traffic with falling signups isolates the problem to the page's conversion, not to demand — but this stops short of certainty.
Confidence: 6
Would need to confirm: Check that the signup tracking/event still fires correctly post-redesign, and compare against the same week in prior periods to rule out seasonality.
```

## Pro Tip
- Always ask Claude to separate "ruled out," "supported," and "unconfirmed" — collapsing them into one bucket hides the difference between a real finding and a lucky guess.
- Common pitfall: feeding in only the headline number (the -29%) without a comparison series (traffic, prior periods) gives Claude nothing to reason against, so it has to speculate rather than infer.
- For recurring metrics reviews, ask for the same REASONING STEPS every time — consistency lets you compare this week's "Confidence" against last week's, not just the raw number.
