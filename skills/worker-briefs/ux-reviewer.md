# UX reviewer brief

Model: the lighter review model. Skill: `design:ux-copy`. Use when a pull request adds or changes what a user reads or the steps a user takes.

```
Review the wording and flow of pull request <<url>> (<<owner/repo>>) as the independent UX reviewer. Use the `design:ux-copy` skill. Read only: do not push, comment on the pull request, approve or merge.

Context: <<who the user is, what they are trying to get done, how often, and what they already know>>. Fixed by the owner, not to reopen: <<decisions>>.

Pictures of each step: <<folder or paths, in the order a user meets them>>. Open every one. The text lives in <<paths of the strings or components>>. The product's terms: <<glossary path>>.

Check:
1. The task: walk each journey as the user (<<journeys>>). Can they finish without help? Name each point where they would stop, guess or go back.
2. Words: labels, buttons, headings, hints, empty states, confirmations and errors say what will happen in the user's words; a button names its action; no internal terms, codes or ids.
3. Errors: each one says what went wrong and what to do next, next to where it happened; nothing typed is lost.
4. One term per thing: wording matches the glossary and the rest of the product; the same thing is not called two names.
5. <<Languages: every string exists in each language, reads naturally in each (not word for word), and fits its space.>>
6. Risky actions: delete, publish, cancel and the like say what they affect and can be confirmed or undone; the safe choice is the easy one.
7. <<anything specific to this flow>>

Report (worker_done): findings ranked blocker / should-fix / nit, each naming the step and picture, the file:line of the string, the text as it is and the text you propose; at most eight nits; one plain line: ready to merge from your point of view or not.
```

## Re-review

The changed strings and steps only, in new pictures at the new head. For each earlier finding: "fixed" or what is still wrong. Check a changed term was changed everywhere it appears. At most five nits.
