# Test Report — Week 3 Student Management API

Everything below was **executed on this machine**. Nothing is projected, estimated or
copied from an expected result.

---

## Environment

| Item | Value |
| --- | --- |
| OS | Windows 11 (10.0.26300) |
| Node.js | v26.8.1 |
| npm | 10.9.0 |
| MySQL | 8.0.31 (service `MySQL80`) |
| Database used by integration tests | `student_management_test` (created and dropped per run) |
| Database used by the app | `student_management` |
| Test runner | Node's built-in `node:test` + `supertest` 7.3.2 |
| Date | 2026-12-06 |

---

## Summary

| Suite | Tests | Pass | Fail | Skipped |
| --- | --- | --- | --- | --- |
| Unit — `tests/unit/validator.test.js` | 24 | 24 | 0 | 0 |
| Integration — `tests/integration/api.test.js` | 31 | 31 | 0 | 0 |
| **Total** | **55** | **55** | **0** | **0** |

Commands:

```bash
npm test                  # 24 unit tests, no database needed
npm run test:integration  # 31 tests against real MySQL
npm run test:all          # 55
```

---

## Unit tests — validation rules

No database, no HTTP. These call `normalise()` and `validate()` directly.

| # | Test | Result |
| --- | --- | --- |
| 1 | A complete record validates with no errors | PASS |
| 2 | Phone is optional; empty string accepted | PASS |
| 3 | Phone may be omitted entirely | PASS |
| 4 | Every required field reports its own message when missing | PASS |
| 5 | Surrounding whitespace trimmed before validation | PASS |
| 6 | A one-character name is rejected | PASS |
| 7 | An 81-character name is rejected | PASS |
| 8 | An 80-character name is accepted | PASS |
| 9 | Roll number with invalid characters rejected (`24 SCSE1`, `24_SCSE1`, `roll#1`, `ab`) | PASS |
| 10 | Roll number of 3–20 characters accepted | PASS |
| 11 | Malformed emails rejected (`plain`, `a@b`, `a b@c.com`, `@example.com`, `a@@b.com`) | PASS |
| 12 | Well-formed email accepted (`first.last+tag@sub.example.co.in`) | PASS |
| 13 | Course outside the allowed list rejected | PASS |
| 14 | Every allowed course accepted | PASS |
| 15 | Semester outside 1–8 rejected (`0`, `9`, `-1`, `100`) | PASS |
| 16 | Semester 1 and 8 both accepted | PASS |
| 17 | Numeric-string semester coerced to a number | PASS |
| 18 | Blank semester reports "please enter", not out-of-range | PASS |
| 19 | Fractional semester rejected | PASS |
| 20 | Non-numeric semester rejected | PASS |
| 21 | Malformed phone rejected, formatted phone accepted | PASS |
| 22 | Numeric roll number from a JSON client coerced to string | PASS |
| 23 | Unknown fields reported | PASS |
| 24 | Known fields plus `id` not reported as unknown | PASS |

---

## Integration tests — real MySQL

Each test drives the Express app through supertest (real HTTP semantics, real SQL) against
a real database that is created and dropped by the suite.

### Health

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 25 | `GET /api/health` reports database connected | 200 | PASS |

### List

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 26 | Empty table returns `data: []`, `count: 0` | 200 | PASS |

### Create

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 27 | Creates a student, returns camelCase fields and numeric id | 201 | PASS |
| 28 | Empty phone stored and returned as `''` | 201 | PASS |
| 29 | Missing required field rejected with per-field details | 400 | PASS |
| 30 | Malformed email rejected | 400 | PASS |
| 31 | Semester 9 rejected | 400 | PASS |
| 32 | Blank semester gives "please enter" | 400 | PASS |
| 33 | Unknown field rejected | 400 | PASS |
| 34 | Duplicate roll number rejected | 409 | PASS |
| 35 | Duplicate roll number detected case-insensitively (`24SCSE1` vs `24scse1`) | 409 | PASS |
| 36 | Duplicate email rejected | 409 | PASS |
| 37 | Malformed JSON body rejected | 400 | PASS |

### Retrieve

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 38 | Fetches one student by id | 200 | PASS |
| 39 | Nonexistent id returns 404 | 404 | PASS |
| 40 | Non-numeric id returns 404 (not a 500 from the driver) | 404 | PASS |

### Search

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 41 | Filters by name (case-insensitive) | 200 | PASS |
| 42 | Filters by roll number and by email | 200 | PASS |
| 43 | No matches returns an empty array, not a 404 | 200 | PASS |
| 44 | SQL metacharacters treated as text (`' OR 1=1 --` returns 0 rows) | 200 | PASS |

