# Motion

How the site moves and reacts: six upgrades, plus the rubric each one is checked against. Layout, colour and components are in [design.md](design.md). Colour role names (`--link`, `--hl`, `--surface`, `--line`, `--line-strong`) are defined in design.md §3.2.

Scope (owner, 12 Nov 2026):

| # | Item | Pages |
|---|---|---|
| 1 | Cross-document page transitions | all |
| 2 | Richer index with preview on hover | index |
| 3 | Inline reveals for terms, figure refs and footnotes (replaces `<hoverimage>`) | posts |
| 4 | Link underline that draws in on hover | all |
| 6 | Scroll-driven highlight sweep on key claims | posts |
| 8 | Typography polish | all |

Out of scope: reading progress and sticky contents list (5), diagram lightbox (7), GSAP, smooth scrolling, WebGL, SplitText, custom cursors and marquees.

---

## 1. Principles

1. **It must not feel slow.** No library, no web font, no main-thread work before first paint. Every effect adds to a page that is already complete without it.
2. **Every animation has a purpose.** It gives feedback, shows a state change, or carries the eye from one place to another. If removing it loses nothing, remove it (NN/g purpose test).
3. **Nothing moves the text being read.** Motion stays on things the reader touched or is about to look at. At most one noticeable motion in view at a time.
4. **One easing, three durations.** Every effect uses the same motion tokens (§2).
5. **Progressive enhancement.** Without support, reduced motion or JS, each effect falls back to the current static page and loses no content (§9).
6. **Phone first.** Hover effects only apply under `(hover: hover) and (pointer: fine)`. On phones they become tap, or nothing.

## 2. Tokens

These live once, in `/site.css`:

```css
:root {
  --ease: cubic-bezier(0.2, 0, 0, 1);   /* M3 "emphasized"; also used for exits */
  --t-1: 120ms;  /* hover feedback: underline, colour */
  --t-2: 180ms;  /* reveals: popover, preview image */
  --t-3: 260ms;  /* page transition */
}
```

- Exits run at about 0.6× the enter time (`calc(var(--t-2) * .6)`).
- Scroll-linked animations use `linear`, because the scroll position is the clock.
- No duration over 300 ms. Nothing loops. Nothing autoplays for more than 5 s (WCAG 2.2.2).

**Colour.** This file uses the palette roles from design.md §3.2 only. It never uses raw colours.

## 3. Files and budget

| File | Loaded by | Contents | Budget |
|---|---|---|---|
| `/site.css` | index + every post, `<link>` before the palette `<style>` (design.md §7) | tokens, items 1, 3 (card styles), 4, 6, 8 | ≤ 4 KB gzip |
| `/reveal.js` | posts that use reveals, `defer` | hover/focus open for reveals on fine-pointer devices | ≤ 1.5 KB raw, no deps |
| `/style.css` | index | index layout (item 2) | — |

- Cache-bust with the existing `?v=YYYYMMDDx` pattern.
- No third-party requests. No new fonts.
- Page weight on a phone grows only by `/site.css` (the index preview images are not fetched on phones, §5).

## 4. Item 1: page transitions

**Behaviour.** When you click a post on the index, its title morphs into the post's H1, and the rest of the page cross-fades. Going back runs the reverse.

```css
@view-transition { navigation: auto; }
@media (prefers-reduced-motion: reduce) { @view-transition { navigation: none; } }
::view-transition-group(*) { animation-duration: var(--t-3); animation-timing-function: var(--ease); }
```

- **Names.** Each post gets one unique name, `vt-<slug>`. It goes on that post's title link in the index and on the post's `h1.post-title`, as inline `style="view-transition-name: vt-<slug>"`. With only a few posts, static names are cheap, so no `pageswap` JS is needed.
- **Titles match.** The index link text must equal the post H1, so the morph doesn't jump. The Saturn index entry currently differs ("a health log…" vs "Personal Health System…"). Fix the index.
- **Header.** `.site-header` gets `view-transition-name: site-header`, so it stays put instead of cross-fading.
- **No render blocking.** Do not use `<link rel="expect" blocking="render">`. LCP must not wait on a transition.
- **Support.** Chromium 126+ and Safari 18.2+ animate. Firefox (partial) navigates normally.

