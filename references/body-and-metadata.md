# Body and Metadata

Read this reference only when a message needs explanatory paragraphs, issue
references, breaking-change notices, or trailers.

## Decide Whether to Add a Body

Add a body when at least one of these facts would otherwise be difficult to
recover from the diff:

- the problem or failure mode that motivated the change;
- an important difference between prior and new behavior;
- the reason for a non-obvious design choice;
- a compatibility, security, performance, or migration consequence;
- an intentionally retained limitation;
- the scope of a fix when the subject could imply a broader change; or
- a repository-required explanation.

Omit the body when the subject and small diff already give sufficient context.
More text does not automatically make a better history.

## Organize the Body

Use this order when each part is relevant:

1. State the prior problem or context.
2. State the new behavior.
3. Explain why this approach was selected.
4. State important consequences or limitations.

Do not add an empty section heading. Prefer short paragraphs over a rigid
template when two sentences are sufficient.

## Add References and Trailers

- Follow the repository's exact trailer names, capitalization, and placement.
- Put issue references and other trailers after the explanatory body.
- Separate the trailer block from the preceding paragraph with a blank line.
- Copy an issue key exactly from reliable context.
- Do not infer that a commit closes an issue. Use a closing trailer only when the
  user or repository context establishes that relationship.
- Do not invent pull request numbers, issue numbers, review links, or sign-offs.
- Use a breaking-change marker only when the change is breaking and the
  repository convention requires that marker.

Example with generic issue metadata:

```text
Reject expired session tokens

Check token expiry before the cache lookup. This prevents cached
sessions from extending access beyond the token lifetime.

Refs: AUTH-241
```

Treat `Refs: AUTH-241` only as an example. A real message must use the local
repository's syntax and a verified issue identifier.

## Keep Attribution Out

Do not add `Co-authored-by`, `Signed-off-by`, `Generated-by`, or similar trailers
for Claude, Codex, an AI system, an agent, or the agent provider. Read
`authorship.md` before any operation that creates or changes a commit.
