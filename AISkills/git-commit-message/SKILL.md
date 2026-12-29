---
name: git-commit-message
description: Git commit message conventions and atomic commit advice. Use when writing, rewording or reviewing a commit message, or before running `git commit`.
---

# Git Commit Message

Write for a future reader who runs `git blame` and asks why this line exists. Create the commit only if the user asked for one; otherwise reply with the message.

## 1. Find the repo's convention

Stop at the first of these that settles the format:

1. Contributor docs and agent instructions.
2. Commit tooling config, such as commitlint or a commit template.
3. A pattern shared by most of the last 30 or so commits, leaving out merges, bot commits and auto-generated messages such as GitHub's `Update README.md`.

The repo's convention overrides any format rule below, including where work item references go. Where there is none, use Conventional Commits.

Keep git's generated subject for merges and reverts, and say why in a revert's body.

## 2. Check the change is atomic

Read the commit being reworded or reviewed, otherwise the staged diff, otherwise every modified and untracked file. An atomic commit is one logical change, whatever its size: reverting it undoes one thing and nothing else.

Keep together:

- Code and its tests.
- A thin vertical slice of a feature. Split a larger one by layer only where each layer stands on its own.
- A dependency upgrade and the code changes it forces.

Separate:

- Refactoring from behaviour changes.
- Formatting and sorting usings from everything else.
- File moves and renames from edits to the moved code.
- Unrelated fixes noticed along the way.

A small tidy-up on lines that are already changing can stay in.

If the change is atomic, move on without commenting on it. If it is a real mix, list the suggested commits, with a subject and files for each, and wait for the user to choose.

## 3. Write the message

**Subject:** imperative, naming the actual change rather than the file. Aim for 50 characters including the prefix, with a limit of 72. Start in lowercase after a type prefix. Pick the most specific type, and use `chore` only when no other fits. Add a scope only if the repo already uses them.

**Body:** include one unless the subject and diff already make the reason obvious. Leave a blank line after the subject and wrap at 72 characters. Cover what was wrong or missing before, what is different now and why, plus any real alternative you rejected and any repercussions. Stay at the level of intent, since the diff shows how.

Take the reason from the conversation, the code or the work item. If none of them gives it, ask the user, because future readers will trust a guess.

**Work item:** if the ID is known from the conversation or an issue-style branch name, such as `118-raise-timeout`, add `Refs: <id>` as the last line. Leave it out if uncertain. Use a closing keyword, such as `Fixes #123`, only if the user asks, because it changes the state of the item.

**Breaking change:** put `!` before the colon, and add a `BREAKING CHANGE:` paragraph that says what callers must do.

Put a blank line before each footer, including between `BREAKING CHANGE:` and `Refs`, or git won't recognise `Refs`.

Leave out AI attribution, such as `Co-Authored-By` lines for an assistant, unless the repo requires it.

## Example

```text
feat!: return order totals in minor units

Totals were decimals, and clients rounded them differently, so
invoices could be a cent out. Whole cents leave nothing to round.

BREAKING CHANGE: `total` is now an integer number of cents. Clients
must divide by 100 before displaying it.

Refs: #482
```
