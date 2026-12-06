# Docs reviewer brief

Model: the lighter review model. Use when a pull request adds or changes a README, a spec, a plan, a glossary or a decision record.

```
Review the documentation changes of pull request <<url>> (<<owner/repo>>) as the independent docs reviewer. Read only: do not push, comment on the pull request, approve or merge.

Context: <<what the pull request adds; who will read these docs next and what they will do with them>>. Fixed by the owner, not to reopen: <<decisions>>.

Files: <<doc paths in the diff>> at head <<sha>>. The code they describe: <<paths>>.

Check:
1. True against the code: follow each instruction as written, in the order written (commands, call order, file paths, names, numbers). An instruction that would leave a reader with a wrong result is a should-fix or worse. Cite the file:line that proves it.
2. Sourced: every claim about a decision, a finding or a number points at something in the repo; a note carried over from elsewhere says so.
3. Complete: a rule that exists only in the code and that the next builder needs is stated in the docs; open items and things left for later are listed.
4. One term per thing: wording matches the glossary; a renamed or removed concept is gone everywhere (search for it), not only in the files of this diff.
5. Stale neighbours: other docs that this change makes wrong.
6. A reader new to this area can act on it without asking.

Report (worker_done): findings ranked blocker / should-fix / nit, each with the doc file:line, the proof, and the text you propose; at most ten nits, the ones that would mislead first; one plain line: ready to merge from your point of view or not.
```

## Re-review

The doc lines changed by the fix commits only. For each earlier finding: "fixed" or what is still wrong. Follow any reordered instructions again from the top. At most five nits.
