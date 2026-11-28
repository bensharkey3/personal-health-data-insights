# Step 10: Full backfill and go-live

**Goal:** load all available history for the in-scope metrics (D13), then keep it up to date automatically (D14).

## Scope

- History starts 1 January 2026 (D40). Google Health: the step 03 backfill mode in 14-day chunks, newest first, from 31 December 2025 so steps (UTC days) cover local 1 January. Each chunk starts the transform for its months
- Weather: invoke `phdi-weather` with `{"start": ..., "end": ...}`, which uses the archive API at the latest fix, i.e. assumed home (D30). It ends the day before the daily runs began, so it doesn't overwrite their travel-aware days
- Garmin: one `{"start": ..., "end": ...}` run. Tasker has no history to fetch
- Switch on the ongoing incremental loads: Google Health webhook subscription (step 04), phone endpoints (step 06), morning chain (step 08)
- Check cost after the first week

## Done when

- Every in-scope type has curated rows from 1 January 2026 (or its first day with data) to today, with no gaps beyond the known device gap (D11)
- New data arrives automatically for a week with no manual step, and freshness alarms stay quiet

## Out of scope

Types outside D13.
