# Images

Diagrams, charts, screenshots, photos, video and share images. Tags: [O] owner rule, [R] researched, [H] house choice.

## 1. Every image

- **Purpose.** Each image makes one point, and the caption says what it is [R: one idea per figure; H].
- **Alt text** [R: W3C alt decision tree]:
  - Decorative images get `alt=""`.
  - Informative images get one sentence, ≤ ~125 characters, that does not start with "image of".
  - Complex diagrams and charts get a short alt plus a long description in the caption or the text, and that description states the numbers [O, R: W3C complex images].
  - Screenshots of text or code: put the text itself in the alt or the body.
- **Words match colours** in the alt text and caption (design.md §3.2) [O].
- **Size attributes.** `width` and `height` are always set, so nothing shifts as it loads [R: web.dev CLS].
- **Loading.** Below-the-fold images get `loading="lazy" decoding="async"`. The first visible image, if it is the LCP element, is never lazy and gets `fetchpriority="high"` [R: web.dev].
- **Variants.** Responsive variants go in `<picture>`/`srcset`, never as hidden duplicates, so hidden variants are not downloaded [O].
- **Credits.** Credit and link the work a design came from, in the prose, the caption and the research list [O].

## 2. Formats and budgets

| Kind | Format | Budget (transfer) | Max displayed width |
|---|---|---|---|
| Diagram, chart | SVG, text as `<text>` | ≤ 30 KB [H] | column or `--wide` |
| Screenshot | PNG, or lossless WebP if smaller | ≤ 150 KB [H] | 360 px phone shots [O]; 1200 px desktop shots |
| Photo | AVIF or WebP, with a JPEG fallback in `<picture>` | ≤ 150 KB [H] | 1200 px (send 2× at most) |
| Video | MP4 H.264, muted, `playsinline`, poster JPEG, `preload="none"` | ≤ 3 MB; poster ≤ 60 KB [H] | `--wide` |
| Share image | PNG 1200×630 | ≤ 300 KB [H] | — |

- Large originals are always re-encoded [O]. Nothing wider than 2400 px is ever committed [H].

## 3. Diagrams

- **Research the form first.** Look at good system-design posts and talks. Don't copy an earlier post's style [O].
- **Source.** Diagrams are text sources (D2 or a generator script) kept beside the post in `blogs/<slug>/build/` and rendered from there, so every change is a diff [O].
- **Colour.** Use the post's `--d1`…`--d6` and status roles only (design.md §3), and pair each colour with a label, shape or line style.
- **Architecture diagrams** [O]:
  - Laid out by hand on a grid.
  - At most about 22 boxes and 14 orthogonal edges.
  - Policies go in a callout band.
  - Show only the failure paths that matter, about three.
  - No UML or mermaid look, and no criss-cross lines.
  - Prefer an illustrated map: few zones, icons, and one numbered path with a verb on each step.
- **Labels and text** [O]:
  - Label things directly; no legends where a direct label fits [R].
  - Text fits inside its box with padding.
  - Text is ≥ 16 px at 1200 px wide and ≥ 14 px **effective** on a phone. Check by rendering at 390 px.
  - Whitespace is under a quarter of the canvas.
- **Two variants.** Every figure has a landscape variant (desktop) and a portrait one (phone), or two stacked parts. Wide screens tap through to full size; phones do not [O].
- **Accessibility.** Each SVG has `<title>` and `<desc>` [O].

## 4. Charts

- **Measured numbers only.** Find the numbers that can be shown and measure them. Don't illustrate claims that weren't measured, and say plainly when something wasn't measured [O].
- **Labelling.** Each chart has a takeaway title (the finding, not the axis names), a source line, `<title>`/`<desc>`, and an alt that states the numbers [O].
- **Colour.** The series colours pass the palette validator on the page background [O] (testing.md §2).

## 5. Screenshots

- **Framing.** Crop to what matters. Annotate with a box or an arrow only where the eye needs help [R].
- **Redaction.** Cover every personal detail with a solid block labelled REDACTED, even when the data is synthetic. Blur can be reversed, so never use it [O, R].
- **Metadata.** Strip it: no tEXt, iTXt or eXIf chunks in a PNG, and no EXIF or GPS in a JPEG [O].
- **Final check.** Look at each screenshot at full size for any text left uncovered [O].
- **Text as text.** Don't screenshot something that could be a code block [R].

## 6. Video

- **Playback.** No autoplay with sound, and no loop over 5 s without controls [R: WCAG 2.2.2].
- **Poster.** The poster frame shows the moment the video is about.
- **Captions.** The caption states what happens in the video, for readers who don't press play.

## 7. Share image

- **Spec.** A PNG drawn from source, in the post palette, at 1200×630 [O]. The source sits beside the post (`og-<slug>.svg`).
- **Safe zone.** Keep title text inside a 10% margin. Title ≥ 60 px tall, at most 2 lines [R: OGP crop behaviour; H: sizes].
- **Tags.** Set `og:type=article`, `og:title`, `og:description`, `og:image` (an absolute URL), `og:image:width`, `og:image:height`, `og:image:alt`, `og:url`, `twitter:card=summary_large_image`, `twitter:title` and `twitter:image` [O, R: ogp.me].
- **Index preview.** The same image is used for the index hover preview (motion.md §5).

## 8. Open questions

1. A shared diagram generator (one script plus a style module for every post) vs a script per post. Shared means less reinvention, but it is a bigger first investment.
2. Should the 360 px phone-screenshot cap also apply to desktop screenshots shown on phones, or should those get their own crop?
