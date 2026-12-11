# nimet skills

Skills for AI assistants, taken from systems that run every day inside a trading business.

Each skill here is the working core of a method described in a note on [nimet.ai](https://nimet.ai): what the problem was, what was built, and where it broke. The note explains the reasoning. The skill lets you try it.

## Skills

| Skill | What it does |
|---|---|
| [evidence-before-done](evidence-before-done/SKILL.md) | Stops the assistant from saying "done" before it has checked the result and shown you what it saw. |

More will be added as the notes are published.

### Status of `evidence-before-done`

Checked on three trap scenarios: a save tool that writes nothing, a publish tool that leaves the old page live, and a converter that drops a row. The assistant caught all three with and without this skill, in an environment that already had a similar rule. The skill's effect on its own has not been measured yet.

## How to use one

Each folder is one skill: a `SKILL.md` file with instructions the assistant reads when the situation comes up.

Add the folder to the assistant you use, following its own documentation for skills. With Claude Code, a personal skill lives at `~/.claude/skills/<skill-name>/SKILL.md`.

Then work as usual. The skill applies itself when its trigger appears; for `evidence-before-done`, that is any moment the assistant is about to say that something is finished.

## What these are, and are not

These are test versions: one file, self-contained, free to use and change. They carry the method, not a full setup. Business-specific data (prices, fees, templates, names) has been removed on purpose.

## License

MIT. See [LICENSE](LICENSE).

`evidence-before-done` is adapted from the `verification-before-completion` skill in [obra/superpowers](https://github.com/obra/superpowers), also MIT; its copyright notice is kept in the license file.
