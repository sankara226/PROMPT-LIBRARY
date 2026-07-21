# Sentiment + Topic Extraction

> Extracts sentiment and the specific topic driving it from a customer review, instead of a flat positive/negative score.

## CONTEXT
I'm analyzing product reviews for `[product name]` to spot what's actually driving satisfaction or complaints, not just an overall star rating.

## TASK
For each review, extract the overall sentiment (`Positive`, `Negative`, or `Mixed`) and the specific topic(s) the sentiment is about (e.g. shipping, price, quality, customer service, ease of use).

## EXAMPLES
```
Review: "Arrived two days late but the build quality is fantastic, worth the wait."
→ Sentiment: Mixed
→ Topics: [Shipping (negative), Quality (positive)]

Review: "Way overpriced for what you get. Returned it."
→ Sentiment: Negative
→ Topics: [Price (negative)]

Review: "Support team walked me through setup in 10 minutes, couldn't be easier."
→ Sentiment: Positive
→ Topics: [Customer Service (positive), Ease of Use (positive)]

Review: "It's fine. Does what it says."
→ Sentiment: Positive
→ Topics: [Quality (neutral-positive)]
```
*(Last example shows the low-signal case — mild sentiment still needs a call, not a "can't tell".)*

## FORMAT
```
Sentiment: [Positive/Negative/Mixed]
Topics: [Topic (sentiment), Topic (sentiment), ...]
```

## EXPECTED RESULT
```
Sentiment: Mixed
Topics: [Shipping (negative), Quality (positive)]
```

## NOTES
- **Variations:** Add a `Quote:` field pulling the exact phrase that justifies each topic tag, useful when you need to audit the classification later.
- **When to use:** Aggregating themes across dozens/hundreds of reviews to find what to fix next, not just how happy people are.
- **When not to use:** Single-sentence reviews with no concrete detail ("Great!", "Terrible.") — there's no topic to extract, only sentiment.
