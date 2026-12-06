# Code reviewer brief

Model: the review model. Skill: `code-review`.

```
Review pull request <<url>> (<<owner/repo>>) as the independent code reviewer. Use the `code-review` skill. Read only: do not push, comment on the pull request, approve or merge.

Context: <<what the pull request adds, in two or three sentences; which ticket of which spec; what is a stub for later>>. The builders' reports, with their departures from the spec: <<paths>>. Owner's decisions, fixed: <<decisions>>. Known and not this pull request's job: <<list>>.

Review <<either: the whole diff | or: only this pull request's own diff over its base BRANCH>> at head <<sha>>.

Look hardest at:
1. <<the riskiest behaviour, with the cases to try>>
2. <<design against the spec: interface size, one way to do the thing>>
3. Tests: they assert behaviour, not implementation; what matters and is untested; the local checks really run them and fail when one fails.
4. The departures from the spec the builders list: each is right, and the spec now matches the code.
5. Docs match the code. Nothing outside <<expected paths>> changed.

You may run it: ports <<port block>> only; stop and remove everything you start.

Report (worker_done): findings ranked blocker / should-fix / nit, each with file:line and a concrete fix; at most eight nits; one plain line: ready to merge from your point of view or not.
```

## Re-review

```
Re-review the fix round of pull request <<url>> as the independent code reviewer. Use the `code-review` skill. Read only.

Review the fix commits only: git diff <<old head>>..<<new head>>. The review that asked for the fixes: <<path>>. The fix worker's report: <<path>>.

Check:
1. <<each fix, restated as the behaviour that must now hold>>; re-run your own reproduction.
2. <<anything the fix worker changed beyond the brief, or did differently, with its stated reason>>: judge it.
3. No earlier test was weakened or removed (compare test names and assertions removed in the diff); docs match.

Report (worker_done): each point "done correctly" or the problem; new findings ranked as before, at most five nits; one plain line: ready to merge or not.
```

A fix can introduce its own bug: ask the re-reviewer to measure, not read, wherever the fix claims a race, a timing or a picture is now right.
