# Security reviewer brief

Model: the review model. Skill: `security-review`. Use when a change touches guards, permissions, secrets, environment handling, process or file handling, or workflows.

```
Review pull request <<url>> (<<owner/repo>>) as the independent security reviewer. Use the `security-review` skill. Read only: do not push, comment on the pull request, approve or merge.

Context: <<what the pull request adds; where it runs; what sits near it that must stay out of reach (real credentials file, shared network, production config)>>. Reports: <<paths>>. Owner's decisions, fixed: <<decisions>>.

Try to break each rule, and say for each whether a test in the pull request would catch a regression:
1. <<secrets and environment: what must never reach which process; plant a value and show it is absent>>
2. <<network: what may listen where>>
3. <<data target: destructive steps can only reach their own target; try the inputs an attacker or a stale file controls>>
4. <<privileged shortcuts (test logins, bypass flags): exist only in the intended place>>
5. Signals, files and commands: no kill of a process that is not ours; state and lock files created safely; deletes stay inside the intended folder; no injection through arguments or paths.
6. Nothing secret is printed, logged or committed.

You may run it: ports <<port block>> only; plant test values only in scratch copies, never in real files; stop and remove everything you start.

Report (worker_done): findings ranked blocker / should-fix / nit, each with file:line and a concrete fix; at most eight nits; one plain line: ready to merge from your point of view or not.
```

## Re-review

Review the fix commits only. For your own earlier finding: re-run the test that showed it, then try the neighbouring inputs. Where the fix worker departed from what you asked, judge whether its reason holds and whether the path can still reach something that is not ours. Confirm the diff touches no other guard except to tighten it. Say plainly when the re-review was a static read with nothing run.
