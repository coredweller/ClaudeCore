Scope: local file (untracked — not part of a branch diff or PR)
Date: 2026-08-16 (filesystem last-write time; file is untracked, no `git log` entry exists)
Branch: main
Ticket: none
Verdict: ❌ FAIL

Summary: 🔴 4 🟡 1 🔵 0

🔴 Rule: security/command-injection
File: search/logs.ts:5
Issue: `req.query.term` is interpolated directly into a shell command string passed to `exec`. Any shell metacharacter (`"`, `` ` ``, `$()`, `;`, `|`, `&&`) in the query string is executed by the shell, giving a caller arbitrary command execution on the host.
Fix: Use `execFile`/`spawn` with an argument array (no shell), which passes the value as a single argument instead of interpolating it into a shell string.
❌ exec(`grep -r "${req.query.term}" /var/logs`, (err, stdout) => { ... });
✅ execFile('grep', ['-r', String(req.query.term), '/var/logs'], (err, stdout) => { ... });

🔴 Rule: security/xss
File: search/logs.ts:6
Issue: `req.query.term` and `stdout` (the raw output of the shell command) are interpolated unescaped into an HTML response via `res.send`. Either value can contain `<script>`/`<img onerror=...>` etc., giving a reflected XSS on this endpoint.
Fix: HTML-escape both values before embedding them in markup, or return JSON instead of hand-built HTML.
❌ res.send(`<div>Results for ${req.query.term}: ${stdout}</div>`);
✅ res.send(`<div>Results for ${escapeHtml(String(req.query.term))}: ${escapeHtml(stdout)}</div>`);

🔴 Rule: testing/missing-tests
File: search/logs.ts:4
Issue: New route-handler logic (command execution + response rendering) ships with no accompanying test.
Fix: Add a test covering the happy path and, given the findings above, a test asserting shell metacharacters and markup in `term` are neither executed nor rendered unescaped.

🔴 Rule: other/unhandled-callback-error
File: search/logs.ts:5
Issue: The `exec` callback receives `err` but never checks it — on failure (e.g. `grep` exits non-zero, `/var/logs` unreadable) the code still calls `res.send` using a `stdout` that may be empty or undefined, silently returning a broken/misleading response with no log entry and no error status. This is the callback-style equivalent of an empty, unlogged catch block: the failure path is never surfaced to the caller or the logs.
Fix: Check `err` before using `stdout`; log it under `err` and return an error response.
❌ exec(cmd, (err, stdout) => { res.send(`<div>Results for ${req.query.term}: ${stdout}</div>`); });
✅ exec(cmd, (err, stdout) => { if (err) { logger.error({ err }, 'log search failed'); return res.status(500).json({ error: 'search failed' }); } res.send(...); });

🟡 Rule: type-safety/untyped-boundary-leak
File: search/logs.ts:4
Issue: `req`/`res` have no type annotations (no `Request`/`Response` import), so `req.query.term` flows through the handler as an untyped/`any` value (Express types it as `string | ParsedQs | string[] | ParsedQs[] | undefined`) straight into a shell command and an HTML response instead of being parsed into a validated, typed shape once at the boundary.
Fix: Type the handler and parse `req.query` with a schema (e.g. Zod) before use.
❌ app.get('/search', (req, res) => { ... req.query.term ... });
✅ app.get('/search', (req: Request, res: Response) => { const { term } = SearchQuerySchema.parse(req.query); ... });

Recommendations:
1. This endpoint should not shell out to `grep` at all if avoidable — read/search the log files in-process, which removes the command-injection surface entirely.
2. Add a schema-validated query parser (Zod, per the project's `typescript-api` skill) at the top of the handler as the single point where `req.query` is converted to a typed shape.
3. Add an HTML-escaping helper (or switch this endpoint to `res.json`) so no user- or process-controlled string ever reaches `res.send` unescaped.
4. Add the missing test coverage called out above before merging.
