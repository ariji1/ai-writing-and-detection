# ai-writing-and-detection

Universal agent skill for **Claude Code**, **Google Antigravity**, and **Codex**, backed by a fully expanded, source-verified **3,007-line / 141-source research dossier** compiled from:

- [`Signs of AI writing`](https://en.wikipedia.org/wiki/Signs_of_AI_writing) (`revid=1385962192`)
- [`Wikipedia:Signs of AI writing`](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (`revid=1391119908` — all 78 sections)
- [`Artificial intelligence content detection`](https://en.wikipedia.org/wiki/Artificial_intelligence_content_detection) (`revid=1390531051`)
- All **141 cited external papers, PDFs, datasets, and articles** (`118` directly fetched/extracted via HTML, PyMuPDF, NCBI `efetch`, Crossref DOI API, and Wayback/ACL Anthology; `23` paywalled/bot-blocked sources documented with exact Wikipedia citation wikitext and open summaries)

---

## Install

### Claude Code

Install globally as a plugin from this repository:

```bash
claude plugin install ai-writing-and-detection --marketplace ariji1/ai-writing-and-detection
```

Or copy the skill directory into `~/.claude/skills/`:

```bash
git clone https://github.com/ariji1/ai-writing-and-detection.git
mkdir -p ~/.claude/skills
cp -r ai-writing-and-detection/skills/ai-writing-and-detection ~/.claude/skills/
```

### Google Antigravity

Copy the skill into your global Antigravity config directory (`~/.gemini/config/skills/`):

```bash
git clone https://github.com/ariji1/ai-writing-and-detection.git
mkdir -p ~/.gemini/config/skills
cp -r ai-writing-and-detection/skills/ai-writing-and-detection ~/.gemini/config/skills/
```

### Codex

```bash
git clone https://github.com/ariji1/ai-writing-and-detection.git
mkdir -p ~/.agents/skills
cp -r ai-writing-and-detection/skills/ai-writing-and-detection ~/.agents/skills/
```

---

## What's Inside

- `skills/ai-writing-and-detection/SKILL.md` — Core evidence rules (detector false-positive limits, Liang et al. non-native bias, Weber-Wulff 14-tool evaluation, durable vs. historical tells), 3 actionable workflows (text/citation audit, truth-preserving prose rewrite, detection/watermark fact-checking), and a verified line-range index.
- `skills/ai-writing-and-detection/references/tells-cheatsheet.md` — Quick lookup tables for hard provenance artifacts (`utm_source=`, placeholders, `oaicite`, leaked markdown), citation audit checklist, prose tells, and signs of human writing.
- `skills/ai-writing-and-detection/references/ai-writing-and-detection-research.md` — Complete 3,007-line research dossier covering all 78 sections of `Wikipedia:Signs of AI writing`, `Artificial intelligence content detection`, claim-vs-source cross-checks, and all 141 referenced sources.

---

## Attribution & License

Wikipedia-derived content is adapted under **CC BY-SA 4.0** from English Wikipedia contributors ([`Wikipedia:Signs of AI writing`](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) and [`Artificial intelligence content detection`](https://en.wikipedia.org/wiki/Artificial_intelligence_content_detection)).
