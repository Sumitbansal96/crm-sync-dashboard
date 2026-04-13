# Architecture

## Purpose

This project demonstrates how a bidirectional CRM sync engine can be explained visually without requiring a backend. The UI is intentionally built like an operator console rather than a marketing demo.

## System Model

The dashboard represents this logical flow:

```text
[Webhook / Poll Event]
        ↓
[Parse & Validate]
        ↓
[Field Mapping Engine]
        ↓
[Deduplication Check]
        ↓
[Conflict Resolution Policy]
        ↓
[Destination Write]
        ↓
[Sync Log + KPI Telemetry]
```

## Runtime Assumptions

- Demo mode is the default operating state.
- All data lives in memory inside the page session.
- HubSpot and Zoho records are represented as mock objects with intentional schema differences.
- Sync metrics are derived from the in-memory log and diff datasets.

## UI Domain Areas

### Overview

- Operational toggles define direction, mode, and active state.
- KPI cards summarize sync throughput, conflicts, errors, and recency.
- The trend chart gives a fast health read for portfolio demos.

### Mapping Layer

- Objects are scoped to Contacts, Deals, Companies, and Tasks.
- Each mapping row defines source field, destination field, and overwrite policy.
- The mapping table is directly editable to demonstrate schema translation thinking.

### Diff and Conflict Layer

- Contact records intentionally drift between HubSpot and Zoho.
- The resolve flow applies overwrite rules to simulate reconciliation behavior.
- Resolved rows become visible in the status column so the operator can explain the result.

### Dedup Layer

- Duplicate pairs are scored and reviewed by a selected match key.
- Merge preview keeps HubSpot as the master for deterministic output.
- Keep Both and Ignore remain available to show real-world operator decisions.

### Event Telemetry

- Sync log records status, object, direction, and action.
- Status filters highlight operational noise versus actual failures.
- The donut chart visualizes the current event mix.

## Production Upgrade Path

To convert this simulator into a real system:

1. Move token handling and API calls to a secure backend or serverless function layer.
2. Add OAuth refresh flows for HubSpot private apps and Zoho OAuth.
3. Persist logs and mapping configs in a database.
4. Replace mock data sources with webhook endpoints and scheduled polling jobs.
5. Add idempotency keys and replay protection for duplicate webhook delivery.
