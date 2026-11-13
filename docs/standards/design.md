# Design

Layout, type, colour and components for every page. Motion is in [motion.md](motion.md). Tags: [O] owner rule, [R] researched, [H] house choice (see [README](README.md)).

## 1. Principles

1. **Phone first** [O]. Most readers are on a phone. Design and check at 390 px before desktop.
2. **Shared by default.** Layout, type, spacing and components come from `/site.css`. A post sets only its palette (§3). A post may add a component only with a reason (§5).
3. **Reading comes first.** Nothing decorative competes with the text column. Each element earns its place.
4. **Complexity is debt.** Fewer components, fewer tokens and fewer breakpoints. Add one only when an existing one can't do the job.

## 2. Layout

| Token | Value | Rule |
|---|---|---|
| `--col` | 44rem | Text column [O]. About 70 characters per line at 17 px, inside the 45–75 range [R: Butterick, *line length*] |
| `--wide` | `min(60rem, 100vw - 3rem)` | Figures, card grids and tables may break out to this width above 700 px [H] |
| `--pad` | 1.5rem desktop, 1.15rem phone | Page side padding [H] |
| breakpoint | **700 px** | The only breakpoint. Below it is the phone layout [H] |

- No horizontal page scroll at 320 px [R: WCAG 1.4.10]. Code blocks and the rare wide table scroll inside their own box.
- No wide tables on phones: they become stacked cards or lists [O].
- Phone screenshots are capped at 360 px wide and centred [O].

## 3. Colour

Each post picks its own palette [O, 12 Nov 2026]. The standard fixes the **roles** and the **contrast each role must reach**, so an agent can pick colours from the post's subject and have the result checked by a script (testing.md §2).

### 3.1 Mode

Dark only for now [H] (see open questions). The background is never pure black, and body text is never pure white, because that causes halation [R: Material dark theme].

### 3.2 Roles and contrast

Contrast is the WCAG 2 ratio. "On" means every background the role is actually used on.

| Role | Used for | Must reach | On |
|---|---|---|---|
| `--bg` | page | OKLCH L 0.14–0.22, C ≤ 0.03 | — |
| `--surface` | cards, contents, code, popovers | 1.08–1.30 : 1 vs `--bg` | — |
| `--line` | decorative borders, rules | 1.3–2.5 : 1 | `--bg` |
| `--line-strong` | functional edges: focus ring, link resting underline, input borders | ≥ 3 : 1 [R: WCAG 1.4.11] | `--bg`, `--surface` |
| `--ink` | body text | 8–14 : 1 [R: AAA ≥ 7; H: cap ≤ 14 against glare] | `--bg`, `--surface` |
| `--title` | H1, strong | ≥ `--ink`, ≤ 16 : 1 | `--bg` |
| `--muted` | meta, captions, source lines | ≥ 4.5 : 1 [R], and ≤ 0.75 × `--ink` contrast so the hierarchy shows [H] | `--bg`, `--surface` |
| `--accent` | subtitle, H2, labels | ≥ 5 : 1 [O] | `--bg`, `--surface` |
| `--link` | links | ≥ 5 : 1 [O], and a visibly different hue from `--ink` and `--accent` (ΔH ≥ 40° in OKLCH, or the same hue with ΔC ≥ 0.06) [H] | `--bg`, `--surface` |
| `--hl` | highlight fill | `--ink` on `--hl` (composited over `--bg`) ≥ 4.5 : 1 [R] | — |
| `--ok` `--warn` `--bad` `--info` | status words, marks | ≥ 5 : 1 as text [O], in their hue bands (§3.3) | `--bg`, `--surface` |
| `--d1`…`--d6` | diagram and chart series | ≥ 3 : 1 vs `--bg` [R: WCAG 1.4.11]; distinguishable under deuteranopia and protanopia simulation [R: Okabe–Ito]. At most 6 | `--bg` |

More rules:

- **Text on a filled mark.** Use white only where white reaches 4.5 : 1 on that fill. Otherwise use `--bg` as the text colour. Compute this per fill [O].
- **Never colour alone** [R: WCAG 1.4.1]. Every status or series also has a word, shape, line style or label.
- **Words match colours** [O]. If a mark is amber, every caption, alt text and annotation calls it "amber".
- **A palette request changes colours only** [O]: never layout, spacing, borders or component shapes.

### 3.3 Picking a palette from the post's subject

Work in OKLCH, so lightness can be tuned without the hue drifting.

1. **Choose the anchor.** It is the colour a reader already links with the subject, such as the hardware's colour, the material, the place or the mood. Write one sentence of rationale in the palette comment. Don't copy a third-party brand's palette wholesale.
2. **Derive the neutrals from the anchor hue `h`** (starting points; tune L only):
   ```
   --bg          oklch(0.17 0.015 h)    --ink    oklch(0.84 0.025 h)
   --surface     oklch(0.22 0.018 h)    --title  oklch(0.93 0.02  h)
   --line        oklch(0.32 0.02  h)    --muted  oklch(0.66 0.02  h)
   --line-strong oklch(0.52 0.03  h)    --accent oklch(0.80 0.10  h)
   ```
3. **Choose `--link`** at L ≈ 0.78, C ≈ 0.10, with a hue at least 40° from `h`. A complementary or analogous hue both work.
4. **Set `--hl`** to `--accent` at about 14% alpha. Higher alpha brightens the fill until body text fails.
5. **Set status and series colours** at L ≈ 0.75, C ≈ 0.12, within these hue bands [H]:
   - `--ok`: 130–160
   - `--warn`: 70–95
   - `--bad`: 15–35
   - `--info`: 230–260
   - `--d1`…`--d6`: spaced ≥ 45° apart, starting from `h`
