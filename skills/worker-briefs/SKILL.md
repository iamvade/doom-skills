---
name: worker-briefs
description: Brief templates for dispatched workers, one per role (spec writer, spec reviewer, builder, code reviewer, security reviewer, UI reviewer, UX reviewer, docs reviewer, fix worker). Use when writing the brief for any worker or reviewer.
---

# Worker briefs

A worker knows only its brief. It has not seen the conversation, the owner's decisions or the earlier workers' reports unless the brief gives them. Write every brief so a capable stranger could do the job from it alone.

## Steps

1. Pick the role file: [spec-writer](spec-writer.md), [spec-reviewer](spec-reviewer.md), [builder](builder.md), [code-reviewer](code-reviewer.md), [security-reviewer](security-reviewer.md), [ui-reviewer](ui-reviewer.md), [ux-reviewer](ux-reviewer.md), [docs-reviewer](docs-reviewer.md), [fix-worker](fix-worker.md). Choose reviewers by what the change touches: code always; security for guards, secrets and workflows; UI and UX for screens and wording; docs for anything a later reader builds from. A re-review uses the reviewer file's "Re-review" section.
2. Fill every `<<placeholder>>`. Delete a line whose placeholder has no value; never send a brief with one left in. Done when `grep -n '<<' brief.md` prints nothing.
3. Add the lines from "Every brief" below.
4. Save the brief to a file and start the worker with that file, the role's model and effort, and the item it belongs to.
5. When the worker reports, save its report to a file and check the file is not empty before any later brief points at it.

## Every brief

- **First line**: the role, the repo, the pull request or ticket, and the skills to use by name. A worker uses a skill only when the brief names it.
- **Context**: what exists, what earlier workers did, the owner's fixed decisions (marked as fixed, not to reopen), and the full paths of earlier reports.
- **Numbered work**: what to build or check, most important first. Name the hard part; say what a wrong answer would look like.
- **Truth rule**: when the spec and the code disagree, the code is the truth; say so in the report.
- **Own resources**: the worker's own port block, never another worker's; stop and remove everything it starts.
- **Boundaries**: the files or tickets it owns; ask before touching another's. May it push, open a pull request, rebase? It never merges or approves.
- **Proof by looking**: a claim about a picture, a page or a run is made only after opening it. "It passed" names the command and its result.
- **Report**: the exact list the final report must contain, ending in one plain verdict line.

## Lessons the templates carry

- A fix round can break what it fixes: every fix round gets a re-review of its own commits.
- A worker that could not reproduce a problem says so; identical results across runs are weaker proof than a before and after.
- A run that spanned a machine sleep, a rebase or a restart does not count; redo it.
- Parallel workers that edit neighbouring lines of one file are told so, and which side rebases.
- UI and UX reviewers judge pictures of the running app, taken by a separate short worker or the repo's screenshot command; a reviewer that only read the diff says so.
- Findings are ranked blocker / should-fix / nit, each with file:line and a concrete fix; cap the nits.
