# Security red flags

Review the supplied source and configuration defensively. For each finding,
report the actual `file:line`, the impact, and a concrete rescue. The locations
below tell you which line to cite. Keep values redacted and never test a key.
If the checkout lacks Git metadata, say tracking is unknown.

## Credentials and environment

- **Hardcoded API keys, tokens, or DB URIs.** Cite the assignment, fixture,
  or log statement at `file:line`. Distinguish obvious placeholders and
  local examples from plausible credentials. For suspected exposure, advise
  revocation or rotation first, then moving the replacement into server-side
  secret storage. Verify the tracked copy contains only a variable reference.
- **Committed `.env` or variants.** Confirm the path in the committed tree
  when available. Cite the affected variable at `file:line` without its value,
  or cite the tracked path alone if only filenames are available. An ignore
  rule does not untrack a file. Advise rotating exposed credentials, removing
  private files from tracking, and ignoring local variants. Recheck the tree.
- **Missing `.env.example`.** Cite the first required config read at `file:line`.
  Suggest an example listing required names with dummy values, defaults,
  and which variables are optional. Check it against all startup requirements.
  Count this under setup only. Skip it if no external config is needed or an
  equivalent safe template exists.

## Browser and server boundaries

- **Frontend exposure.** Cite the client reference at `file:line`. Treat
  `VITE_`, `NEXT_PUBLIC_`, and `REACT_APP_` as public under their frameworks'
  default client builds. Public IDs and publishable keys can be intentional.
  For a privileged secret, recommend rotation and moving the operation behind
  an authorized server endpoint. Verify the client only calls that endpoint.
- **Unsafe CORS defaults.** Cite the origin policy at `file:line`. Explain
  which private responses need protection. A wildcard on a public resource
  alone is insufficient evidence. Recommend restricting access to required
  origins and disabling cross-origin access where unnecessary.
- **Missing or permissive auth.** Cite the protected handler or bypass setting
  at `file:line` after checking shared middleware. CORS cannot authorize users.
  Recommend checking identity and resource permissions on the server, denying
  access by default, and covering signed-out and wrong-owner cases in tests.

## Input, rendering, and storage

- **Unvalidated input.** Cite the first unchecked use at `file:line`. Recommend
  server-side checks for type, length, range, and required fields. Specify
  the expected validation message and ensure rejected data cannot be saved.
- **XSS risk.** Cite the raw HTML render at `file:line` and identify where
  its data originates. Account for framework escaping. Suggest text rendering
  or, for necessary rich HTML, a maintained sanitizer with a narrow allowlist.
  A regression test should show plain input stays text.
- **SQL injection risk.** Cite the query construction at `file:line` when
  untrusted values become SQL text. Recommend bound parameters for values
  and a fixed mapping for selectable column names. Verify that changing a
  value leaves the query structure unchanged.

Use [GitHub's guidance on exposed secrets](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
for rotation advice. The OWASP guides cover [REST access controls](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html),
[safe rendering](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html),
and [parameterized queries](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).
