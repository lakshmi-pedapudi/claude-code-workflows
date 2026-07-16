<!-- Ensure the repo is deployable on Railway: start command, PORT binding, env vars, migrations, health checks -->
Prepare the project for Railway deployment.

1. STARTUP CONTRACT
   - App starts via a single command per service
   - Binds to 0.0.0.0 and respects $PORT

2. CONFIG
   - No secrets in repo; `.env.example` only
   - Ensure required env vars are documented

3. DATABASE
   - Railway Postgres connection documented
   - Migrations strategy defined (when/how they run)

4. HEALTH / OBSERVABILITY
   - Add basic health endpoint if missing
   - Ensure logs are helpful for debugging failures

5. VERIFY
   - Provide steps to deploy + validate that UI loads and jobs run