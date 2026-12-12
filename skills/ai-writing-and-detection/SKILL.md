---
name: ai-writing-and-detection
description: >
  Editorial and analytical guide to AI-generated writing: how to spot AI tells, audit
  citations for hallucinations, rewrite prose so it reads human without inventing facts,
  and judge claims about AI-text detectors and watermarks against primary evidence. Backed
  by a 141-source dossier (Wikipedia "Signs of AI writing", AI content detection, Liang et al.
  non-native bias, Weber-Wulff 14-tool test, Taloni paraphrase drop, SynthID, GLTR, DetectGPT,
  RAID). Use when the user asks whether text is AI-written, how reliable AI detectors
  (GPTZero, Turnitin, Pangram, Originality.ai) are, whether a student or writer was falsely
  accused, to audit references for fake DOIs / utm_source=chatgpt.com / placeholders / oaicite
  leaks, to humanize, de-AI-ify or edit robotic prose (puffery, negative parallelisms,
  "serves as", rule of three, delve/tapestry vocabulary), or to fact-check watermarking and
  detection claims. For stripping metadata, C2PA, invisible Unicode or statistical watermarks
  use remove-ai-marks instead.
---

# AI writing and detection

Editorial + evidence guide. Full dossier: `references/ai-writing-and-detection-research.md` (3,007 lines). Quick tell tables: `references/tells-cheatsheet.md`.

**Boundary with `remove-ai-marks`:** that skill is a service client for stripping watermarks, C2PA/EXIF metadata and invisible Unicode. This skill diagnoses, audits, edits and fact-checks. If the task is "clean the file/metadata/watermark", hand off to `remove-ai-marks`. Do not promise detector evasion here: edit for quality and truth, and say detectors are unreliable either way.

## Core evidence rules (state these before judging any text)

1. **Detectors are not proof.** Never call text "AI-written" on a detector score alone. Even the Wikipedia guide says not to rely solely on GPTZero/Pangram; they beat chance but have non-trivial error, and break under paraphrase, markup/spacing changes and unseen models (dossier L128-135; RAID, L1985).
2. **Non-native bias (Liang et al., *Patterns* 2023).** Seven GPT detectors averaged **61.3%** false positives on non-native English essays (Stanford HAI reports 61.22% of 91 TOEFL essays; 97% of them flagged by at least one detector, 19% by all seven), while near-perfect on US-born essays (L1777, L1787, L2200).
3. **Weber-Wulff et al. (2023), 14 tools.** Tools were "neither accurate nor reliable" (L1767). Via MIT Tech Review: ~96% accurate on human text, 74% on plain ChatGPT output, **42%** once lightly tweaked (L2724). **Unverified:** the oft-quoted "all below 80%, only 5 above 70%" is not in any abstract the dossier scraped (L1767, L1889). Cite it as "reported", not confirmed.
4. **Paraphrasing collapses detection (Taloni et al., *Eye* 2023).** Reported: Originality.AI 91.3% on GPT-4 text, dropping to 27.8% after Undetectable.ai. **Both figures are unverified in the dossier** because the scraped abstracts were empty (L1845-1846, L2123). MIT TR independently reports tools struggling with lightly rearranged/paraphrased text (L1816).
5. **False positives hit real people.** Turnitin claims <1%, which Vanderbilt computed as ~750 wrongly flagged papers out of 75,000 in 2022 (L1784); WaPo's small test saw ~50% (L1774); Common Sense Media 2024: 20% Black, 10% Latino, 7% White students falsely flagged (L1779). Texas A&M-Commerce: a professor asked ChatGPT to detect AI; it cannot (L1785). OpenAI withdrew its own classifier in July 2023 (L1815).
6. **Humans are poor detectors too.** Cheng et al. 2025: no better than chance (L143). Fiedler & Döpke: 57% (AI) / 64% (human) on German theses (L144). Murray & Tersigni 2024: only **35%** of 20 writing instructors judged all four essays correctly (L2930). Exception: frequent LLM users (Russell et al.) hit 90% with 3.3% false positives (L145). Confirmation bias is the main risk.
7. **Durable vs historical tells.** Hard artifacts (placeholders, `utm_source=chatgpt.com`, `oaicite`, Markdown leaks, fake DOIs, chatbot talk to the user) stay reliable. Puffery, knowledge-cutoff talk, "In conclusion" wrap-ups, em dashes and specific vocabulary (*delve*) are era-bound and fading (L1540-1660, L591-596). Em dashes are now contested (L1600-1625).
8. **Tells are density signals.** One word or one dash means nothing; many co-occurring tells in post-2022 text is the signal (L589). Human writers also use them (L105). Ineffective alone: perfect grammar, mixed register, "bland" or "fancy" prose, transitions, unsourced claims (L1523-1537).
9. **Fixing the signs is not fixing the problem.** The guide warns that treating tells as the problem "could just make detection harder"; the real risk is unverified or generic content (L109-112).

