# Signs of AI writing: full catalogue

A paraphrased digest of
[Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
(WikiProject AI Cleanup). That page is an advice essay, "descriptive, not prescriptive." The
quoted terms are the page's own examples. Some signs are specific to Wikipedia; they are
included because the same habits show up in READMEs, docs, and blog posts.

> "Please do not merely treat these signs as the problems to be fixed; that could just make
> detection harder." Fix the underlying problems: specificity, sourcing, verifiability, neutrality.

Most common signs as of late 2026, per the page: Markdown in non-Markdown contexts, AI-style
edit/commit summaries, hedging disclaimers about source availability, vague
"connection/association" wording, undue emphasis on what a database or listing "identifies",
and chatbot messages left in comments.

---

## 1. Content

LLMs regress to the mean, and RLHF smooths their output, so specific facts turn into generic,
positive descriptions.

### 1.1 Undue emphasis on significance, legacy, broader trends
"stands/serves as", "is a testament/reminder", "a crucial/pivotal/vital/significant/key
role/moment", "underscores/highlights its importance/significance", "reflects broader",
"symbolizing its ongoing/enduring/lasting", "contributing to the", "setting the stage for",
"marking/shaping the", "represents/marks a shift", "key turning point", "evolving landscape",
"focal point", "indelible mark", "deeply rooted", "forms part of the wider",
"[this] distinction matters because".
Variant: a hedge first, then a claim of importance anyway. In biology topics: tangential
ecosystem links and belaboured conservation notes.

**Influence on discussion:** "has shaped conversations/discussions/debate about ...", often
in a rule-of-three list.

### 1.2 Notability, attribution and media-coverage padding
"independent coverage", "local/regional/national media outlets", "music/business/tech outlets",
"trade publications", "cited/featured/profiled in". These echo guideline wording and often
credit sources with analysis they never made.
- **Primary/tertiary identification:** "records/listings/filings identify [X] as ...",
  "is listed in", "their professional profile lists". Stronger when the fact is trivial.
- **Online presence:** "maintains an active/strong digital presence", "social media presence".

### 1.3 Superficial analyses (trailing participle clauses)
"..., highlighting/underscoring/emphasizing ...", "..., ensuring ...",
"..., reflecting/symbolizing ...", "..., contributing to ...", "..., cultivating/fostering ...",
"..., encompassing ...", "..., enhancing ...", "valuable insights", "align/resonate with".
These tack interpretation onto a fact without support. Search-augmented chatbots also pin such
claims on named sources that do not make them.

### 1.4 Vague connection / association
"in connection with", "connected to", "in association with", "associated with", often with
"particularly" or "widely". The text implies a relationship it never states.

### 1.5 Vague attributions and overgeneralization (weasel words)
"Industry reports", "Observers have cited", "Experts argue", "Some critics argue",
"several sources/publications" (when one or two are cited), "such as" before a list that is
actually exhaustive.

### 1.6 Formulaic challenges and future outlook
"Despite its ..., [X] faces several challenges ...", "Despite these challenges",
section titles "Challenges and Legacy", "Future Outlook". The problem is the rigid formula,
not the act of mentioning challenges.

### 1.7 "Awards and recognition" sections
Close to universal in AI-generated biographies and organization pages.

---

## 2. Language and grammar

### 2.1 AI vocabulary
These words cluster together. One or two may be coincidence; many in post-2022 text is
"one of the strongest tells."

**Core list:** Additionally (especially to open a sentence), align with, boasts (meaning "has"),
bolstered, crucial, deep dive, delve, emphasizing, enduring, enhance, fostering, garner,
highlight (verb), interplay, intricate/intricacies, landscape (abstract), meticulous/
meticulously, pivotal, robust, showcase, tapestry (abstract), testament, underscore (verb),
valuable, vibrant.

**By era (approximate):**
- 2023 to mid-2024 (GPT-4): Additionally, boasts, bolstered, crucial, delve, emphasizing,
  enduring, garner, intricate, interplay, key, landscape, meticulously, pivotal, underscore,
  tapestry, testament, valuable, vibrant.
- Mid-2024 to mid-2025 (GPT-4o): align with, bolstered, crucial, emphasizing, enhance,
  enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant.
- Mid-2025 to mid-2026 (GPT-5): emphasizing, enhance, highlighting, showcasing, plus
  notability/attribution phrasing (1.2).
- Mid-2026 on (newer models; the page marks its source as unreliable): challenge, clearer,
  dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize,
  quietly, steady, universally. Also more short sentences of 8 to 20 words.
- Grok tends to overuse: causal, empirical, correlate, underscore.

Caveats: take the lists literally. Overuse of a word does not mean its synonyms are overused.
"Underscore" can be literal, and in music it means incidental score.

### 2.2 Copula avoidance
"serves as", "stands as", "marks", "functions as", "operates as", "represents",
"boasts", "features", "maintains", "offers", "refers to", used in place of "is"/"has".
Use of is/are in academic writing fell by more than 10% in 2023. Don't confuse this with the
present perfect ("has been featured").

### 2.3 Negative parallelisms
- "Not just X, but also Y" / "not only ... but also" / "it's not just ..., it's ..."
- "It's not X, it's Y" / "no X, no Y, just Z"
- "Y rather than X" (the reversed form, common in recent output)

Human listicles that debunk myths use these too, but they are a stereotypical AI tell.

### 2.4 Rule of three
"adjective, adjective, and adjective", "phrase, phrase, and phrase", used by reflex.
Especially telling in short summaries.

### 2.5 Lead sentences that treat a broad title as a proper noun
"**Machine learning in agriculture** refers to ..." where no such named thing exists.

### 2.6 Elegant variation (historical)
Rotating synonyms to avoid repeating a word, caused by repetition penalties. Caveat:
non-native writers are often taught to do this on purpose.

---

## 3. Style and formatting

- Title Case In Headings.
- Overused **boldface**, sometimes as literal `**asterisks**` where Markdown doesn't render.
- Bullet lists with inline headers: `- **Label:** sentence.`
- Wrong heading levels (a level-1 heading for the title, several level-1 headings).
- Emoji at the start of headings or list items.
- Curly quotes and apostrophes in contexts that otherwise use straight ones.
- **Em dashes** (roughly 2022 to 2026): spaced em dashes where a comma, colon, or parentheses
  would fit; formulaic punched-up clauses. Combine with other signs before drawing conclusions;
  some newer models avoid em dashes entirely.

---

## 4. Communication meant for the chat user

### 4.1 Collaborative chatter
"I hope this helps", "Of course!", "Certainly!", "You're absolutely right!", "Would you
like ...", "Is there anything else", "Let me know", "a more detailed breakdown",
"Here is a ...", "a Wikipedia-style article". It can appear in body text or in comments.

### 4.2 Hedging disclaimers
- "[claim] should be treated as [speculative/partial] rather than [definitive/verified]"
- "based on available information", "... does not by itself establish that ..."
- "While specific details are limited/scarce", "not widely available/documented/disclosed"
- "in the provided/available sources / search results"
- "maintains a low profile", "keeps personal details private"
- Older didactic forms: "It's important to note/remember ...", safety and jurisdiction warnings.
- Missing information followed by speculation ("not publicly available ... it is likely
  that ..."). The speculation is often fabricated.

### 4.3 Templates and placeholders left unfilled
`2025-XX-XX`, `INSERT_SOURCE_URL_##`, `INSERT_WEBSITE_URL_HERE`, `PASTE_..._URL_HERE`,
`SOURCE_PUBLISHER`, `example.com/source1`. (Non-LLM templates exist too, so check.)

### 4.4 Instructions left in comments
"<!-- Add/Verify/Confirm ... before publishing -->", "Editor note", "Drafting note",
"... once confirmed/available", "source audit".

### 4.5 Knowledge cutoff and refusals (historical)
"as of my last knowledge update", "Up to my last training update", "As an AI language
model", "I cannot offer medical advice, but ...", "I'm sorry, but ...".

### 4.6 Summary codas (historical but persistent)
"In summary", "In conclusion", "Overall", a "Conclusion" section, or a closing paragraph
that restates the text.

### 4.7 Promotional language (historical, 2023 to 2025)
"boasts a", "vibrant", "rich", "profound", "enhancing", "showcasing", "exemplifies",
"commitment to", "natural beauty", "nestled", "in the heart of", "groundbreaking",
"renowned", "featuring", "diverse array".

### 4.8 Abrupt cut-off
The text stops mid-sentence (an output token limit). It can also be a copy-paste error.

---

## 5. Markup irregularities

- Markdown where the target format isn't Markdown: `**bold**`, `# Heading`, `---` rules,
  `[text](url)` links, and above all fenced code blocks (often labelled `wikitext`).
- Leaked internal citation markup: `contentReference[oaicite:1]`, `【...†source】`, a trailing `↩`.
- References to categories, templates, or files that don't exist.
- Not AI-specific: stray `<span>` tags and editor or translation-tool artefacts.

---

## 6. Citations

- Several dead links that are not in the Internet Archive (a strong sign). Caveats: paywalls,
  library-only access, links mangled by bots or truncated in copy-paste.
- Complete-looking citations whose URL is only the site's homepage.
- ISBNs with invalid checksums; DOIs that don't resolve, or resolve to an unrelated paper.
- Nonexistent journal issues, or authors who were dead at the publication date.
- Book citations with no page number, for claims the book doesn't contain.
- Odd reference usage: the same reference reused after every sentence, a real source paired
  with an irrelevant link, named references that are declared but never used.
- Tracking parameters: `utm_source=openai`, `utm_source=chatgpt.com`, `utm_source=copilot.com`,
  `referrer=grok.com`. These prove a chatbot was used to *find* the link, not that it wrote the text.

---

## 7. Edit, commit and PR summaries

Templated summaries were rare before 2023. Watch for:
- First-person narration: "I revised the section to ...".
- Canned assurances: "ensured that ... adheres to", "refined", "enhanced", "enriched",
  "streamlined", "improved clarity and flow", "in compliance with [guidelines]", "neutral tone".
- "Preserved/retained/avoided" statements: "Revised X to improve Y while preserving Z."
- Citation overemphasis: "added verified information with reliable, independent sources."
- Itemized parameter-by-parameter changelogs.

Terse human-style summaries ("ce", "fix typo", "add source for X") point the other way.

---

## 8. Discussion and review comments

Misquoted policies or invented shortcuts; Markdown subheadings in a reply; claims of
"carefully reviewed"; apologies for any inconvenience that "may have" been caused; "If there
are specific issues, please point them out"; dismissing concerns as "speculation" while
demanding "concrete" evidence; a clerk-like, customer-service tone.

---

## 9. Other contextual signs

- **Style shift:** flawless prose that doesn't match the author's other (especially pre-2022)
  writing, or a style that changes with each year's model.
- **Canned profile pages:** "Welcome To My Page!", "About Me", "My Interests", "Let's Connect!".
- **Model differences:** ChatGPT and Grok add broad context; Gemini and Claude are terser.
- **Bias:** Western-centric framing; hallucination is more likely for less-represented
  languages and topics.

---

## 10. Signs of human writing

- Text written before **30 November 2022** can be ruled out as LLM output.
- The author can explain specific editorial choices. A URL that looks fabricated may just
  be a typo.
- Plain syntax and words: "there is a", "it has a"; "wrote" not "authored"; "moved" not
  "relocated"; "used" not "utilized"; "tried" not "attempted"; "died" not "passed away".
- Concrete superlatives ("one of the best", "was the first"); qualifiers ("very", "perhaps",
  "tends to"); wordy but natural constructions ("in order to", "the fact that", "all of the").

---

## 11. Ineffective indicators (do not rely on these)

"False accusations of AI use can drive away new editors and foster an atmosphere of
suspicion." Before you accuse anyone, check yourself for confirmation bias.

Not reliable alone:
- perfect grammar or spelling;
- a register that mixes casual and formal, or clinical and emotional;
- "bland", "robotic", or "academic" prose in general (only *specific* words count);
- transition words on their own ("Additionally", "Consequently", "Notably");
- missing citations (huge numbers of human-written pages lack them);
- strange markup from editors or translation tools; correct markup;
- identical paragraphs across pages (boilerplate or transclusion).

**Detectors** (GPTZero, Pangram, etc.) beat chance but have real error rates and are easy to
fool with paraphrasing. **Humans** are poor judges: in studies, ordinary readers were at or
near chance. Heavy LLM users did much better (about 90% caught, 3.3% false positives).