6. **Run the validator** (testing.md §2). Fix failures by changing **L only**. If that doesn't work, then C. Change the hue last.
7. **Write the palette** into the post as the only page-level CSS, in this form:
   ```css
   :root { /* palette: <anchor> — <one-sentence rationale>. validated <date> */
     --bg: …; --surface: …; …; color-scheme: dark; }
   ```
   Also set `<meta name="theme-color">` to `--bg`.

## 4. Type

| Token | Desktop | Phone | Rule |
|---|---|---|---|
| body | 17px / 1.6 | 16.5px / 1.6 | ≥ 16 px on phone [O, R]; line height 1.5–1.6 [R: WCAG 1.4.12] |
| H1 `.post-title` | `clamp(1.95rem, 4.4vw, 2.75rem)` / 1.1 | — | one per page |
| H2 | 1.5rem / 1.25 | 1.35rem | `--accent` |
| H3 | 1.125rem / 1.3 | 1.06rem | `--title` |
| small, caption | 0.85rem / 1.5 | — | `--muted` |
| `.meta` | 0.75rem mono, uppercase, tracking 0.08em | — | the only all-caps style |

- **Faces.** The system sans and the system mono only [H]. No web fonts, for the speed budget.
- **Scale.** Ratio about 1.25 on desktop and about 1.2 on phone [H, after type-scale convention]. Two weights only: 400 and 620.
- **Headings.** Sentence case [R: Google style]. No skipped levels. More space above than below.
- **Units.** rem, never a fixed root size, so 200% zoom works [R: WCAG 1.4.4].
- **Text wrapping and numbers.** Use `text-wrap` and tabular figures as set out in motion.md §9.

## 5. Spacing, radius, surfaces

- **Spacing scale (rem)** [H]: `0.25 · 0.5 · 0.75 · 1 · 1.5 · 2 · 3 · 4`.
  - Paragraph gap: 1.05em.
  - Section gap: 3rem desktop, 2.4rem phone.
  - Figure margin: 2rem.
- **Radius:**
  - `--r` 12px for cards and banners.
  - `--r-sm` 8px for code and popovers.
  - 4px for inline code.
- **Depth** comes from a lighter surface and a `--line` border, not from shadows. The only shadow is on popovers, which float [R: Material dark elevation].
- **Tap targets** are ≥ 44 px tall [O]. Inline text links are exempt [R: WCAG 2.5.8].

## 6. Components

These live in `/site.css`, and `templates/post.html` uses all of them. Use them as they are. If a post needs something new, add it here first, with a purpose and rules, then build it in `/site.css`.

| Component | Markup | Purpose and rules |
|---|---|---|
| Site header | `header.site-header` | Brand link home, plus nav (Blogs, GitHub, Contact). Same on every page |
| Post head | `.meta` → `h1.post-title` → `.post-subtitle` → `.lede` | Meta reads `<kind> · <date> · ~<n> min`. The subtitle is one line. The lede is at most 4 short lines (content.md §3) [O] |
| Repo link | `a.repo-link` | "Code is public", visible without scrolling, when there is code [O] |
| Contents | `nav.toc` | An ordered list of H2s. Two columns on desktop, one on phone [O] |
| Definition | `dl.def` (Input / Output / Side effects) | Defines the thing early [O]. On a phone each term stacks above its description |
| Note | `aside.note` + `.note-label` | One style only. Use it for an aside that would break the flow. At most one per section [H] |
| Code | `pre > code`, inline `code` | content.md §5. Horizontal scroll inside the block. Never wrap lines |
| Table | `.table` | ≤ 4 columns. Below 700 px it becomes stacked cards (`data-label` per cell) [O] |
| Figure | `figure` + `figcaption` (+ `.source`) | images.md. Wide variant `figure.wide`. Responsive variants via `<picture>`, not hidden duplicates [O: don't download hidden variants] |
| Cards | `.cards` (2–3 children) | Parallel facts side by side. Stacks on a phone |
| Research list | `details.research` | Open on desktop, collapsed on phone [O] |
| Reveal | `button.reveal` + `[popover].reveal-card` | motion.md §6 |
| Highlight | `mark.hl` | motion.md §8 |
| Post footer | `.post-foot` | "Back to top · All posts" [O] |

## 7. Page skeleton

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{Title} — Tushar Pandey</title>
  <meta name="description" content="{120–160 chars}">
  <link rel="canonical" href="https://tusharpandey.com/blogs/{slug}/">
  <!-- og:* + twitter:* per images.md §7 -->
  <meta name="theme-color" content="{--bg}">
  <link rel="stylesheet" href="/site.css?v={date}">
  <style>:root { /* palette: … */ }</style>
  <script type="application/ld+json">{BlogPosting: headline, datePublished, dateModified, author, image}</script>
</head>
<body>
  <header class="site-header">…</header>
  <main><article> post head · toc · sections (<section id> + h2) · research · post-foot </article></main>
</body>
</html>
```

- **One H1, inside `<article>`** [O]. Each H2 sits in a `<section id>` with a `scroll-margin-top`.
- **Inline CSS** is the palette only. Anything else that seems to need page CSS means a component is missing (§6).
- **JS:** none by default. `/reveal.js` loads only when the page uses reveals (motion.md §3).

## 8. Open questions

1. **Light mode.** Should posts be allowed (or required) to offer a light palette via `prefers-color-scheme`? That would double the validation work.
2. **APCA.** Should APCA be added alongside the WCAG 2 ratio? It judges dark themes better, but it isn't a standard yet.
3. **Shared CSS vs canvas review.** The review canvas needs inline CSS [O]. The assemble step should inline `/site.css` into review copies. Confirm that this fits the canvas workflow.
