---
name: commit
description: Write a conventional commit message for the staged changes and commit them. Use when the user asks to commit.
---

1. Run `git --no-pager diff --cached`. If it is empty, say nothing is staged and stop.
2. Write a Conventional Commits message based only on that diff.
3. Run `git commit` with that message.
4. Report the commit hash and subject.

Never run `git add`, `git push`, `git commit --amend` or use `--no-verify`.
If the diff contains what looks like a secret, or a hook fails, stop and report it.
