# visual-compare (U): read-only worker spec

1. Goal: show how <page/flow> looks at <w>x<h>, scale <s>, and whether it drifted from <baseline path or "none">.
2. Repo: <repo>, base <branch> at <sha>. App start: <command>.
3. Scope: <pages and states>. Non-goals: code changes, baseline updates.
4. Constraints: read-only, no edits, no secrets. Never update baselines or snapshots.
5. Method: `browser.open` with `app: "own"` and `viewport {width: <w>, height: <h>, scale: <s>}`, then `tab.observe()` and `tab.screenshot()`. Take paired before/after captures at identical viewport, scale and state. No baseline: inspect only and say so. No browser available: report "not tested". Report functional failures (broken flow, wrong behavior) as findings.
6. Evidence: screenshot paths per pair, visible differences with location, what was not checked.
7. Stop and ask if the app needs credentials or the base moved.
