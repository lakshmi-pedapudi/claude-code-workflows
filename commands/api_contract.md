<!-- Create/modify FastAPI endpoints with explicit schemas and ensure the web client stays typed and consistent -->
Build or change API endpoints with stable schemas suitable for a typed Next.js client.

1. DEFINE CONTRACT
   - For each endpoint: purpose, request schema, response schema, error cases
   - Ensure it supports the UI needs (cards/charts/slices/inspector)

2. IMPLEMENT (FastAPI)
   - Use explicit Pydantic models
   - Validate inputs; return user-readable errors
   - Keep OpenAPI accurate

3. TYPED CLIENT (web)
   - Ensure the Next.js client uses a consistent typed shape
   - Avoid ad-hoc fetch payloads that diverge from OpenAPI

4. TESTS / VERIFICATION
   - Happy path + one failure path for key endpoints

5. DOCS
   - Update developer-facing notes via `document` if contract changes