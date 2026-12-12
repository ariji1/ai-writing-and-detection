# AI-writing tells: quick cheatsheet

Condensed from `ai-writing-and-detection-research.md` (the "dossier"). Line numbers below point into the dossier.
Tells are **observations, not proof** (dossier L105-112). Never conclude "AI-written" from one tell.

## A. Hard artifacts (near-unambiguous; check these first)

| Artifact | Example / pattern | Dossier |
|---|---|---|
| Chatbot talking to the user | `Certainly!`, `I hope this helps`, `Would you like...`, `let me know`, "here is a ... check before publishing" | L838-930 |
| Unfilled placeholders | `[Your Email Address]`, `[Describe the specific section...]`, `[Article Title 1]` | L991-1113 |
| Tracking params in links | `utm_source=openai`, `utm_source=chatgpt.com`, `utm_source=copilot.com`, `referrer=grok.com` (proves the *link* came via that tool, not that the *prose* did) | L1208-1239 |
| Leaked citation markup | `contentReference[oaicite:1]`, `↩` / `↩²` footnote returns | L1125, L1198-1206 |
| Markdown in non-Markdown medium | `**bold**`, `# heading`, `---` dividers, `[url](text)`, triple-backtick wrappers | L1114-1129 |
| Prompt refusal / cutoff talk | "As an AI language model...", "As of my last knowledge update..." (historical, 2022-23) | L1562-1598 |

## B. Citation audit checklist (L1132-1276)

1. **Resolve every DOI.** Unresolvable DOI, or a DOI that resolves to an *unrelated* paper = hallucination marker (L1146-1163).
2. **ISBN checksum.** Invalid checksum = very likely wrong (L1146-1150).
3. **Book cites need page numbers.** No page, no URL = unverifiable. If pages exist, search the book for the claim's key term; real book + fake page is common (L1165-1183).
4. **Dead links.** Several broken links in a *new* document, absent from the Internet Archive, suggests the link never existed. Rule out paywalls, mangled URLs, truncated copy-paste (L1137-1144).
5. **Does the source say it?** Open it. Resolving is not verifying.
6. **Reference hygiene.** Sources listed but never cited inline; named refs cited but never defined (L1240-1276).
7. **Low PMID / odd identifiers.** A rat-liver paper cited for a Disney list = AI *or* the 2018-2023 VisualEditor PMID bug. Fix either way, don't over-attribute (L1163).
8. **Stale `access-date`** (older than the draft). Weak, older models only (L1631-1635).

## C. Prose tells (durable-ish; weigh by density and co-occurrence)

| Tell | What to look for | Dossier |
|---|---|---|
| Undue significance / legacy | "stands as a testament", "pivotal role", "underscores its importance", "broader trends" | L168-253 |
| Notability / media-coverage padding | "independent coverage", "featured in / profiled in", classifying outlets (trade, regional, national); strongest in mid-2025 to mid-2026 tools | L254-363 |
| Superficial analysis | sentence-final present-participle clauses: "highlighting...", "reflecting...", "ensuring...", "contributing to..."; RAG tools may pin them on a named source that never said it | L364-424 |
| Vague connection | "in connection with", "associated with" instead of a direct fact ("was CEO of"); also "ventured into", "began his career as" instead of "was" (L644) | L425-467 |
| Vague attribution | "Industry reports", "Observers have cited", "Experts argue", "Some critics argue", "several sources" when one is cited, "such as" before non-exhaustive lists | L468-496 |
| Challenges-and-future-prospects outline | formulaic "Despite challenges... continues to..." endings | L497-540 |
| AI vocabulary density | *delve, tapestry, intricate, pivotal, underscore, showcase, fostering, vibrant, enduring, meticulous, interplay, landscape (abstract), testament, garner, align with, boasts*. **Density and co-occurrence matter, one word does not** | L556-631 |
| Copulative avoidance | "serves as / stands as / features / offers / boasts" instead of "is / has" | L634-657 |
| Negative parallelism | "not just X, but Y", "It's not X, it's Y", "rather than" disclaimers | L659-736 |
| Rule of three | triplets of adjectives or short phrases, even in places humans would not flourish | L758-779 |
| Style | Title Case headings, bold overuse, inline-header bullet lists, emoji headings, curly quotes | L781-793 |
| Hedging disclaimers (2026) | "does not by itself establish", "should be treated as ... rather than ...", "should not be confused with" | L931-990 |
| Elegant variation | synonym chains instead of repeating the noun (older models) | L1636-1657 |

**Why they happen:** regression to the mean + RLHF smoothing. Specific, odd facts get replaced by generic, positive, important-sounding filler (L158-164). That is the one underlying signal: *less specific, more exaggerated*.

## D. Durable vs historical vs era-dependent

- **Historical (fading; mostly older models):** puffery/travel-guide tone (2023-25, L1544-1560), knowledge-cutoff talk (L1562), "In summary/In conclusion" section wrap-ups (L1572), prompt refusal (L1591), abrupt cut-offs (L1626), stale access-dates (L1631), elegant variation (L1636).
- **Era-dependent:** vocabulary. *delve* peaked 2023-24 and dropped sharply in 2025 (L591-596). The "GPT-6 era" word list at L596 rests on a source tagged `Unreliable source?`; treat as low confidence.
- **Em dashes:** was a tell, now unstable. Vendors suppressed them (GPT-5.1, L1609); an Economist study found only Claude still above professional writers (L1610); suppression itself shifted punctuation toward more commas/periods (L1611). Use only in combination, never alone.
- **Still current (per dossier, as of Oct 2026):** Markdown, AI edit summaries, hedging disclaimers about sources, vague connection phrasing, undue emphasis on primary-source identification (L116-122).

## E. Signs that do NOT indicate AI (L1523-1537)

Perfect grammar; mixed casual/formal register; "bland" prose; "fancy"/academic prose; transition words in isolation; unsourced content; weird wikitext/HTML artifacts (usually tool bugs); correct complex formatting.

## F. Signs that point to human authorship (L1496-1520)

- Text predates 30 Nov 2022 (ChatGPT launch). Caveat: raw-token beta users existed ~2021 (L1500-1504).
- Author can explain their own choices and supply the real source (L1506-1508).
- Plain syntax humans favour: "is/has" phrasing, plain words (*wrote, used, died*), superlatives ("the first", "the only"), intensifiers (*very, perhaps*), wordy "in order to / the fact that" (L1514-1519).
