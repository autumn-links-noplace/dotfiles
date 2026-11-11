---
name: Conventional Commits
description: Use when writing, reviewing, or creating Git commit messages, including Conventional Commits prefixes, scopes, and breaking-change footers.
---

# Conventional Commits

Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) as the default for new commit messages, unless the user or explicit project instructions specify a different convention. Existing unprefixed history alone is not a reason to rewrite history or abandon this default.

## Message format

```text
<type>(<optional-scope>): <short description>

<optional body>

<optional footers>
```

- Use `feat` for a feature and `fix` for a bug fix. Common additional types: `docs` for documentation, `test` for tests, `refactor` for behavior-preserving code changes, `perf` for performance, `build` or `ci` for build or automation changes, `style` for formatting, and `chore` for other maintenance. These additional types are conventions, not requirements of the specification.
- Use a brief scope only when it adds useful context, such as `feat(metronome): add rhythms and accents`.
- Write a clear, concise imperative description; aim for roughly 50 characters in the whole subject when practical. Do not sacrifice clarity to meet a rigid limit.
- When useful, add a body separated by a blank line explaining motivation, important tradeoffs, or consequences. Wrap prose near 72 characters when practical.
- Mark a breaking change with `!` before the colon and/or a `BREAKING CHANGE: <description>` footer. Describe migration consequences in the body or footer when needed. Do not mark ordinary internal changes as breaking merely because behavior changes.
- Include issue references or other trailers when relevant or requested. Do not invent references, release versions, or sign-offs.

## Workflow and safety

1. Follow the user's requested scope and inspect the status and relevant diff, including staged changes, before proposing or creating a commit. Do not include unrelated user work without authorization.
2. Choose the type based on the primary change. Prefer separate coherent commits when practical and authorized; do not split or rewrite history just to fit a label.
3. Create a commit only when the user has authorized it. Do not amend, rebase, force-push, or otherwise rewrite history without explicit permission; never assume permission to push.
4. Report the commit identifier and any relevant verification gaps. Conventional Commit types can support release automation, but do not assume automation or a version bump is configured.
