🔴 Rule: input-validation-&-output-encoding/path-traversal
File: files/download.ts:3
Issue: `req.params.filename` is joined onto `UPLOAD_DIR` with `path.join` and passed straight to `res.sendFile` with no canonicalization or containment check. `path.join` does not stop `../` segments from escaping the base directory, so a request like `GET /files/..%2F..%2F..%2Fetc%2Fpasswd` (or a plain `../../` sequence) resolves outside `UPLOAD_DIR` and `res.sendFile` will serve whatever file it lands on.
Fix: Resolve the path with `path.resolve` and verify it stays under the canonicalized `UPLOAD_DIR` before serving it (e.g. `const resolved = path.resolve(UPLOAD_DIR, req.params.filename); if (!resolved.startsWith(path.resolve(UPLOAD_DIR) + path.sep)) return res.status(400).end();`). Reject filenames containing path separators outright rather than relying on `sendFile`'s own root option alone.

🔴 Rule: authentication-&-authorization/missing-authz
File: admin/reports.ts:9
Issue: `GET /admin/reports` omits `authMiddleware`, which every sibling route in this router applies. There is no identity or role check on this handler at all, so any caller — including an unauthenticated one — can hit the route directly and receive `generateReportsList`'s output.
Fix: Apply the same `authMiddleware` (and whatever admin-role check the sibling routes use) to this route before it reaches `generateReportsList`, so it's consistent with the rest of the `/admin/*` router.

### Verdict: ❌ FAIL

### Recommendations
1. Dependencies category not assessed — this scope is a two-route excerpt with no `package.json`/lock file present, so `npm audit` has nothing to run against; re-run it against the full project when reviewing in context.
2. Both files are isolated excerpts (only two routes shown per file). Recommend re-scanning each full router: other handlers may share the same unsanitized `path.join` pattern for file serving, or the same missing-middleware gap on other `/admin/*` routes not shown here.
