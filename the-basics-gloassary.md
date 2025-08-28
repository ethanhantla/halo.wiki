Core

Backend → code running on a server that handles requests, talks to databases, and returns data.

API → “Application Programming Interface”; routes/endpoints you expose so other code (like a frontend or mobile app) can talk to your backend.

Route/Endpoint → URL in your API (e.g. GET /users).

CRUD → Create, Read, Update, Delete (basic database operations).

Node & Express

Node.js → lets you run JavaScript outside a browser.

Express → framework for building APIs in Node.

Middleware → functions that run before your route handler (e.g., auth checks, logging, error handling).

Async/await → syntax for handling promises (non-blocking operations).

Database (Postgres)

SQL → structured query language (commands to talk to a relational DB).

Relational DB → tables with rows/columns and relationships (foreign keys).

Schema → structure of the database (tables, columns, types).

Migration → versioned SQL script to change the schema (add table, drop column).

Transaction → grouping multiple queries so either all succeed or all fail.

Index → special DB structure that speeds up searches/lookups.

psql → command-line tool to talk directly to Postgres.

Auth & Security

JWT (JSON Web Token) → encoded string given on login, used to prove identity on future requests.

Access token → short-lived JWT for requests.

Refresh token → longer-lived token used to issue new access tokens.

Hashing (bcrypt) → one-way scrambling of passwords; can’t reverse it.

Salt → random data added before hashing to make attacks harder.

SQL injection → attack where someone sends malicious SQL in inputs; fixed by parameterized queries.

CORS → rules that control which frontends/websites can call your backend.

HTTP & APIs

HTTP methods → GET (read), POST (create), PUT/PATCH (update), DELETE.

Status codes → numbers describing response result:

200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden,

404 Not Found, 409 Conflict, 429 Too Many Requests, 500 Server Error.

Idempotent → safe to call multiple times without messing things up (e.g., DELETE /user/1).

Pagination → splitting data into chunks (?limit=20&offset=40).

Error & Logging

Error middleware → Express function that catches all thrown errors and returns JSON.

Error taxonomy → standard categories of errors (validation, auth, server, etc.).

Logs → messages about what the server is doing (info, warnings, errors).

RequestId → unique ID per request to trace logs.

Performance & Scaling

N+1 query problem → making a DB query inside a loop, causing hundreds of queries instead of one.

Cache → temporary storage to avoid recalculating (in-memory, Redis, etc.).

Rate limiting → restrict how many requests a user can send (prevents spam/attacks).

Streaming → send data in chunks instead of all at once.

Testing & CI

Unit test → tests one function.

Integration test → tests how multiple parts (API + DB) work together.

E2E test → full flow (signup → login → CRUD).

Supertest → library for testing Express endpoints.

CI (Continuous Integration) → automation that runs tests/lint on every commit/PR.

Ops & Deployment

Env variables → secrets/config kept outside code (in .env files or cloud).

Process manager → tool that restarts your app if it crashes (PM2, Railway, Render handle this).

Health check → simple /health route that returns ok if app + DB are up.

Uptime monitor → service that pings /health regularly to alert if down.

Observability → logs, metrics, and alerts that tell you what’s happening in prod.

Team & Code Hygiene

Branch → separate line of development in Git.

Commit → snapshot of changes in Git.

Pull Request (PR) → asking to merge your changes into main.

Linting → tool that checks code style/syntax (eslint).

Refactor → cleaning code without changing behavior.