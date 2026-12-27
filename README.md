# CampusDrive

## 1. Project overview
- Name: YOUR NAME, Roll no: YOUR ROLL NO
- Problem: 3, CampusDrive
- Summary: A private file vault for ABES clubs with quotas, versions and expiring links.

## 2. System parameters (`backend/config.js`)
Quota 15 MB per tenant, share link 10 minutes, 3 versions kept, PDF/PNG/JPG/DOCX only.

## 3. Technical architecture
![Architecture](docs/architecture.png)

| Layer | Service | Model and reason |
|---|---|---|
| Frontend | Vercel (static HTML, CSS, JS) | PaaS: we deploy code, Vercel runs the hosting and CDN |
| Backend | Render (Node.js, Express) | PaaS: no OS or server to manage |
| Database | Supabase Postgres | PaaS (managed database) |
| Storage | Supabase Storage, private bucket | Managed cloud object storage (IaaS-type storage resource, offered as a managed service) |

CampusDrive itself is SaaS, deployed on a public cloud. The API is stateless (JWT login, no files on disk).
Isolation: every query is filtered by the logged-in user's tenant. Bonus: deduplication (SHA-256) and PDF/image previews.

## 4. Proof of zero cost
Free tiers only: Vercel Hobby, Render Free, Supabase Free, GitHub. No card entered and no paid plan started.

## 5. Scaling to 800 users
The single free Render instance fails first: it sleeps when idle, has little RAM, and every upload and download passes through its memory.
Next come the limits of Supabase Free (5 GB egress, 1 GB storage). 800 tenants x 15 MB would be 12 GB, though 800 students in a few clubs need far less.
Fixes: run more API instances behind a load balancer (safe because the API is stateless), upload and download directly with signed URLs,
add pagination and rate limits, or move the API to serverless functions.

## 6. Setup and API
1. Run `backend/schema.sql` in the Supabase SQL Editor.
2. `cd backend && npm install`, copy `.env.example` to `.env`, fill it, then `npm run dev`.
3. `cd frontend && npx serve .`

Variables: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET`, `ROLL_NO`, `FRONTEND_URL`.

| Method | Endpoint | Use |
|---|---|---|
| GET | /health | Status, roll number, commit |
| POST | /api/auth/signup, /api/auth/login | Accounts |
| GET | /api/me | Current user |
| GET, POST | /api/files | List, upload (field `file`) |
| GET | /api/files/{id}/download?version=n | Download |
| POST | /api/files/{id}/restore | Restore `{version}` |
| POST | /api/files/{id}/share | Create link |
| DELETE | /api/files/{id} | Delete (owner) |
| GET | /s/{token} | Public download, 410 after expiry |
| GET | /api/tenants/{id}/usage | Quota |
| GET | /api/activity | Latest 100 log entries |

## 7. Important links
Live demo: | /health: | Repository: | Video:

## 8. Declaration
This is my own submission. AI tools used: Claude (Anthropic) generated the initial code, README and diagram. ADD YOUR OWN CHANGES HERE.
