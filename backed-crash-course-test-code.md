Perfect — here’s a no-BS crash course doc you can literally hand them. This is “backend survival notes” for total first-timers who need to actually ship something fast:

🚀 Backend Crash Course (Survival Notes)
1. The Stack (don’t deviate)

Node.js + Express → server framework.

Postgres → database.

pg (npm package) → Postgres client.

dotenv → manage secrets.

2. Setup
# Install Node modules
npm init -y
npm install express pg dotenv

# Create project files
touch server.js .env


In .env:

DATABASE_URL=postgres://user:password@localhost:5432/mydb

3. Minimal Server
// server.js
require("dotenv").config()
const express = require("express")
const { Pool } = require("pg")

const app = express()
app.use(express.json())

const pool = new Pool({ connectionString: process.env.DATABASE_URL })

app.get("/", (req, res) => {
  res.json({ message: "API is running" })
})

app.listen(3000, () => console.log("Server running on http://localhost:3000"))


Run with:

node server.js

4. Add a Route
// GET all users
app.get("/users", async (req, res) => {
  try {
    const result = await pool.query("SELECT * FROM users")
    res.json(result.rows)
  } catch (err) {
    console.error(err)
    res.status(500).json({ error: "Server error" })
  }
})

5. Database Cheatsheet

Open Postgres shell: psql mydb

Create table:

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL
);


Insert data:

INSERT INTO users (name, email) VALUES ('Jack', 'jack@test.com');

6. Tools You MUST Use

Postman/Insomnia → test endpoints.

psql shell → test queries before wiring to Node.

GitHub → push code every day.

7. Golden Rules

Every endpoint returns JSON.

Wrap everything in try/catch.

Never hardcode DB credentials → use .env.

Commit small, frequent.

If you don’t understand a line, ask why until you do.

8. ChatGPT Cheat Code

Paste full error + code.

Ask: “Explain why this error happens and how to fix it in context of my code.”

When it works, ask: “Show me how to refactor/clean this code.”

9. Places to Ask for Help

Express Docs

[Postgres Docs](https://www.postgresql.org/docs/?utm_source=chatgpt.com)

MDN JS Reference

[StackOverflow](https://stackoverflow.com/?utm_source=chatgpt.com)

[r/learnprogramming](https://www.reddit.com/r/learnprogramming/?utm_source=chatgpt.com)

10. The Goal

Don’t write pretty code — write working code.

Ship an API with at least:

GET all items

GET one item

POST new item

DELETE item

Once that’s live, you’re officially a backend dev.