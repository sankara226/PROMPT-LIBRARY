# 05 · Chain-of-Thought Reasoning

Templates that make Claude show its reasoning step-by-step before answering, instead of jumping straight to a conclusion. Each follows **CONTEXT → TASK → REASONING STEPS → FORMAT**, adding an explicit `REASONING STEPS` section on top of the base library formula so the model works through the problem in a fixed order you control.

| Template | What it does |
|---|---|
| [Comparative Analysis](analysis-template.md) | Compares multiple options systematically and recommends one |
| [Debugging](debugging-template.md) | Walks through root-cause analysis before proposing a fix |
| [Decision-Making](decision-making-template.md) | Works through a go/no-go decision with explicit trade-offs |
| [Technical Evaluation](technical-evaluation-template.md) | Assesses a tool/library/architecture against your requirements |
| [Data Interpretation](data-interpretation-template.md) | Reasons from raw metrics to a supported conclusion |

## Why chain-of-thought

Forcing explicit reasoning steps catches errors a jump-to-conclusion answer would hide — it surfaces the "why" behind a recommendation, makes weak reasoning visible before you act on it, and gives you a natural point to push back ("re-check step 3") instead of re-prompting from scratch.
