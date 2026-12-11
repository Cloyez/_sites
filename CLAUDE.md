<!-- Copyright 2026 EchoJustus. All rights reserved. Part of clogem-support. -->
# Cloyez (`_sites`): standing rules for maintainers

The rules every maintainer of this repository follows, Claude and any
other AI agent included (`AGENTS.md` points here). Claude Code loads this
file in every session. The README says how the site is made; this file
holds the policies that every page published here, and every app's page in
its folder of `gh-pages`, must keep.

## Footer copyright notices

(owner, 2026-10-26)

- **One publisher, always in full:** the publisher in a footer's copyright
  notice is `EchoJustus (Jiapeng Ji)`.
  - `EchoJustus` is the legal English name and the GitHub account name.
  - `Jiapeng Ji` is the pinyin of the Singapore Chinese name, which
    carries legal weight in some Singapore contexts.
  - The part in parentheses is never left out, shortened or split from
    the name.
- **A product's own support page** may add the product's name after the
  publisher:

  ```
  © 2026 EchoJustus (Jiapeng Ji). Wmark Pro: Video Watermarker.
  ```

- **The hub's own pages** (the front page in every language, and the 404
  page) name the publisher alone:

  ```
  © 2026 EchoJustus (Jiapeng Ji).
  ```

- **Where it is applied:**
  - The hub's footer takes the name from `copyright-holder` in
    `scripts/portal.clj`, and `test/portal_test.clj` checks the footer on
    every page.
  - Each app's repository writes its own page's footer by this rule.
    Wmark Pro's support page follows it.
- **What it covers:** footers only. The licence lines in source files and
  in the README ("Copyright 2026 EchoJustus. All rights reserved.") and
  the MIT `LICENSE` are a separate matter, and this policy doesn't change
  them.

## Support page `<main>` content width and alignment

(owner, 2026-12-10)

Every project or product support page published under `gh-pages` uses a
centered single-column `.page` shell (`max-width: 58rem`–`62rem`, centered
with `margin: 0 auto`) that already bounds reading line length on wide
viewports.

- **One full-column width inside `<main>`:** Direct prose blocks inside
  `<main> <section>` — plain paragraphs (`section > p`), lists
  (`section > ul`, `section > ol`), and subheadings (`section > h3`) —
  MUST fill `100%` of the section's content width, matching full-width
  blocks such as card grids (`.cards`), code blocks (`pre`), and the
  footer.
- **No narrow flush-left sub-column caps:** Never apply a narrower
  `max-width` (such as `44rem` or `65ch`) to `section > p`,
  `section > ul`, `section > ol`, or `section > h3` inside `<main>`.
  Capping plain paragraphs narrower than `.page` while cards, code blocks,
  and dividers span `100%` leaves an asymmetric flush-left column with a
  large empty margin on the right.
- **Grid track safety:** Keep `grid-template-columns: minmax(0, 1fr)` on
  `main` and `min-width: 0` on `section` so wide `<pre>` or inline code
  blocks scroll internally rather than widening the column.
- **Scoped exceptions:**
  - The short hero deck `.lead` inside `<header>` may keep its own measure
    (e.g. `40rem`–`42rem` with `text-wrap: pretty`) so the hero intro does
    not end on an orphan character.
  - Multi-column cards (`.card p`) naturally bound their own width via
    their grid tracks.
- **Verification:**
  - Each support page's static test suite must assert that `main` uses
    `minmax(0,1fr)`, `section` uses `min-width:0`, and no stylesheet rule
    caps `section > p`, `section > ul`, or `section > h3` to a narrower
    `max-width`.
  - Where browser tests exist, assert at desktop widths (`1024px`–`1440px`)
    that every `main section > p` (and `section > ul`) matches its parent
    `<section>` width (within `1px`).
