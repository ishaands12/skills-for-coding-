---
name: scale-guide
description: A guide for every project you want to scale - a 48-point production-readiness checklist covering speed, UI polish, security, scalability and reliability. Use it whenever the user asks to make an app production ready, launch ready or scalable, asks "what is this app missing", "is this ready for users", "harden this", "audit this project", "prep this for launch", or mentions growing traffic, more users, or going live - even if they never say "checklist" or "scale-guide". Also use it when starting a new project that is meant to grow, to plan these items in from the start.
---

# Scale Guide

A 48-point checklist every app should pass before and while it scales. Use it to audit a project, report what is missing, and then close the gaps in the right order.

The point is not to bolt all 48 things onto every project. A weekend prototype with ten users does not need circuit breakers, and adding them early costs time and adds moving parts that can break. The point is to know where a project stands and to do the right things at the right stage.

Items 1-32 came first; 33-48 were added later and sit inside the same categories. The numbers are stable so old audits still make sense - a new item gets the next free number, it never renumbers an old one.

## How to use it

1. **Read the project first.** Work out the stack, how it is deployed, whether it has a database, auth, a public API, a frontend, background work, and roughly how many users it has or expects. Every later judgement depends on this.

2. **Audit all 48 items.** For each one, look at the actual code and config and mark it:
   - **Done** - point to the file or config that proves it.
   - **Partial** - say what exists and what is missing.
   - **Missing** - it applies and is not there.
   - **N/A** - say why in a few words (for example "no database", "static site", "single user tool").

   Check, do not assume. "It uses an ORM" does not prove there is no SQL injection; look for raw queries built from user input.

3. **Report before changing anything.** Give one table per category with item, status and evidence, then a short ordered list of what to do next, following the stages below. Keep it scannable - the user should see the state of the project in under a minute.

4. **Fix in stage order, one item at a time.** After each item, verify it actually works (run the test, hit the endpoint, measure the before and after) rather than assuming the code is right. Small verified steps beat one giant change that is hard to review.

If the user asks for a single item ("add rate limiting"), just do that item well - no need for a full audit. Mention any Stage 1 gap you notice on the way, since those are the ones that hurt.

## What to do when

**Stage 1 - before any real user touches it: SECURE (14-19, 41-44) and backups (26).**
A slow app loses some users. A leaked database or lost data ends the project, and neither can be undone afterwards. These come first on every project, however small. Within the newer security items, row level security (42) and webhook signatures (43) are the urgent ones wherever they apply, because each is a single missing check that exposes everyone's data or lets a fake payment through.

**Stage 2 - once people are using it: error tracking (45) first, then FAST (1-7, 33-35), LOOKS GOOD (8-13, 37-40), and the basics of RELIABLE (27 logging, 29 timeouts, 30 integration tests, 47 health checks, 48 staging).**
Error tracking goes first because it is cheap and it is how you find out what else is broken - without it you learn about failures from users, or not at all. The rest is what makes the app feel good and lets you see and fix problems. Measure before optimising - add caching or an index where a query is actually slow, not everywhere.

**Stage 3 - when users and traffic are growing: SCALABLE (20-25), connection pooling (36), feature flags (46) and the rest of RELIABLE (28 tracing, 31 rollbacks, 32 p95 monitoring).**
These pay off under real load and with real deploy frequency. Before that they are mostly overhead. Two exceptions: **keep servers stateless (22) from day one**, because retrofitting it later is painful and it costs almost nothing early; and **pool connections (36) from day one on serverless**, because every function instance opens its own connection and a small traffic spike can exhaust the database.

Do not add everything in one go. Security first, then error tracking, then the rest a few at a time, verifying each - a pile of unverified changes is its own reliability problem.

If the project is already at a later stage, still check the earlier stages first - a scaling app with plaintext API keys in the frontend has a Stage 1 problem.

## The checklist

