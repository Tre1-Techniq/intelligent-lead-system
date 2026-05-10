# Chapter 6: Data Flow Design

## Overview

This chapter defines how data moves through the Intelligent Lead System from ingestion to action.

## Why It Matters

Poor data flow design leads to:

* Data loss
* Delayed automation
* Incorrect lead scoring

A clean data pipeline ensures real-time responsiveness and accuracy.

## Architecture / Concept

The data flow follows this sequence:

1. Lead enters system (form, API, webhook)
2. Data is normalized
3. Stored in database
4. Scoring engine processes lead
5. Event is emitted
6. Automation engine triggers workflow
7. Outreach is executed

## Implementation

We structure data as events:

```typescript
const leadCapturedEvent = {
  type: "LEAD_CAPTURED",
  payload: {
    email: "user@example.com",
    source: "landing_page",
  },
}
```

## Code Example

```typescript
function handleLeadCapture(lead) {
  const normalized = normalizeLead(lead)

  saveToDatabase(normalized)

  emitEvent({
    type: "LEAD_READY_FOR_SCORING",
    payload: normalized,
  })
}
```

## Diagram (Optional)

![Data Flow](../assets/diagrams/data-flow.png)

## Key Takeaways

* Data flows through events, not direct calls
* Each step transforms the data
* Real-time processing is critical
