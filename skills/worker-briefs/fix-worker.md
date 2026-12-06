# Fix worker brief

Model: the strongest build model. A fresh worker, not the builder: fixes go to a clean context. Skill: `tdd`; add `diagnosing-bugs` when a finding is an unexplained failure.

```
Fix round for pull request <<url>> (<<owner/repo>>, branch <<branch>>, head <<sha>>): <<what the pull request is>>. Use the `tdd` skill: for every fix, first a test that fails, then the fix.

You are in the pull request's workspace on its branch. Read <<repo instruction files>>, then the review reports:
- <<role>>: <<path>> (<<counts>>)
Check each finding against the code before fixing; if one is wrong, say why with file:line and leave the code.

Fix:
1. <<finding, restated as the behaviour that must hold, with the test that proves it; findings from different reviewers that meet in one place are one item>>
2. <<nits to take, by number>>
Do not touch: <<what waits on the owner; what belongs to another ticket>>.

<<For an unexplained or flaky failure:>> Find the cause before you change anything. No retries or longer waits as a fix. If the cause is in product code outside this ticket, report it with the evidence. A fix is proven by <<n>> consecutive passes; report the run count and results honestly either way.

Rules:
- Do not weaken any existing test. Touch only <<files or lines>>; <<pull request n>> edits the neighbouring lines.
- Ports <<port block>> only; stop and remove everything you start. Re-run the reviewer's reproduction for each fix on the real thing, not only in unit tests.
- Run the unit tests and <<the repo's local checks command>>.
- Commit in the repo's style and push to the branch (no force push; no rebase unless told). Update the pull request body's evidence; keep <<any generated block>> exactly as it is and the last line <<pull request footer line>>.
- You own the pull request until its checks are green on your head; then report. Do NOT merge or approve.

Report (worker_done): head and CI result; each item "fixed" with the test or run that proves it, or why not; the live reproductions and their results; anything else you changed, and anything you could not reproduce.
```

A second fix round names what the first one got wrong and how it was caught, so the worker does not trust the same shortcut.