## Workflow A: audit text and citations

1. **Triage artifacts first** (cheap, near-conclusive): `Certainly!`, `I hope this helps`, `[Your ...]` placeholders, `**bold**`/`#` Markdown in plain-text media, `oaicite`, `↩`, `utm_source=openai|chatgpt.com|copilot.com`, `referrer=grok.com`. `utm_source` proves a link came through that tool, not that the prose did (L1217). See cheatsheet §A.
2. **Audit every citation** (cheatsheet §B): resolve each DOI and confirm it matches the title/authors/venue; check ISBN checksum; require page numbers for books and grep the claim in the book; flag links dead in the Internet Archive; confirm the source actually says the claim. Hallucinated DOIs often resolve to an unrelated paper (L1152-1163).
3. **Scan prose tells** (cheatsheet §C): undue significance/legacy puffery, superficial "-ing" analysis, vague attribution, vague "associated with", copulative avoidance (*serves as, boasts, features* for *is/has*), negative parallelism (*not just X, but Y*), rule of three, formulaic "Despite challenges..." endings, AI-vocabulary density.
4. **Weigh, then report** per finding: tell, quoted span, line/location, strength (hard artifact / strong / weak), and the innocent explanation. Check "signs of human writing" (cheatsheet §F) and ineffective indicators (§E) before concluding.
5. **Verdict language:** "shows N hard artifacts and M co-occurring tells; consistent with LLM involvement" or "insufficient evidence". Never "this is AI" from prose style alone. If a person is accused, recommend asking them to explain their choices and show sources (L1506-1508), and note non-native and neurodivergent false-positive risk.

## Workflow B: rewrite / de-AI-ify prose without inventing claims

1. **Keep the facts, change the form.** Do not add dates, names, numbers, quotes or sources that are not in the input. If a sentence is generic filler with no fact behind it, delete it rather than inventing detail (Humanizer-style rewrites: "nestled within the breathtaking region" becomes "a town in the Gonder region", L2783-2792).
2. **Replace puffery with the underlying fact.** "Stands as a testament to its enduring legacy" becomes the concrete event, date or effect, or goes.
3. **Restore plain verbs:** *serves as / boasts / features / offers* to *is / has*; *utilize, relocate, attempt* to *use, move, try* (L1514-1519).
4. **Unwind negative parallelisms** into the positive claim; **break rule-of-three lists** to the real number of items; drop trailing "-ing" analysis clauses unless a named source says it.
5. **Name vague attributions** ("experts argue") with a verifiable source, or cut them. Never fabricate the source.
6. **Cut meta-talk and hedging boilerplate:** "does not by itself establish", "should be treated as... rather than..." (L931-990), section-ending summaries, chatbot pleasantries.
7. **Vary rhythm, not just vocabulary.** Synonym-swapping word lists alone is the weakest fix, and word lists drift by model era (L591-596). Prefer specific, concrete, slightly uneven human prose; repeat a noun instead of an elegant-variation chain (L1636-1657).
8. **Verify:** diff against the original and confirm every fact survives and none was added. Say plainly that the result is edited for quality, not guaranteed to pass any detector.

## Workflow C: fact-check detection and watermarking claims

1. **Find the primary source** (paper, vendor doc), not the news summary. The dossier's per-source digests list venue, date, design and what the abstract does and does not say (Part IV, L1908-2867).
2. **Check the number against the abstract.** Known gaps: Weber-Wulff 80%/70% quote and Taloni 91.3%/27.8% unverified (see rules 3-4); Kirchenbauer abstract does **not** claim the watermark stays "highly accurate" under paraphrase (L1834); attack taxonomy (homoglyph, tokenization) is not in the abstract (L1854). The cross-check table is at L1885-1907.
3. **Match claims to scope.** Detector accuracy depends on text length, domain, model, paraphrase and threshold. A vendor "<1% false positives" claim and an independent "~50%" test can both be true on different samples (L1773-1774).
4. **Watermarks:** Kirchenbauer "green token" statistical watermark (L1832-1834); SynthID-Text in *Nature*, Oct 2024, ~20M Gemini responses, quality preserved, detection needs no LLM access (L1866-1867, L2125); attacks and spoofing can degrade or forge marks (L1849-1854, L2843). Watermarks only work if the generator cooperates; they say nothing about unmarked text.
5. **Mark confidence:** confirmed (primary source read), reported (secondary only), unverified (dossier says it could not check). Part V lists 23 sources the dossier could not fetch (L2868-3007); do not cite their content as verified.
6. If the claim is newer than the dossier (scrape dated 2026-12-13), look it up live rather than extrapolating.

## Line-range map: `references/ai-writing-and-detection-research.md` (3,007 lines)

