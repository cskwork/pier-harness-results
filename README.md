# Pier Harness Benchmark Results

This public repository contains one generated dashboard for the curated
DeepSWE `etree-xml-diff-patch` harness comparison.

It intentionally does not contain benchmark source code, raw sessions,
credentials, patches, hidden-verifier payloads, account identifiers, or Git
history from the private benchmark workspace. The page itself states the
single-task scope, account-confounding caveat, score definition, time scope,
and price-estimate limits.

## Published files

- `index.html` — the audited static dashboard and its inline, allowlisted
  aggregate evidence projection.
- `.nojekyll` — serves the file without a Jekyll transformation step.

To update the result snapshot, regenerate and audit the dashboard from the
private benchmark workspace, then replace `index.html` in a new public commit.
