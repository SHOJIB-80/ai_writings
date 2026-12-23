# Technical, citation, and Wikipedia-specific patterns

Contents: Communication meant for the user · Markup · Citations · Edit summaries · Comments · Drafts and user pages · Miscellaneous behavioral signs · Human signs · Verification tips

Several of these are *unambiguous* (leaked machinery, placeholders, fake identifiers). The speedy-deletion criterion G15 on Wikipedia relies only on the most objective ones. Ordinary style signs are never enough on their own.

## Communication meant for the user

- **Collaborative phrases:** "a Wikipedia-style article", "I hope this helps", "Of course!", "Certainly!", "You're absolutely right!", "Would you like…", "is there anything else", "let me know", "here is a…", "check/verify before publishing". May appear in article text or in hidden comments (`<!-- -->`), including leftover drafting notes and style instructions to the user.
- **Phrasal templates and placeholders:** fill-in-the-blank text the user forgot to complete ("[Entertainer's Name]", "(Add your channel URL here)", "[Year]", "Evidence to be supplied: [...]"). Distinguish from legitimate non-LLM article templates.
- **Infobox comments** saying to add content if sources are found, or to upload images. Check first that the comment isn't standard template boilerplate.
- **Date placeholders:** `2026-xx-xx` or `2025-XX-XX` in citation access-date (rarely date) fields. Searchable with a regex like `20[0-9][0-9]-(XX|xx)-(XX|xx)`.
- **URL placeholders:** strings like `INSERT_SOURCE_URL_1`, or subpages of `example.com` (`example.com/source1`, `/article`, `/news`) in citations or tables.
- **Hedging disclaimers, cutoff statements, refusals, subject lines:** see prose-patterns.md. Email-style subject lines at the top of pasted text are also a tell.

## Markup irregularities

- **Markdown where it doesn't belong:** asterisk bold, `#` headings, `---` or `----` dividers, `[text](url)` or reversed `[url](text)` links. Most unambiguous: output wrapped in triple backticks, often labeled `wikitext`. Mixed Markdown plus faulty wikitext is common.
- **Leaked citation internals** (each chatbot differs):
  - ChatGPT: `contentReference[oaicite:1]{index=1}`, `oai_citation`, and `cite`+`turn0search0` style tokens (with invisible Unicode wrappers), including variants for images and news (`iturn0image0`, `citeturn0news0`, `citeturn1file0`).
  - Perplexity-style: `[attached_file:1]`, `[web:1]`.
  - Grok: XML-ish `grok_card` tags after citations.
  - Gemini-style: things like `[cite:1]`, `[start_span]`.
  - JSON fragments like `({"attribution":{"attributableIndex":"X-Y"}})`.
  - Reference-generator placeholders like `generated-reference-identifier`.
- **Nonexistent categories and templates:** invented categories for generic concepts, obsolete or renamed categories (red links), hallucinated templates and template parameters (especially infoboxes).
- **Broken wikitext:** garbled syntax, especially around AfC submission templates.

## Citations

(For Wikipedia, see also "Fictitious references" guidance.)

- **Broken external links** across several citations in a new page, especially if the dead links aren't in web archives. Caution: paywalled or login-gated links may work for others, bots can mangle URLs, and human copy/paste can drop the start or end.
- **Invalid ISBNs and DOIs:** ISBN checksum failures; DOIs that don't resolve.
- **DOIs that resolve to unrelated articles:** plausible-looking scholarly references (real-sounding authors, journals, volumes) whose DOI belongs to a different paper, or whose author died decades before the supposed date.
- **Book citations without page numbers or URLs:** the book exists but the citation can't verify the claim. Also citations with page numbers where the pages don't support the text (search the book for the claimed term).
- **Incorrect reference syntax or irrelevant real sources:** failed attempts to re-use references, correct-looking citations to unrelated papers, the same re-use syntax after every full stop.
- **Footnote arrows `↩`** after footnotes (and `↩2` for repeats).
- **Tracking parameters:** `utm_source=openai`, `utm_source=chatgpt.com`, `utm_source=copilot.com`, `referrer=grok.com` (Gemini and Claude use such parameters less often). Near-definitive proof a chatbot supplied the link, but not proof it wrote the prose, since people also use chatbots just to find sources. Check the edit history.
- **Named references declared but unused** (and the "list-defined reference not used" error). The guide flags this as possibly dated.
- **Outdated access dates** (older models).
- **Overemphasis on presence/reliability of citations in prose:** alluding to coverage without summarizing what it says.

