# ai-writing-signs

A skill for AI assistants (built for Claude) that helps you **spot, explain, and fix the telltale patterns of AI-generated writing**.

It is based on Wikipedia's field guide [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), written by the volunteer editors of WikiProject AI Cleanup after reviewing a very large number of real AI-generated edits.

> **Status:** v0.1. The skill validates and packages correctly, but it has not yet been formally tested against a set of example texts. Feedback and test cases are welcome.

## What is a "skill"?

A skill is a folder of plain-text instructions that an AI assistant reads when a task matches the skill's description. Nothing runs on your computer. There is no code, no network access, and nothing to install except the files themselves. You can read every line before you use it.

## What this skill does

Ask your assistant things like:

- *"Does this read like ChatGPT wrote it?"*
- *"Audit this draft for AI tells."*
- *"Clean up the AI-isms in this paragraph."*
- *"Make this sound less robotic."*
- *"Which words and phrases give away AI writing?"*
- *"Check these citations. Some look made up."*

It works in three modes:

| Mode | What you get |
|---|---|
| **Audit** | A calibrated verdict, quoted evidence grouped by strength, a check for deeper problems (unsupported claims, fake citations), and suggestions for what would settle the question. |
| **Revise** | A rewrite that fixes the *cause* of each tell (for example, replacing vague "importance" claims with concrete facts) instead of swapping words for synonyms, plus a note on claims that need verification. |
| **Write fresh** | Drafting with the catalog as a checklist, so the text avoids the common tells from the start. |

## Important principles built into the skill

- **Signs are evidence, not proof.** Every pattern also appears in human writing. The skill looks for clusters of different patterns and never claims certainty.
- **People and detectors are both unreliable.** Studies cited by the Wikipedia guide show humans without much LLM experience do about as well as chance, and detection tools have real error rates. The skill ties every claim to a quotable pattern.
- **The style signs are symptoms.** The real issues are unsupported claims, fabricated sources, and non-neutral framing. The skill checks for those, not just the surface.
- **It lists what does *not* indicate AI** (perfect grammar, formal vocabulary, a lack of citations, and so on), to reduce false accusations.

## Installation

First, get the skill folder: download this repo (green **Code** button, then **Download ZIP**) and unzip it. The skill is the folder `skills/ai-writing-signs/`.

### Claude.ai (web, desktop, mobile)

1. Zip the skill folder so that `ai-writing-signs/` is the top level of the zip:
   ```bash
   cd skills
   zip -r ai-writing-signs.zip ai-writing-signs
   ```
   (On Windows or macOS you can also right-click the `ai-writing-signs` folder and choose "Compress" or "Send to, Compressed folder".)
2. Go to **Settings, Capabilities, Skills** and upload `ai-writing-signs.zip`.
3. Make sure the skill is switched on.

Skill upload availability depends on your plan and your organization's settings.

### Claude Code

Copy the folder into your skills directory:

```bash
# available in all your projects
cp -r skills/ai-writing-signs ~/.claude/skills/

# or only in one project
mkdir -p .claude/skills && cp -r skills/ai-writing-signs .claude/skills/
```

### Any other assistant

The skill is just Markdown. You can paste the contents of `skills/ai-writing-signs/SKILL.md` into a system prompt or custom instructions, and attach the two files in `references/` when you need the full catalog.

## What's in this repo

```
ai-writing-signs/
├── README.md
├── LICENSE
└── skills/
    └── ai-writing-signs/
        ├── SKILL.md                      # workflows, ranking of strongest tells, false positives
        └── references/
            ├── prose-patterns.md         # content, language, and style tells; vocabulary by model era
            └── technical-and-wiki.md     # chatbot markup leaks, citation checks, edit summaries, comments
```

`SKILL.md` is the entry point and is kept short. The two reference files are loaded only when needed.

## Limitations

- The patterns come from **informational and encyclopedic writing**. Fiction has its own tells that are not covered.
- Some sections (edit summaries, AfC drafts, wikitext) are **Wikipedia-specific**. The skill tells the assistant to skip them in other contexts.
- AI writing **changes with every model generation**. The catalog reflects the Wikipedia guide as of late 2026 and will go stale. Check the source page for updates.
- This is a **judgment aid**, not a detector. It should never be the sole basis for an accusation, a grade, a deletion, or a ban.

## Contributing

Issues and pull requests are welcome, especially:

- Test texts (AI-written and human-written) where the skill got it wrong.
- Newer patterns from recent models.
- Corrections where the catalog drifts from the Wikipedia source.

Please keep contributions under the same license (see below).

## Credits and license

The patterns in this skill are **paraphrased and adapted from the Wikipedia page "Wikipedia:Signs of AI writing"** by WikiProject AI Cleanup and the page's many contributors (see its [page history](https://en.wikipedia.org/w/index.php?title=Wikipedia:Signs_of_AI_writing&action=history) for authorship). That text is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Because this repo is a derivative work, it is released under the same license: **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. You may share and adapt it, including commercially, as long as you give credit and license your version the same way. See `LICENSE`.

This project is not affiliated with or endorsed by Wikipedia or the Wikimedia Foundation.
