# Chapter 16: Outreach Strategy

## Overview

This chapter defines the strategic framework for engaging leads based on their intent, behavior, and position within the funnel.

## Why It Matters

Even with perfect scoring and automation, poor outreach strategy leads to:

* Low response rates
* Missed conversions
* Lead fatigue

A strong outreach strategy ensures:

* Right message
* Right timing
* Right channel

## Architecture / Concept

Outreach should be aligned with lead intent levels:

### Cold Leads (0–40)

* Objective: Educate and build awareness
* Approach: Value-driven content
* Channels: Email newsletters, blog content

### Warm Leads (41–80)

* Objective: Build trust and deepen engagement
* Approach: Case studies, insights, soft CTAs
* Channels: Email sequences, retargeting

### Hot Leads (81–100)

* Objective: Convert
* Approach: Direct offers, urgency, scheduling
* Channels: Email, SMS, direct sales contact

## Implementation

Define outreach strategies as intent-based mappings.

## Code Example

```typescript
function determineOutreachStrategy(score: number) {
  if (score > 80) return "conversion"
  if (score > 40) return "engagement"
  return "nurture"
}
```

## Key Takeaways

* Outreach must align with intent level
* Strategy defines tone, timing, and channel
* Mismatched outreach reduces conversion
