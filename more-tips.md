Security (non-negotiable)

Hash passwords with bcrypt, never plain.

JWT: short expiry (15–60m), refresh token endpoint, rotate on login, revoke on logout.

Validate every input (zod/joi). Parameterize SQL.

Store secrets only in .env/cloud secrets. Least-privileged DB user.

HTTP correctness

Use the right codes: 200/201, 400 (bad input), 401 (no/invalid auth), 403 (not allowed), 404, 409 (conflict), 429, 500.

Make endpoints idempotent where possible (PUT/DELETE safe to retry).

Pagination: ?limit & offset (cap limit, e.g., 100). Return total if cheap.

DB reality checks

Migrations are the source of truth; never hand-edit prod.

Add indexes for columns used in WHERE/JOIN (email, foreign keys).

Use transactions for multi-step writes.

Backups exist? Restore one to prove it works.

Error handling & logging

One central error middleware maps thrown errors → JSON {code,message,details?}.

Log with context: route, userId (if any), requestId, duration.

Never log secrets or full JWTs. Truncate payloads.

Performance basics

N+1 queries will kill you: prefer single JOINs/batch queries.

Cache hot GETs for 30–120s (in-memory first).

Don’t block the event loop with big JSON or crypto — offload/stream.

Node gotchas

Everything async → always await DB calls; unhandled promises crash later.

Use process.on('unhandledRejection') to log & kill; rely on a process manager (Render/Railway/PM2) to restart.

Keep your server stateless; don’t store user sessions in memory.

Background work

Don’t do slow tasks in request path. Use a queue (start with a simple cron + “outbox” table).

Retries with backoff; make jobs idempotent.

Testing that matters

Supertest for endpoints: happy path + bad input + unauthorized + not found.

A couple of DB integration tests beat 50 unit tests of mocks.

CI must fail on lint/test.

API contracts

Write an OpenAPI (Swagger) spec or at least a clear README with request/response examples.

Version your API (/v1) before you need /v2.

Team hygiene

One branch per task; small PRs (<300 lines).

Commit messages: “feat: add POST /users with zod validation”.

Code review: check errors, validation, SQL safety, tests added.

Ops: don’t fly blind

Health check (/health) returns {status:'ok', db:true}.

Uptime monitor hitting prod every minute.

Alert when 5xx rate or latency > threshold (start with free tools).

CORS & clients

Lock CORS to known origins in prod.

Don’t return raw errors to clients; give a safe message, log the details server-side.

Env & tooling

.nvmrc (Node 20), eslint + prettier, editorconfig.

Separate envs: dev, staging, prod with distinct DBs/secrets.

Seed data script for local dev.

Cost/discipline

Kill unused DBs/services. Add row/page limits. Logs can get pricey—set retention.

What will 100% break if ignored

Skipping validation → garbage data.

No migrations → prod drift and weekend outages.

Long-lived JWTs → account hijacks that never expire.

No backups/restore test → irreversible data loss.

Doing work in request path → timeouts under load.

If you want, I’ll add:

a tiny error taxonomy module,

a JWT auth scaffold (access+refresh), and

a centralized DB/migrations script
so they can paste it in and be “right” by default.