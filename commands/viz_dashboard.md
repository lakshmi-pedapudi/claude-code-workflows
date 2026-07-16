<!-- Create/upgrade a Next.js dashboard that proves an algorithm works: cards + charts + slices + inspector + exports -->
Build a demo-ready visualization dashboard for a workflow/run.

1. DEFINE THE USER QUESTIONS
   - What is the algorithm supposed to do?
   - What failure modes must be visible?
   - What comparison matters (baseline vs candidate)?

2. REQUIRED UI COMPONENTS (minimum standard)
   - Summary cards: key metrics (+ deltas if applicable)
   - Distribution view: histogram/box/violin (choose what fits)
   - Slice table: group-by comparisons + filters
   - Inspector: drilldown per row/item showing inputs → intermediate → output
   - CSV export for key tables
   - Loading/empty/error states

3. DATA CONTRACT
   - Specify exact API payloads needed for:
     - summary metrics
     - distribution series
     - slice table rows
     - inspector detail
   - If shapes are missing, trigger `api_contract` / `run_registry`

4. IMPLEMENTATION NOTES
   - Use consistent charting + table components
   - Ensure deep links: run_id and view filters encoded in URL
   - Handle large tables: pagination/virtualization if needed

5. VERIFICATION
   - Confirm the UI can reveal:
     - best/worst/weird cases
     - obvious regressions
     - slice-specific failures

6. DOCS
   - Update webapp docs via `document` after major UX additions