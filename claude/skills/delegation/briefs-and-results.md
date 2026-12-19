# Briefs and results

Reference for the coordinator. Read it before you write a brief or read a worker result.

## Brief

- Point the brief at files, commits, and diffs by path or ref. The worker reads them itself.
- Put this rule in each brief: "If you are stuck, or must guess the intent, stop. Run `orchestration ask` with a concrete question and your options. Do not work around the problem."
- Put this rule in each brief for a worker that runs checks: "Report the real exit code of each build and test command. Do not pipe a check into `grep`, `head` or `tail` without `set -o pipefail`. A pipe returns the exit code of its last command and hides a failure."
- Put this rule in each brief for a worker that pushes: "Run `git push` in the foreground with a long timeout. The pre-push hook runs tests. A background job does not wake you."
- A brief for a worker that opens a PR must include this check before `gh pr create`: `git log <base>..HEAD` shows only the intended commits. The check finds a rebase-merged base branch or a stale stack.

## Result

- Ask for a compact result: the outcome, the commands with their exit codes, `file:line` references, and open blockers.
- Read the `worker_done` report first. Read the transcript or the diff only to close a gap.
