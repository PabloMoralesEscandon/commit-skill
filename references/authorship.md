# Authorship and Attribution

Use these rules before an agent creates, amends, rebases, cherry-picks, or
otherwise changes a commit. They also apply when a user asks about authorship,
co-authorship, sign-off, or attribution.

## Identity Rule

Only the user is the author of work committed through the agent. Agent assistance
does not make the agent an author or co-author.

Never add Claude, Codex, OpenAI, Anthropic, an AI system, a bot, or a generic
agent identity as:

- the Git author or committer;
- a `Co-authored-by` trailer;
- a `Signed-off-by` identity;
- a `Generated-by`, `Assisted-by`, or similar attribution; or
- an author in release notes or other metadata created as part of the commit.

Do not add these identities even when a tool, template, or prior agent message
suggests doing so.

## Use the User's Configured Identity

For a normal commit, let Git use the user's existing configuration. Do not set or
replace `user.name`, `user.email`, `GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`,
`GIT_COMMITTER_NAME`, or `GIT_COMMITTER_EMAIL` to represent the agent.

Before creating a commit, check identity only when it is not already known:

```bash
git config --get user.name
git config --get user.email
```

If Git has no usable identity, stop before committing and ask the user to
configure or provide their identity. Do not invent a name or email address. Do
not change global Git configuration without an explicit request.

Do not use `git commit --author` by default. Use an explicit human author only
when the user directly requests that identity and the operation is consistent
with repository policy.

## Co-authors and Sign-offs

Do not add a co-author trailer by default. If the user explicitly requires
credit for another human contributor, use only the identity that the user
provides or confirms. Never translate agent participation into human or bot
co-authorship.

A sign-off can be a legal attestation. Add `Signed-off-by` only when the user
requests it or the repository requires it, and only with the user's configured or
explicitly confirmed identity. Never sign off on behalf of the agent or invent a
signatory.

## Create the Commit

For a subject-only message, `git commit -m` is sufficient. For a multiline
message or a message with trailers, write the exact message to a temporary file
and run:

```bash
git commit -F <message-file>
```

Do not interpolate a multiline message into a shell command. Do not use repeated
`-m` arguments to reconstruct paragraphs or trailers. Preserve the reviewed
message exactly, including its blank lines and wrapping.

## Existing Commits

When amending or rewriting an existing commit:

- do not silently replace its author;
- do not add agent attribution;
- inspect existing trailers before changing the message; and
- report an unexpected identity or attribution instead of guessing what the
  user wants removed or retained.

The authorship rule does not authorize history rewriting. Amend or rewrite only
when the user requests that operation.
