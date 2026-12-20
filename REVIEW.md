# Review instructions

What a reviewer should flag in a Hoard pull request. Each rule is here
because that kind of bug already shipped once. How the app is built, and why,
is in CLAUDE.md; this file only says what to look for in a diff.

Add a rule when a kind of miss gets through review, with the condition that
shows it in a diff and the incident behind it. Remove a rule that has not
fired in months.

## Always flag

- **A control placed under a layer with `pointer-events: none`.** The toast's
  Undo button rendered perfectly and did nothing, because the toast layer
  passes taps through. Any button, link or input added inside such a layer
  needs its own `pointer-events: auto`, and a test that clicks it.
- **A test that asserts something rendered, for a control that should do
  something.** The test must click it and check the result.
- **Money as a float, or a stored running total.** Amounts are integer cents
  and every total is derived from entries. Flag `* 100` on a parsed float, and
  any new state field that holds a balance or a sum.
- **Deleting or editing one half of a transfer.** Both entries share a
  `transferId`; anything that removes, restores or edits one must act on the
  set, undo included. Deleting one alone invented money once.
- **A destructive action without undo.** What is removed must be captured
  before it is removed, linked records with it.
- **A colour literal outside `src/styles/tokens.css`**, and any `color-mix`
  toward `--ink-2`, whose role flips between themes. Damp hues toward
  `--hue-damp`.
- **A `SCHEMA_VERSION` bump for a field that was only added.** Additive fields
  ride on the sanitiser's default; the version changes only when a field
  changes shape.
- **A number in README.md that a command produces** (test counts, sizes). It
  has been wrong three times.
- **A change to `.github/workflows/pages.yml` triggers.** Only `main` deploys.
  A second branch there makes every push to it a production release.

## How to report

- A claim about behaviour needs a file and a line as evidence.
- Style and naming are a Nit. Report five Nits at most.

## Do not report

- Style the linter or formatter already enforces.
- `package-lock.json` churn that matches a `package.json` change.
