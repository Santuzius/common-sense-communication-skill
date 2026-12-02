# common-sense-communication

An agent skill for how an agent talks with its user: the core answer first, little new material per message, worked examples with small numbers instead of derivations, one question instead of option lists, and silent checks. A second part covers checking the user's own text, formulas or claims: right in substance means right, changes only for real errors.

Written for Claude Code; the `SKILL.md` format is also read by other agents.

## Installation

Clone the repository into the skills folder of your agent, under the skill's name:

```sh
git clone https://github.com/Santuzius/common-sense-communication-skill.git ~/.claude/skills/common-sense-communication
```

For a single project, use `<project>/.claude/skills/common-sense-communication` instead. Start a new session and check that `common-sense-communication` appears in `/skills`.

## Always on

The rules apply to every reply, so loading them on demand is not enough. In Claude Code, import the file into your user-level `CLAUDE.md` with a line of its own: `@~/.claude/skills/common-sense-communication/SKILL.md`. Other agents: add the file to their always-on instructions.

## License

MIT, see [LICENSE](LICENSE).
