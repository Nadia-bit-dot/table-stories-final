# Table Stories — AI Development Guide

## Mission and audience
Table Stories is a Traditional Chinese (Taiwan) editorial-style recipe website for students and beginner home cooks. Keep instructions practical, readable, and honest. The site is a static GitHub Pages project; no backend, accounts, or external API keys.

## Read before editing
1. Read this file and `README.md`.
2. Inspect `index.html`, `style.css`, `app.js`, and an existing recipe page.
3. Preserve the current site navigation, design tokens, accessibility, and existing content unless asked to change them.
4. Do not invent personal testing claims, nutritional values, image authorship, or sources.

## Repository structure
- `index.html`: homepage and recipe directory.
- `<slug>.html`: one recipe per page; lowercase ASCII kebab-case filenames.
- `style.css`: shared styles and responsive layout.
- `app.js`: shared client-side behavior, including category filters.
- ``: optional locally licensed images. Record image source and license in `IMAGE_SOURCES.md`.
- `AGENTS.md`: these reusable instructions.
- `README.md`: project overview, demo link, and extension evidence.

## Visual system
- Palette: ivory `#F8F5EE`, ink `#26352C`, sage `#728775`, clay `#B76C4D`, line `#DDD9CE`.
- English display headings: Georgia (or Playfair Display when available). Chinese body: system sans-serif, with Noto Sans TC fallback.
- Approved visual direction: simplified geometric flat-vector food illustrations, recognizable ingredients and plating, smooth shapes, soft shadows, warm natural food colors, plain white/ivory backgrounds. No unrelated decorative color blobs, stickers, labels, embedded text, or emoji as primary illustrations. Preserve generous whitespace and simple cards.
- Content container max-width 1160px; mobile breakpoint 760px; ensure no horizontal overflow.
- Use locally stored, approved illustrations in ``, preferably WebP. Use `<img>` with descriptive alt text, `object-fit: contain`, and a stable image frame so the whole dish remains visible. Never crop food to fill a frame. Do not imply an AI-generated illustration is a photograph. Record provenance in `IMAGE_SOURCES.md`.

## Recipe content contract
Every recipe page must contain: category, Chinese name, English subtitle, short introduction, serving count, estimated time (clearly estimated), ingredients with quantities, numbered steps, one practical tip, an allergy/food-safety note where relevant, and a back-to-home link. Do not claim recipes were personally tested unless verified. Use `lang="zh-Hant"` and meaningful headings. Avoid medical or nutrition claims.

## Standard workflow for a new recipe
1. Confirm recipe name, category (`quick`, `breakfast`, `dessert`), ingredients, quantities, steps, serving size, and time. Ask for missing essential details rather than inventing a tested outcome.
2. Copy an existing page in `` and replace all content; name it `<slug>.html`.
3. Update the homepage recipe card with the exact new URL and matching category filter attribute.
4. Keep relative asset links correct (`../assets/...` from recipes).
5. Verify no broken internal links, consistent category names, sensible cooking safety, keyboard access, and layout at 375px and 1280px widths.
6. Record what changed in `README.md` under 'Extension log'.
7. If any check fails, return to the affected page, fix, and repeat checks before reporting completion.

## Change discipline
- Make the smallest change that meets the request; do not rewrite unrelated pages.
- No external JS frameworks or tracking scripts; HTML/CSS/vanilla JS only.
- Never commit credentials or private data.
- External media must have verified reuse permission and attribution where required.
- Do not report checks as passed unless actually run.

## Definition of done
A new page is done only when its recipe fields are complete, it is reachable from `index.html`, category filtering still works, and navigation and mobile display have been checked. Document remaining unverified checks explicitly.

## Verified extension example (v2)
- Requested new recipe: Tomato Risotto (quick meals).
- Created `tomato-risotto.html` using the existing recipe-page structure and required fields.
- Added a matching `data-category="quick"` card and link in `index.html`.
- Added a locally generated geometric SVG illustration, `tomato-risotto.svg`, with no decorative background blobs.
- The recipe is an illustrative draft, not a personally tested recipe; verify before cooking or publishing as tested.
- Run the same link, category, image, and responsive checks on every future extension.