## 5. Item 2: index

**Each entry** (`<li class="post">`) has:

```
[title — link, also the transition name]
[subtitle — one line, muted]
[meta — mono: 11 Nov 2026 · Build note · ~9 min]
```

**Preview (desktop only).** On wide, fine-pointer screens (≥ 960 px), a fixed-size panel to the right of the list shows the share image of the hovered or focused entry.

- **Image source.** The URL is set per entry as a custom property, `style="--og:url('/blogs/<slug>/og-<slug>.png')"`. Always use a root-relative path, because a relative `url()` inside a custom property resolves inconsistently between browsers.
- **Phones fetch nothing.** The panel's `background-image: var(--og)` sits only inside `@media (hover: hover) and (pointer: fine) and (min-width: 960px)`. A background image in a media query that doesn't match is never fetched.
- **Reveal.** `clip-path: inset(0 0 100% 0)` → `inset(0)` over `--t-2`, plus opacity. Switching between entries cross-fades over `--t-1`.
- **No layout shift.** The panel's size is reserved (`aspect-ratio: 1200/630`), and the preview never covers the list or sits under the pointer (`pointer-events: none`).
- **Posts without a share image** (ghostlock, no-one-blogs-anymore) show a quiet placeholder: the post's kind in mono on `--surface`. Drawing them a share image is a separate task.
- **Image weight.** If a share image is over 80 KB, use a 600×315 WebP thumbnail instead. Saturn (58 KB) and whoosh (49 KB) are under this.
- **Interaction.** The preview opens on `:hover` and `:focus-within`. It closes 0 ms after leaving. No hover-intent delay is needed, because this is a passive preview, not a popup.

**Phone.** A plain list: title, subtitle, meta. Tap target ≥ 44 px per entry, achieved with padding, not with a bigger font.

## 6. Item 3: inline reveals

Replaces `<hoverimage>`, and its CSS block in `/style.css` is removed. `no-one-blogs-anymore` is migrated.

### Markup

```html
<button type="button" class="reveal" popovertarget="r-desk" style="anchor-name:--r-desk">very simple desktop setup</button>
<span popover id="r-desk" class="reveal-card" style="position-anchor:--r-desk">
  <img src="./desk.webp" alt="…" width="600" height="375" loading="lazy" decoding="async">
  <span class="reveal-text">Optional one-line caption.</span>
</span>
```

**Kinds.** The card contents are always just text and/or one image, so a single component covers all three:

| Kind | Card holds | Use it for |
|---|---|---|
| term | 1–2 lines of text | a definition of a term like OpenBikeControl |
| figure ref | thumbnail + figure title | "see figure 3"; the thumbnail is the figure's narrow variant |
| footnote | 1–3 lines + optional link | asides that would break the paragraph |

**Accessibility pattern.** A disclosure via the Popover API, not an ARIA tooltip, because tooltips may not hold images or work on touch (APG).

- **Without JS.** Click or tap toggles, outside-tap and Esc dismiss, and the card is in the top layer. All of this is native.
- **With `/reveal.js`, fine pointer only.**
  - Opens after 100 ms of hover, so a passing mouse doesn't trigger it.
  - Closes 200 ms after the pointer leaves both the trigger and the card. Re-entering cancels the close (WCAG 1.4.13: hoverable).
  - Opens on `:focus-visible` and closes on blur, unless focus moved into the card.
  - Esc returns focus to the trigger.
  - Guard each call with `matches(':popover-open')`.
- **Persistence.** The card stays open until the pointer or focus leaves it, or it is dismissed. Nothing closes it on a timer (WCAG 1.4.13).

### Placement

- **≥ 700 px, anchor positioning supported.** The card sits below the trigger with `position-try-fallbacks: flip-block, flip-inline`, `max-width: min(22rem, 100vw - 2rem)`, and a 6 px gap. The gap is bridged by an invisible `::before` so the pointer path stays inside.
- **< 700 px, or `@supports not (anchor-name: --a)`.** A bottom sheet: `inset: auto 0.75rem 0.75rem`, full width, radius `--r`. This is the intended phone design, not a degraded state.

### Look

