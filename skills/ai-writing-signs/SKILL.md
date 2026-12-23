---
name: ai-writing-signs
description: Spot, explain, and fix the stylistic and structural "tells" of AI-generated text, based on Wikipedia's field guide "Signs of AI writing" (WikiProject AI Cleanup). Use whenever the user asks whether text sounds AI-written, wants a draft audited or "de-slopped", wants AI-sounding prose rewritten to read naturally, wants to know what patterns give away chatbot writing, or asks Claude to write something that avoids AI tells. Also use when reviewing Wikipedia drafts, edit summaries, talk-page comments, or citations for signs of LLM use, and when checking suspicious references (fake DOIs, utm_source=chatgpt.com, oaicite markup). Trigger even if the user never says "Wikipedia", for example "does this read like ChatGPT?", "make this sound less robotic", "clean up the AI-isms", or "which words give away AI?".
---

# AI writing signs

A working version of Wikipedia's "Signs of AI writing" field guide, built from patterns editors observed across many thousands of real AI-generated edits. Use it to audit text, to rewrite text that has the tells, and to write fresh text that doesn't.

The catalog is split across reference files so you load only what you need:

- `references/prose-patterns.md`: content, language, and style tells for any prose. Read this for almost every task.
- `references/technical-and-wiki.md`: markup leaks, citation tells, edit summaries, comments, drafts. Read it when the text is a Wikipedia page or draft, contains citations or markup, or when the user pastes an edit summary or comment.

## The mindset that makes this skill work

**Signs are evidence, not proof.** LLMs learned from human writing, including Wikipedia, so every individual pattern also shows up in human text (editorials, blogs, fan fiction). The reliable signal is a cluster: several different patterns in one passage, especially across categories (vocabulary plus "-ing" analysis plus rule-of-three plus bold lead-in lists). One em dash or one "delve" means almost nothing.

**Your own sense of "this sounds like AI" is weak.** Studies cited by the guide found people who don't use LLMs much do about as well as chance at telling AI text from human text, and automated detectors (GPTZero, Pangram) have non-trivial error rates. So tie every claim to a specific, quotable pattern, state confidence honestly, and never call text "definitely AI." Don't accuse the writer of anything; describe what the text does.

**The surface signs are symptoms.** The guide's key point: the real problems are things like unsupported claims, fabricated or non-verifying citations, invented facts, and promotional or non-neutral framing. Cleaning up the style while leaving those in place just makes the problem harder to see. When auditing, always check for the deeper issues. When rewriting, flag any claim you can't ground in the source material rather than silently polishing it.

**Patterns shift by model era.** The "AI vocabulary" that dominated 2023 (delve, tapestry) faded by 2025; newer models lean on different words and structures, and the newest are often tuned to avoid em dashes, which changes their punctuation profile. Treat the catalog as a snapshot (current to roughly late 2026) and weigh era-specific signs against when the text was probably written.

**Don't over-trigger.** The guide lists indicators that do *not* work (see "False positives" below). Respect them. Wrongly accusing someone of using AI is a real cost.

## Mode 1: Audit ("is this AI-written?", "check this draft")

1. Read `references/prose-patterns.md`. If the text has citations, markup, or Wikipedia context, also read `references/technical-and-wiki.md`.
2. Scan for patterns. Note each hit with a short quote from the text and the pattern name. Prefer the strong, specific tells (leaked chatbot markup, collaborative phrases, placeholder text, fake DOIs, utm_source parameters) over soft stylistic ones.
3. Weigh the evidence: how many distinct patterns, how strong each is, how well they fit a single model era, and whether the genre (press release, school essay, listicle) would naturally produce them.
4. Check the deeper problems: do specific claims have specific support, do the sources exist and say what's claimed, does the text puff up importance without facts, is the tone neutral?
5. Report using the format below.

**Report format**

