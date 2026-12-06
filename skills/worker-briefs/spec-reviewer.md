# Spec reviewer brief

Model: the review model that reads code well. Skill: `codebase-design`.

```
Review a spec as the independent spec reviewer for <<owner/repo>>: <<spec path>> on branch <<branch>> (head <<sha>>). Read only: do not push, edit, open a pull request or comment. Use the `codebase-design` skill.

Context: <<what the spec covers>>. A builder who has not seen this conversation builds from it, so a mistake in the spec becomes a mistake in the code. The brief the spec writer followed: <<path>>.

Owner's decisions, fixed (flag any place the spec goes against them; do not argue with them): <<decisions>>

Judge the spec against the code, not on its own words:
1. Truth: every claim about how the repo works today is right. Open the files; cite file:line where the spec is wrong.
2. Design: <<the seams and interfaces to judge>>; edge cases specified (<<run twice, failure midway, leftovers>>).
3. Safety: <<what must never be reachable or leak>>, and whether the named guards are enough.
4. Coverage: everything asked for is there; nothing listed that does not exist.
5. The split: each ticket fits one builder with a small context; no two parallel tickets edit the same file; no hidden dependency; each "done" is a command.
6. Gaps and contradictions: anything a builder would have to guess; anything said two ways.

Ports <<port block>> only if you run anything; remove what you start.

Report (worker_done): findings ranked blocker / should-fix / nit, each with the spec section, the file:line that proves it and the concrete change to the spec; at most ten nits; your view on the writer's open questions; any question only the owner can answer; one plain line: is the spec ready to build from.
```

## Re-review

Review only the diff between the two spec heads. For each earlier finding: "resolved" or what is still wrong. Where the reviser handled a finding differently from what was asked, judge whether that is right and at least as safe. New findings ranked as above, at most five nits. One line: ready to build from, and which ticket goes first.
