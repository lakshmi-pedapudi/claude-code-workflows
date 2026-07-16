<!-- Establish a Postgres run/job/artifact registry that supports ML reproducibility and UI inspection -->
Create or extend the Postgres-backed registry that powers runs, jobs, artifacts, and metrics.

1. SCHEMA DESIGN (minimum viable)
   - runs: id, created_at, status, config_jsonb, dataset_refs, seed, version info
   - jobs: id, run_id, status, progress, started_at, finished_at, error_summary
   - artifacts: id, run_id, type, schema_version, uri/path, metadata_jsonb
   - metrics: run_id, summary_jsonb OR normalized tables as needed
   - (optional) per_item_diagnostics table for inspector

2. MIGRATIONS
   - Add migration scripts (and backfills if needed)
   - Add indexes for common queries (run list, run_id joins, status filters)

3. API WIRING
   - Endpoints to:
     - create run/job
     - update job progress/status
     - fetch run/job detail
     - fetch metrics/slices/inspector payloads

4. OPERATIONAL REQUIREMENTS
   - Structured logging for job execution
   - Clear error messages stored for later inspection

5. DOCS
   - Record schema + usage notes via `document` after major additions