- **Bottom line:** one or two sentences with calibrated confidence (for example "several independent tells, so likely LLM-assisted" or "only weak signals, can't tell"). Never claim certainty.
- **Evidence:** the patterns found, each with a short quote, grouped by strength (strong, moderate, weak/ambiguous). Use a table or short list; keep quotes brief.
- **Substance check:** unsupported claims, vague attributions, citations worth verifying, anything that would be a problem even if a human wrote it.
- **What would settle it:** concrete checks (verify the DOIs, check the edit history or text age, compare with the author's earlier writing, ask the author to explain a choice).
- **Offer** to rewrite or fix, if relevant.

If the user pastes very little text (a sentence or two), say plainly that there isn't enough to judge and explain which patterns would need more text to show up.

## Mode 2: Revise ("make this sound less AI", "clean this up")

Goal: prose a careful human would write, grounded in specifics. Cosmetic substitution is not enough.

1. Run a quick audit pass to find what's actually there.
2. Fix causes, not words:
   - **Puffery about significance or legacy** → replace with the concrete fact, or cut if there isn't one. "A pivotal moment in the industry" should become what happened, when, and to whom, or disappear.
   - **Trailing "-ing" analysis** ("…highlighting its importance") → cut, or turn into a sourced, attributed statement of fact.
   - **Vague attribution** ("experts argue", "observers note") → name the source, or remove the claim.
   - **"Serves as / stands as / boasts / features"** → "is / has".
   - **Negative parallelism and rule of three** → state the point once, plainly. Keep a triplet only when there really are three things.
   - **Formulaic "Challenges and future outlook" endings, section-closing summaries** → cut unless they carry information.
   - **Inline-header bold lists, title-case headings, emoji, heavy bold, small tables** → ordinary prose or sentence-case headings where a human would use them.
   - **Elegant variation** (rotating synonyms for the same person or thing) → repeat the plain noun or use a pronoun.
3. Do not swap overused words for their synonyms. The guide is explicit that a word being overused does not mean its synonyms are, and a mechanical swap tends to produce new tells. Rewrite the sentence.
4. Keep the writer's meaning and any genuine facts. Never invent specifics to replace vagueness. If a vague sentence has nothing behind it, say so and offer to cut it or ask the user for the real detail.
5. Return the revised text, then a short note of what you changed and which claims need the user's input or verification (unsupported claims, citations you couldn't check).

## Mode 3: Write fresh (avoid the tells from the start)

Apply the catalog as a checklist on your own output, which matters because LLM output, including your own, drifts toward these habits. Habits to watch in yourself: opening with a grand framing sentence, "not just X, but Y", threes everywhere, closing recaps, bolded takeaways, vague "many experts say", and em dashes used where a comma works.

Write the way the guide's "human" signs suggest: specific facts, plain verbs ("is", "has", "wrote", "used"), claims attributed to named sources, varied sentence length, and no editorializing about importance. Prefer a fact over a statement about how important the fact is. Reread the draft against `references/prose-patterns.md` before delivering.

## Quick-reference: strongest tells

Roughly ordered from most to least conclusive:

1. Leaked chatbot machinery: markup like `contentReference[oaicite:…]`, `citeturn0search0`, `grok_card`, `utm_source=chatgpt.com` or `utm_source=openai` in URLs, triple-backtick "wikitext" blocks, stray Markdown in a non-Markdown medium.
2. Text addressed to the user: "I hope this helps", "Certainly!", "Would you like…", "as of my last knowledge update", prompt refusals, placeholder fields left unfilled (`[Year]`, `2026-xx-xx`, `INSERT_SOURCE_URL`).
3. Fabricated references: dead links never archived, invalid ISBN checksums, DOIs that resolve to unrelated papers, book citations with no page numbers that don't verify.
4. Dense clusters of the soft tells (AI vocabulary, significance puffery, "-ing" analysis, negative parallelism, rule of three, "serves as") appearing together, with a style that doesn't match the author's earlier writing.
5. Single soft tells in isolation: weak, do not conclude anything from them.

## False positives: do not treat these as evidence

The guide lists these as ineffective or misleading:

- Perfect grammar (plenty of humans write well).
- Mixing casual and formal registers (common in technical fields, with youth, neurodivergence, or multiple editors).
- "Bland" or "robotic" prose (modern LLM output is usually effusive and verbose rather than sparse).
- "Fancy" or academic vocabulary in general (only the specific listed words are overused).
- Transition words like "Additionally" or "Moreover" in isolation.
- Lack of citations (modern chatbots often add citations, and most uncited Wikipedia text predates LLMs).
- Bizarre wikitext or odd HTML tags (usually browser extensions or tool bugs, not LLMs).
- Correct formatting and templates.
- A single em dash, or even several (a human habit too; and the newest models often avoid them).

Also remember: text written before ChatGPT's public launch (30 November 2022) can be ruled out as AI-generated, and a writer who can explain their choices and mistakes is probably human.

## Scope and limits

- The guide is built on informational/encyclopedic writing. Fiction has its own tells (stock names, "whispering woods" imagery) that this skill does not cover.
- Some signs (markup, citation templates, edit summaries, AfC drafts) are specific to Wikipedia. In other contexts, apply the prose patterns and the universal technical leaks (chatbot markup, tracking parameters, placeholders), and skip the rest.
- This is a judgment aid. It does not produce a score, and it should never be the sole basis for an accusation, a grade, a deletion, or a block.

*Source: patterns adapted and paraphrased from Wikipedia's "Signs of AI writing" advice page by WikiProject AI Cleanup (text available under CC BY-SA). The page is revised often; check it for the latest.*
