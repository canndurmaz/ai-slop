---
name: ai-slop
description: Detect and fix "AI slop", the telltale signs of LLM-generated writing catalogued in Wikipedia's "Signs of AI writing" field guide. Use when the user asks to review, audit, check, de-slop, humanize, or edit text (docs, READMEs, articles, emails, PR descriptions, essays) for AI-sounding prose, or asks "does this sound like AI?" / "is this AI-written?". Covers puffery about significance and legacy, AI vocabulary (delve, tapestry, underscore, pivotal, showcase...), superficial -ing analyses, vague attributions, negative parallelisms, rule of three, copula avoidance, chatbot leftovers ("I hope this helps"), hedging disclaimers, Markdown/formatting tells, em dash overuse, and fabricated or placeholder citations.
---

# ai-slop

Find and remove the patterns that make text read as machine-generated. The source is
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing),
maintained by WikiProject AI Cleanup.

The full catalogue with word lists is in [references/patterns.md](references/patterns.md).
Read it whenever you audit text in detail.

## Core principle

LLMs **regress to the mean**. They replace specific, checkable facts with generic, positive
statements that could describe almost any subject. Each sign below is a symptom of that.
**Fix the substance, not just the words.** If you swap "pivotal" for "important" and leave a
claim with no content, the text is still slop, only harder to spot. A good rewrite is more
specific, more concrete, and shorter.

## Modes

Infer the mode from the request. If it is unclear, default to **Rewrite**.

1. **Audit** ("does this sound like AI?", "review this"): report the findings and leave the text unchanged.
2. **Rewrite** ("de-slop", "fix", "humanize", "clean up"): return the revised text, then a brief list of changes.
3. **Self-check**: when *you* write prose for the user (docs, READMEs, commit/PR text), run the
   quick checklist below on your own draft before you hand it over.

## Workflow

1. **Scan** the text against the categories below. Note each hit with a short quote.
2. **Weigh the evidence.** One or two hits mean little. Clusters are the strong signal: AI
   vocabulary words co-occur, so "where there is one, there are likely others."
   Never call text AI-written on a single weak sign (see *Not reliable* below).
3. **Rewrite** (Rewrite mode) by applying the fixes. Keep the author's meaning, facts, voice and
   formatting conventions. Do not invent facts to replace vague claims. If a claim has nothing
   specific behind it, cut it, or mark it `[specific detail needed]` and tell the user.
4. **Report.** Audit: findings grouped by category with severity (strong / moderate / weak)
   and an overall verdict that says how certain it is. Rewrite: the clean text, then a short list of
   the main changes.

## Quick checklist (the highest-yield signs)

| # | Sign | Typical tells | Fix |
|---|------|---------------|-----|
| 1 | **Inflated significance / legacy** | "stands as a testament", "plays a pivotal role", "marks a turning point", "evolving landscape", "indelible mark", "deeply rooted", "reflects broader trends" | State the concrete fact, or delete the sentence |
| 2 | **AI vocabulary** | additionally, align with, boasts, bolstered, crucial, delve, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate, landscape (abstract), meticulous, pivotal, robust, showcase, tapestry, testament, underscore, valuable, vibrant | Plain words: "has", "shows", "important", or nothing |
| 3 | **Superficial -ing tails** | "..., highlighting its importance", "..., ensuring ...", "..., reflecting ...", "..., contributing to ...", "..., fostering ..." | Drop the clause, or make it a real sentence with a real claim |
| 4 | **Vague attribution** | "experts argue", "observers have noted", "industry reports", "several sources" (with only one cited) | Name the source, or remove the claim |
| 5 | **Copula avoidance** | "serves as", "stands as", "functions as", "boasts", "features", "represents" where "is"/"has" would do | Use "is", "are", "has" |
| 6 | **Negative parallelism** | "not just X, but Y", "it's not X, it's Y", "no X, no Y, just Z", "Y rather than X" | Say what it *is*, directly |
| 7 | **Rule of three** | reflexive triplets: "innovative, dynamic, and forward-thinking" | Keep the one item that matters, or list real items |
| 8 | **Formulaic challenges / outlook** | "Despite its ..., X faces several challenges", "Despite these challenges", "Future Outlook", "Challenges and Legacy" | Name the specific problem, or cut it |
| 9 | **Chatbot leftovers** | "I hope this helps", "Certainly!", "Of course!", "Great question", "Let me know if...", "Would you like...", "Here is a ..." | Delete |
| 10 | **Hedging disclaimers** | "based on available information", "while specific details are limited", "it's important to note", "should be treated as X rather than Y", "maintains a low profile" | Delete, or state plainly what is known |
| 11 | **Summary codas** | "In summary", "In conclusion", "Overall, ..." paragraphs that restate the text | Delete |
| 12 | **Promotional tone** | "nestled in the heart of", "rich heritage", "groundbreaking", "renowned", "diverse array", "commitment to", "natural beauty" | Neutral, factual phrasing |
| 13 | **Formatting tells** | Title Case Headings, bold on every other phrase, "**Label:** text" bullet lists, emoji on headings or bullets, curly quotes in plain-text contexts, `---` dividers | Sentence-case headings, prose paragraphs, sparing emphasis |
| 14 | **Em dash overuse** | spaced em dashes used for "punched-up" asides where a comma, colon, or parentheses fit | Use the normal punctuation. Keep only the dashes that earn their place |
| 15 | **Citation red flags** | dead or invented links, homepage-only URLs, invalid ISBNs/DOIs, `utm_source=chatgpt.com`, `contentReference[oaicite:N]`, `INSERT_SOURCE_URL`, `2025-XX-XX` | Verify every reference. Remove anything you cannot verify and tell the user |

## Not reliable on their own (avoid false positives)

The page warns that false accusations do real harm. These do **not** indicate AI by themselves:
perfect grammar; "bland", "robotic", or formal prose in general; transition words used alone
("Additionally", "Notably", "Consequently"); mixed registers; missing citations; odd markup from
editors or translation tools; text written before **30 Nov 2022** (before ChatGPT). Detectors
such as GPTZero have real error rates, and humans spot AI text at little better than chance.
State your uncertainty honestly.

## Signs of human writing (keep these)

Plain "is"/"has"/"there is"; plain verbs ("wrote", not "authored"; "used", not "utilized"; "died",
not "passed away"); specific superlatives backed by facts ("was the first to..."); natural
qualifiers ("perhaps", "tends to"); idiosyncratic opinions and concrete details; some
repetition of the same word instead of rotating synonyms.

## Rewrite example

**Before:**
> Nestled in the heart of the valley, the town stands as a testament to the region's rich
> heritage. Its vibrant festival not only showcases local crafts but also fosters a sense of
> community, highlighting the enduring importance of tradition. Despite facing several challenges,
> the town continues to thrive. In summary, it remains a pivotal cultural hub.

**After:**
> The town lies in the valley. Its annual festival, held since [year], features local pottery
> and weaving.

*(The claims about "community", "challenges", and "cultural hub" had nothing concrete behind
them, so they were cut. `[year]` marks a detail to take from the source. Never invent it.)*
