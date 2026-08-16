---
name: commit-message
description: Draft, review, revise, or validate Git commit messages from a change, diff, staged worktree, or existing commit. Use when an agent must propose a commit subject or body, explain a change in Git history, check a message against repository conventions, or create or amend a commit. Inspect the actual change and local conventions, apply the separately installed ASD-STE100 skill, and keep all agent identities out of Git authorship and attribution.
---

# Writing Git Commit Messages

## Nonnegotiable Rules

1. Describe the change that the commit contains. Do not describe unrelated work.
2. Follow the repository's documented commit convention before the generic style
   rules in this skill.
3. Do not invent rationale, issue identifiers, test results, breaking changes,
   or metadata.
4. Keep Claude, Codex, and every other agent out of the author, committer,
   co-author, sign-off, and attribution fields. The user's configured identity
   is the only identity that an agent can use by default.
5. Draft or review a message without creating a commit unless the user also asks
   to create or amend the commit.
6. Do not stage extra changes to make a proposed message fit the worktree.

## Workflow

1. Determine whether the request is for a message only or also for a Git
   operation.
2. Load only the references that the task requires.
3. Inspect the applicable instructions, history, diff, and user context.
4. Identify one coherent change and its purpose. If the proposed commit contains
   unrelated changes, report that problem and recommend a split.
5. Draft the subject and add a body only when the reader needs more context.
6. Apply the separately installed `$asd-ste100` skill in Agent/Strict mode.
   Preserve technical terms, identifiers, paths, commands, issue keys, and
   trailer syntax. Use STE Compliance mode only when the user explicitly
   requests formal ASD-STE100 compliance. If the skill is unavailable, do not
   claim ASD-STE100 review or compliance.
7. Compare the message with the diff. Remove every unsupported claim.
8. Return only the format that the user requests. Create or amend the commit only
   when the user explicitly requests that operation.

## Reference Routing

- Read [references/change-context.md](references/change-context.md) whenever the
  task occurs inside a repository, or when deriving a message from a diff, staged
  changes, issue, or existing commit.
- Read [references/message-rules.md](references/message-rules.md) for every draft,
  rewrite, or review.
- Read [references/body-and-metadata.md](references/body-and-metadata.md) only
  when the commit needs a body, issue references, breaking-change notices, or
  other trailers.
- Read [references/authorship.md](references/authorship.md) before creating,
  amending, rebasing, cherry-picking, or otherwise changing a commit, or whenever
  identity or attribution is in scope.

Do not load every reference by default. When working inside a repository, always
read `change-context.md`, even when the user supplies a change summary or diff.
Skip it only when no repository context exists and the user supplies the complete
change and any applicable commit convention. Every draft, rewrite, or review also
requires `message-rules.md`.