| Lines | Content |
|---|---|
| 1-37 | Title, scope, verification ledger (118/141 sources fetched, 23 blocked), TOC |
| **Part I** 38-827 | Wikipedia *Signs of AI writing* + guide, lead and sections 1-4 |
| 50-83 | Mainspace article summary, media coverage, impact |
| 84-125 | Guide lead, scope, "signs vs underlying problem", most common signs Oct 2026 |
| 126-153 | §1 Caveats: detectors (128-136); human detection ability (137-152) |
| 155-547 | §2 Content: mechanism 155-166; significance/legacy 168; notability/media 254; superficial analysis 364; vague connection 425; vague attribution 468; challenges outline 497; awards 541 |
| 548-793 | §3 Language: AI vocabulary 556 (era shifts 591-597); copulatives 634; negative parallelisms 659; proper-noun leads 737; rule of three 758; §4 Style 781 |
| 794-827 | Appendix: shortcuts, policies, studies cited in §1-4 |
| **Part II** 828-1728 | Wikipedia guide §5-18 |
| 836-1113 | §5 Messages to the user: collaborative 838; hedging disclaimers 931; placeholders 991 |
| 1114-1131 | §6 Markup irregularities (Markdown, `oaicite`) |
| 1132-1276 | §7 Citations: broken links 1137; invalid DOI/ISBN 1146; DOI to unrelated paper 1152; book pages 1165; reference misuse 1184; `utm_source` 1208; unused refs 1240 |
| 1277-1387 | §8 Comment indicators 1277; §9 Edit summaries 1296 |
| 1388-1495 | §10 Misc: style shift 1390; canned pages 1441; differences between LLMs 1477; biases 1486 |
| 1496-1522 | §11 Signs of human writing |
| 1523-1539 | §12 Ineffective indicators |
| 1540-1660 | §13 Historical indicators: puffery 1544; cutoffs 1562; summaries 1572; refusal 1591; em dashes 1600; cut-offs 1626; access-date 1631; elegant variation 1636 |
| 1661-1728 | §14-18 See also, notes, references 1681, further reading |
| **Part III** 1729-1907 | *AI content detection* article breakdown |
| 1757-1798 | Accuracy: Weber-Wulff 1761; false positives 1769-1788; false negatives 1789 |
| 1799-1835 | Text detection: GLTR/DetectGPT 1803; institutions 1810; case studies 1819; watermarking 1830 |
| 1836-1855 | Anti-detection: *Eye*/Taloni 1841; watermark attacks 1849 |
| 1856-1870 | Image, video, audio, SynthID 1864 |
| 1885-1907 | Claim vs evidence cross-check table |
| **Part IV.A** 1908-2309 | Sources idx 2-73 (index 1912-1982; digests 1983-2296; summary 2297) |
| 1985, 1990, 1995 | S2 RAID; S3 Russell (frequent users detect AI); S4 "delve" (Juzek & Ward) |
| 2010-2030 | S7/S10 GLTR; S11 Kirchenbauer; S12 Weber-Wulff arXiv; S13 Pangram |
| 2080, 2110, 2120 | S23 GPTZero accuracy; S31 Weber-Wulff DOI; S35 Taloni (empty abstract) |
| 2125, 2175, 2180, 2200 | S36 SynthID-Text (*Nature*); S47 Murray & Tersigni DOI; S48 Shane/Fortune; S53 Stanford HAI |
| 2260-2285 | S67 Kirchenbauer PMLR; S68 DetectGPT; S70 Liang PubMed; S71 Taloni PubMed |
| **Part IV.B** 2310-2867 | Sources idx 74-141 (reading guide 2316) |
| 2413-2436 | S84 TechCrunch on Wikipedia guide; S86 tropes.fyi; S87 "delve" Wayback |
| 2449-2456, 2552 | S88/S99 Common Sense Media; S89 EdWeek (bias vs Black students) |
| 2602-2656 | S109 Texas A&M; S110 Liang PMC; S111 Taloni PMC; S113 Kobak vocabulary; S114 Cheng (detectors and humans) |
| 2682-2729 | S120 Purdue/Turnitin; S121 Rolling Stone; S123 chatbot styles; S124 MIT TR (Weber-Wulff 96/74/42); S125 SynthID open-source |
| 2740-2860 | S126-S141: Guardian, Verge Humanizer (2783), THE, Turnitin false positives 2802, UC Davis 2811, Vanderbilt 2821, Wired arms race 2831, Wired watermarks broken 2843, Wired plug-in 2853 |
| **Part V** 2868-3007 | 23 blocked/paywalled sources: Murray & Tersigni 2926-2930; Economist 2944; NYT Kriss 2974; WaPo em dash 3004 |
| `tells-cheatsheet.md` | Artifact table, citation audit checklist, prose tells, durable vs historical, ineffective/human signs |

Read the dossier by line range (`Read` with offset/limit), not whole: it is ~370 KB.
