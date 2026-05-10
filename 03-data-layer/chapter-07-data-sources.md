# Chapter 7: Data Sources

## Overview

This chapter defines the data sources that feed the Intelligent Lead System. These sources provide the raw signals used to identify, score, and engage leads.

## Why It Matters

The quality of the system depends on the quality of the incoming data. If the sources are incomplete, inconsistent, or delayed, the downstream scoring and automation logic becomes unreliable.

A strong data-source strategy ensures:

* Broader visibility into lead behavior
* More accurate intent detection
* Better personalization
* More reliable automation triggers

## Architecture / Concept

The Intelligent Lead System should ingest lead data from multiple categories of sources:

### 1. Direct Input Sources

These are sources where users intentionally submit their information.

Examples:

* Website contact forms
* Landing page opt-in forms
* Demo request forms
* Newsletter signups
* Chatbot lead capture forms

### 2. Behavioral Sources

These capture how leads interact with digital assets over time.

Examples:

* Email opens
* Email link clicks
* Pricing-page visits
* Time on site
* Resource downloads
* Webinar registrations
* Repeated return visits

### 3. System and Integration Sources

These originate from connected platforms and external systems.

Examples:

* CRM records
* Enrichment APIs
* Ad platform lead forms
* Calendar booking tools
* Customer support systems
* Webhook-based partner systems

### 4. Agent-Generated Sources

These are derived or inferred by internal automation and agentic processes.

Examples:

* AI-generated lead summaries
* Intent classifications
* Segmentation labels
* Outreach recommendations
* Risk flags
* Qualification status

## Implementation

Each source should be classified using a common ingestion model so the system can process all lead signals in a consistent way.

## Code Example

```typescript
type DataSourceType =
  | "form"
  | "behavior"
  | "crm"
  | "api"
  | "agent"
  | "webhook"

interface LeadSignal {
  sourceType: DataSourceType
  sourceName: string
  eventType: string
  timestamp: string
  leadId?: string
  payload: Record<string, unknown>
}
```

## Diagram (Optional)

![Data Sources](../assets/diagrams/data-sources.png)

## Key Takeaways

* Data sources should include direct, behavioral, integrated, and agent-generated signals
* Source diversity improves scoring quality
* All incoming data should be normalized into a unified event model
