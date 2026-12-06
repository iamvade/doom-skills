# doom-skills

Skills for a coordinator agent that runs other coding agents as workers.

## worker-briefs

Brief templates for dispatched workers, one per role: spec writer, spec reviewer, builder, code reviewer, security reviewer, UI reviewer, UX reviewer, docs reviewer and fix worker, plus the re-review variants.

A worker knows only its brief. These templates keep each brief complete: the role and skills on the first line, the context and fixed decisions, numbered work, the worker's own ports and boundaries, and the exact report it must send back.

Start at [`skills/worker-briefs/SKILL.md`](skills/worker-briefs/SKILL.md). Placeholders are written `<<like this>>`; a brief is ready when none are left.

## Use

Copy `skills/worker-briefs` into your agent's skills folder.
