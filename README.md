# ai-slop

A [Claude Code](https://claude.com/claude-code) skill that **detects and removes signs of
AI-generated writing**. It is based on Wikipedia's field guide
[Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

It catches inflated significance ("stands as a testament..."), AI vocabulary ("delve",
"tapestry", "underscore"), superficial *-ing* clauses, vague attributions, negative
parallelisms, reflexive rules of three, chatbot leftovers ("I hope this helps!"), hedging
disclaimers, formatting tells, and fabricated or placeholder citations. It also warns
against false positives.

## Install

```bash
# personal (all projects)
git clone https://github.com/canndurmaz/ai-slop ~/.claude/skills/ai-slop

# or per project
git clone https://github.com/canndurmaz/ai-slop .claude/skills/ai-slop
```

## Use

The skill triggers on its own for requests like these:

- "Does this README sound AI-written?" (**audit**: findings only, text unchanged)
- "De-slop this blog post" / "make this sound less like ChatGPT" (**rewrite**)
- It also tells Claude to check its own prose before handing it over (**self-check**)

You can also invoke it directly with `/ai-slop`.

## Layout

```
SKILL.md                 # workflow, quick checklist, false-positive guidance, example
references/patterns.md   # full catalogue of signs with word lists, by category and era
```

## Philosophy

Wikipedia's guide warns that hiding the surface signs "could just make detection harder."
This skill aims for *better writing*, not camouflage: it replaces vague, puffed-up claims with
specific facts, or cuts them, and it never invents details to fill the gap.

## Credits and license

The pattern catalogue paraphrases
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
by WikiProject AI Cleanup and other Wikipedia contributors. It is licensed
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), and so is this repository.
