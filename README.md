# Technical Portfolio — Distributed Systems & Architecture

## Executive Summary

This repository documents selected technical contributions from my career, with a strong focus on distributed systems architecture, complex integrations, asynchronous processing, event-driven systems, and scalable solutions in critical environments.

The projects described here were developed in real-world, high-load contexts involving multiple stakeholders and strict requirements around reliability, consistency, and observability. The goal of this repository is to demonstrate **how complex problems were modeled and solved from an architectural perspective**, rather than to present full proprietary implementations.

---

## Table of Contents

1. Instant EOR Off-Cycle Payment System  
2. PDF Processing & Tax Automation API  
3. Microservices Mesh & Fiscal Document Processing  
4. Fleet Telemetry & Tracking Platform  
5. Year in Review Data Platform  

---

## Project 1 — Instant EOR Off-Cycle Payment System

**Stack:** JavaScript (Node.js), NATS, Event-driven Architecture  
**Company:** BorbaCorp

### Problem Context

BorbaCorp needed to support **off-cycle payments** for Employer of Record (EOR) contracts, with the following constraints:

- Automated and auditable execution  
- Integration with multiple systems (adjustments, payroll, invoices)  
- Strong consistency guarantees in asynchronous flows  
- Payment release within 24 hours  
- Support for multiple countries and currencies  

The main challenge was orchestrating the full flow without introducing tight coupling between systems, while preserving scalability and observability.

---

### Architectural Solution

The solution was designed as an **event-driven pipeline**, where each processing step is decoupled and triggered by events published to NATS streams.

Key architectural decisions:

- Process initiation via events, not synchronous APIs  
- Specialized listeners, each responsible for a single, well-defined step  
- Validations and feature flags to avoid unnecessary processing  
- Logical idempotency and controlled retries for external integrations  
- Strong observability with correlation IDs and structured logging  

---

### Simplified Workflow

```
Adjustments Team
      |
      v
NATS: adjustments.odp.entity.status.update
      |
      v
InstantEorOffCycleListener
      |
      |  (validations, rules, FX, approvals)
      v
Cycle Created (OFFCYCLE, isAutomated = true)
      |
      v
NATS: PAYROLL_MANAGEMENT.CYCLE.STATE_UPDATED_TO_PROCESSING
      |
      v
InstantEorOffCycleToProcessingListener
      |
      v
Cycle Published
      |
      v
Invoices Generated
      |
      v
NATS: EOR_INVOICES.INVOICE_GENERATION.COMPLETED
      |
      v
InstantEorOffCyclesInvoiceListener
      |
      v
Invoice Issued
```

---

### Representative Code (Simplified Example)

**Initial listener:**

```js
async function InstantEorOffCycleListener(event) {
  validatePayload(event);

  if (!isFeatureFlagEnabled(event.country)) {
    return;
  }

  if (!meetsInstantOffCycleConstraints(event)) {
    return;
  }

  const cycle = await createOffCycle(event);
  await publishCycle(cycle);
}
```

**Cycle publishing listener:**

```js
async function InstantEorOffCycleToProcessingListener(message) {
  if (message.type !== 'OFFCYCLE') return;
  if (!message.isAutomated) return;

  await publishCycle(message.cycleId);
}
```

These snippets illustrate the system’s philosophy and flow, not the full implementation.

---

## Project 2 — PDF Processing & Tax Automation API

**Stack:** JavaScript  
**Company:** BorbaCorp

API responsible for receiving PDFs up to 15MB, processing complex financial documents, and integrating with GPT-4 for:

- Financial term translation  
- Semantic data extraction  
- Automatic population of corporate tax forms  

### Architectural Challenges

- Asynchronous processing of large files  
- Cost and latency control for AI calls  
- Security and isolation of sensitive data  
- Orchestration between traditional parsing and semantic interpretation  

---

## Project 3 — Microservices Mesh & Fiscal Document Processing

**Stack:** TypeScript, Kubernetes  
**Company:** BorbaCorp

Microservices mesh architecture focused on:

- Batch processing  
- Fiscal document generation with ACID guarantees  
- Multi-tenant fiscal sequence management  
- Auto-scaling based on workload  

### Architectural Challenges

- Strong consistency in a distributed environment  
- Coordination across services without sacrificing throughput  
- Tenant isolation with operational efficiency  

---

## Project 4 — Fleet Telemetry & Tracking Platform

**Stack:** .NET, Python, JavaScript  
**Company:** BorbaCorp

Platform responsible for fleet telemetry and tracking across Europe:

- GPS and mechanical sensor synchronization  
- Delivery prediction and route optimization  
- Physical and mechanical safety monitoring  
- Workforce load management  

### Architectural Challenges

- High-volume, near-real-time event ingestion  
- Tolerance to intermittent connectivity  
- Correlation of heterogeneous data sources  

---

## Project 5 — Year in Review Data Platform

**Stack:** JavaScript  
**Company:** BorbaCorp

Entertainment analytics platform focused on:

- Large-scale user event processing  
- Aggregated insight generation  
- Gamified data presentation  
- Post-campaign and end-of-year engagement  

### Architectural Challenges

- Efficient processing of large historical datasets  
- Balancing accuracy and performance  
- Data-driven user experience design  

---

## Final Notes

This repository does not aim to expose proprietary code.  
Its purpose is to demonstrate **architectural thinking, technical decision-making, and the ability to solve complex problems at scale**.
