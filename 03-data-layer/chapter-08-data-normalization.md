# Chapter 8: Data Normalization

## Overview

This chapter explains how raw lead data is transformed into a consistent format that can be reliably stored, scored, and used by automation.

## Why It Matters

Raw data from multiple systems is rarely clean or consistent. Different tools use different field names, formats, timestamp styles, and identifiers.

Without normalization:

* Duplicate records increase
* Lead histories fragment
* Scoring becomes inaccurate
* Automation triggers misfire

Normalization ensures that all systems operate on a shared data model.

## Architecture / Concept

Normalization is the process of converting incoming records into a canonical structure.

Typical normalization tasks include:

* Standardizing field names
* Formatting timestamps
* Lowercasing emails
* Removing whitespace and invalid characters
* Mapping source-specific labels to internal enums
* Resolving missing or partial values
* Matching records to existing leads

### Example Problem

One platform may send:

```json
{
  "EmailAddress": "JohnDoe@Example.com ",
  "event_name": "form_submission"
}
```

Another may send:

```json
{
  "email": "johndoe@example.com",
  "eventType": "lead_created"
}
```

Both may refer to the same lead, but unless normalized, they will be treated as different entities.

## Implementation

The normalization layer should run immediately after ingestion and before persistence or scoring.

A recommended flow:

1. Receive raw event
2. Validate required fields
3. Transform into canonical structure
4. Resolve lead identity
5. Store normalized event
6. Emit downstream event for processing

## Code Example

```typescript
interface NormalizedLeadEvent {
  leadId?: string
  email?: string
  eventType: string
  sourceName: string
  sourceType: "form" | "behavior" | "crm" | "api" | "agent" | "webhook"
  occurredAt: string
  attributes: Record<string, unknown>
}

function normalizeEmail(email?: string): string | undefined {
  if (!email) return undefined
  return email.trim().toLowerCase()
}

function normalizeLeadEvent(raw: Record<string, unknown>): NormalizedLeadEvent {
  const emailValue =
    typeof raw.email === "string"
      ? raw.email
      : typeof raw.EmailAddress === "string"
        ? raw.EmailAddress
        : undefined

  const eventValue =
    typeof raw.eventType === "string"
      ? raw.eventType
      : typeof raw.event_name === "string"
        ? raw.event_name
        : "unknown_event"

  return {
    email: normalizeEmail(emailValue),
    eventType: eventValue,
    sourceName: typeof raw.sourceName === "string" ? raw.sourceName : "unknown_source",
    sourceType: "webhook",
    occurredAt: new Date().toISOString(),
    attributes: raw,
  }
}
```

## Diagram (Optional)

![Data Normalization](../assets/diagrams/data-normalization.png)

## Key Takeaways

* Normalization converts messy data into a canonical format
* Consistent identity resolution is critical
* Normalization must happen before scoring and automation
