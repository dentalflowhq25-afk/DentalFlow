# DentalFlow (MVP)

Monorepo:
- apps/web: Next.js + Tailwind (mobile-first)
- apps/api: Django + DRF
- infra: docker-compose

## Run locally
1. Install Docker Desktop
2. From repo root:

```bash
docker compose -f infra/docker-compose.yml up --build
```

Web: http://localhost:3000  
API: http://localhost:8000/api/health/  
Admin: http://localhost:8000/admin  (admin / admin12345)
