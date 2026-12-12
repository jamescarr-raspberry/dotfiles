# measure (DEEDEE): read-only worker spec

1. Goal: test the claim <…>.
2. Repo: <repo>, base <branch> at <sha>.
3. Scope: variants <A> vs <B>; change one variable at a time. Non-goals: fixes, tuning the test to match the claim.
4. Constraints: no edits, no secrets. Fixed inputs: <…>. Runs per variant: <runs, default 10>.
5. Method: record command, environment, versions and raw numbers for every run.
6. Evidence: median and min–max per variant; call it noise when the ranges overlap; state what the result does not show.
7. Stop and ask if the setup needs credentials or the base moved.
