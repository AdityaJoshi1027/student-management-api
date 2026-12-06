# Student Management API — Week 3

A REST API for student records built with **Node.js, Express 4 and MySQL 8**, using the
`mysql2` connection pool. It is the backend for the Week 2 React app and the base for the
Week 4 full-stack build.

**Repository:** <https://github.com/AdityaJoshi1027/student-management-api>
**Live API:** <https://student-management-api-k1mm.onrender.com/api/students>
**Live health check:** <https://student-management-api-k1mm.onrender.com/api/health>

> **The live deployment is read-only.** `GET` endpoints work for anyone; `POST`, `PUT` and
> `DELETE` return **403** with `READ_ONLY`, because there is no authentication and an open
> write API would let anyone erase the sample data. Locally `READ_ONLY=false` by default, so
> full CRUD works — see [Quick start](#quick-start).
>
> The live API is also shared with the [Week 4 full-stack app](https://aditya-student-management.netlify.app),
> since Week 4 uses this same code as its backend.
>
> **First request is slow:** the API runs on Render's free tier, which sleeps after 15
> minutes idle and takes up to a minute to wake.

---

## Contents

- [Quick start](#quick-start)
- [Endpoints](#endpoints)
- [Project structure](#project-structure)
- [How a request flows](#how-a-request-flows)
- [Testing](#testing)
- [Postman](#postman)
- [Security decisions](#security-decisions)
- [Week 2 compatibility](#week-2-compatibility)
- [Limitations](#limitations)

---

## Quick start

**Prerequisites:** Node.js 20+ and a running MySQL 8.0+ server.

### 1. Create the database

From this folder, using the MySQL root account:

```bash
mysql -u root -p < schema.sql
```

That creates the `student_management` database and the `students` table. It is safe to
re-run — everything is `CREATE ... IF NOT EXISTS`.

Optional demo data (six fictional students):

```bash
mysql -u root -p < seed.sql
```

In **MySQL Workbench** or the MySQL command line, open `schema.sql` and run it instead if
`mysql` is not on your PATH.

### 2. Configure the environment

```bash
copy .env.example .env      # cmd
# or
cp .env.example .env        # Git Bash / PowerShell
```

Open `.env` and set `DB_PASSWORD` to your MySQL password. Nothing else needs changing for
a default local install.

### 3. Install and run

```bash
npm install
npm start
```

```
[api] Database "student_management" is reachable.
[api] Listening on http://localhost:3000
```

`npm run dev` does the same with `--watch`, restarting on file changes.

### 4. Confirm it works

```bash
curl http://localhost:3000/api/health
```

```json
{ "success": true, "status": "ok", "database": "connected", "students": 6 }
```

If startup prints *"Could not reach the database"*, the API exits with code 1 and tells you
which of the three common causes to check: wrong password in `.env`, MySQL not running, or
`schema.sql` not yet applied.

---

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | API + database status |
| `GET` | `/api/students` | List all |
| `GET` | `/api/students?search=term` | Search name / roll number / email |
| `GET` | `/api/students/:id` | One student |
| `POST` | `/api/students` | Create |
| `PUT` | `/api/students/:id` | Update (full replace) |
| `DELETE` | `/api/students/:id` | Delete |

Full request/response shapes, every status code and every error code are in
**[docs/API_REFERENCE.md](docs/API_REFERENCE.md)**.

### Examples

```bash
# Create
curl -X POST http://localhost:3000/api/students \
  -H "Content-Type: application/json" \
  -d '{"name":"Aarti Sharma","rollNumber":"24SCSE1010001","email":"aarti.sharma@example.com","course":"B.Tech Computer Science","semester":3,"phone":"9876543210"}'

# Search
curl "http://localhost:3000/api/students?search=aarti"

# Update
curl -X PUT http://localhost:3000/api/students/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Aarti S. Sharma","rollNumber":"24SCSE1010001","email":"aarti.sharma@example.com","course":"B.Tech Computer Science","semester":4,"phone":"9876543210"}'

# Delete
curl -X DELETE http://localhost:3000/api/students/1
```

---

## Project structure

```
student-management-api/
├── src/
│   ├── server.js                  # entry point: check DB, listen, handle shutdown
│   ├── app.js                     # Express app: middleware, CORS, routes
│   ├── config/
│   │   ├── env.js                 # reads and validates .env once, at startup
│   │   └── db.js                  # mysql2 pool + query helper
│   ├── routes/
│   │   ├── healthRoutes.js
│   │   └── studentRoutes.js
│   ├── controllers/
│   │   ├── healthController.js
│   │   └── studentController.js   # parse -> validate -> model -> respond
│   ├── models/
│   │   └── studentModel.js        # the only file containing SQL
│   ├── validators/
│   │   └── studentValidator.js    # pure functions, unit tested
│   ├── middleware/
│   │   ├── errorHandler.js        # every error response is shaped here
│   │   └── notFoundHandler.js
│   └── utils/
│       └── errors.js              # AppError + factory helpers
├── tests/
│   ├── unit/validator.test.js     # no database needed
│   └── integration/api.test.js    # real MySQL, supertest
├── postman/
│   ├── Student_Management_API.postman_collection.json
│   └── Student_Management_API.postman_environment.json
├── docs/
│   ├── API_REFERENCE.md
│   ├── DATA_MODEL.md
│   ├── TEST_REPORT.md
│   ├── VIVA_NOTES.md
│   └── LINKEDIN_POST.md
├── schema.sql
├── seed.sql
├── .env.example
└── package.json
```

### Why these layers

| Layer | Holds | Does not hold |
| --- | --- | --- |
| **Routes** | URLs and HTTP verbs | logic |
| **Controllers** | request parsing, orchestration, response shape | SQL |
| **Models** | SQL and row→JSON mapping | HTTP concepts |
| **Validators** | pure rules, no I/O | database access |
| **Middleware** | cross-cutting concerns | business rules |

The payoff is testability: `validate()` can be unit tested without MySQL, and the
duplicate check can be integration tested without going through HTTP parsing.

---

## How a request flows

`POST /api/students` with a duplicate roll number:

```
Express
  └─ CORS check          origin not in CORS_ORIGIN? -> 403
  └─ express.json()      unparseable body?         -> 400 INVALID_JSON
  └─ route: POST /api/students
       └─ controller.create
            ├─ rejectUnknownFields   extra field?  -> 400 UNKNOWN_FIELD
            ├─ normalise             trim, coerce semester
            ├─ validate              bad field?    -> 400 VALIDATION_ERROR (+details)
            ├─ model.findConflicts   SELECT LOWER(roll_number) ...
            │                        duplicate?    -> 409 CONFLICT
            └─ model.create          INSERT ... -> SELECT the stored row
                 └─ 201 { success, message, data }
  └─ errorHandler        any thrown AppError -> JSON with its status
```

Nothing after the controller knows about HTTP, and nothing before the model knows about
SQL.

---

## Testing

```bash
npm test                 # unit tests only — no database required
npm run test:integration # real MySQL; creates and drops student_management_test
npm run test:all         # both
```

**Results on this machine (Node 26.8.1, MySQL 8.0.31):**

| Suite | Tests | Result |
| --- | --- | --- |
| Unit (`tests/unit/`) | 24 | 24 pass |
| Integration (`tests/integration/`) | 31 | 31 pass |

The integration suite is **not mocked**. It creates a real `student_management_test`
database, exercises the Express app over HTTP with supertest, asserts on status codes and
response bodies, then drops the database. Your `student_management` data is never touched.

If MySQL is unreachable the integration tests **skip** with a printed reason rather than
failing, so `npm test` still works on a machine without a database. See
**[docs/TEST_REPORT.md](docs/TEST_REPORT.md)** for the full matrix.

---

## Postman

1. Import both files from `postman/`.
2. Choose the **Student Management API — Local** environment.
3. Start the API, then run the collection with the Collection Runner.

The **Create student (valid)** request stores the new id in a `{{studentId}}` collection
variable, so Retrieve / Update / Delete work without copy-pasting an id. Run the folders in
order: Health → List & Search → Create → Retrieve, Update, Delete.

Re-running Create after it succeeded returns **409** (the roll number now exists). Delete
the record first, or change the roll number and email.

No Postman screenshots are included because no Postman GUI session was run here. The
requests were verified with `curl` and with the integration suite, which sends the same
HTTP calls. If you want screenshots for a report, run the collection and capture the
Collection Runner summary — those will be genuine results from your machine.

---

## Security decisions

This is a demo, so the goal is *correct habits*, not production hardening.

| Decision | Reason |
| --- | --- |
| **Parameterised queries everywhere** | Every value is a `?` placeholder. A search for `' OR 1=1 --` is treated as literal text; there is a test asserting it returns zero rows. |
| **Server-side validation is the authority** | The Week 2 browser rules are duplicated deliberately. Client validation is a convenience anyone can bypass with curl. |
| **Credentials only in `.env`** | `.env` is git-ignored; `.env.example` holds placeholders. `env.js` fails at startup if a required value is missing, rather than defaulting to something insecure. |
| **Errors never include SQL or stacks** | `errorHandler` shapes every response. Unrecognised errors become a generic `INTERNAL_ERROR`; the stack is printed to the server console only. |
| **CORS allowlist, not `*`** | Only the origins in `CORS_ORIGIN` may call the API from a browser. |
| **Body size cap (10 kB)** | A student record is a few hundred bytes; the cap stops a large POST being buffered. |
| **`x-powered-by` disabled** | No free framework fingerprint. |
| **No auth** | Deliberate, and documented. Do not expose this port to the internet. |

What is *not* done, because the task did not ask for it: rate limiting, request
authentication, HTTPS, and per-user authorisation. Those are the first things to add
before any real deployment.

---

## Week 2 compatibility

The API returns exactly the field names Week 2 uses: `id, name, rollNumber, email,
course, semester, phone`. A record from the React app can be POSTed unchanged.

**Two documented differences** (full detail in [docs/DATA_MODEL.md](docs/DATA_MODEL.md)):

1. **`id` is a number, not a UUID string.** MySQL auto-increments; `localStorage` could
   not. The Week 4 frontend treats `id` as opaque and never assumes a format.
2. **`createdAt` / `updatedAt` exist only in the database.** They are read-only extras the
   frontend can ignore.

`phone` is `NULL` in SQL but always `''` in JSON, so the frontend never binds `null` to an
`<input>`.

---

## Deployment

Deployed on **Render** (free web service) with **TiDB Cloud Starter** as the MySQL-compatible
database, because there is no free MySQL left on the obvious hosts (Aiven discontinued it;
Render's free databases are Postgres only).

| Setting | Value |
| --- | --- |
| Live API | <https://student-management-api-k1mm.onrender.com> |
| `READ_ONLY` | `true` — writes return 403 |
| `DB_SSL` | `true` — TiDB requires TLS |
| Blueprint | [`render.yaml`](render.yaml) |
| Cloud schema | [`schema-cloud.sql`](schema-cloud.sql) — no `CREATE DATABASE` |

Two files exist specifically for hosted databases:

- **`schema-cloud.sql`** — TiDB hands you a fixed database (`test`) and does not allow
  `CREATE DATABASE`, so `schema.sql` fails there. This version creates only the table.
- **`render.yaml`** — a Render Blueprint. Secrets are marked `sync: false`, so they are
  entered in the dashboard and never committed.

`DB_SSL=true` enables TLS with certificate verification (`rejectUnauthorized: true`). It is
off by default so a local MySQL without a certificate still works.

Full walkthrough, including the free-tier limits and the read-only rationale, is in the
Week 4 repo: [docs/DEPLOYMENT.md](https://github.com/AdityaJoshi1027/student-management-fullstack/blob/main/docs/DEPLOYMENT.md).

---

## Limitations

- **No authentication.** Anyone who can reach port 3000 can read and write every record.
- **No pagination.** `GET /api/students` returns every row. Fine for a demo database; a
  real one needs `LIMIT`/`OFFSET`.
- **Search is `LIKE '%term%'`**, which cannot use an index for a leading wildcard. Fine at
  demo scale.
- **No migrations.** `schema.sql` is a single create-if-missing script. A real project
  would use numbered migrations.
- **Timestamps are server-local**, stored as `TIMESTAMP` and returned as strings.
- **No rate limiting or request logging to a file** — console logging only.
