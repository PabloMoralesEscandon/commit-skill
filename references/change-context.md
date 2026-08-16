# Change Context

Use this reference when the message must be derived from repository state, a
diff, an issue, or an existing commit.

## Establish the Applicable Convention

Check sources in this order:

1. The user's explicit instructions.
2. Repository instructions such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`,
   or a commit guide.
3. Machine-enforced rules in hooks, continuous integration,
   `commitlint.config.*`, `.commitlintrc*`, `package.json`, and Git commit
   templates.
4. Recent history for stable patterns.
5. The generic rules in `message-rules.md`.

Do not infer a strong convention from one unusual commit. Inspect enough recent
subjects to identify a repeated pattern. Do not introduce Conventional Commits,
emoji, scopes, issue prefixes, or other syntax unless the repository or user
requires them.

Useful read-only commands include:

```bash
git status --short
git diff --cached --stat
git diff --cached
git log -12 --format='%s'
rg -n "commit|changeset|conventional" \
  AGENTS.md CLAUDE.md CONTRIBUTING* docs .github package.json \
  commitlint.config.* .commitlintrc* .gitmessage 2>/dev/null
git config --get commit.template
```

If `git config --get commit.template` returns a path, read that file. The path
can identify a repository-specific template or a template from the user's Git
configuration.

Adapt the commands to the repository. Do not expose secrets or load unrelated
large files.

## Select the Change

- For a requested commit, treat the staged diff as the commit boundary.
- For a message-only request about staged work, inspect the staged diff first.
- For an explicit request about unstaged work, inspect the named files or
  worktree diff.
- For an existing commit, inspect both its message and patch.
- Use issue or task context only when the user supplies it or the repository
  provides a reliable local reference.

Do not silently include unstaged or untracked changes in a message for the staged
diff. Do not stage files unless the user's request authorizes staging and the
intended set is clear.

## Recover the Purpose

Use evidence from the request, tests, documentation, code comments, and the
before-and-after behavior. Identify:

- the problem or limitation before the change;
- the observable result after the change;
- the reason for the selected approach, when the evidence establishes it;
- side effects, compatibility constraints, or migration needs; and
- the scope that the change does not affect, when that boundary matters.

The diff reliably shows what changed. It does not always show why. If the reason
is unknown, omit it or state only the supported outcome. Never create a plausible
but unsupported rationale.

## Check Commit Coherence

A useful subject should summarize one coherent change. Look for unrelated
features, fixes, refactors, formatting, or generated files in the same patch.

If the changes are not coherent:

1. Do not hide the problem behind a vague subject such as `Update files`.
2. Tell the user which concerns appear independent.
3. Recommend separate commits.
4. Do not restage or rewrite history unless the user authorizes that work.

Continue with one message only when the user requests it or the changes have a
clear shared purpose.
