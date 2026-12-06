# Builder brief

Model: the strongest build model. Skills: `tdd`, `pr`.

```
Build ticket <<id>> ("<<title>>") of the spec <<spec path>> in <<owner/repo>>. Use the `tdd` skill while building and the `pr` skill for the pull request body.

## Setup
- <<where the spec lives; which branch to start from; the branch to create or continue on>>
- <<if continuing another builder's branch: its head, its report path, what it left for you; do not rewrite its commits>>
- Read <<repo instruction files>>, then the spec's shared rules and ticket <<id>> only. Build exactly ticket <<id>>. If it cannot be finished without something another ticket owns, stop and ask.
- (if it applies) another builder is on ticket <<n>> in parallel and edits <<files>>; touch only <<your lines>>

## What matters most
- <<the rule that must hold, and the test that proves it>>
Do not weaken a test to get it green. If the spec and the code disagree, the code is the truth: say so in the report.

## Running things
- Your port block is <<ports>>. Use only these; stop and remove everything you start.
- Run the ticket's "done" commands and <<the repo's local checks command>>.

## Deliverable
- Commits on <<branch>>, pushed. <<either: Open one pull request to BASE | or: Open no pull request, tickets A and B share one, opened after B>>. Title by the repo's rule; body sections as recent pull requests; the last line exactly: <<pull request footer line>>
- When you edit the pull request body later, keep <<any generated block>> exactly as it is and that last line last.
- You own the pull request you open until its checks are green: watch them, fix what fails, then report. Do NOT merge or approve.
- Tick the ticket's checkbox lines in the spec only for what you finished and proved.

## Report (worker_done)
Pull request URL or branch, head, CI result; what was built; each "done" command with its result; anything in the spec that was wrong or that you decided yourself; what the next ticket needs to know.
```

For screens: "look at each picture you produce before you call a screen done: a blank page, a login page or an error overlay is a failure, not a screenshot."
