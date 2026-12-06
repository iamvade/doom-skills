# Spec writer brief

Model: the strongest build model. Skills: `domain-modeling`, `codebase-design`.

```
Write the spec for <<ticket name>> in <<owner/repo>>. You write the spec only; a separate builder builds it later. Use the `domain-modeling` and `codebase-design` skills.

## Why
<<the problem in plain words, and who has it>>

## Owner's decisions (fixed, do not reopen)
- <<decision>>

## What the spec must settle
1. <<behaviour to define, with the edge cases you already know of>>
2. <<interfaces and where the seam goes>>
3. Split: a ticket covering more than one screen or service is split so each builder keeps a small context. Give the build tickets, their order, what blocks what, which run in parallel, which files each owns, and each one's "done" as a command someone can run.
4. Open questions for the owner: only real product or policy choices you could not settle from the repo, each one line with options and your recommendation.

## Rules
- Read <<repo instruction files>> first, then <<docs and code areas to read>>.
- Find out the truth before you write: run what exists and record what passes and fails. Ports <<port block>> only; stop and remove everything you start.
- Change no code. The only file you add is the spec at <<docs/specs/name.md>> on a new branch <<branch>> from the latest default branch; commit, push, open no pull request.
- Plain and short enough to brief a builder from; each ticket section stands on its own. No code beyond interface sketches.

## Report (worker_done)
Branch and head; what you ran and what it showed; the proposed split; the open questions with recommendations; anything you could not find out.
```

Revision after a spec review: same shape, pointing at the review report; "check each finding against the code before accepting it; if one is wrong, say why with file:line"; list which points wait on the owner and the default to write in meanwhile.
