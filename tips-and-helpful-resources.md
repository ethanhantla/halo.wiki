** Stick to One Stack**

Node.js + Express + Postgres → don’t let them wander to Django, Mongo, or Rust. Too many choices = paralysis.

** Golden Rules for Beginners**

Google/ChatGPT every error message before asking me.

Commit code every 15–30 min to GitHub. That way rollbacks are painless.

When stuck: rubber-duck explain (“this function takes X and should return Y, but it…”) — half the time they’ll spot the bug just saying it out loud.

** Resources They MUST Keep Open**

Express Docs → https://expressjs.com/

Node.js Docs → https://nodejs.org/api/

Postgres Docs → [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/?utm_source=chatgpt.com)

MDN JS Reference → https://developer.mozilla.org/

(tell them these are the bibles — no skipping)

 **How to Use ChatGPT Efficiently**

Paste the exact error + the broken code block.

Be laser-specific: “Why is res.send undefined in this Express route?”

Ask for refactors/explanations once code is working so they actually understand.

If something breaks after a fix, paste the diff (“here’s before, here’s after, now it fails”).

** Backend Survival Checklist**

API routes return JSON, not HTML.

Always handle errors with try/catch.

Never hardcode secrets — .env + dotenv.

Test routes with Postman or curl, not the browser.

Write one SQL query at a time and run it in psql before wiring to code.

** Places to Ask for Help (when ChatGPT fails)**

StackOverflow → search first, post if stuck >30 mins.

Discords like The Odin Project / CodeSupport.

Reddit r/learnprogramming → quick sanity checks.

** Expectations (Reality Check)**

you will write garbage code at first. That’s fine — working garbage > perfect nothing.

Don’t let them “tutorial binge.” Every line should live inside the project repo.

Speed matters → backend MVP should be ugly but working in days, not weeks. You can clean later.


** How to Get the Most out of ChatGPT**

Be explicit → “write me an Express route for GET /users that queries Postgres with pg library.”

Ask for explanations AND code → “show me code AND explain each line like I’m 15.”

Iterate in small steps → don’t dump a giant project and say “fix.” Instead:

step 1: “make a server that returns hello world.”

step 2: “add route GET /users.”

step 3: “connect to Postgres.”

Paste your error messages → ChatGPT can debug if you copy the full error + the code block.

Refactor sessions → once it works, ask: “how can I clean this up?” That’s where they’ll learn real patterns.