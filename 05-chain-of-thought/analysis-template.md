# Comparative Analysis with CoT

> Uses chain-of-thought to analyze and compare multiple options systematically before recommending one.

## When to Use
- Choosing between tools, frameworks, or approaches
- Evaluating alternatives with real trade-offs
- Making a data-driven recommendation you'll have to defend later

## Full CoT Prompt

CONTEXT:
I need to make a decision between `[X options]`. This decision impacts `[what it impacts]`.

TASK:
Analyze all options systematically and recommend one.

REASONING STEPS:
1. For each option, identify: strengths, weaknesses, risks, costs.
2. Weight these factors by importance — which matter most for my goals?
3. Explicitly compare any close contenders.
4. Acknowledge what could go wrong with the recommendation.
5. Rate confidence (1-10) and explain any uncertainty.

FORMAT:
For each option:
- Name: `[X]`
- Strengths: [bullets]
- Weaknesses: [bullets]
- Risks: [bullets]
- Cost/Effort: [estimate]

Recommendation: `[X]`, because `[reasoning]`
Confidence: `[1-10]`
Alternative if wrong: `[backup plan]`

## Expected Output
One structured block per option (Strengths/Weaknesses/Risks/Cost), followed by a single `Recommendation`, a `Confidence` score, and a named fallback — not just prose comparing the options in passing.

## Example

**Input:**
```
CONTEXT: I'm transitioning to data roles and need to choose a Python data library for portfolio projects.
TASK: Compare Pandas, Polars, and DuckDB. Recommend which to learn first.
```

**Output:**
```
Name: Pandas
Strengths: Largest ecosystem, most tutorials/Stack Overflow answers, expected by most employers
Weaknesses: Slower on large data, verbose for complex chains
Risks: Learning habits that don't transfer well to faster tools later
Cost/Effort: Low — most beginner material assumes it

Name: Polars
Strengths: Much faster, modern API, growing adoption
Weaknesses: Smaller community, fewer learning resources
Risks: Portfolio reviewers may not recognize it as readily as Pandas
Cost/Effort: Medium — good docs but less hand-holding

Name: DuckDB
Strengths: SQL-native, excellent for analytics on local files
Weaknesses: Not a general dataframe library, narrower use case
Risks: Doesn't cover data-cleaning/manipulation tasks Pandas/Polars do
Cost/Effort: Low if you already know SQL

Recommendation: Pandas, because it's still the default expectation in job postings and portfolio reviews, and switching to Polars later is easy once the concepts are learned.
Confidence: 8
Alternative if wrong: If speed/modernity is emphasized in target job postings, lead with Polars and mention Pandas fluency as a secondary skill.
```

## Pro Tip
- Add a "Confidence + Fallback" section — it forces Claude to acknowledge uncertainty instead of presenting one option as risk-free.
- If two options are close, explicitly ask Claude to argue both sides before committing to a recommendation.
- Common pitfall: skipping the weighting step (2) lets Claude default to whichever option has the longest strengths list, even if those strengths don't matter for your actual goal.
