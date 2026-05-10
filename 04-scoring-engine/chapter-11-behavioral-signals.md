# Chapter 11: Behavioral Signals

## Overview

This chapter defines the behavioral signals that feed into the scoring engine and represent lead intent.

## Why It Matters

Behavioral signals are the **strongest indicator of intent**. Unlike static data (job title, company size), behavior reflects real-time interest.

Without behavioral tracking:

* Scoring becomes guesswork
* Personalization weakens
* Timing is lost

## Architecture / Concept

Behavioral signals are categorized into tiers:

### High-Intent Signals

* Visiting pricing page
* Requesting demo
* Booking a call
* Repeated visits in short time

### Mid-Intent Signals

* Clicking email links
* Downloading resources
* Watching videos
* Webinar registration

### Low-Intent Signals

* Opening emails
* Visiting blog posts
* Social media engagement

### Negative Signals

* Unsubscribing
* Bouncing emails
* Long inactivity

## Implementation

Each behavioral signal should map to:

* Event type
* Timestamp
* Associated lead

## Code Example

```typescript
type BehavioralEvent = {
  leadId: string
  eventType: string
  occurredAt: string
}

function isHighIntent(eventType: string): boolean {
  return [
    "pricing_page_visit",
    "demo_request",
    "call_booking"
  ].includes(eventType)
}
```

## Key Takeaways

* Behavior is more valuable than static data
* Signals should be categorized by intent level
* Timing and frequency amplify signal strength
