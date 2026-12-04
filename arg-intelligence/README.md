# ARG Intelligence v1

A small, read-only engineering intelligence dashboard, isolated from the Arg runtime and ArgCore.

## Scope

- Static snapshot of real GitHub Actions results for Arg PR #143.
- Exact candidate SHA and source links.
- Clear separation between current and historical CI evidence.
- Explicit NOT INSTRUMENTED / DEFERRED states for TCS, agent telemetry, governance aggregation, production reliability and ROI.

## Safety

- No API credentials or secrets.
- No GitHub write operations.
- No merge, deployment, production, or database actions.
- No external JavaScript dependencies or network polling.
- No changes to Arg or ArgCore.
- Snapshot date: 2026-12-03.

## Open

Open `index.html` in any modern browser. The page is self-contained and works offline.

## Refresh policy

Update the snapshot only from verified GitHub workflow and ArgAtlas records. Every CI status must remain tied to its exact commit SHA. Never carry a green result from one commit to another.
