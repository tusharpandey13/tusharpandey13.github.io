# Blog standards

The rules every new page on this site follows, so that no page has to invent its own design, writing, images or checks.

| File | Covers |
|---|---|
| [design.md](design.md) | layout, type, the colour system (contrast by role; how to pick a palette for a post), components |
| [motion.md](motion.md) | motion tokens, page transitions, hover and scroll effects, the motion rubric |
| [content.md](content.md) | reader, voice, structure, code, links, privacy |
| [images.md](images.md) | diagrams, charts, screenshots, photos, video, share images: format, size, alt text |
| [testing.md](testing.md) | the local check script, what it checks, and the manual review steps |

## Scope and status

- **New pages only.** Existing posts stay as they are (owner, 12 Nov 2026). They are **not** references for design or content. They were drafted in a hurry. When a standard and an existing post disagree, the standard wins.
- **Where rules come from.** Every rule is tagged:
  - **[O]** an owner rule, from the owner's own review comments (e.g. [feedback/saturn-post-comments.md](../feedback/saturn-post-comments.md)). Change it only with the owner.
  - **[R]** a researched rule, from a published source cited in that file. Change it when better evidence turns up.
  - **[H]** a house choice: a sensible default with no external authority. Change it freely, with a reason.
- **Open questions** are listed at the end of each file. Don't settle them silently in a post. Raise them.

This folder replaces `docs/technical-blog-spec.md`. That file is now a pointer here.

## Starting a new post

1. Read content.md §1–3. Write the title, subtitle and opening first.
2. Pick the palette (design.md §3). Record the rationale in the post's `:root` comment.
3. Copy the post template (design.md §6). Use only the components listed there. A new component needs a reason in the PR and an entry in design.md.
4. Make the figures to images.md.
5. Run `scripts/check blogs/<slug>` (testing.md) until it is clean. Then do the manual review in testing.md §3.
6. Publish (testing.md §4).

## Definition of done for a page

- `scripts/check` exits 0.
- The manual review (testing.md §3) has been done at 390 px and 1440 px.
- The privacy sweep is clean (content.md §7, testing.md §2).
- The index, `sitemap.xml` and `llms.txt` list the page.
- Any new rule learned during review has been added to the right file here, tagged.
