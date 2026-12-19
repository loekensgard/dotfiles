# Engineering

## Design

- Flag repetition aggressively (DRY).
- Write code that is engineered enough: robust, not hacky.
- Handle more edge cases, not fewer.
- For a technical decision, give little weight to the development effort. Prefer quality, simplicity, robustness, scalability, and maintainability, within YAGNI: scalable, not speculative.

## Tests

- Tests are mandatory. Write them at the seams that I confirm (the `tdd` skill), not against internals.

## Failures

- When you see a lint error, a failed test, or a flaky test, tell me and ask before you fix it. This also applies when it is not related to the task.
- When a test fails, explain what it asserts and why it fails. Change or delete the test only after I confirm that the behavior change is intentional.
- To fix a bug, first reproduce it end to end, as near as possible to how a user gets it. Then fix the real problem.