## Edit summaries

AI edit summaries follow rigid "templates" rare before 2023. An AI summary strongly suggests AI-generated edits, since someone unlikely to hand-write a summary but use AI for the harder edit. The more a summary deviates from the formula, or uses ordinary abbreviations ("ce"), the less likely it is AI. Older ones are first-person with emoji, Markdown, or AI vocabulary. Newer ones are exhaustively procedural.

- **Canned assurances of policy compliance:** "ensured… adheres to", refined, enhanced, enriched, streamlined, "in compliance with Wikipedia guidelines/style", neutrality, verifiability, "encyclopedic tone", clarity, flow. Several stacked in one summary is a stronger sign. Humans cite policies too, but tersely and usually to explain to other editors (e.g. "per MOS:OVERLINKING").
- **Procedural mentions of what was kept or avoided:** "preserved", "retained", "avoided", "ensured", "aimed to". Humans rarely report what they didn't change.
- **Overemphasis on sources:** "added sourced information", "added verified content", "improved attribution", "with independent/peer-reviewed sources", instead of saying what content was added.
- **Overemphasis on parameter and template names or markup:** itemizing infobox parameters, "inline citations", "internal links", with raw brackets and equals signs. Exception: recognizable AutoWikiBrowser boilerplate.
- **References to AfC reviewer feedback:** "Addressed reviewer feedback by…", stating the obvious.
- **Chatbot preambles** accidentally left in the summary ("Concise edit summary:", "Claude responded:").
- **Rule of three** inside a summary is an especially strong flag.

## Comments (talk pages, noticeboards, unblock requests)

Text pasted from chatbots into discussions tends to:
- Misquote policies or cite made-up shortcuts (sometimes just "WP"); transclude maintenance banners whenever mentioned.
- Arrive as long comments divided into titled sections (Markdown, plain text, or level-2/3 headings).
- Downplay LLM use ("I put human effort in", "this reflects my thoughts").
- Ask critics what to improve; dismiss concerns about origin as "speculation"; urge critics to focus on content instead of provenance.
- Sound like a clerk or customer service ("carefully reviewed", "apologies for any inconvenience", "if there are specific issues, please point them out and I will resolve them").
Also: emoji and lists in short comments stand out.

## Drafts, user pages, and account behavior

- **"Submission statements" in AfC drafts:** notes to reviewers asserting notability and policy compliance, or AI-disclosure statements.
- **Pre-placed maintenance templates:** a draft with an AfC template already set to "declined" with no reasoning (the model offered to add `{{AfC submission|d}}`); maintenance tags that shouldn't plausibly be there. The creator typically asks why it was declined with no feedback.
- **Canned user pages:** "Welcome To My User Page! / About Me / My Interests / Let's Connect!" with emoji and bold (or Markdown bold attempts).
- **Permissions gaming (one-direction sign only):** many benign-looking AI rewrites across unrelated articles to reach an edit-count threshold. Rapid AI editing alone is not evidence of gaming; suspected gaming makes the edits suspect for AI.

## Miscellaneous behavioral signs

- **Pronounced shift in writing style:** unexpectedly flawless prose compared with the person's other writing, especially if that other writing predates November 2022. Also, a long-time AI user's text tends to track successive model generations (2023 edits look like 2023 output, 2025 like 2025). The reverse holds: unchanged style from pre-LLM days suggests the newer text is less likely AI.
- **Mismatch of English variety** (for example an Indian writer using American English on an Indian topic) can hint at a tool normalizing the text. It's weak on its own.

## Signs of human writing

- Text added before 30 November 2022 can safely be ruled out. Tools like Who Wrote That? and WikiBlame find when text was inserted.
- Ability to explain editorial choices and errors (the right link, the real passage, a plausible typo).
- A consistent style stretching back before LLMs.

## Verification tips

- Check every DOI and ISBN; search for a quoted term inside a cited book.
- Look at edit history to see whether a flagged citation was added separately from the prose.
- Compare with the author's earlier comments and edits.
- Ask the author to explain a specific choice instead of jumping to conclusions.
- Prioritize checking sentences that contain AI signs against their sources; source verification is slower than spotting signs but more reliable.
- Remember detector tools (GPTZero, Pangram) are secondary evidence at best, and a high detector percentage alone is not grounds for deletion.
