# Commit Message Skill

A Claude Code and Codex skill that helps coding agents write commit messages that
make Git history easier to understand and maintain.

## Intent

This skill makes an agent inspect the actual change and the repository's local
conventions before it writes a commit message. The result identifies one coherent
change, uses a concise imperative subject, and adds a body only when future
maintainers need context about what changed and why.

The skill also sets a strict authorship boundary: only the user can be the author
of work committed through the agent. Claude, Codex, and other agents must never
appear as an author, committer, co-author, signatory, or generated-by attribution.

This skill does **not** contain ASD-STE100 rules. It expects a separate
[ASD-STE100 skill](https://github.com/PabloMoralesEscandon/asd-ste100-skill)
to be installed. The commit-message workflow applies that skill after the message
is technically accurate. Keeping the two skills separate prevents duplicated
language rules and lets each agent load only the guidance required for its task.

## What the Skill Contains

[`SKILL.md`](SKILL.md) is the compact entry point. It defines the workflow,
nonnegotiable rules, and reference routing. Detailed guidance is split so an
agent reads only what it needs:

- [Change context](references/change-context.md) explains how to inspect local
  conventions, diffs, history, and commit coherence.
- [Message rules](references/message-rules.md) defines the subject, body, and
  final-review rules derived from the main source articles.
- [Body and metadata](references/body-and-metadata.md) covers optional bodies,
  issue references, and trailers.
- [Authorship](references/authorship.md) protects the user's identity and keeps
  every agent out of commit attribution.

[`agents/openai.yaml`](agents/openai.yaml) contains Codex-facing interface
metadata: the display name, short description, and suggested default prompt
shown in skill-selection interfaces. It does not contain the skill's behavioral
instructions, and Claude Code does not use it; both agents get the actual
workflow from `SKILL.md`.

## Installation

Install both this skill and the separate ASD-STE100 skill. If ASD-STE100 is
already installed, do not clone it again.

### Claude Code

```bash
git clone https://github.com/PabloMoralesEscandon/commit-skill \
  ~/.claude/skills/commit-message
```

Claude Code adds commit and pull-request attribution by default. To keep Claude
out of commit authorship and all generated-by attribution, merge this setting
into `~/.claude/settings.json`. Do not replace unrelated existing settings:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

This user-level setting applies to every Claude Code project. An empty `commit`
removes the Claude co-author trailer, an empty `pr` removes pull-request
attribution, and `sessionUrl: false` prevents a Claude session trailer. See the
[Claude Code attribution settings](https://code.claude.com/docs/en/configuration#attribution-settings).

### Codex

```bash
git clone https://github.com/PabloMoralesEscandon/commit-skill \
  ~/.agents/skills/commit-message
```

Codex detects skills in `~/.agents/skills` automatically. If the skills do not
appear, restart Codex.

## Usage

Examples:

```text
Write a commit message for my staged changes
Review the message in .git/COMMIT_EDITMSG
Draft a subject and body for this diff
Commit these staged changes with a clear message
```

The first three requests produce or review text only. The final example also
authorizes a commit. It does not authorize staging unrelated changes, changing
Git identity, or adding the agent as a co-author.

## Main References

The commit-message guidance is based principally on:

- Tim Pope, [A Note About Git Commit Messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- Chris Beams, [How to Write a Git Commit Message](https://cbea.ms/git-commit/)

## License

MIT — see [LICENSE](LICENSE).
