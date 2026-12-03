# Zevryon AI Studio

Cloud-ready starter monorepo for a payment-free long-form AI video studio.

## Included
- Next.js responsive dark studio UI
- FastAPI backend
- PostgreSQL schema and migration
- Redis + Celery worker scaffold
- Project, render-job, scene-checkpoint APIs
- Admin bootstrap by server-side email allowlist
- Provider router interface with safe mock mode
- FFmpeg stitching scaffold
- Docker Compose development deployment

## Important
This is a runnable application foundation, not a claim that paid third-party video APIs work without credentials.
Set provider credentials and implement/verify each adapter against the provider's current official API docs.
No payment, subscription, billing, or credit system is included.
"Unlimited admin" means no application-level quota; external provider/GPU/storage limits and costs still apply.

## Requirements
- Docker Desktop / Docker Engine + Compose
- Copy `.env.example` to `.env`
- For local demo only, set `DEV_AUTH_ENABLED=true` and `ADMIN_EMAIL=demo@example.com`. Set a strong `JWT_SECRET` and Supabase credentials before production.
- For local demo, the API uses a development bearer token mode. Do not expose this mode publicly.

## Run
```bash
cp .env.example .env
docker compose up --build
```
Open:
- Frontend: http://localhost:3000
- API docs: http://localhost:8000/docs
- Health: http://localhost:8000/health

The demo login is disabled by default. For local-only testing set `DEV_AUTH_ENABLED=true`, then use the demo token shown in the API docs / README:
`Authorization: Bearer dev-user-token`
This token resolves to a local demo user. Never enable DEV_AUTH_ENABLED in production.

## Database
The SQL migration runs automatically on first PostgreSQL initialization:
`backend/migrations/001_initial.sql`

For an existing database, apply it manually:
```bash
docker compose exec -T db psql -U zevryon -d zevryon < backend/migrations/001_initial.sql
```

## Production checklist
1. Disable `DEV_AUTH_ENABLED`.
2. Integrate Supabase Auth JWT verification or another trusted OIDC provider.
3. Configure HTTPS, secure cookies/CORS, secrets manager, database backups.
4. Configure R2/S3 bucket and private signed URLs.
5. Implement and test real provider adapters + signed webhooks.
6. Use a separate scalable worker pool with GPU/CPU sizing and queue monitoring.
7. Restrict FFmpeg workers (non-root, resource limits, no public network access).
8. Add moderation, consent, retention, audit logs, alerting, and load tests.

## API quick start
- `GET /health`
- `GET /api/v1/me`
- `POST /api/v1/projects`
- `GET /api/v1/projects`
- `GET /api/v1/projects/{project_id}`
- `POST /api/v1/projects/{project_id}/plan`
- `POST /api/v1/projects/{project_id}/render`
- `GET /api/v1/jobs/{job_id}`
- `POST /api/v1/scenes/{scene_id}/reroll` (project owner/admin only)

Example:
```bash
curl -X POST http://localhost:8000/api/v1/projects \
 -H 'Authorization: Bearer dev-user-token' \
 -H 'Content-Type: application/json' \
 -d '{"title":"Rainy Mumbai","prompt":"A young man walks through a rainy Mumbai street","duration_seconds":600,"aspect_ratio":"16:9","resolution":"4k"}'
```

## Admin
Set `ADMIN_EMAIL` to the exact verified email used by your auth provider. In this starter, demo auth uses a fixed local user and is not suitable for production admin authentication. Production admin roles must be assigned server-side, protected with MFA, and audited.
