# Chapter 17: Email/SMS Sequencing

## Overview

This chapter defines how outreach messages are structured into sequences that guide leads toward conversion.

## Why It Matters

Single messages rarely convert. Sequences:

* Build familiarity
* Reinforce value
* Increase response probability

Without sequencing:

* Engagement is inconsistent
* Timing is ineffective
* Opportunities are lost

## Architecture / Concept

Sequences are **time-based or event-based message flows**.

### Sequence Types

* Nurture sequences (educational)
* Engagement sequences (relationship building)
* Conversion sequences (action-driven)

### Key Elements

* Message timing (delays)
* Channel selection (email, SMS)
* Conditional branching
* Exit conditions

## Implementation

Sequences should be defined as structured configurations.

## Code Example

```typescript
type SequenceStep = {
  delayInHours: number
  action: string
}

type Sequence = {
  name: string
  steps: SequenceStep[]
}

const nurtureSequence: Sequence = {
  name: "nurture_sequence",
  steps: [
    { delayInHours: 0, action: "send_welcome_email" },
    { delayInHours: 24, action: "send_educational_email" },
    { delayInHours: 72, action: "send_case_study" },
  ],
}
```

## Key Takeaways

* Sequences guide leads through a journey
* Timing and consistency increase engagement
* Structured sequences enable automation