- **Trigger.** Ink colour, 1 px dotted underline in `--link` (so it differs from a link's solid underline), and `cursor: help` on fine pointers. Button chrome is reset so it reads as inline text.
- **Card.** `--surface` background, 1 px `--line` border, radius `--r-sm`, soft shadow, `0.9rem` text.
- **Enter (`--t-2`).** Opacity 0→1, `translateY(4px) scale(.98)` → none, via `@starting-style` and `transition-behavior: allow-discrete` on `display` and `overlay`.
- **Image enter ("Focus Pull").** `filter: blur(6px)` → 0 over `--t-2`. This is the only borrowed Codrops flourish.
- **Exit.** Opacity only, `0.6 × --t-2`.
- **Reduced motion.** Opacity only, `--t-1`, no blur or translate.

### Rules

- **Images load on open.** A hidden popover is `display: none` and its image is `loading="lazy"`, so nothing is fetched until the card opens. Size attributes are always set.
- **Limits.** No more than about 1 reveal per 150 words, and never inside headings, links or code.
- **Target size.** The trigger is inline text, so it is exempt from WCAG 2.5.8. It must still never be shorter than the line it sits in.

## 7. Item 4: link underline

Applies to links in prose (`main p a, main li a, figcaption a`) and in the header nav. It does not apply to the repo banner, TOC, buttons or reveal triggers.

```css
a.u, main p a, … {
  text-decoration: none;
  background:
    linear-gradient(var(--link), var(--link)) 0 100% / 0 2px no-repeat,                                     /* draw-in */
    linear-gradient(color-mix(in srgb, var(--link) 45%, transparent), …) 0 100% / 100% 1px no-repeat;     /* resting */
  box-decoration-break: clone; -webkit-box-decoration-break: clone;
  padding-bottom: 0.08em;
  transition: background-size var(--t-1) var(--ease), color var(--t-1) var(--ease);
}
a:hover, a:focus-visible { background-size: 100% 2px, 100% 1px; }
```

- **The resting underline is always visible** (WCAG 1.4.1). It has ≥ 3:1 contrast against the background.
- **Hover/focus.** A 2 px full-colour line draws in from the left. Wrapped links draw every line at once, which is acceptable.
- **Focus** also keeps a `:focus-visible` outline, 2 px with 2 px offset (WCAG 2.4.7).
- **Reduced motion.** No transition. The line appears at once.
- **No layout shift.** It is paint only, and the padding is reserved at rest.

## 8. Item 6: highlight sweep

**Markup.** `<mark class="hl">` around a key claim. Limit: one per section, at most four per post, and only on achievements or rules, never decoration.

```css
mark.hl { background: var(--hl); color: inherit; padding: 0 .12em; border-radius: 2px;
  box-decoration-break: clone; -webkit-box-decoration-break: clone; }
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    mark.hl {
      background: linear-gradient(var(--hl), var(--hl)) 0 0 / 0% 100% no-repeat;
      animation: hl-sweep linear both;
      animation-timeline: view();            /* after the shorthand */
      animation-range: entry 100% cover 30%;
    }
    @keyframes hl-sweep { to { background-size: 100% 100%; } }
  }
}
```

- **Colour.** `--hl` is the post accent at about 14% alpha (design.md §3.3). Ink on `--hl` must be ≥ 4.5:1.
- **Timing.** The sweep finishes before the line reaches the upper third of the screen, so it never runs while the line is being read.
- **Fallback.** A static highlight in unsupported browsers and under reduced motion. It is reversible on scroll-up, which is acceptable.

## 9. Item 8: typography

```css
h1, h2, h3, .post-title, .post-subtitle { text-wrap: balance; }
p, li, figcaption { text-wrap: pretty; }
.meta, .post-date, table, pre.frames { font-variant-numeric: tabular-nums; }
html { hanging-punctuation: first; }    /* Safari only; harmless elsewhere */
```

- `balance` only on blocks of 6 lines or fewer (the Chromium limit).
- No font changes. System stacks stay.

## 10. Fallback matrix

| Condition | 1 transition | 2 preview | 3 reveal | 4 underline | 6 highlight |
|---|---|---|---|---|---|
| Firefox / no VT | normal nav | works | works | works | static if no SDA |
| No anchor positioning | — | — | bottom sheet | — | — |
| No JS | works | works | tap/click only | works | works |
| Reduced motion | off | instant | fade only | instant | static |
| Phone / touch | works | hidden, not fetched | tap → bottom sheet | resting line | works |

## 11. Acceptance rubric

Each item ships only when every row passes. Run the checks with the existing Playwright pass (testing.md §2–3) at 390 × 844 and 1440 × 900, in Chromium and WebKit, plus one manual Firefox check.

| Area | Check | Pass |
|---|---|---|
| Speed | LCP (lab, Moto-G4-ish throttle) vs before | no regression > 100 ms |
| Speed | CLS during load and after every hover, tap and reveal | 0.00 |
| Speed | Input → first visual change (hover, tap) | < 100 ms; INP ≤ 200 ms |
| Speed | Index on a phone: requests | no share image fetched |
| Speed | Post: reveal images requested before opening | 0 |
| Motion | Durations and easings in use | only `--t-1/2/3`, `--ease`, linear for scroll |
| Motion | Noticeable animations in view at once | ≤ 1 |
| Motion | `prefers-reduced-motion: reduce` | no translate, scale, blur or sweep; no VT |
| A11y | Reveal: Esc closes and returns focus; pointer can move onto the card; no auto-close | WCAG 1.4.13 |
| A11y | Reveal reachable and openable by keyboard (Tab, Enter) | yes |
| A11y | Link resting underline contrast; focus ring contrast | ≥ 3:1 |
| A11y | Text on highlight and in cards | ≥ 4.5:1 |
| A11y | Focus never hidden under an open card | WCAG 2.4.11 |
| Layout | 390 px: no horizontal scroll; bottom sheet inside the viewport | yes |
| Layout | Index tap targets | ≥ 44 px tall |
| Taste | Remove each effect: is something lost (feedback, state, continuity)? | yes, or the effect goes |
| Weight | `/site.css` gzip; `/reveal.js` raw | ≤ 4 KB; ≤ 1.5 KB |

## 12. Open decisions

1. **Content.** The owner picks which phrases become reveals (§6) and highlights (§8). The implementer proposes candidates per post, and the owner approves them in the canvas review.

## 13. Rollout

Each step is one commit and is checked against §11 before the next.

1. `/site.css` with tokens + item 8 (typography), linked from every page.
2. Item 4 (underline).
3. Item 1 (transitions), and fix the index titles to match the H1s.
4. Item 2 (index redesign).
5. Item 6 (highlights), once the content is approved.
6. Item 3 (reveals + `/reveal.js`), migrate `no-one-blogs-anymore`, and delete `<hoverimage>`.
7. Move the A12/A14 checks into `scripts/check` (testing.md §2).

## Sources

- NN/g, animation duration: https://www.nngroup.com/articles/animation-duration/
- Material 3 motion tokens: https://m3.material.io/styles/motion/easing-and-duration/tokens-specs
- Carbon motion: https://carbondesignsystem.com/elements/motion/overview/
- WCAG 2.2 Understanding: 1.4.13 https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html · 2.3.3 https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html · 2.4.11 https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html · 2.5.8 https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- APG tooltip pattern (why not a tooltip): https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/
- Popover API: https://developer.mozilla.org/en-US/docs/Web/API/Popover_API
- Cross-document view transitions: https://developer.chrome.com/docs/web-platform/view-transitions/cross-document · https://caniuse.com/cross-document-view-transitions
- Scroll-driven animations: https://developer.chrome.com/docs/css-ui/scroll-driven-animations · https://webkit.org/blog/17333/webkit-features-in-safari-26-0/
- Core Web Vitals: https://web.dev/articles/vitals · animation performance: https://web.dev/articles/animations-guide
- Codrops reference: https://github.com/codrops/InlineHoverReveals (Focus Pull), RapidImageHoverMenuEffects, OnScrollTextHighlight, PreviewContentTransition

**Still to verify before implementing** (the research flagged these as uncertain):
- Firefox support for cross-document view transitions, anchor positioning and `text-wrap: pretty`.
- Safari's behaviour with lazy images inside `display: none`. Check this in the network panel during the §11 pass.
