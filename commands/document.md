<!-- Document current session into session-level doc, update master registry, and update webapp docs -->
Analyze the current conversation and create/update documentation at 3 levels.

1. ANALYZE CONVERSATION
   - Identify the major feature/bugfix/change
   - Extract decisions, trade-offs, and why the approach was chosen
   - Capture implementation details (DB/API/UI/jobs)
   - Capture verification performed (tests, manual checks, screenshots)

2. SESSION DOC (level 1)
   - Preferred location:
     - `docs/sessions/YYYY-MM-DD_<topic>.md`
     - If `docs/` doesn’t exist, use `sessions/YYYY-MM-DD_<topic>.md`
   - Include:
     - Objective
     - What changed
     - How to run/verify
     - Results (metrics + examples)
     - Known issues / next steps
     - Links (PRs, run_ids)

3. PROJECT MASTER DOC (level 2)
   - Preferred file:
     - `docs/PROJECT_MASTER.md`
     - If missing, use `PROJECT_MASTER.md`
   - Add/update an entry:
     - one-line summary
     - impact
     - pointers to session doc + relevant modules
     - migration/deploy notes (if any)
   - Maintain chronological order (newest first)

4. WEBAPP DOCS (level 3)
   - Preferred location:
     - `docs/webapp/`
     - If `docs/` doesn’t exist, use `webapp_docs/`
   - Update or create:
     - a user-facing note: what the page does + how to interpret charts/slices/inspector
     - a dev note: how to run locally + key env vars + endpoints powering the UI
     - troubleshooting/failure modes if relevant

5. CONFIRM
   - Summarize what was updated (3 bullets)
   - List files created/modified
   - Suggest follow-up docs if something is missing