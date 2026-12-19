---
name: obsidian-vault
description: Obsidian "work" vault at ~/Obsidian/work. Use for "dev log", "write to Obsidian", "ingest" (Inbox drops), "lint the vault", wiki/index/log upkeep, or a question that the vault would answer.
---

# Obsidian Vault

The vault is `~/Obsidian/work` (the only vault registered in Obsidian on this Mac). It is a git repo.

Before any vault work, read `~/Obsidian/work/CLAUDE.md`. It is the schema: three layers (inputs you read, `wiki/` you own, `index.md` + `log.md` you maintain), ownership rules, operations (ingest, query, lint), commit conventions. This skill is only the entry point.

## Write a dev log ("write dev log")

Event-triggered, one per project. Frozen after the day.

1. Pick the folder. One repo: `Projects/<Project>/<repo>/Dev log/`, for example `Projects/Example/example-api/Dev log/`. Two or more repos: `Projects/<Project>/Dev log/`. The file name is `<YYYY-MM-DD>.md`.
2. Read the newest file in that folder for style.
3. Write the entry in the format below.
4. Add one line to `index.md` next to that project's previous dev-log line: `- [[Projects/.../Dev log/<date>]] — <d. month yyyy> single-repo|cross-repo: <summary>`.
5. Append to the END of `log.md`: `## [<date>] edit | <repo> dev log <date>` plus 2-4 lines.
6. Stage only the files you touched (entry, `index.md`, `log.md`). The user's Inbox changes stay unstaged. Commit `chore: edit <repo> dev log <date> → <topic>`.

Done when `git show --stat HEAD` in the vault lists exactly the entry, `index.md` and `log.md`, and `git status` still shows the user's Inbox changes unstaged.

### Dev log format

- One-sentence topline with PR refs and test count. Then flat `-` bullets of concrete changes.
- `## PR #N - <title>` sections only when multiple PRs land the same day. `## Follow-ups` only when there is real backlog. No H1.
- Inline refs: `closes #N`, PR/commit SHAs and file paths in backticks.
- Language: match the latest entry in that folder (technical entries are usually English, index/log lines Norwegian).

## Answer a question

Start from `index.md`.

## Guardrails

- Write only where the operation says: dev log, `wiki/`, `index.md`, `log.md`. Rewrite `Meetings/`, `Personal/`, `Reference/` only on explicit request.
- To retire a file, move it to the archive, on request only. Never delete files.
- Commit locally. Never push.
- Use this schema for the `work` vault only.
