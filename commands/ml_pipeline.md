<!-- Build/refactor an ML/data processing pipeline with artifacts, caching, checkpoints, and eval-ready outputs -->
Implement or refactor a processing/ML pipeline optimized for reproducibility, persistence, and visualization.

1. DEFINE THE PIPELINE CONTRACT
   - Inputs: dataset refs, params, seed, versions
   - Outputs: metrics, artifacts, per-item diagnostics
   - Stages: ingest → transform → compute → evaluate → persist

2. RUN LOGGING (Postgres-backed)
   - Ensure each execution is a Run:
     - config JSON (versioned), dataset refs, timestamps, status
   - Link artifacts + metrics to the run_id

3. ARTIFACT PERSISTENCE
   - Decide what goes in Postgres JSONB vs files (parquet/csv/images)
   - Always store artifact metadata in Postgres
   - Provide a fast reload path (avoid recompute)

4. PERFORMANCE STRATEGY
   - Prefer: vectorization → caching/memoization → async for I/O → multiprocessing for CPU-heavy
   - For large data: parquet, chunking, streaming where needed
   - Add indexes/query optimizations if DB reads become bottlenecks

5. EVALUATION OUTPUTS (viz-first)
   - Produce:
     - summary metrics for cards
     - distributions for charts
     - slice tables (group-by comparisons)
     - per-item diagnostics for inspector
   - If comparing versions: baseline vs candidate deltas

6. JOB INTEGRATION (if heavy)
   - Make it a job: status/progress/error capture
   - Add checkpoints/resume if long-running

7. VERIFY
   - Small reproducible test dataset / minimal repro
   - Sanity checks + one regression check if relevant

8. DOCS
   - Use `document` after major changes