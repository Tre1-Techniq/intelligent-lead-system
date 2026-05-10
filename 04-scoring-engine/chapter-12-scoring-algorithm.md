# Chapter 12: Scoring Algorithm Implementation

## Overview

This chapter defines how scoring rules and behavioral signals are combined into a working algorithm that produces a lead score.

## Why It Matters

The scoring algorithm is the engine that transforms raw data into actionable intelligence.

A weak implementation results in:

* Misclassified leads
* Poor automation decisions
* Lost revenue opportunities

## Architecture / Concept

The scoring algorithm should:

* Aggregate all relevant events
* Apply weighted rules
* Factor in recency
* Normalize the final score

## Implementation

Basic scoring flow:

1. Retrieve lead events
2. Apply scoring rules
3. Adjust for recency
4. Cap or normalize score

## Code Example

```typescript
function calculateLeadScore(events: { eventType: string; occurredAt: string }[]) {
  let score = 0
  const now = Date.now()

  for (const event of events) {
    const rule = scoringRules.find(r => r.eventType === event.eventType)
    if (!rule) continue

    const eventTime = new Date(event.occurredAt).getTime()
    const ageInDays = (now - eventTime) / (1000 * 60 * 60 * 24)

    // Apply time decay (recent events matter more)
    const decayFactor = Math.max(0.5, 1 - ageInDays * 0.05)

    score += rule.weight * decayFactor
  }

  // Normalize score
  return Math.min(100, Math.max(0, Math.round(score)))
}
```

## Advanced Considerations

* Time decay functions
* Frequency weighting
* Session-based scoring
* ML-based scoring (future enhancement)

## Key Takeaways

* Scoring combines rules + behavior + time
* Recency is critical for intent accuracy
* Scores must be normalized for consistency
