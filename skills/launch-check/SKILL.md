---
name: launch-check
description: Pre-launch check of a whole web or mobile app for security and production readiness - leaked secrets, .env in git, login rate limiting, password hashing, sessions, row level security, server-side authorization, business rules, input and upload validation, AI prompt injection, CORS, HTTPS, error messages and logs, webhook signatures, dependencies, backups, spending caps, monitoring, privacy. Use before putting a SaaS or app online, or when the user asks "is my app ready to launch?" or "is my app secure?". Audits first, fixes on request. To review only the pending changes, use security-review instead.
argument-hint: "[folder] [secrets|auth|access|input|production|data...]"
---

# launch-check

Say what would hurt the user or the owner if this app went online today. Every verdict needs evidence: a box ticked without proof is worse than an open one.

## Rules

- **Audit only.** Change nothing until the user asks for fixes.
- **Never print a secret.** Report the file, the line and the kind of key, not the value.
- **Test only what the user owns:** the code, a local run, or a test environment they name. Never send attack requests to production or to a third party.
- **Arguments** narrow the check to a folder or to groups (`secrets`, `auth`, `access`, `input`, `production`, `data`). No argument: the whole app, all groups.

## Method

1. Map the app: stack, auth provider, database and its rules, every server route or function, upload points, webhooks, paid APIs, hosting config.
2. Go through every check below in scope.
3. Give each one a verdict:
   - **Fail:** the problem is there. Cite `file:line` or the command output.
   - **Pass:** cite what proves it. Finding nothing is a pass only if you say where you looked.
   - **Unverified:** it lives outside the code (dashboard, DNS, host settings). Tell the user where to look.
   - **N/A:** the app has no such thing. Say why.

## Checks

### secrets
1. **Keys outside the code.** Search sources and config for hard-coded keys, tokens and connection strings.
2. **Env files never committed.** `.gitignore` covers them, `git ls-files` lists none, and `git log --all --oneline -- '.env*' '**/.env*'` shows no past commit (`.env.example` with fake values is fine). A key that was ever committed must be revoked and replaced: removing the file is not enough.
3. **Only public keys reach the client.** Anything prefixed `NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_` or `PUBLIC_`, or bundled in a mobile app, is readable by anyone. No service role or secret key there. Check the built bundle if there is one.

### auth
A hosted auth provider covers several of these: confirm its settings instead of the code.

4. **Rate limiting** on login, signup, password reset and code verification, enforced on the server.
5. **Passwords** hashed with argon2, bcrypt or scrypt, never plain, reversible or a bare SHA/MD5. A minimum length is enforced on the server, not only in the form (8 at least, 15 when the password is the only factor), and known leaked passwords are refused. Length beats composition rules.
6. **Sessions expire,** logout invalidates them, reset links are single-use and short-lived. On the web, session tokens are not kept in `localStorage` or `sessionStorage`, where any injected script reads them: cookies are `HttpOnly`, `Secure`, `SameSite`, and cookie-based writes are protected against CSRF. On mobile, tokens go in the keychain or keystore.
7. **No account enumeration.** Same message for wrong email and wrong password; reset and signup do not reveal whether an account exists.
8. **Accounts are proven.** Email (or phone) confirmed before the account can do anything that costs money or reaches other people. Admin accounts require a second factor, checked on the server.

### access
9. **Row level security** on every table the client can reach (Supabase, Postgres; Firebase rules likewise), storage buckets included. Enabled is not enough: read each policy, flag `using (true)` or `with check (true)` on private data, and views or `security definer` functions that bypass it.
10. **Authorization on the server** for every route and function: who is calling, and does this record belong to them? Ids, roles, prices and plan sent by the client are never trusted.
11. **Business rules on the server:** no zero or negative quantity or amount, and a promo code or any single-use action keeps its limit under simultaneous requests (a database constraint or atomic update, not read then write).

With a local or test environment, prove 9 and 10 with two accounts: B tries to read, change and delete A's data.

### input
12. **Input validated on the server** against a schema before it reaches the database. Queries are parameterized.
13. **No script injection.** User content is escaped; every raw HTML sink (`dangerouslySetInnerHTML`, `v-html`, `innerHTML`) is sanitized; user-supplied URLs cannot be `javascript:`.
14. **Upload size limit,** enforced by the server or the storage bucket.
15. **Upload types checked** on the server from the content, not only the name; uploaded files are never executed or served as HTML.
16. **AI features treat user text as untrusted:** instructions typed by a user cannot make the model read another user's data or act without a server-side authorization check, its output is handled like user content, and its prompt holds no secret.

### production
17. **HTTPS everywhere,** HTTP redirected, no `http://` calls.
18. **CORS** lists the allowed origins; no wildcard or reflected origin with credentials. CORS is not access control.
19. **Errors say little** to the user: no stack trace, query or path; debug mode off.
20. **Logs stay quiet:** no tokens, passwords or personal data in `console.log` or server logs.
21. **Webhooks verify the signature** on the raw body, and a repeated event does not act twice. Access or an order is granted only once the payment provider confirms it to the server, amount and product checked: reaching the success page proves nothing.
22. **Dependencies:** run the stack's audit (`npm audit`, `pip-audit`, ...). Report known vulnerabilities that reach production, not the raw count.
23. **Spending cap and alerts** on every paid API (AI, email, SMS) and on hosting, plus per-user limits on the routes that call them.
24. **Someone is told when it breaks:** error monitoring and an uptime alert.

### data
25. **Automatic backups** of the database and user files, and a restore that was actually tried.
26. **Privacy basics:** privacy policy, legal notice where required, account and data deletion that works, consent before non-essential trackers, forms and database that collect only what the app uses, with consent where required (marketing emails, sensitive data). This is a checklist, not legal advice.

## Report

In the language of the conversation, readable by someone who has not read the code.

1. Two or three sentences: can it go online, and what to fix first.
2. Failures, most serious first. **Blocker** (data or money at risk), **Important** (fix soon after), **Minor**. Each one: what could happen in a concrete scene, the fix, `file:line`.
3. **Unverified:** one line each, with where to check.
4. **Passed** and **N/A:** one line each, with the evidence.

State what was not covered. Never call the app secure: say what was checked.

Then offer to fix, blockers first. After fixing, run the failed checks again.
