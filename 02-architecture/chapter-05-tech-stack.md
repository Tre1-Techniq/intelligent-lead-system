# Chapter 5: Tech Stack Selection

## Overview

This chapter outlines the recommended technology stack for building the Intelligent Lead System.

## Why It Matters

Choosing the wrong stack leads to:

* Scaling limitations
* Integration issues
* Development bottlenecks

The right stack accelerates development and supports automation.

## Architecture / Concept

The stack is divided into functional layers:

### Backend

* Node.js + TypeScript

### Database

* PostgreSQL (or Supabase)

### Automation / Events

* Webhooks / Event Bus (Kafka, RabbitMQ, or lightweight queue)

### AI / Agent Layer

* OpenAI API (for agent reasoning)

### Frontend (Optional)

* Next.js dashboard

## Implementation

Example environment configuration:

```bash
NODE_ENV=production
DATABASE_URL=postgresql://user:password@localhost:5432/leads
OPENAI_API_KEY=your_api_key
EVENT_BUS_URL=your_event_bus
```

## Code Example

```typescript
import OpenAI from "openai"

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})
```

## Key Takeaways

* Choose tools that support event-driven systems
* TypeScript ensures maintainability
* AI integration is a first-class component
