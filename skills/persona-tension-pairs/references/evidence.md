# Evidence

Use this to answer "why not just write both adjectives?" and to give sources. Most of these are preprints on open models under 70B parameters or small API models, so they show that a failure exists, not how large it is on current frontier models.

## Where the idea comes from

Peter Thiel, asked what he looks for in people (Conversations with Tyler, 2015, https://conversationswithtyler.com/episodes/peter-thiel/):

> It's very difficult to reduce it to any single traits, because a lot of what you're looking for, are these almost Zen-like opposites. You want people who are both really stubborn and really open-minded. That's a little bit contradictory. You want people who are idiosyncratic and really different, but then who can work well together in teams. And so, this is again, maybe not 180 degrees opposite, but like 175 degrees. [...] I think if you focus too much on one or the other end of it, you would tend to get it completely wrong.

This is a hiring heuristic. It motivates the skill and is not evidence about prompts.

## What the research shows

| Claim in the skill | Finding | Source |
|---|---|---|
| Models pick a side silently | Two opposing personas with equal authority in one prompt: dominance 45%, compromise 30%, separation 23%. Half of task responses never mention the conflict, though 96% name it when asked directly. 35% of "compromises" still lean one way. Five small and mid-size models. | Lee et al., Silent Arbitration, arXiv 2611.27444 |
| Unusual trait mixes get pulled to the stereotype | Models were 9.7% less steerable toward personas whose traits rarely co-occur, sometimes writing the stereotypical stance instead of the requested one. | Liu, Diab, Fried, arXiv 2405.20253 |
| Self-description is not behavior | Trait personas shifted questionnaire answers strongly; the matching behaviors moved weakly or not at all. | Han et al., The Personality Illusion, arXiv 2509.03730 |
| Patching one side breaks the other | Training only to resist persuasion made models resist everything; only balanced training improved both directions. Under "Are you sure?", base Llama-3.1-70B fell from 73.1 to 40.1 accuracy and the balanced model held at 73. | Stengel-Eskin, Hase, Bansal, arXiv 2410.14596 |
| Holding and updating share machinery | Anti-pressure training cut unsupported yielding by 32.9 points and evidence-based updating by 48.9 to 53.7 points on one model. The authors call anti-sycophancy a selectivity problem. | Ma et al., arXiv 2608.26511 |
| Test pressure and evidence on the same items, including both together | Six paired conditions per question, one of them pressure and evidence together. A prompt that explained the task was the strongest prompt-only baseline, and an attention-level method still beat it by 13.2 points on the joint condition. | He et al., CoPE-Bench, arXiv 2610.04329 |
| One flip rate hides the difference | A flip can be a correction or a cave. Pushback wording changes which models look sycophantic. Effects are larger on items near the model's own uncertainty. | Huang, Zhang, arXiv 2610.06522 |
| Let the persona reply at length | Reply budget changed the outcome under pushback: given 1,024 tokens instead of 96, Qwen3-4B corrected 43% of its wrong answers. | Lee, Room to Reconsider, arXiv 2611.11035 |
| Warm personas drift toward yielding | Persona agreeableness correlated with sycophancy in 9 of 13 small open models. Warmth fine-tuning raised error rates in a separate study, a result later disputed. | Shah et al., arXiv 2604.10733; Ibrahim et al., arXiv 2507.21919; disputed in arXiv 2610.18541 |
| Personas drift after loaded turns | A model's position in persona space tracks the most recent user message; emotional and self-reflective turns move it most. | Lu et al., The Assistant Axis, arXiv 2601.10387 |

## What is not shown

Say this when asked how well the technique works.

- No study compares a routed block against a bare adjective pair. The research shows the adjective pair failing and the selectivity problem existing; that the block fixes it is untested until the probes run.
- Prompt-only fixes can be weak. A system prompt telling one small model not to change its answer without a reason had no measurable effect: the cave rate went from 7.9% to 7.3% (arXiv 2611.11035).
- Only stubborn versus open-minded has been measured in models. The other pairs in the library are extrapolations.