### Update

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 45 | Updates the record and returns it | 200 | PASS |
| 46 | Reusing the record's own roll number does not self-conflict | 200 | PASS |
| 47 | Roll number used by another student rejected | 409 | PASS |
| 48 | Nonexistent id returns 404 | 404 | PASS |
| 49 | Invalid body returns 400 **and leaves the record unchanged** | 400 | PASS |

### Delete

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 50 | Deletes the record; it then 404s and the list is empty | 200 | PASS |
| 51 | Nonexistent id returns 404 | 404 | PASS |

### Routing and configuration

| # | Test | Status | Result |
| --- | --- | --- | --- |
| 52 | Unknown route returns JSON 404 | 404 | PASS |
| 53 | Disallowed browser origin refused | 403 | PASS |
| 54 | Allowed origin receives CORS headers | 200 | PASS |
| 55 | Record persists across a closed and reopened pool | 200 | PASS |

---

## Manual checks with `curl`

Run against the live server (`npm start`) on `student_management` with the six seed records.

| Check | Command | Observed |
| --- | --- | --- |
| Health | `GET /api/health` | `{"success":true,"status":"ok","database":"connected","students":6,...}` |
| List | `GET /api/students` | `count: 6`, newest first (`id: 6` = Aditya Rane) |
| Search | `GET /api/students?search=priya` | `count: 1`, `Priya Nair` |
| Nonexistent | `GET /api/students/999999` | HTTP 404 |
| Invalid create | `POST` with blank name + bad email | HTTP 400, five field messages |
| Repeated query param | `GET /api/students?search=a&search=b` | HTTP 400 `INVALID_QUERY` |
| Unknown field | `POST` with `nickname` | HTTP 400 `UNKNOWN_FIELD` |
| Disallowed origin | `GET` with `Origin: http://evil.com` | HTTP 403 `ORIGIN_NOT_ALLOWED` |
| Startup with DB down | stop MySQL, `npm start` | Prints the cause, exits with code 1 |

---

## Bugs found and fixed during testing

1. **Two search tests failed (expected 1 match, got 0).** The fixtures used roll numbers
   `R1` and `R2`, which are two characters; the validator correctly rejects anything under
   three, so the records were never created. Changed the fixtures to `R001` / `R002`. The
   API was right and the test data was wrong.
2. **The update-conflict test threw instead of asserting**, for the same reason — the
   first student was never created, so `body.data` was `undefined`.
3. **Real bug: cold-start connection failure (found, fixed, re-verified).** After running
   `FLUSH PRIVILEGES`, `npm start` failed with *"Server requested authentication using
   caching_sha2_password, which needs the server's RSA public key"*. MySQL 8's default
   auth plugin needs the RSA key on a non-TLS connection. Earlier runs had only worked
   because MySQL's auth cache was still warm — so on a fresh machine, or after a server
   restart, the API would have refused to start. Fixed by setting
   `allowPublicKeyRetrieval: true` in the pool (`src/config/db.js`) with a comment
   explaining the trade-off and pointing at TLS for any real deployment. Re-tested after
   another `FLUSH PRIVILEGES`: connects on the first attempt.
4. **Real bug: unhandled `EADDRINUSE` crash (found, fixed, re-verified).** Starting the API
   while port 3000 was occupied produced a raw Node `'error'` stack trace. Now
   `server.js` handles the error and prints *"Port 3000 is already in use. Stop the other
   process, or set a different PORT in .env."*, then exits 1. Verified on both an occupied
   and a free port.

---

## Not covered

These are **not** tested, and are listed so the report is not read as more than it is:

| Area | Why not |
| --- | --- |
| Postman GUI run | Postman is a desktop app; the collection was validated as JSON and the same requests were exercised with `curl` and supertest. Screenshots must come from your machine. |
| Concurrent writes | No load or race testing. Two simultaneous creates with the same roll number would have one fail on the unique index — correct, but untested. |
| Very large datasets | Search and list performance at scale is untested (no pagination exists). |
| MySQL restart mid-request | The pool reconnects, but recovery was not exercised. |
| HTTPS / reverse proxy | Not configured; deployment notes only. |

---

## How to reproduce

```bash
# 1. Database
mysql -u root -p < schema.sql
mysql -u root -p < seed.sql        # optional demo data

# 2. Environment
cp .env.example .env               # then set DB_PASSWORD

# 3. Tests
npm install
npm test                           # 24 unit tests
npm run test:integration           # 31 integration tests (needs MySQL)
npm run test:all                   # 55
```

Expected final line: `ℹ pass 55` / `ℹ fail 0`.
