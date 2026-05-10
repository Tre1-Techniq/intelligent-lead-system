# Chapter 9: Data Storage Schema

## Overview

This chapter defines how normalized lead data should be stored so that the Intelligent Lead System can support scoring, automation, analytics, and agent-based decision-making.

## Why It Matters

A weak schema creates reporting blind spots, fragile automations, and poor traceability. A strong schema allows the system to reconstruct lead history, evaluate behavior over time, and support future system expansion.

The schema must support:

* Lead identity
* Behavioral history
* Scoring state
* Outreach status
* Agent decisions
* Auditability

## Architecture / Concept

At minimum, the storage layer should include the following logical entities:

### 1. Leads

Stores the canonical profile for each lead.

### 2. Lead Events

Stores the historical stream of normalized activity.

### 3. Lead Scores

Stores current and historical scoring outputs.

### 4. Outreach Actions

Stores triggered communication and delivery history.

### 5. Agent Decisions

Stores classifications, recommendations, and reasoning artifacts.

This structure separates profile state from behavioral history.

## Implementation

A relational database such as PostgreSQL is a strong fit because it supports:

* Structured relationships
* Queryable event history
* Transaction safety
* Reporting and analytics
* Future extensibility

## Code Example

```sql
CREATE TABLE leads (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE,
  first_name TEXT,
  last_name TEXT,
  company TEXT,
  phone TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE lead_events (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  event_type TEXT NOT NULL,
  source_name TEXT NOT NULL,
  source_type TEXT NOT NULL,
  occurred_at TIMESTAMP NOT NULL,
  payload JSONB NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE lead_scores (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  score INTEGER NOT NULL,
  model_version TEXT NOT NULL,
  score_reason TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE outreach_actions (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  action_type TEXT NOT NULL,
  status TEXT NOT NULL,
  channel TEXT NOT NULL,
  metadata JSONB,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE agent_decisions (
  id UUID PRIMARY KEY,
  lead_id UUID REFERENCES leads(id),
  agent_name TEXT NOT NULL,
  decision_type TEXT NOT NULL,
  decision_value TEXT NOT NULL,
  rationale TEXT,
  metadata JSONB,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

## Diagram (Optional)

![Data Storage Schema](../assets/diagrams/data-storage-schema.png)

## Key Takeaways

* Separate lead profiles from event history
* Use structured tables plus flexible JSON fields where needed
* Schema design must support scoring, outreach, analytics, and agents
