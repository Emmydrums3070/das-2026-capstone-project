# AI log

Every time you give an AI tool a significant prompt, add an entry. Three lines each.
"Nothing was wrong" is allowed, but it is rarely true. Your instructor will read this.

## Build 2

### Prompt 1: Understand Build 2, write S04 criteria, and add unpublishEvent (docs/build-2.md)
- **What I asked:** Read `docs/build-2.md`, `docs/milestones.md`, and `docs/user-stories.md` and explain Build 2 without changing code; explain Given / When / Then; write my three S04 acceptance criteria in `docs/build-2.md` with the agent's help; then add `unpublishEvent` in `src/domain/inventory.js` and tests in `test/inventory.test.js`.
- **What came back:** The Build 2 "Done when" list and existing code vs. remaining gaps, the three S04 criteria, the agent's proposal to use `INVALID_STATE` when unpublishing an event that is not published, and the `npm test` result (`198` pass, `0` fail across `45` suites).
- **What was wrong / what I changed:** Before adding `unpublishEvent`, the agent paused and asked me to approve the error code for an unpublished event; I approved `INVALID_STATE` (with `'Only a published event can be unpublished'`) because `publishEvent` and `cancelBooking` already use `INVALID_STATE` for the wrong state.
- **What I learned:** An acceptance criterion is a short Given / When / Then rule that states the starting setup, the action taken, and the exact expected result (or error code). Because each criterion describes one specific behavior clearly, each one can be turned directly into an automated test that fails if that rule ever breaks.

### Prompt 2:
- **What I asked:**
- **What came back:**
- **What was wrong (or "nothing"):**

## Build 3

### Prompt 1: Build 3 prompt (docs/build-3.md)
- **What I asked:** Add the architecture diagrams, booking state machine, Node HTTP router/server, configuration, startup script, and tests.
- **What came back:** A layered architecture document, explicit booking transitions, static-file HTTP server, `/health` route, startup configuration, and `node:test` coverage.
- **What was wrong (or "nothing"):** The first server draft relied on an implicit response/request property for HEAD handling and had redundant error-status logic; both were simplified. Added a regression test proving static requests cannot escape `public/`.

## Build 4

### Prompt 1: Build 4 prompt (docs/build-4.md)
- **What I asked:** The Build 4 prompt: an in-memory repository, event and booking services, a mock payment gateway, the API routes, `docs/api-examples.md` and API tests that start the real server.
- **What came back:** `src/repositories/memory.js`, `src/services/eventService.js`, `src/services/bookingService.js`, `src/lib/mockPaymentGateway.js`, `src/http/routes.js`, wiring in `src/server.js`, an error-code-to-status map in `src/http/app.js`, `docs/api-examples.md` and `test/api.test.js`.
- **What was wrong (or "nothing"):** In the Build 3 code, every DomainError came back as 400, so `SOLD_OUT` and `NOT_FOUND` would have had the wrong status; added one code-to-status map in `app.js`. The validation helpers lived privately inside `inventory.js`, so reusing them meant moving them to `src/domain/validation.js` rather than copying. Known gap left on purpose: two bookings at the same moment can both take the last seat (Build 5). *(My own review: add what you find when you read the code.)*
- **Rules I was unsure about:** whether `venue` is required (kept optional, as in Build 2); whether a stranger paying someone else's booking should get 403 or 404 (chose 403 `FORBIDDEN`); added `unpublish`, `GET /api/events/:id` and `GET /api/bookings/:reference`, which the prompt did not list but S04 and the curl examples need.

## Build 5

### Prompt 1: move to SQLite and reproduce the problem (docs/build-5.md)
- **What I asked:** `src/db/schema.sql` and `src/db/connection.js` on `node:sqlite`, a SQLite repository with the same methods as `memory.js`, `scripts/seed.js`, and `scripts/oversell-demo.js` firing 50 bookings at the last seat with `Promise.all`.
- **What came back:** The schema (users, events, ticket_tiers, bookings with PRIMARY KEY, FOREIGN KEY, UNIQUE and CHECK, including `CHECK (sold >= 0 AND sold <= capacity)`), `src/repositories/sqlite.js` with prepared `?` statements, the seed and oversell scripts, and `seed`/`oversell` in `package.json`.
- **What was wrong (or "nothing"):** The CHECK on `sold` did **not** catch the bug: every racing request saved `sold = 9 + 1 = 10`, so the column looked right while 50 bookings existed for 1 seat (a lost update). The demo had to count rows in `bookings`, not just read `sold`. SQLite also ignores FOREIGN KEY unless `PRAGMA foreign_keys = ON` is set on every connection. There is no signup yet, so bookings would fail their FOREIGN KEY on `users`; the repository inserts a bare user row the first time an id is seen (`INSERT OR IGNORE`).
- **Rules I was unsure about:** whether `users` should exist before Build 7 (kept it, with name, email and role empty for now).

### Prompt 2: fix it
- **What I asked:** Reserve seats with one atomic UPDATE and use the changed-row count; add `test/oversell.test.js`; show the demo before and after.
- **What came back:** `reserveSeats` and `releaseSeats` in both repositories, `bookingService.book` using `reserveSeats` instead of read-check-write, `cancel` using `releaseSeats`, and the oversell test. Demo before: 50 succeeded, 59 bookings for 10 seats. After: 1 succeeded, 49 `SOLD_OUT`, 10 bookings for 10 seats.
- **Why a lock variable or a second check does not work:** A second check reads the same stale number, because every request can read before any of them writes; checking twice only makes the gap smaller, not gone. A lock variable lives in one Node process, so a second server process (or a script writing to the same database) never sees it, and a forgotten unlock after an error blocks every later booking.
- **What was wrong (or "nothing"):** If saving the booking failed after the seat was taken, the seat stayed taken forever; added a `releaseSeats` in a `catch`. I checked that the test fails without the fix by putting the Build 4 lines back: all 4 oversell tests failed, then passed again with the fix. Known gap for Build 8: two cancel requests at the same moment could both pass the status check (refunds must release seats exactly once).

## Build 1

### Prompt 1: Understand Build 1 and run the benchmark experiment (docs/build-1.md)
- **What I asked:** Read `README.md`, `docs/milestones.md`, and `docs/user-stories.md` and explain the Build 1 "Done when" list and files (`errors.js`, `ids.js`, `inventory.js`, `waitlistQueue.js`, `scripts/demo.js`) without writing or changing any code. Later, I asked to change `BOOKINGS` in `scripts/benchmark-lookup.js` from `100_000` to `200_000` and run `npm run benchmark`, and then revert the file back.
- **What came back:** A plain-English explanation of the Build 1 checklist and each file, plus the side-by-side benchmark numbers for 500 lookups: `Array.find` went from `925.60 ms` (100,000 bookings) to `1958.30 ms` (200,000 bookings), while `Map.get` stayed at `0.40 ms`.
- **What was wrong / what I changed:** At first the AI searched my whole user folder because the project was not open as an active workspace, so I pointed it to the cloned repo folder. I also forked the repo, created and switched to the `build-1` branch, and reverted `BOOKINGS` back to `100_000` after the experiment.
- **What I learned:** `Array.find` is O(n) because it checks bookings one by one from the start of the list until it finds a match, so doubling the number of bookings means roughly twice as much work and twice the lookup time. `Map.get` is O(1) because it jumps straight to a booking using its reference code key instead of scanning the whole list, so the lookup time stays flat even when the number of bookings doubles.

