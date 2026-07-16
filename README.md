# Claude Code Workflows

Twelve slash commands for [Claude Code](https://claude.com/claude-code) that encode an ML engineering workflow: reproducible runs, background jobs, visualization-first validation, and mandatory documentation. Extracted from commands in daily use across production ML projects since March 2026.

## Philosophy

Three rules run through every command:

1. **Postgres is the system of record.** Every run logs config, seed, dataset refs, and status. Every artifact and metric links to a run_id. Nothing is reproducible if it is not recorded.
2. **Visualization-first validation.** An algorithm is not done until a dashboard can show its distributions, slice comparisons, per-item drilldowns, and baseline-vs-candidate deltas. If the UI cannot reveal the worst cases, the work is not verified.
3. **Documentation is part of the work.** Major changes end with `/document`, which writes session docs, updates the project master registry, and refreshes user-facing webapp docs.

## Commands

| Command | Purpose |
|---------|---------|
| `/flow` | Decision matrix: which command fits the current scenario |
| `/build_feature` | End-to-end feature: DB migrations, API, pipeline, dashboard, docs |
| `/ml_pipeline` | Processing pipeline with artifacts, caching, checkpoints, eval outputs |
| `/viz_dashboard` | Next.js dashboard: cards, charts, slice tables, inspector, exports |
| `/run_registry` | Postgres run/job/artifact/metrics registry |
| `/api_contract` | FastAPI endpoints with explicit schemas and a typed web client |
| `/optimize` | Performance pass: vectorization, async, parallelization, in that order |
| `/railway_ship` | Deployment readiness: start command, PORT binding, env vars, migrations |
| `/review` | Code review against project guidelines |
| `/document` | Three-level documentation: session, project master, webapp docs |
| `/sessions` | Session history summary from the project master doc |
| `/transcribe` | Audio transcription: denoise, pyannote diarization, cloud STT with provider fallback chains |

## Installation

```bash
cp commands/*.md ~/.claude/commands/
```

Commands become available as `/name` in any Claude Code session. Each file is plain markdown; edit them to match your stack. The defaults assume Next.js, FastAPI, and Postgres.

## Adaptation

The commands reference each other (`/build_feature` ends by invoking `/document`; `/viz_dashboard` triggers `/api_contract` when payload shapes are missing). Keep the set together or edit the cross-references out. `/transcribe` additionally needs provider API keys and the [asr-quality](https://github.com/lakshmi-pedapudi/asr-quality) package for diarization.
