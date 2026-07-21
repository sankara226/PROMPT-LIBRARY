# Prompt Library

A small, curated collection of reusable prompts for Claude, built to save time on recurring tasks — learning plans, data cleaning, career-transition writing — instead of re-explaining context from scratch every time.

Each prompt follows the same formula: **CONTEXT → TASK → FORMAT**.

- **CONTEXT** tells Claude who you are and why you're asking, so the depth and tone are calibrated instead of generic.
- **TASK** states exactly what to produce — an action, not a topic.
- **FORMAT** specifies how the answer should be delivered, so the output is usable immediately (pasted into a table, run as a script, copied into an email) instead of needing to be reformatted by hand.

See [TEMPLATE.md](TEMPLATE.md) to write your own prompt using this structure.

## Table of Contents

| Category | Prompt | What it does |
|---|---|---|
| [01 · Learning & Planning](01-learning-planning/) | [Python Learning Plan](01-learning-planning/python-learning-plan.md) | 8-step, time-boxed roadmap for a career-transition learner |
| | [Skill Gap Assessment](01-learning-planning/skill-assessment.md) | Ranks skill gaps against a target role, not just a wishlist |
| [02 · Data Analysis](02-data-analysis/) | [CSV Cleaning](02-data-analysis/csv-cleaning.md) | Generates a runnable pandas cleaning script for known data issues |
| | [SQL Query Builder](02-data-analysis/sql-query-builder.md) | Turns a plain-English question into a query against your real schema |
| [03 · Career Transition](03-career-transition/) | [Portfolio Planning](03-career-transition/portfolio-planning.md) | Sequences 3 scoped portfolio projects toward a target role |
| | [Cover Letter](03-career-transition/cover-letter.md) | Job-specific cover letter tied to real experience, not filler |
| [04 · Few-Shot Examples](04-few-shot-examples/) | [Email Classification](04-few-shot-examples/email-classification.md) | Classifies customer emails into routing categories |
| | [Sentiment + Topic Extraction](04-few-shot-examples/sentiment-extraction.md) | Extracts sentiment and the topic driving it from a review |
| | [Structured Data Extraction](04-few-shot-examples/data-extraction.md) | Pulls structured JSON fields out of unstructured text |
| | [Urgency Scoring](04-few-shot-examples/urgency-scoring.md) | Scores tasks/issues by real priority, not reporter tone |
| | [Product Category Tagging](04-few-shot-examples/category-tagging.md) | Tags e-commerce listings by category and sub-category |
| [05 · Chain-of-Thought](05-chain-of-thought/) | [Comparative Analysis](05-chain-of-thought/analysis-template.md) | Compares multiple options systematically and recommends one |
| | [Debugging](05-chain-of-thought/debugging-template.md) | Walks through root-cause analysis before proposing a fix |
| | [Decision-Making](05-chain-of-thought/decision-making-template.md) | Works through a go/no-go decision with explicit trade-offs |
| | [Technical Evaluation](05-chain-of-thought/technical-evaluation-template.md) | Assesses a tool/library/architecture against your requirements |
| | [Data Interpretation](05-chain-of-thought/data-interpretation-template.md) | Reasons from raw metrics to a supported conclusion |

Few-shot prompts ensure consistent, reliable outputs for automation tasks.

### 05-Chain-of-Thought Reasoning
Templates for step-by-step analysis and decision-making.
[05-chain-of-thought/](05-chain-of-thought/)

## How to use a prompt

1. Open the relevant `.md` file.
2. Copy the `CONTEXT`, `TASK`, and `FORMAT` sections into your Claude conversation, filling in the bracketed placeholders with your own details.
3. Check the `EXPECTED RESULT` section to sanity-check the shape of what you get back.
4. Check `NOTES` for variations if your exact situation isn't covered.

## Adding a new prompt

1. Copy [TEMPLATE.md](TEMPLATE.md) into the right category folder (or a new one, added to the table above).
2. Fill in all five sections — CONTEXT, TASK, FORMAT, EXPECTED RESULT, NOTES.
3. Test it against Claude before committing, so every prompt in this library is verified, not just plausible.

## Structure

```
prompt-library/
├── README.md
├── TEMPLATE.md
├── 01-learning-planning/
│   ├── python-learning-plan.md
│   └── skill-assessment.md
├── 02-data-analysis/
│   ├── csv-cleaning.md
│   └── sql-query-builder.md
├── 03-career-transition/
│   ├── portfolio-planning.md
│   └── cover-letter.md
├── 04-few-shot-examples/
│   ├── email-classification.md
│   ├── sentiment-extraction.md
│   ├── data-extraction.md
│   ├── urgency-scoring.md
│   └── category-tagging.md
└── 05-chain-of-thought/
    ├── README.md
    ├── analysis-template.md
    ├── debugging-template.md
    ├── decision-making-template.md
    ├── technical-evaluation-template.md
    └── data-interpretation-template.md
```
