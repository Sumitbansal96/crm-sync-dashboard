# Conflict Resolution Rules

## Resolution Priorities

1. Respect the configured field-level overwrite policy.
2. Preserve destination values when a field uses `Fill if Empty` and the destination is already populated.
3. Mark a row as `Resolved` once the simulated write aligns the destination with the chosen policy.

## Rule Behavior

### Always Overwrite

- Destination field is updated with the source value.
- Best for deterministic master-data fields.

### Fill if Empty

- Destination field is only updated if it is currently blank.
- Best for contact enrichment where either CRM may have partial information.

### Never Overwrite

- Destination field remains unchanged.
- Best for manually curated or compliance-sensitive values.

## Dedup Interaction

Conflict handling runs after duplicate review in the modeled pipeline because:

- Duplicates change which record becomes authoritative.
- Merge actions can create a new effective source record.
- Keep Both and Ignore decisions defer field-level harmonization.

## Logging Expectations

Every conflict-resolution action should write a log entry with:

- timestamp
- object
- record ID
- direction
- action
- status

The dashboard simulates this by pushing reconciliation events into the in-memory sync log.
