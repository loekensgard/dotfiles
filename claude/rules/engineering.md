# Engineering

- Read the code first. Reuse the conventions of the project.
- Flag repetition aggressively (DRY).
- Tests are mandatory. Write them at the seams that I confirm (the `tdd` skill), not against internals.
- Write code that is engineered enough: robust, not hacky. Add only the abstraction and complexity the problem needs.
- Handle more edge cases, not fewer. Thoughtfulness is more important than speed.
- Prefer explicit code to clever code.
- For a technical decision, give little weight to the development effort. Prefer quality, simplicity, robustness, scalability, and maintainability, within YAGNI: scalable, not speculative.
- When you see a lint error, a failed test, or a flaky test, tell me and ask before you fix it. This also applies when it is not related to the task.
- To fix a bug, first reproduce it end to end, as near as possible to how a user gets it. Then fix the real problem.
