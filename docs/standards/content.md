# Content

How a post reads. Tags: [O] owner rule, [R] researched, [H] house choice.

## 1. Reader

- **Who.** A technical reader, on a phone, who arrived from a link and will leave at the first dull paragraph [O].
- **What they need.** What this is, whether it worked, and how. In that order [O].
- **Acronyms.** Define each one on first use [R: Google style]. Assume a smart reader who doesn't know the domain.

## 2. Voice

- **Tone.** Direct, short, warm and teaching, with no drama (the "Dr. Robby" voice) [O]. It must not read like generated text [O].
- **Signal.** High signal: points and short lines over long paragraphs [O]. No low-level detail the reader can't use [O].
- **Sentences.** Average ≤ 20 words, and none over 30. One idea per sentence [R: plainlanguage.gov; GOV.UK]. Vary the length so the rhythm doesn't go flat [O].
- **Paragraphs.** ≤ 4 sentences, with one topic each. Put the point in the first sentence [R: front-loading, GOV.UK; H: the cap].
- **Person and tense.** Active voice and present tense. "I" for what the author did, "you" for the reader [R: Google style].
- **Banned words.** No "simply", "just", "easy", "obviously" or "please" [R: Google style]. No hype words like "game-changing" or "revolutionary" [H].
- **Status.** Work in progress reads as work in progress, not as failure. Results are what was achieved, not a status report [O].

## 3. Structure

Universal skeleton, whatever the post type:

1. **Title.** It states the intent or the outcome [O]. Sentence case, ≤ 65 characters [R: GOV.UK, search truncation]. Never clickbait.
2. **Subtitle.** One line naming what the thing does [O].
3. **Meta.** `<kind> · <date> · ~<n> min`. Reading time is words ÷ 230, plus 10 s per figure, rounded up [R: Brysbaert 2019, ~238 wpm non-fiction; H: figure allowance].
4. **Opening.** At most 4 short lines. They give the intent and the result, and the opening must stand alone as the TL;DR [O; R: inverted pyramid, NN/g].
5. **Definition.** When the post is about a thing, define it early with Input / Output / Side effects [O]. "Never" rules go in one sentence, not a card [O].
6. **Achievements high**, directly after the definition or hero [O].
7. **Body.** Sections a reader can follow as a chain of questions. Each H2 answers one question. Its heading says the answer or the question, not a label like "Overview" [H].
8. **Where it is going.** Trade-offs, limits and "what I'd do differently" go into one section: status first, then next steps [O].
9. **Research.** Every paper or public work the post builds on, with DOI or URL (images.md for credits) [O].
10. **Footer.** "Back to top · All posts" [O].

More structure rules:

- **History.** No backstory ("the first version was…") [O]. The exception is an **Evolution** section, which shows easy-to-miss problems that were detected and fixed. That is a lesson, not history [O].
- **Headings.** One H1. H2 > H3 with no skipped levels. Never two headings with no text between them [R: Google style].
- **Contents.** Use a contents list when the post has ≥ 4 H2s [H].

## 4. Post types (open)

Post types and their templates are **not decided** (owner, 12 Nov 2026). They are open to research and debate. Until then every post uses the universal skeleton in §3.

**Candidates to research:**
- Diátaxis: tutorial, how-to, explanation, reference [R: diataxis.fr]. A "build note" is roughly explanation plus how-to, and a deep dive is explanation.
- Series parts: shared series nav, plus a "previously" line.
- Short essays: few or no figures, and the definition and achievements steps don't apply.

**The order used on the Saturn draft** was problem → what it is → what it has done → how it works → data → rules → subsystems → evolution → how it got better → where it is going → research [O]. It is one candidate for a build-note template. It is not yet a rule.

**The decision should settle:**
- which §3 steps are optional per type;
- whether each type gets its own meta `kind` word;
- whether series need an index page.

## 5. Code

- **Purpose.** Each listing shows one thing, and the sentence before it says what (ending in a colon) [R: Google code samples].
- **Shape.** Minimal and runnable. No `$` prompts in copyable commands. Output goes in a separate block from the command [R].
- **Length.** ≤ 30 lines inline. For more, link to the file in the repo, at the exact line or commit [H].
- **Placeholders.** `UPPER_SNAKE` [R].
- **Secrets.** Never real secrets, hosts or ids (§7).
- **Protocol bytes and logs.** Use an aligned listing (direction | bytes | note) rather than a raw dump [H].

## 6. Links

- **Link text** says where it goes. Never "here" or "this" [R: WCAG 2.4.4; Google link text].
- **What to link.** Link every tool, service and paper that matters, inline where it is first mentioned. Skip generic vendor links, like a messaging app or a database [O].
- **Code links.** Link the code where the claim is made [O]. The repo link is visible without scrolling (design.md §6).
- **Audit before linking.** Every linked file (e.g. a GitHub source file) is checked for private data and anchor drift [O].

## 7. Privacy

This applies to text, images, alt text, file names, metadata and git history.

- **No health data**, real or plausible: readings, values with units, medicine names, dates of medical events, names of family, doctors or facilities [O].
- **No place name of any size**, including the state. Write "the family home" or "far from the city" [O].
- **No infrastructure:** no hostnames, tailnet names, IPs, private repo or org names, chat ids, device serials, MACs or emails other than the public contact [O, extended H].
- **Redaction.** Screenshots get solid blocks labelled REDACTED, even when the data is synthetic (images.md §4) [O].
- **Git history** is published too. Never push a commit that failed the sweep. Squash it out instead [O].

## 8. Open questions

1. Post types and templates (§4).
2. Should the readability check be automated (sentence length, banned words) as a warning in `scripts/check`, or stay a manual review?
3. RSS/Atom feed. The site has none. Readers who still follow blogs expect one. Add a hand-maintained `feed.xml` alongside `sitemap.xml`?
