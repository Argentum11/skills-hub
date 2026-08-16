---
name: mkcommit
description: >
  Generate a git commit message in Conventional Commits format, i.e.
  "type(scope) followed by a colon and a short message". Trigger this
  skill only when the literal word "mkcommit" appears somewhere in the
  user's message (case-insensitive).
---

# mkcommit — Conventional Commit Message Generator

Generates a single-line git commit message in the format:

```
type(scope): message
```

## Trigger

Only the literal word `mkcommit` appearing anywhere in the user's message activates this skill.

## Step 1: Get the changes

1. **If Claude has shell/git access to a real working repository** (e.g. running in Claude Code or a connected terminal — not this sandboxed container), always run:
   ```
   git status --porcelain
   ```
   first, then:
   ```
   git diff --staged
   ```
   If that's empty, fall back to:
   ```
   git diff
   ```
   Do this even if the user already pasted a diff or described the change in the same message — the actual repo diff is the source of truth. Do not run this in an ephemeral sandbox that isn't the user's actual project.
   - If the user also gave a description or diff, compare it against the real diff. If they roughly match, proceed normally.
   - If they conflict, or the real diff includes changes the user didn't mention, base the commit message on the real diff and briefly flag the discrepancy (e.g. "note: the diff also touches `config.py`, which your description didn't mention").
   - **Untracked files (first commit or new files):** `git diff` and `git diff --staged` only show changes to files git already tracks — they stay empty for untracked files, which is normal on a brand-new repo's first commit or whenever new files haven't been `git add`ed yet. So always check the `git status --porcelain` output for `??` entries, not just the diff. If there are untracked files:
     - If nothing is staged yet, run `git add -N <files>` (intent-to-add — marks the files as tracked without staging their content), then `git diff` again; this shows the new files' contents as additions, same shape as a normal diff.
     - Alternatively, just read the untracked files directly to see what's being added.
     - Treat the whole batch as new-file additions when picking `type` (usually `feat`, `chore`, or `docs` depending on content) and `scope`.
   - Only conclude there's nothing to commit if both the diff *and* `git status --porcelain` come back completely empty.
2. **If Claude does not have real repo/git access** (e.g. this chat interface), fall back to whatever the user provided: a pasted `git diff` block, a list of changed files, or a plain-English description.
3. **If neither is available** — no repo access and no pasted diff or description — ask the user (in one short line) to paste the diff or describe the change. Don't guess at a commit message with no basis.

## Step 2: Determine `type`

Pick exactly one from this fixed list, based on the *primary* intent of the change. If a change mixes types (e.g. a refactor plus a small doc update), pick the type that reflects the main purpose and mention the secondary aspect isn't captured, rather than inventing a compound type.

| type | when to use |
|---|---|
| `feat` | a new feature or capability |
| `fix` | a bug fix |
| `docs` | documentation only |
| `style` | formatting, whitespace, semicolons — no logic change |
| `refactor` | code change that neither fixes a bug nor adds a feature |
| `test` | adding or correcting tests |
| `chore` | tooling, build config, dependency bumps, housekeeping |
| `perf` | a performance improvement |
| `ci` | CI/CD pipeline or workflow changes |

For a breaking change, append `!` after the type/scope (e.g. `feat(api)!: ...`) and note in a follow-up line that a `BREAKING CHANGE:` footer should be added, briefly stating what breaks.

## Step 3: Determine `scope`

The scope is the module, directory, package, or component the change touches — e.g. `auth`, `payment`, `api`, `cli`, `docs`. Infer it from the file path(s) changed (e.g. `src/payment/retry.py` → `payment`). If changes span multiple unrelated modules, omit the scope rather than guessing, or ask the user to split into separate commits if it seems like the diff is doing too much.

## Step 4: Write `message`

- Imperative mood, present tense: "add", "fix", "remove" — not "added", "adds", "fixing".
- Lowercase after the colon, no trailing period.
- Concise: aim for the whole line (`type(scope): message`) to stay under ~72 characters, ideally under 50.
- Describe *what* the commit does, not *how* it does it internally.

## Step 5: Output

Reply with the commit message in a code block by itself so it's easy to copy:

```
feat(payment): add retry logic with exponential backoff
```

If the change is genuinely too large or mixed for one line to describe honestly, say so briefly and offer either a slightly longer message or a suggestion to split the commit — don't stretch a single line to cover unrelated changes.

## Examples

Input: "mkcommit — fixed the null pointer crash when a user has no avatar set, in profile page"
Output:
```
fix(profile): handle missing avatar without crashing
```

Input: "mkcommit\n\ndiff --git a/docs/README.md b/docs/README.md\n... (added install instructions)"
Output:
```
docs(readme): add installation instructions
```

Input: "mkcommit — bumped lodash to 4.17.21, updated eslint config, reorganized the utils folder"
Output: (flag as mixed)
```
chore(deps): bump lodash to 4.17.21
```
Note: this also touches eslint config and reorganizes utils/ — consider splitting into separate commits, or let me know if you'd like a single message that covers all three.
