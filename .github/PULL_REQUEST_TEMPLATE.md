## What changes for users

Describe the problem and how to reproduce the change with invented data. Keep real inputs and private file paths out of this public review.

## Checks

List what you ran and any checks you could not run.

- Run `node build.cjs --check` and `node --test core.test.cjs compare.test.cjs cli.test.cjs inputs.test.cjs`.
- For timing changes, include a hand-counted interval example and check missing waits.
- For export changes, show that private marker strings stay out of reports in both languages.
