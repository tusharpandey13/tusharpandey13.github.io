# Testing

What a page must pass before it is published, and how it is checked. Everything runs locally from one script. Nothing new runs in CI (owner, 12 Nov 2026). Tags: [O] owner rule, [R] researched, [H] house choice.

## 1. The script

```
scripts/check blogs/<slug>      # one page
scripts/check --site            # every page plus site files
```

- **Output.** Full logs go to `.check/<slug>/`. The terminal shows only the summary and the failures. The script exits non-zero on any **fail** [H].
- **Tools.** Node with Playwright (Chromium + WebKit), `html-validate`, `@axe-core/playwright`, `lychee`, `gitleaks`, `exiftool`, and a small palette validator. No Java, no server: Playwright opens the files over a local static server that the script starts [H].
- **Speed.** Under 60 s for one page [H].

## 2. Automated checks

| # | Check | Tool | Pass | Level |
|---|---|---|---|---|
| A1 | HTML valid | html-validate (recommended preset) | 0 errors | fail |
| A2 | Head complete | script | title, description of 120–160 chars, canonical, og/twitter set (images.md §7), theme-color, `lang`, BlogPosting JSON-LD parses | fail |
| A3 | Internal links and anchors | lychee `--offline --include-fragments` | 0 broken | fail |
| A4 | External links | lychee (online) | 0 broken | warn |
| A5 | Accessibility | axe-core, tags `wcag2a wcag2aa wcag22aa`, at 390 and 1440 | 0 violations | fail |
| A6 | Palette | validator: every role in design.md §3.2 on every surface it is used on, plus the series colours | all pass | fail |
| A7 | Structure | script | one H1 inside `<article>`; no skipped heading levels; each H2 in `<section id>`; contents list matches the H2s | fail |
| A8 | Images | script | `alt` present; width/height set; budgets (images.md §2); no lazy loading on the first visible image | fail |
| A9 | Image metadata | exiftool | no EXIF/GPS/tEXt/iTXt | fail |
| A10 | Page weight | Playwright, phone, cold cache | ≤ 500 KB to first scroll; ≤ 1.5 MB fully scrolled (excluding video); ≤ 20 requests; 0 third-party | fail |
| A11 | Layout | Playwright at 320, 390 and 1440 | no horizontal page scroll; tap targets ≥ 44 px (excluding inline links); body text ≥ 16 px on phone | fail |
| A12 | Stability | Playwright | CLS 0.00 during load and after every reveal/hover (motion.md §11) | fail |
| A13 | Lab vitals | Lighthouse, mobile preset, median of 3 | LCP ≤ 2.5 s, TBT ≤ 200 ms, Accessibility 100, Best Practices ≥ 95, SEO ≥ 95 [R: web.dev vitals] | warn (only with `--perf`) |
| A14 | Reduced motion | Playwright with `reducedMotion: 'reduce'` | no running transform/filter animations; no view transition | fail |
| A15 | Privacy | gitleaks (default rules + the owner's denylist) over the page files and the commits not yet pushed; greps for names, places, hosts, repos and values | 0 hits; report **counts only**, never the matches [O] | fail |
| A16 | Content lint | script | no sentence over 30 words, no banned words (content.md §2), title ≤ 65 chars | warn |
| A17 | Site files | script (`--site`) | page listed in the index, `sitemap.xml` and `llms.txt`; `robots.txt` points to the sitemap | fail |
| A18 | Screenshots | Playwright | full-page captures at 390 and 1440 written to `.check/<slug>/`, for the manual review | — |

- **The denylist** lives outside the repo, at a path set by an environment variable, so the denylist itself is never published [H].
- **No visual-regression baselines for posts**, because they are content and baselines would churn [H]. `/site.css` changes are checked against one fixture page, `templates/post.html`, using Playwright `toHaveScreenshot` with a diff ratio ≤ 0.01.

## 3. Manual review

Automation catches only part of what matters [R: Deque, about 57% of accessibility issues]. A person does these at 390 px and at 1440 px, using the A18 screenshots and a real phone:

1. **Canvas review** [O]. Publish the draft to the review canvas (desktop and phone copies, with `/site.css` inlined). The owner comments per element. Log every comment and its revision in `docs/feedback/<slug>-comments.md`.
2. **Keyboard pass.** Tab through the whole page. Focus is always visible and never hidden, and every reveal opens and closes with the keyboard.
3. **200% zoom pass.** Nothing is cut off or overlapping.
4. **Read-through.** The opening alone tells the reader what this is and whether it worked. Every figure makes its one point at phone size.
5. **Taste pass** (motion.md §11). Remove each effect in your head. If nothing is lost, remove it from the page.
6. **Privacy look.** Look at each image at full size for any text left uncovered [O].

## 4. Publish

1. `scripts/check blogs/<slug>` exits 0, and `scripts/check --site` exits 0.
2. Make signed commits [O]. Any commit that ever failed A15 is squashed out before pushing [O].
3. Merge to the Pages branch and wait for the build. Then confirm that the page, the share image and one figure return 200 [O].
4. Turn any new rule from the review log into a tagged rule in this folder [O].

## 5. Build order

None of this exists yet. Build it in this order, so the cheap high-value checks land first:

1. A1, A2, A3, A7, A8, A9, A17: static file checks.
2. A6 palette validator.
3. A15 privacy.
4. A5, A10, A11, A12, A14, A18: Playwright.
5. A4, A13, A16: warnings.

## 6. Open questions

1. Where the denylist lives (which path, and what format) [O to decide].
2. Should `scripts/check` also run on the existing posts? They are left as they are, so failures there would be noise. The default is new pages only, with an allowlist.
