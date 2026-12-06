# Viva Notes — Week 3 Student Management REST API

Answers in the order a viva usually goes: what it is, how it is built, why each choice,
then the awkward questions.

---

## 1. What did you build?

A REST API for student records: create, list, search, read one, update and delete. It is
built with Node.js and Express, and stores data in MySQL. It exposes seven endpoints under
`/api`, validates everything on the server, and returns consistent JSON with correct HTTP
status codes.

## 2. What is a REST API?

An interface over HTTP where **resources** live at URLs and **HTTP verbs** say what to do
with them. `GET /api/students` reads the collection, `POST /api/students` adds to it,
`GET /api/students/7` reads one item, `PUT` replaces one, `DELETE` removes one. The client
and server stay independent: the Week 4 React app could be replaced by a mobile app without
changing the API.

## 3. Why Express?

It is a thin layer over Node's HTTP module. Node alone means writing routing, body parsing
and error handling by hand. Express gives routing and middleware in a few lines, and
middleware is the feature I actually rely on: CORS, JSON parsing, 404s and error handling
are each one small function in a chain.

## 4. What is middleware?

A function `(req, res, next)` that runs in order. It can change the request, answer it, or
call `next()` to continue. Order matters — `express.json()` must run before a controller
reads `req.body`, and the error handler must be last.

## 5. Why a connection pool instead of one connection?

Express handles requests concurrently. A single connection would make them queue behind
each other, and a dropped connection would break everything until restart. A pool keeps
several connections open and hands one to each request. `mysql2/promise`'s pool also
reconnects automatically.

## 6. Why is SQL injection not possible here?

Every user value goes through a `?` placeholder:

```js
await query('SELECT ... WHERE name LIKE ?', [`%${search}%`]);
```

The driver sends the SQL and the values separately, so a value can never be read as SQL.
There is a test that searches for `' OR 1=1 --` and asserts zero rows come back — the input
is treated as literal text.

Note the wildcards are inside the *parameter*, not the SQL string. `LIKE '%?%'` would be
broken: the `?` inside quotes is a literal question mark, not a placeholder.

## 7. Why validate on the server when the browser already validates?

Client-side validation is a **convenience** for the user; it is not a security control.
Anyone can send a request with curl or Postman, or disable JavaScript. The server is the
only place validation is enforceable. The rules are duplicated on purpose — the browser
copy gives instant feedback, the server copy is the authority.

## 8. Where do the validation rules live, and why there?

In `src/validators/studentValidator.js` as pure functions with no database access. Because
they are pure, 24 unit tests run in milliseconds without MySQL. Duplicate detection is
deliberately *not* in the validator — that needs a query, so it lives in the model.

## 9. Walk me through a request.

`POST /api/students` with a duplicate roll number:

1. CORS middleware — origin not allowed? `403`.
2. `express.json()` — unparseable body? `400 INVALID_JSON`.
3. Router sends it to `controller.create`.
4. Controller rejects unknown fields (`400`), normalises (trim, coerce semester),
   validates (`400` with per-field details).
5. `model.findConflicts` runs a `SELECT` for the roll number and email.
6. Duplicate found? Throw a `409 CONFLICT` `AppError`.
7. Otherwise `model.create` inserts, re-selects the stored row, controller returns `201`.
8. Any thrown error reaches `errorHandler`, which shapes the JSON.

## 10. Why does `errorHandler` have four parameters?

That is how Express recognises error middleware — by arity. A three-argument function is
treated as normal middleware and never receives errors.

## 11. What is the difference between 400, 404, 409 and 500?

- **400** — the request is malformed or invalid; the client must change it.
- **404** — the URL or the id does not exist.
- **409** — the request is valid but conflicts with current state (duplicate roll number).
- **500** — the server failed unexpectedly; the client did nothing wrong.

Using the right one matters: a client that gets 409 knows to show "already registered",
where a generic 400 would be unhelpful.

## 12. Why is `id` a number here but a UUID string in Week 2?

`localStorage` has no auto-increment, so Week 2 generated UUIDs. MySQL's natural choice is
`INT AUTO_INCREMENT`. The API therefore returns a number, and Week 4 treats `id` as an
opaque value — it never does arithmetic on it or assumes a format. This is documented in
`docs/DATA_MODEL.md`.

## 13. Why is `phone` NULL in SQL but `''` in JSON?

Absent means unknown, so the column is nullable. But the frontend binds `phone` to an
`<input value>`, and `null` there produces a React controlled-input warning. The model
converts `NULL` → `''` on read and `''` → `NULL` on write, so the frontend always sees a
string.

## 14. Why `PUT` instead of `PATCH`?

`PUT` replaces the whole record; the client sends every field. It is simpler and matches
the form, which always has all six fields. `PATCH` would mean deciding what "field absent"
means, which this demo does not need.

## 15. How do you know it actually works?

- 24 unit tests on the validation rules.
- 31 integration tests against **real MySQL**, over real HTTP via supertest.
- Manual `curl` checks against the running server for every endpoint and each error case.

Total: 55 tests, all passing. Two real bugs were found by this process (a cold-start
authentication failure and an unhandled port-in-use crash), both fixed and re-verified —
see `docs/TEST_REPORT.md`.

## 16. What are the weaknesses?

- **No authentication.** Anyone who can reach the port can write. Deliberate for a demo,
  and the README says so.
- **No pagination** — the list endpoint returns every row.
- **`LIKE '%term%'`** cannot use an index for a leading wildcard.
- **No migrations** — one `schema.sql` rather than numbered migrations.
- **`allowPublicKeyRetrieval: true`** is a localhost convenience; a deployment should use
  TLS instead.
- **No rate limiting**, so the API is open to trivial abuse if exposed.

## 17. What would you do next?

Authentication and authorisation, pagination, request-level rate limiting, structured
logging, and a migration tool. Then containerise it so the database and API start together.

## 18. Why is `.env` not committed?

It holds the database password. Committing it would leak the credential to anyone with repo
access and permanently into git history. `.env.example` documents the shape with
placeholders, and `.gitignore` excludes `.env`. `env.js` fails at startup if a required
value is missing, so a forgotten copy is obvious immediately rather than at the first
request.

## 19. What does `npm start` do before it listens?

It runs `checkConnection()`, which executes `SELECT 1` and a `SELECT ... FROM students
LIMIT 1`. If either fails, it prints the cause and exits with code 1. Failing at startup is
much easier to diagnose than a 500 on the first request.

## 20. Why is the database error message generic to the client?

A raw MySQL error can reveal table names, column names or connection details. The client
gets `INTERNAL_ERROR` with a fixed message; the real error and stack go to the server
console only.
