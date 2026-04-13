# CRM Sync Dashboard

CRM Sync Dashboard is a single-file HTML portfolio application that simulates a production-style Zoho CRM ↔ HubSpot sync layer. It is designed for senior Automation Engineer and Solution Architect portfolios, with emphasis on mapping strategy, conflict handling, deduplication, event telemetry, and webhook-driven orchestration.

The main app lives in [crm-sync-dashboard.html](/Users/sumitbansal/crm-sync-dashboard/crm-sync-dashboard.html). A small [index.html](/Users/sumitbansal/crm-sync-dashboard/index.html) redirect is included so GitHub Pages can open the dashboard from the repo root.

## Features

- Overview panel with KPI counters, sync-direction selector, sync mode controls, operational status toggle, animated pipeline stages, and a 7-day Chart.js trend line.
- Editable field mapping matrix for Contacts, Deals, Companies, and Tasks with overwrite rules and custom row support.
- Record diff workspace with 5 preloaded mismatch-heavy contact comparisons, bulk resolution, and CSV export.
- Deduplication engine with 3 duplicate pairs, similarity scores, pair-level actions, and merge preview.
- Sync log with 20+ mixed-status events, status filtering, CSV export, clear action, and donut breakdown chart.
- Webhook simulator with preloaded HubSpot and Zoho examples, JSON parse, dry-run processing stages, and copy-as-JSON output.
- Settings surface for in-memory credentials, live-mode toggle, mock connection test, and sync preference controls.
- Responsive navigation with desktop sidebar, mobile drawer, and dark/light theme toggle.

## Architecture

The app models a sync pipeline that behaves like an integration middleware layer:

1. Parse webhook or poll payload.
2. Validate the inbound object envelope.
3. Map fields between HubSpot and Zoho schemas.
4. Check duplicates using a configurable identity key.
5. Apply conflict resolution rules.
6. Write to the destination CRM.
7. Emit sync telemetry and KPI updates.

Supporting docs live in [docs/architecture.md](/Users/sumitbansal/crm-sync-dashboard/docs/architecture.md), [docs/field-mapping.md](/Users/sumitbansal/crm-sync-dashboard/docs/field-mapping.md), and [docs/conflict-rules.md](/Users/sumitbansal/crm-sync-dashboard/docs/conflict-rules.md).

## Live Mode Setup

Live mode is intentionally a front-end only simulation:

- Credentials are held in JavaScript memory only.
- No `localStorage`, `sessionStorage`, or backend persistence is used.
- The connection test is mocked for safe portfolio demos.

To turn this into a real integration later, replace the mocked connection and write stages with a secure backend or serverless token exchange flow.

## Built With

- HTML, CSS, and vanilla JavaScript
- Chart.js
- Lucide icons
- Google Fonts Inter

## GitHub Pages

If the repo is published with GitHub Pages from the `main` branch root, `index.html` redirects to the main dashboard file automatically.

## Author

Sumit Bansal