### FAST
1. **Redis caching** - cache expensive, frequently read, rarely changing data. Needs a clear invalidation rule, or users see stale data. N/A if nothing is slow or repeated.
2. **Debounce the search box** - wait for a pause in typing (about 300ms) before calling the API, and cancel stale requests so old results cannot overwrite new ones.
3. **Lazy-load images** - below-the-fold images load on scroll. Keep the main above-the-fold image eager so the page does not feel slower.
4. **Convert photos to WebP** (or AVIF) - with correctly sized variants, not one huge file scaled down in CSS.
5. **Paginate API results** - no endpoint returns an unbounded list. Prefer cursor pagination for large or fast-changing tables.
6. **Fix N+1 queries** - a list page should run a fixed number of queries, not one per row. Look at loops that query, and at ORM lazy loading.
7. **Brotli compression** - for text responses (HTML, JS, CSS, JSON), with gzip as fallback. Often just a host or CDN setting; check it is actually on.
33. **Put the app on a CDN** - static files (and cacheable pages) are served from a location near the user, so it opens fast in every country. Check the cache headers: hashed assets cached for a long time, HTML and anything per-user not cached publicly.
34. **Database indexes** - every column used to filter, join or sort on a large table has an index. Find the slow queries first (`EXPLAIN`, the slow query log) rather than indexing everything - each index slows writes. Foreign keys are the usual miss.
35. **Split code by page** - each route loads only its own JavaScript, so the first page is light. Heavy things (charts, editors, PDF viewers) load when they are needed. Check the bundle report, not just that lazy imports exist.
36. **Connection pooling** - the app reuses a bounded pool of database connections instead of opening one per request, so the database is not overwhelmed. On serverless, use the provider's pooler (PgBouncer, Supabase pooler, Neon) and check total pool size across all instances stays under the database limit.

### LOOKS GOOD
8. **Skeleton loaders** - show the shape of the content while it loads, instead of a blank screen or a lone spinner.
9. **Optimistic UI** - show the result of an action immediately and roll back visibly if the server rejects it. Only for actions that almost always succeed.
10. **Prevent layout shifts** - reserve space for images, embeds and late-loading content so the page does not jump while someone is reading or about to tap.
11. **Responsive layouts** - works from a small phone up to a wide desktop. Check real breakpoints, not just "it has media queries".
12. **Proper empty states** - an empty list explains what goes here and offers the next action, instead of showing nothing.
13. **Smooth page transitions** - quick and subtle, and switched off for people who set reduced motion.
37. **Dark mode** - follows the system setting, lets the user override it, and remembers the choice without a flash of the wrong theme on load. Check contrast in both themes; a dark mode with unreadable grey text is worse than none.
38. **Toast messages** - every action tells the user what happened (saved, failed, copied). Errors stay until dismissed and say what to do next; successes disappear on their own. Announced to screen readers.
39. **Clear form errors** - the message sits next to the field, says what is wrong and how to fix it, and appears without wiping what the user typed. The server validates too; client checks are only for speed.
40. **Undo** - destructive or easy-to-misclick actions (delete, archive, send) can be taken back for a few seconds, usually from the toast. Prefer this over "are you sure?" dialogs. Needs a soft delete or delayed commit behind it, so the undo is real.

### SECURE
14. **Hash passwords with Argon2id** - never plain, never a fast hash like MD5 or SHA-256. N/A if auth is fully handed to a provider (Clerk, Auth0, Supabase Auth, OAuth only).
15. **Keep API keys on the server** - no secret in frontend code, the client bundle, or the git history. If one was ever committed, it needs rotating, not just deleting.
16. **RBAC** - permissions are checked on the server for every protected action. Hiding a button in the UI is not access control.
17. **Prevent SQL injection** - parameterised queries everywhere; no query strings built from user input.
18. **Rate limiting** - at least on login, signup, password reset, and anything that costs money per call (LLM calls, email, SMS).
19. **Secure cookies** - `HttpOnly`, `Secure`, and a deliberate `SameSite` on session cookies.
41. **Two-factor login** - a stolen password alone is not enough to get in. At least available to every user and required for admins. TOTP or passkeys over SMS; recovery codes exist; the second step is rate limited and enforced on the server, not just shown in the UI. N/A if login is only through a provider that already does it (Google, GitHub).
42. **Row level security** - each user can read and change only their own rows, enforced in the database or in one shared data-access layer, not remembered separately in every query. On Supabase and similar, where the browser talks to the database directly, this is the whole access model: every exposed table needs RLS on, with policies, and the service-role key must never reach the client. Test it by signing in as user A and asking for user B's row by id.
43. **Verify webhook signatures** - every incoming webhook (Stripe, Razorpay, GitHub, Clerk) is checked against the provider's signature on the raw request body before anything is done with it, so a forged "payment succeeded" is rejected. Also reject old timestamps and handle the same event arriving twice (ties to 25).
44. **Keep dependencies updated** - a lockfile is committed, known-vulnerable packages are flagged automatically (Dependabot, Renovate, `npm audit` / `pip-audit` in CI), and updates are actually merged, not left to pile up. Old bugs with public exploits are the cheapest way in.

