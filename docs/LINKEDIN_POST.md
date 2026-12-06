# LinkedIn Post Draft — Week 3

Not posted. Draft only — edit the wording to sound like you, and add the repo link once
the repository is public.

---

## Short version

> Week 3 of my internship: built a Student Management REST API from scratch.
>
> Node.js + Express + MySQL, with a proper layered structure — routes, controllers,
> models, validators and error middleware, instead of everything in one file.
>
> What it does:
> → Full CRUD on student records (create, list, search, read, update, delete)
> → Server-side validation: required fields, email format, semester range, duplicate roll
>   numbers (case-insensitive)
> → Parameterised SQL everywhere, so user input can never become a query
> → Consistent JSON responses with correct status codes (200 / 201 / 400 / 404 / 409 / 500)
> → CORS restricted to an allowlist, credentials only in `.env`
>
> Testing was the part I learned most from: 55 automated tests, 31 of them running
> against a real MySQL database over real HTTP — no mocks.
>
> Two real bugs surfaced that way. The API only connected to MySQL on a warm auth cache,
> so a fresh start failed with an RSA key error; and a busy port crashed with a raw stack
> trace. Both fixed, both re-tested.
>
> Next: connecting this to the React frontend from Week 2 for the full-stack build.
>
> #NodeJS #Express #MySQL #RESTAPI #WebDevelopment #Internship

---

## Longer version (if you prefer more detail)

> **Week 3 — Student Management REST API**
>
> This week I moved from the frontend to the backend and built the API that will power
> the student management app.
>
> **Stack:** Node.js, Express 4, MySQL 8 (via `mysql2` connection pool).
>
> **Structure.** Rather than one big file, the project is split by responsibility:
> routes only map URLs; controllers parse and orchestrate; models hold all the SQL;
> validators are pure functions with no database access; one error middleware shapes every
> error response. The practical benefit is testability — the validation rules have 24 unit
> tests that run in milliseconds without a database.
>
> **What's implemented:**
> - Seven endpoints: health, list, search, get one, create, update, delete
> - Server-side validation for every field, including duplicate roll numbers compared
>   case-insensitively
> - Parameterised queries throughout — a search for `' OR 1=1 --` returns zero rows
>   because it is treated as literal text
> - Correct status codes: 201 on create, 400 on invalid input, 404 on missing ids, 409 on
>   duplicates, 500 only for genuine faults
> - Database credentials and the CORS allowlist in environment variables, never in code
> - A Postman collection where creating a student captures its id for the later requests
>
> **On testing.** I wrote 55 tests: 24 unit tests for the validation rules and 31
> integration tests that run against a real MySQL database over real HTTP — no mocking.
> The integration suite creates its own throwaway database and drops it afterwards, so my
> demo data is never touched.
>
> That caught two bugs I would otherwise have shipped:
> 1. The API connected to MySQL only because the auth cache was warm. After
>    `FLUSH PRIVILEGES` it failed with an RSA public key error — meaning it would have
>    refused to start on any fresh machine. Fixed and re-verified.
> 2. Starting the API while the port was busy crashed with a raw Node stack trace. Now it
>    says which port is taken and what to do.
>
> **Known limits, stated plainly:** no authentication (it's a local demo), no pagination,
> and search uses `LIKE '%term%'` which won't scale. Those are the next things to fix
> before this is anything more than a learning project.
>
> Week 4: wiring this up to the React frontend.

---

## Notes for posting

- Add the repository link at the end once it is public.
- Screenshots are worth more than a long post: the Collection Runner summary and the
  `/api/health` response are the two most convincing images.
- Do not claim a live deployment unless one actually exists.
