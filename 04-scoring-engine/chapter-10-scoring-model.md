# Chapter 10: Scoring Model Design

## Overview

This chapter defines the structure and philosophy behind the lead scoring model used to evaluate intent and prioritize outreach.

## Why It Matters

Without a scoring model:

* All leads are treated equally
* High-intent opportunities are missed
* Sales and automation lack direction

A strong scoring model allows the system to:

* Identify buying signals
* Prioritize leads dynamically
* Trigger the correct automation path

## Architecture / Concept

The scoring model is based on **weighted signals**.

Each lead accumulates points based on:

* Behavioral actions
* Engagement frequency
* Source quality
* Recency

### Score Categories

* **Cold (0–40)** → Nurture
* **Warm (41–80)** → Engage
* **Hot (81–100)** → Convert

### Signal Types

* Positive signals → increase score
* Negative signals → decrease score

## Implementation

Define a scoring configuration that can be adjusted without changing core logic.

## Code Example

```typescript
type ScoreRule = {
  eventType: string
  weight: number
}

const scoringRules: ScoreRule[] = [
  { eventType: "email_open", weight: 5 },
  { eventType: "link_click", weight: 15 },
  { eventType: "pricing_page_visit", weight: 40 },
  { eventType: "demo_request", weight: 50 },
  { eventType: "unsubscribe", weight: -30 },
]
```

## Key Takeaways

* Scoring is driven by weighted behavioral signals
* Categories determine automation paths
* Rules should be configurable and extensible
