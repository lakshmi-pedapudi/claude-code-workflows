<!-- Build an end-to-end ML feature with reproducibility + visualization + demo-ready webapp -->
Build a major feature end-to-end using the default stack (Next.js + FastAPI + Postgres), with reproducibility and visualization-first validation.

1. PLAN (required)
   - Restate goal + constraints + acceptance criteria
   - Identify:
     - DB changes (tables/columns/indexes)
     - API endpoints + schemas
     - pipeline/job steps
     - UI pages/components required
     - docs that must change

2. DATA MODEL (Postgres system of record)
   - Ensure we can represent:
     - Runs (inputs/config/seed/dataset refs/status/timestamps)
     - Jobs (queued/running/succeeded/failed + progress + error)
     - Artifacts metadata (type/schema_version/uri/path/created_by_run_id)
     - Metrics (summary + slice tables + per-item diagnostics as needed)
   - Create migrations + update ORM models

3. API (FastAPI)
   - Add/modify endpoints needed by the UI:
     - create run/job
     - get run/job status + details
     - fetch metrics/slices
     - fetch per-item diagnostics for inspector
   - Use explicit request/response schemas; keep OpenAPI accurate

4. PIPELINE / ALGORITHM IMPLEMENTATION
   - Implement processing as a job if heavy
   - Persist expensive artifacts; ensure reload path (don’t recompute on refresh)
   - Produce outputs suited for UI:
     - summary metrics (cards)
     - distributions (for charts)
     - slice/group-by tables
     - per-item diagnostics for inspector
   - If relevant: baseline vs candidate comparison + deltas

5. WEB UI (Next.js visualization patterns)
   - Include:
     - summary cards (key metrics + deltas)
     - distribution chart(s)
     - slice table (filters + CSV export)
     - inspector drawer/drilldown (inputs → intermediate → output)
     - loading/empty/error states
     - shareable deep links (run id + filters)

6. TESTS / VERIFICATION
   - Minimal but real verification:
     - happy path + one failure path
     - regression test if fixing a bug
   - Add structured logs for debugging and timing

7. DOCUMENTATION (mandatory for major work)
   - Invoke the `document` command after implementation
   - Ensure session + master + webapp docs are updated

8. FINAL OUTPUT
   - Summarize changes, how to run locally, how to verify correctness in the UI
   - List known limitations + next steps