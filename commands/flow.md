<!-- Quick reference: which custom command to use for which scenario -->
Print the decision matrix below and stop. No further action needed.

## Custom Command Decision Matrix

| Scenario | Command | Why |
|----------|---------|-----|
| First major feature (full stack: DB + API + UI + pipeline) | `build_feature` | Need everything wired end-to-end |
| Additional pipeline (algorithm/processing focus) | `ml_pipeline` | Reuse existing infra, focus on logic + eval outputs |
| Adding dashboard/viz for existing data | `viz_dashboard` | UI-only work |
| Schema changes, new run/job/artifact types | `run_registry` | DB + API wiring only |
| New or modified API endpoints | `api_contract` | Schema + OpenAPI + typed client |
| Performance issues or optimization needed | `optimize` | Profiling + targeted fixes |
| Before deploying | `railway_ship` | Deployment readiness checklist |
| After any major work | `document` | Always — maintains session memory |
| Code review before commit | `review` | Quality + consistency check |

## Quick Rules
- **First time building something?** → `build_feature`
- **Adding another pipeline to existing app?** → `ml_pipeline`
- **Just need UI?** → `viz_dashboard`
- **Just need API?** → `api_contract`
- **Done with work?** → `document`