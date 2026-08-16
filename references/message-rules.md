# Commit Message Rules

Use these rules for every commit-message draft, rewrite, or review. Repository
rules take priority when they intentionally specify a different format.

These rules incorporate the applicable guidance from Tim Pope's *A Note About
Git Commit Messages* and Chris Beams's *How to Write a Git Commit Message*.
Treat this file as the complete operational reference. Do not browse or retrieve
the source articles while writing a commit message.

## Subject

- Write one concise summary line.
- Aim for 50 characters or fewer. Treat 72 characters as the generic maximum.
- Capitalize the first word unless a repository convention or literal identifier
  requires another form.
- Use the imperative mood: `Add`, `Fix`, `Prevent`, `Remove`, or `Refactor`.
- Do not end the subject with a period.
- Name the concrete outcome or affected behavior.
- Keep essential identifiers exact.

Test the mood by completing this sentence:

> If applied, this commit will `<subject>`.

For example, `Prevent duplicate refresh requests` fits the sentence. `Fixed
refresh requests` does not.

Do not waste the subject on low-information phrases such as `Make changes`,
`Various fixes`, `Work in progress`, or `Address feedback`. State what the change
does. A repository-required prefix counts toward the line length.

## Subject and Body Boundary

Use a subject alone when it gives a future maintainer enough context. When a body
is necessary, put exactly one blank line between the subject and body.

Correct:

```text
Reject expired session tokens

The API previously accepted a token until the cache refreshed. Check the
token expiry before the cache lookup so revoked access cannot continue.
```

Incorrect:

```text
Reject expired session tokens
The API previously accepted a token until the cache refreshed.
```

Git tools use the first line as the subject. The blank line preserves the
subject-body distinction in logs, rebases, patches, and email workflows.

## Body

- Wrap prose at 72 characters.
- Explain the prior problem, the resulting behavior, and the reason for the
  change when those facts are not obvious.
- Focus on what changed and why. Leave routine implementation detail to the diff.
- Record non-obvious consequences, constraints, or tradeoffs.
- Use present tense and direct constructions unless another tense is necessary
  for accuracy.
- Separate paragraphs with blank lines.
- Use bullets when they make independent facts easier to scan. Use a hanging
  indent for wrapped bullet text.
- Keep URLs, code, commands, stack traces, and other unbreakable literals intact
  when wrapping would corrupt them.

Do not turn the body into a file-by-file narration. Do not copy the diff into
prose. Do not claim that tests pass unless the result is known and the repository
expects test results in commit messages.

Read `body-and-metadata.md` when a body or trailers are needed.

## ASD-STE100 Pass

After the technical content is correct, apply the separately installed
`$asd-ste100` skill in Agent/Strict mode. Use STE Compliance mode only when the
user explicitly requests formal ASD-STE100 compliance. This commit-message skill
does not duplicate ASD-STE100 grammar or vocabulary rules.

During that pass:

- preserve the imperative subject;
- preserve the subject and body length limits;
- preserve all Git and repository syntax;
- preserve code, identifiers, issue keys, and trailers; and
- reject a wording change that alters technical meaning.

Do not claim formal ASD-STE100 compliance unless the separate skill and its
required authoritative sources support that claim.

## Final Review

Confirm that:

- the subject completes the imperative-mood test;
- the subject identifies the change rather than the agent's activity;
- every statement is supported by the change or supplied context;
- a body starts after one blank line and adds useful context;
- prose wrapping follows the selected repository convention;
- terminology stays consistent; and
- no agent identity or generated-by attribution appears.
