# UI reviewer brief

Model: the lighter review model. Skills: `design:design-critique`, `design:accessibility-review`. Use when a pull request adds or changes a screen.

The reviewer judges pictures, not the diff alone. Give it screenshots taken from a running, seeded app (by a separate short worker or the repo's screenshot command), or the command and ports to take them itself.

```
Review the screens of pull request <<url>> (<<owner/repo>>) as the independent UI reviewer. Use the `design:design-critique` and `design:accessibility-review` skills. Read only: do not push, comment on the pull request, approve or merge.

Context: <<what the screens are for, who uses them, on what device>>. Fixed by the owner, not to reopen: <<decisions>>.

Pictures: <<folder or paths; which screen, state and viewport each one shows>>. Open every one. <<If you need a state that is missing, take it with COMMAND on ports PORT BLOCK only, and remove what you start.>>
Code of the screens: <<paths>>. Screens already in the product to compare against: <<paths or pictures>>.

Check:
1. Hierarchy: the main action and the main information are the first things seen on each screen; nothing competes with them.
2. Consistency: spacing, type, colour and components match the existing screens and the repo's shared components (<<where they live>>); no one-off styles or hardcoded values where a token or component exists.
3. States: empty, loading, error, long text, many rows, <<both languages>>; nothing overflows, truncates without a way to read it, or jumps.
4. Viewports: <<desktop and mobile widths>>; nothing cut off, no horizontal scroll, touch targets large enough.
5. Accessibility (WCAG 2.1 AA): text and control contrast; every control reachable and operable by keyboard with a visible focus; inputs and icon buttons have names; errors are tied to their field and not shown by colour alone; headings and landmarks make sense to a screen reader. Read the markup for what a picture cannot show.
6. <<anything specific to this screen>>

Report (worker_done): findings ranked blocker / should-fix / nit, each naming the screen and picture, the file:line, and a concrete fix; at most eight nits; say which pictures you opened and which checks you made from the code only; one plain line: ready to merge from your point of view or not.
```

## Re-review

New pictures of the changed screens at the new head, taken the same way. For each earlier finding: "fixed" or what is still wrong, checked in the picture. Then anything the fix changed nearby. At most five nits.
