# Technical Evaluation with CoT

> Uses chain-of-thought to assess a tool, library, or architecture against your actual requirements, instead of a generic "is it good" opinion.

## When to Use
- Vetting a library/framework/service before adopting it
- Reviewing a proposed architecture against your constraints
- You need the evaluation tied to *your* requirements, not the tool's marketing claims

## Full CoT Prompt

CONTEXT:
I'm evaluating `[tool/library/architecture]` for `[the use case]`. My hard requirements are: `[list — e.g. must support X, budget under Y, team already knows Z]`.

TASK:
Evaluate whether this fits, requirement by requirement, before giving an overall verdict.

REASONING STEPS:
1. List each hard requirement separately.
2. For each, state whether the option satisfies it, partially satisfies it, or fails it — with the specific evidence (docs, known behavior, benchmarks).
3. Note any requirement where the answer is genuinely uncertain from available information.
4. Weigh failures by how hard-blocking they actually are (dealbreaker vs. workaround-able).
5. Give an overall verdict with the single strongest reason for or against.

FORMAT:
Requirement: `[X]` → Status: `[Met/Partial/Failed]` — Evidence: `[...]`
(repeat per requirement)

Verdict: `[Adopt/Reject/Adopt with caveats]`
Strongest reason: `[the one fact that matters most]`
Uncertain: `[anything not confirmable from given info]`

## Expected Output
A per-requirement verdict grounded in stated evidence, not a single paragraph of general impressions — ending in one clear adopt/reject call plus the single fact that drove it.

## Example

**Input:**
```
CONTEXT: Evaluating Redis for session storage in a web app. Hard requirements: sub-10ms read latency, survives a single-node restart without data loss, team has no prior ops experience with it.
TASK: Evaluate whether this fits, requirement by requirement, before giving an overall verdict.
```

**Output:**
```
Requirement: Sub-10ms read latency → Status: Met — Evidence: Redis reads are typically sub-millisecond in-memory; well within 10ms even with network overhead.
Requirement: Survives single-node restart without data loss → Status: Partial — Evidence: Requires AOF or RDB persistence configured explicitly; default config is in-memory only and loses data on restart.
Requirement: No prior ops experience needed → Status: Partial — Evidence: Basic usage is simple, but persistence tuning and failover require some Redis-specific ops knowledge the team doesn't have yet.

Verdict: Adopt with caveats
Strongest reason: The latency requirement is trivially met, and the persistence gap is a configuration fix, not a fundamental limitation — but it must be configured before launch, not assumed.
Uncertain: Actual ops ramp-up time for the team isn't estimable from the facts given.
```

## Pro Tip
- Anchor every "Status" to a requirement you actually stated up front — a template that evaluates unstated criteria ("it's popular", "great docs") isn't doing the job.
- Common pitfall: treating "Partial" the same as "Failed" — ask Claude to explicitly separate dealbreakers from fixable gaps in the verdict.
- For architecture reviews, list requirements as constraints (latency, cost, team skill) rather than features — features without a requirement behind them don't belong in the reasoning steps.
