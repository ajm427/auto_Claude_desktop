# Agent tasks

Small jobs for a GitHub agent. We start very small. If the work is good, the next job is a little bigger. The owner's idea, 2026-12-29.

## Rules for an agent
- Do only what the task says. Change only the files it names.
- Work on a branch and open one pull request. Never commit to `main`.
- Facts about animals, places and history are never guessed. If a fact is missing, say so in the pull request.
- No new dependencies, downloads or workflows, and nothing that costs money.
- This repository is public: no personal information, no private paths.

## How the work is judged
Claude reads the whole change and tries it before the owner merges it. Nothing from here goes into the game unread.

| Level | Kind of job | Moves up after |
|---|---|---|
| 1 | Mend data that has a right answer | 2 clean pull requests in a row |
| 2 | Write a small checking script with its own tests | 2 clean pull requests in a row |
| 3 | One self-contained script for the game, with tests that run without Unity | the owner decides |

## Tasks
| Task | Level | State |
|---|---|---|
| [001: mend five broken table rows](001-mend-five-csv-rows.md) | 1 | ready, not given to anyone |
