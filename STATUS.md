# STATUS — Writing Fiction with Local AI

## What was built

A beginner manual for writing fiction with AI that runs locally on your own
computer, plus a matching static HTML site. Credits Asdale Dynamics, LLC
throughout.

**`docs/` — beginner manual (Markdown)**
- `README.md` — manual index and quick note
- `01-getting-started.md` — pick and run a local AI model (Ollama, LM Studio, KoboldCPP; Llama 3.2 3B, Llama 3.1 8B, Mistral 7B)
- `02-brainstorming.md` — premises, plot outlines, twists, worldbuilding
- `03-character-sheets.md` — essentials, relationships, voice notes, fill-in template
- `04-scene-drafting.md` — scene prompts, marking up drafts, rewriting in your voice, stuck-point toolbox
- `05-keeping-your-voice.md` — what voice means, AI-as-draft-not-final, voice reference, AI telltales, read-aloud check
- `novel-planning-worksheet.md` — printable novel-planning worksheet (one sentence, genre/mood, characters, six-scene outline, twist, worldbuilding rules, voice notes, writing plan)

**`site/` — static HTML site**
- `index.html` — landing page
- `getting-started.html`, `brainstorming.html`, `character-sheets.html`, `scene-drafting.html`, `keeping-your-voice.html` — HTML mirrors of the manual sections
- `worksheet.html` — printable worksheet page (print styles hide navigation)
- `style.css` — shared styles including `@media print` rules

**Root**
- `LICENSE` — MIT License, copyright line `Copyright (c) 2026 Asdale Dynamics, LLC`
- `README.md` — project overview crediting Asdale Dynamics, LLC
- `STATUS.md` — this file

## How to run it

- Read the Markdown: open any file in `docs/` in a text editor or Markdown viewer.
- Read the site: open `site/index.html` in any web browser. No build step, no install, no internet required once downloaded.
- Print the worksheet: open `site/worksheet.html` and press Ctrl+P (or Cmd+P). Print styles hide navigation and keep the form clean on paper.
- Build-check Markdown: `pandoc docs/*.md -o /tmp/out.html` (pandoc available).
- No `.github/workflows` files present, per requirements.

## Verification results

- All Markdown files in `docs/` convert cleanly with pandoc (7/7 OK).
- All internal links in `site/*.html` resolve to existing files (0 broken).
- `style.css` present and linked from every page; `@media print` rules included for the worksheet.
- `LICENSE` line 3 is exactly: `Copyright (c) 2026 Asdale Dynamics, LLC`.
- `README.md` credits Asdale Dynamics, LLC (multiple mentions).
- Secret scan: no API keys, passwords, tokens, or personal data. The only "secret" matches are fictional story-secret examples in the character-sheets/brainstorming sections, which is expected for a fiction guide.
- No `.github/workflows` directory created.

## Known gaps

- No automated test suite or CI (none requested; no workflows added).
- HTML pages are hand-written mirrors of the Markdown, not generated from it; future edits to docs should be mirrored in site/ to keep them in sync.
- The worksheet is printable via browser print; no standalone PDF is generated.
- Local AI runners/models (Ollama, LM Studio, models) are not bundled — the manual tells the user to install them separately.
- Not yet committed to git at time of this status draft (commit is the next step).
