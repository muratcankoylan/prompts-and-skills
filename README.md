# prompts-and-skills

Prompts and agent skills I wrote for my own work on AI personas and agent systems, shared under the MIT license.

A skill is a folder with a `SKILL.md` file that an agent loads when a task matches its description. The skills here follow the [Agent Skills](https://agentskills.io) format, so the same folder works in Claude Code, Codex, Cursor, and other agents that read it.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [persona-tension-pairs](skills/persona-tension-pairs/SKILL.md) | Writes opposing traits into a persona prompt so that both hold, such as stubborn and open-minded. It turns each pair into a rule for when each side applies, plus test scenarios that check both sides. | Draft, not benchmarked |

### persona-tension-pairs

Peter Thiel [told Tyler Cowen](https://conversationswithtyler.com/episodes/peter-thiel/) that he looks for people with "almost Zen-like opposites": stubborn and open-minded, idiosyncratic and good in teams. I wanted the same thing in AI personas, and writing both adjectives into a prompt does not get it. Research on conflicting persona instructions shows that models usually pick one side or average the two, often without saying so.

The skill treats the two traits as answers to different inputs. Stubbornness answers pressure and open-mindedness answers evidence, so the prompt tells the persona how to tell the two apart and what to do in each case. It also writes test scenarios for both sides, because a persona that always gives in and one that never does each pass half the tests.

The papers behind it are listed in [references/evidence.md](skills/persona-tension-pairs/references/evidence.md), along with what they do not show. No study compares this kind of prompt against a plain adjective pair, and I have not benchmarked it myself, so run the test scenarios on your own model before relying on it.

## Prompts

None published yet. They will go in `prompts/`, one file per prompt.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add muratcankoylan/prompts-and-skills
```

Or copy a skill folder into your agent's skills directory:

```bash
git clone https://github.com/muratcankoylan/prompts-and-skills.git
cp -R prompts-and-skills/skills/persona-tension-pairs ~/.claude/skills/
```

| Agent | Personal skills | Project skills |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |

## Contributing

Open an issue if a skill fails to trigger, triggers on the wrong task, or gives bad output. Include the prompt you used and what the agent did.

## License

[MIT](LICENSE)
