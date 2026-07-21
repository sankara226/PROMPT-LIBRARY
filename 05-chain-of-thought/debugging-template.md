# Root-Cause Debugging with CoT

> Uses chain-of-thought to walk through root-cause analysis before proposing a fix, instead of guessing at a patch.

## When to Use
- A bug reproduces but the cause isn't obvious from the stack trace alone
- You want to rule out the easy explanations before going deeper
- You need the reasoning documented, not just a diff, so others can review it

## Full CoT Prompt

CONTEXT:
I'm seeing this bug: `[symptom/error message]`. It happens when `[conditions/steps to reproduce]`. Relevant code/logs: `[paste]`.

TASK:
Diagnose the root cause before proposing any fix.

REASONING STEPS:
1. Restate the symptom precisely — what's expected vs. what actually happens.
2. List every plausible cause suggested by the symptom and code.
3. For each candidate cause, state what evidence would confirm or rule it out.
4. Check that evidence against what's given; discard causes that don't fit.
5. State the most likely root cause, and note if more information is needed to confirm it.

FORMAT:
Symptom: `[expected vs. actual]`
Candidate causes:
- `[cause]` — Evidence for/against: `[...]`
- `[cause]` — Evidence for/against: `[...]`

Root cause: `[most likely explanation]`
Confidence: `[1-10]`
Fix: `[proposed change]`
Still unknown: `[anything unconfirmed, or "none"]`

## Expected Output
A short list of candidate causes each weighed against actual evidence — not a single guess — narrowing to one root cause with a stated confidence level, only then followed by a fix.

## Example

**Input:**
```
CONTEXT: API returns 200 but the response body is empty for about 1 in 20 requests, only under load. No errors in the app logs.
TASK: Diagnose the root cause before proposing a fix.
```

**Output:**
```
Symptom: Expected a populated JSON body on every 200 response; actual is an empty body on ~5% of requests, only under load.

Candidate causes:
- Race condition writing the response before the DB query resolves — Evidence for: intermittent, load-correlated; Evidence against: would usually also raise an error, not fail silently
- Load balancer/proxy timeout truncating the body — Evidence for: matches "only under load" and "no app-level errors" (proxy wouldn't log to app logs); Evidence against: would expect this in proxy access logs, not confirmed yet
- Connection pool exhaustion causing a fallback empty response — Evidence for: load-correlated; Evidence against: would typically produce a 5xx, not a 200

Root cause: Most likely a proxy/load-balancer timeout or buffering issue truncating the response body under load, since it explains both the load-correlation and the absence of app-level errors.
Confidence: 6
Fix: Check proxy/load-balancer access logs and timeout settings for the affected window before changing app code.
Still unknown: Whether the proxy logs actually show truncated/timed-out responses in that window — needs confirming before writing a fix.
```

## Pro Tip
- If confidence comes back low, treat "Still unknown" as the next investigation task, not as license to guess — ask Claude to help design the log/metric check that would confirm it.
- Common pitfall: skipping step 3 (what evidence would confirm/rule out) leads straight to the first plausible-sounding cause, which often isn't the actual one.
- For flaky/intermittent bugs, explicitly ask Claude to weigh "silent failure" causes (timeouts, truncation, race conditions) over causes that would normally throw.
