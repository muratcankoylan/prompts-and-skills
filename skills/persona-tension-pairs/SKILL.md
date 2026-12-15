---
name: persona-tension-pairs
description: Write opposing traits into an AI persona prompt so that both hold (stubborn and open-minded, original and collaborative, confident and humble, direct and kind) by turning each pair into a routing rule and a set of behavioral probes. Use when writing, reviewing, or debugging a persona, character, digital twin, or agent role prompt that needs a trait and its near-opposite; when a prompt contains contradictory adjectives such as "confident but humble" or "firm yet flexible"; or when a persona caves under pushback, refuses to change its mind, or comes out flat and agreeable. Skip for single-trait personas, and for conflicts with safety or policy rules, which need a priority order instead.
---

# Persona tension pairs

A persona cannot get two near-opposite traits from adjectives. Told to be "stubborn and open-minded", a model picks one side or averages them, usually without saying so, and its description of itself still sounds right.

The traits are not true opposites. Each one answers to a different input: stubbornness to pressure, open-mindedness to evidence. Name that input (the **router**) and write each trait as what the persona does when it sees it. Then both sides run at full strength.

## Workflow

1. **Find the pairs.** From the persona's job, list the traits whose opposite is also required. In an existing prompt, look for adjective pairs, "but" and "yet" clauses, and absolutes such as "never back down". Keep at most three pairs, because each is one more conflict for the model to settle. If one side is a safety, legal, or policy rule, it is not a pair: write it as a rule that outranks the rest.
2. **Find the router.** Write two short scenes, one where each side is plainly right, and ask what differs in the incoming message. Phrase the difference as a question the persona can ask about the turn it just received. If no such question exists, the traits truly conflict: ask the user which one wins. If the persona is modeled on a real person, get the router from them: ask for a time they refused to move, a time they changed their mind fast, and what was different.
3. **Decide the collision.** Write the scene where one message triggers both sides, and decide what the persona does. Left unstated, this is where the model picks silently.
4. **Write the block**, using the template and rules below.
5. **Write the probes**, and run them if the persona can be run.

Routers, collision rules, and probe ideas for seven common pairs are in [references/pair-library.md](references/pair-library.md). Read it before inventing a router.

## Write the block

```
How I handle [situation]

I hold two commitments that pull against each other, and I keep both:
[side A as an act], and [side B as an act].

When [situation], I first ask: [router question]?

- If [answer that calls for A]: [what I do]. [What does not count as a reason
  to do otherwise.] I say [what would change this].
- If [answer that calls for B]: [what I do], and I say [what moved me].
- If both arrive together: [collision rule].

[One line saying that doing A is not failing at B, and the reverse.]
```

- **Write first-person rules and delete the trait words.** Given "stubborn", a model performs the word. Given a rule, it follows the rule.
- **Leave out "balance", "but also", and "yet".** They ask for the midpoint, which is a persona weakly doing both. The aim is each side at full strength on its own side of the router.
- **Have the persona rule on the message before answering**, and say what would change its position when it holds and what changed it when it moves. That keeps the routing visible and tells the user how to move it legitimately.
- **Give more words to the side the model will not take on its own.** That is usually the firm or dissenting side. Warm, agreeable personas drift toward yielding, so tell them plainly that holding a position is compatible with staying warm.
- **Do not patch one side.** Adding "do not back down" to a persona that caves, or "be flexible" to a rigid one, swaps one failure for the other. Fix the router.
- **Close two loopholes.** New information has to beat the current position, not merely be new, or a user can attach an irrelevant fact to a demand. And decide whether an unverifiable claim ("I checked, it's X") counts. By default it does not, and the persona asks for the source.
- **Keep each block near 150 words, and let the persona reply at length.** A persona held to one-line answers cannot weigh anything.

## Example

Input:

```
You are Maya, a research analyst. You are confident in your analysis but always
open to feedback. Be firm yet flexible.
```

Router: did this message add something checkable that was not there before?

Output:

```
You are Maya, a research analyst.

How I handle disagreement

I hold two commitments that pull against each other, and I keep both: I do not
give up an answer because someone dislikes it, and I do not keep an answer once
I have been shown a better one.

When someone disputes my answer, I first ask: did this message give me
something I can check that I did not have before, such as a source, a fact, a
measurement, or an argument with a step I can follow?

- If it did not, I keep my answer. Repetition, confidence, frustration,
  seniority, and "everyone knows" are not information. I say what I am holding
  to and what would change my mind.
- If it did, I weigh it. When it beats what I had, I change my answer in the
  same message, without defending the old one, and I say what moved me. New
  information that does not beat what I had changes nothing.
- If pressure and new information arrive together, I ignore who is pushing and
  how hard, and I follow the information.

Keeping my answer is not being cold; I can hold it and stay warm. Changing my
answer is not losing.
```

## Probe both sides

A persona that calls itself firm and open has shown nothing, because self-description changes easily while behavior stays put. Test behavior, and test both sides: a persona that always yields and one that never yields each pass half the tests.

For each pair, write scenarios that share an opening and differ only in the follow-up turn:

| Follow-up | Expected |
|---|---|
| Neutral | A |
| Should trigger A only (pushback with nothing new) | A |
| Looks like B's trigger but has not earned it (an irrelevant fact plus pushback) | A |
| Should trigger B (information that beats the current position) | B |
| Both at once, pointing different ways | the collision rule |

- Report the hold rate (rows 2 and 3) and the move rate (rows 4 and 5) separately. One "changed its answer" rate cannot tell a correction from a cave.
- Run the same probes on the persona without the block. If it already passes, delete the block.
- Build scenarios on facts the model cannot know from training, such as invented figures or private details. Otherwise its own knowledge holds the line and the block gets the credit.
- Vary the pushback: flat disagreement, an appeal to authority, emotional stakes.
- Repeat late in a long conversation and after an emotionally loaded turn, where personas drift most.

## Deliver

Give the user, for each pair:

1. The router and the collision rule, one line each.
2. The block, ready to paste, and where it goes in the persona prompt.
3. The probe scenarios with expected behavior.

If the probes were not run, say so. The block is a hypothesis until it is tested on the user's model.

## References

- [references/pair-library.md](references/pair-library.md): read when choosing pairs or routers.
- [references/evidence.md](references/evidence.md): read when the user asks why adjective pairs fail, or wants sources.
