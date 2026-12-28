# prompts-and-skills

Prompts and agent skills I wrote for my own work on AI personas, agent systems, and creative projects, shared under the MIT license.

A skill is a folder with a `SKILL.md` file that an agent loads when a task matches its description. The skills here follow the [Agent Skills](https://agentskills.io) format, so the same folder works in Claude Code, Codex, Cursor, and other agents that read it.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| [persona-tension-pairs](skills/persona-tension-pairs/SKILL.md) | Writes opposing traits into a persona prompt so that both hold, such as stubborn and open-minded. It turns each pair into a rule for when each side applies, plus test scenarios that check both sides. | Draft, not benchmarked |
| [riff](skills/riff/SKILL.md) | Turns “make it unique” into a concrete change you can try on a rough draft. You can also take the first turn and ask for a constraint. | Draft, not benchmarked |
| [rallying-rhetoric](skills/rallying-rhetoric/SKILL.md) | Writes speeches and calls to action that name the difficulty, build rhythm through repetition, and give each listener a part to play. | Draft, not benchmarked |

### persona-tension-pairs

Peter Thiel [told Tyler Cowen](https://conversationswithtyler.com/episodes/peter-thiel/) that he looks for people with "almost Zen-like opposites": stubborn and open-minded, idiosyncratic and good in teams. I wanted the same thing in AI personas, and writing both adjectives into a prompt does not get it. Research on conflicting persona instructions shows that models usually pick one side or average the two, often without saying so.

The skill treats the two traits as answers to different inputs. Stubbornness answers pressure and open-mindedness answers evidence, so the prompt tells the persona how to tell the two apart and what to do in each case. It also writes test scenarios for both sides, because a persona that always gives in and one that never does each pass half the tests.

The papers behind it are listed in [references/evidence.md](skills/persona-tension-pairs/references/evidence.md), along with what they do not show. No study compares this kind of prompt against a plain adjective pair, and I have not benchmarked it myself, so run the test scenarios on your own model before relying on it.

### riff

![An engraved moth with eyes in its wings sits between Serendipity on the left and Idiosyncratic on the right. Follow the near miss that caught your eye. Build the piece around a quirk you usually hide. Which beautiful accident would you make twice?](assets/riff/serendipity-idiosyncratic-wide.webp)

I kept asking models to make things “unique,” and the word gave them nothing to work with. Sometimes I wanted to see familiar material differently. Other times I wanted the model to leave me the part I was looking forward to making.

Riff gives you [25 words and phrases](skills/riff/references/words.md) for those distinctions, each paired with a request specific enough to change the work. Take an essay you've rewritten a dozen times. **Negative space** asks what a reader could infer from the sentences on either side of a cut. A **palimpsest** lets the old wording show through the new one, like “I hoped” under “I knew.”

In a session, Riff hands you a rough fragment to edit instead of a finished proposal, then builds on whatever you change. If you want the first move, ask for a constraint and write the idea yourself.

Try either of these with Riff installed.

```text
I saved every draft of one essay. Show me two different things
“unique” could mean for it and give me a rough cut I can change.
```

```text
I saved every draft of one essay. Use negative space to give me
one constraint. I want to write the opening myself.
```

Riff is a prompting skill with no stages, scorecards or data collection. The [research note](skills/riff/references/agency.md) explains why editing more tells us little on its own about enjoying the work.

### rallying-rhetoric

Give it an audience, what they're up against, and what you want them to do next.

```text
The storm closed our library for six months. We reopen on Saturday.
Write a one-minute speech asking neighbors to help us put 8,000 books
back on the shelves before the doors open.
```

## Prompts

[Claude security investigation on macOS](prompts/claude-macos-security-investigation.md) asks an agent to review Claude Desktop, Claude Code, and their integrations on your Mac. It separates what each component could access from what the evidence shows it read, stored, or sent. The review starts in read-only mode and requires your approval for active tests.

[Soulless Soul](prompts/soulless-soul.md) asks a creative collaborator to challenge your brief, call out clichés, and defend the details it loves. Open **Raw** on GitHub to copy the prompt with its tags intact.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add muratcankoylan/prompts-and-skills
```

Or clone the repository and copy the folders you want into your agent's skills directory.

```bash
git clone https://github.com/muratcankoylan/prompts-and-skills.git
cp -R prompts-and-skills/skills/persona-tension-pairs ~/.claude/skills/
cp -R prompts-and-skills/skills/riff ~/.claude/skills/
cp -R prompts-and-skills/skills/rallying-rhetoric ~/.claude/skills/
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