### SCALABLE
20. **Horizontal scaling** - the app can run as several identical instances. Depends on 22.
21. **Job queue for heavy work** - emails, file processing, long LLM calls and reports run in the background, so requests return fast and work survives a restart.
22. **Stateless servers** - no sessions, uploads or caches held in one server's memory or local disk; they live in a database, Redis or object storage.
23. **Load balancing** - traffic is spread across instances, with health checks so a dead instance stops receiving requests. Often provided by the host.
24. **Circuit breakers** - when a dependency is failing, stop calling it for a while and degrade gracefully instead of letting every request hang.
25. **Idempotency keys** - retrying a payment, order or other write does not do it twice.

### RELIABLE
26. **Automated backups** - scheduled, stored somewhere other than the database server, and restored at least once as a test. A backup never restored is a hope, not a backup.
27. **Structured logging** - JSON logs with level, request ID and useful context, and no secrets or personal data in them.
28. **OpenTelemetry tracing** - follow one request across services to see where the time goes. Mostly worth it once there is more than one service.
29. **API timeouts** - every outbound call (HTTP, database, LLM) has a timeout, so one slow dependency cannot hang the whole app.
30. **Integration tests** - the few flows the business depends on (signup, login, the core action, payment) are tested end to end.
31. **Automated rollbacks** - a bad deploy can be reverted quickly, ideally automatically when health checks fail.
32. **Monitor p95 API latency** - track the slow tail, not the average, with an alert when it degrades. Averages hide the users having a bad time.
45. **Error tracking** - unhandled errors in the frontend and backend are captured (Sentry or similar) with stack trace, release and request id, and someone is alerted, so you know before a user tells you. Source maps uploaded so traces are readable; personal data and secrets scrubbed.
46. **Feature flags** - a new or risky feature can be switched off without a deploy. A simple env var or config table is enough to start. Checked on the server for anything that matters, and old flags are removed once a feature is settled, or they become dead branches nobody understands.
47. **Health checks** - an endpoint the host polls to restart or stop routing to a dead instance. Keep a cheap liveness check (the process is up) separate from readiness (it can reach its database); a liveness check that fails whenever a dependency blips causes restart loops. Feeds 23 and 31.
48. **Staging site** - changes are tried on a copy of production before real users see them: its own database, its own keys, test-mode payments, never production data or secrets. Preview deployments count if they do not point at the live database.

## Report format

```
# Scale Guide audit - <project>

Stack: <one line>      Stage: <1 / 2 / 3, and why>
Score: <done> of <applicable> applicable items done (<n> N/A)

## SECURE
| # | Item | Status | Evidence |
|---|------|--------|----------|
| 14 | Hash passwords with Argon2id | N/A | Auth handled by Clerk |
| 15 | Keep API keys on the server | Missing | OPENAI key read in src/lib/client.ts |
...
(one table per category, SECURE first)

## Do next
1. <highest priority gap, with the reason it comes first>
2. ...
```

Put SECURE first in the report since that is where the urgent findings are. Keep "Do next" to the handful of items that matter at the project's current stage, and say plainly which gaps can wait.

## Things to keep in mind

- Security changes (14-19, 41-44) are the ones where a plausible-looking wrong answer is hardest to spot. Do them carefully and test the failure case, not only the happy path - for example, confirm a non-admin really gets refused, user A cannot read user B's row, and a webhook with a bad signature is rejected.
- Anything that touches live data or production settings - running a migration, rotating a key, changing DNS or deploy config - needs the user's go-ahead first. Auditing and local code changes do not.
- Prefer what the platform already gives. Vercel, Supabase, Render and similar hosts provide compression, a CDN, connection pooling, health checks, preview deployments, load balancing, backups and rollbacks; the task is then to confirm they are switched on and configured, not to build them.
