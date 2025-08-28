Week 1 — Bare-minimum API online

Goal: CRUD API with Postgres, tested locally, pushed to GitHub.

Mon

Install: Node 20, Postgres, Postman.

Repo: npm init -y && npm i express pg dotenv

Files: server.js, .env, src/routes, src/db.js

Tue

DB: make users table (id, name, email UNIQUE). Test queries in psql.

Code: Express server, /health, /users GET.

Wed

Add /users/:id GET, /users POST (validate body), /users/:id DELETE.

Add global error handler (middleware) + try/catch everywhere.

Thu

Seed script: npm run seed inserts 5 fake users.

ENV: use .env (no secrets in code). Add .gitignore.

Fri

Tests: hit endpoints in Postman; save a collection.

GitHub: push. Add simple CI (Node 20, npm ci, npm run build if any).

Definition of done (W1): All 4 endpoints work, errors return JSON, repo builds green.

Week 2 — Auth, schemas, and deploy

Goal: Realistic API with auth + cloud DB deployed.

Mon

Validation: add zod or joi for request bodies. Reject bad input with 400.

Add helmet, cors, basic rate limit (npm express-rate-limit).

Tue

Auth (simple): POST /auth/login returns signed JWT (use jsonwebtoken), middleware requireAuth protecting /users/* except GET all.

Passwords: store bcrypt hashes (npm bcrypt).

Wed

Migrations: add npm i dotenv-cli + SQL migration scripts (/migrations/001_init.sql). Script: npm run migrate.

Logging: minimal request log with morgan.

Thu

Cloud DB: Supabase or Neon Postgres. Put URL in .env.

Deploy API: Render (free) or Railway. Configure env vars, health check.

Fri

Smoke test prod with Postman collection (point at prod URL).

Definition of done (W2): Deployed URL, JWT auth works, validation on POST, migrations exist, logs present.

Week 3 — Hardening + teamwork

Goal: Reliability, docs, and “good enough” quality.

Mon

Error taxonomy: 400/401/403/404/409/500 standardized JSON {code,message,details}.

Central error middleware maps thrown errors → codes.

Tue

E2E tests: add vitest or jest + supertest. Write tests for all endpoints (success + failure).

Add npm run test in CI; block deploy if tests fail.

Wed

Caching (tiny): cache GET /users for 30s in-memory. Add Cache-Control.

Pagination: GET /users?limit=20&offset=0. Index your email column.

Thu

Docs: README.md with quickstart, env list, curl examples, ERD (ASCII), and deploy URL.

Postman: export collection + env and commit.

Fri

Observability: add basic uptime monitor (Cron-job.org or Better Uptime) hitting /health.

Definition of done (W3): Tests pass in CI, pagination, cache, docs, uptime check, one resolved incident recorded in README (what broke + fix).

Daily Work Ritual (non-negotiable)

90-min build block (no YouTube, no new tools).

Commit every 30 min with useful messages.

When stuck >20 min: 1) read error slowly, 2) Google exact error, 3) ask ChatGPT with code + error, 4) post minimal repro to SO/Discord.

ChatGPT Prompts that actually work

“Here’s my route + error. Explain the root cause and fix, don’t rewrite everything:” (paste code + error)

“Refactor this handler to smaller functions and add input validation with zod.”

“Write supertest cases for these routes covering success + 400 + 401 + 404.”

“Turn these raw SQL queries into parameterized queries and prevent SQL injection.”

“Design a minimal migration script for this schema change: (describe).”

Minimal folder layout
/src
  /routes
    users.routes.js
    auth.routes.js
  db.js
  server.js
/migrations
  001_init.sql
.env  .gitignore  package.json  README.md

Install snippets
npm i express pg dotenv zod jsonwebtoken bcrypt morgan cors express-rate-limit
npm i -D vitest supertest

Bad ideas (don’t):

No ORM week 1–2. SQL first.

No GraphQL, no Docker yet.

No AWS rabbit holes.

Don’t store JWT or passwords in logs.

Good “done” checklist (use it weekly)

✅ All routes return JSON with correct codes

✅ Schema validated, SQL parameterized

✅ Tests pass locally + in CI

✅ Deploy green; Postman smoke test passes

✅ README lets a stranger run it in 10 min