# Pair Feed — project handoff

Owner: Loudon (22, KU Interaction Design student, GitHub: nokeslg). Graphic-design background, alternative / anti-corporate taste. He wants this to feel like a real design tool, not "AI-y".

## What this is
A phone-bookmarkable, single-file web app (`index.html`, vanilla HTML/CSS/JS, no build step) for font-pairing curation. Hosted on GitHub Pages, added to his iPhone home screen.

## What he asked for (in his words, condensed)
- Real examples from fontsinuse.com, NOT Claude-made mockups (those look "AI-y"). He wants to see actual posters, designs, brands and sites that use the fonts, plus their colors.
- Bookmark and save to boards.
- A this-or-that game that teaches pairing (he often doesn't know how to pair fonts).
- Clean card-style single-swipe UI (Tinder / Uber / Airbnb feel, closer to Pinterest), NOT an editorial post scroll.
- Tap to flip a card to reveal fonts and colors.
- Larger cards on mobile (vertical).

## Current state
- **Deployed and live: https://nokeslg.github.io/pair-feed/** (public repo `nokeslg/pair-feed`, `index.html` on `main`, Pages from main root, HTTPS enforced).
- `index.html` (~49KB) is the finished v3 and passed headless QA (Playwright + Chrome with stub images).
- Verified live on 2026-11-26 at 375x812 in a real browser: all 17 hotlinked `assets.fontsinuse.com` images return `image/jpeg` (they 302 to `/use-media/...`, which `<img>` follows automatically), the StockmasterCo cardshot fallback returns `image/jpeg` too, swipe and grid modes render every entry, tap-to-flip shows fonts + palette, and the console is clean. Zero broken images.
- Still untested on his actual iPhone: safe-area insets and home-screen (standalone) mode.
- `icon-180.png` is the home-screen icon ("Aa" in Anton + IBM Plex on the accent red). The app is
  otherwise still a single file; `.claude/launch.json` (gitignored) runs a local server for QA.

## Deploying changes
Edit `index.html`, commit, `git push`. Pages rebuilds in under a minute.

## Architecture
- State in localStorage, key `pairfeed.real.v1`: marks, boards, best, right, total, mode, daily.
- Layout: `#shell` fixed flex column: `#topbar` (swipe/grid mode icons + filter chips: all, Posters/Flyers, Album Art, Books, Branding/Identity, Web, Packaging), `#scroller` (overflow-y auto, scroll-snap-type y mandatory in swipe mode), bottom tab bar. `--sh` is set from `scroller.clientHeight` per slide.
- Card: 3D flip (`.card.flip .inner{transform:rotateY(180deg)}`). Front: the real design image on `palette[0]` background with `fgOn()` luminance-based text color and `--rb` button bg (rgba(0,0,0,.1) on light, rgba(255,255,255,.22) on dark). Back: dark scrollable face with fonts (name + role) and color swatches.
- Grid mode: CSS columns, `.tile` gets class `ld` on image load (avoids empty bands). Titles are 2-line clamped, footer 92px.
- Viewer = overlay. Boards = bottom sheet. Saved view = `viewSaved`.
- Game "Which pair?": Daily 5 (seeded by day number) and Endless. Entries with `game:false` are excluded (81574 has many faces).
- Dark mode supported.
- Functions to know: `slideHtml`, `tileHtml`, `gridHtml`, `viewSaved`, `render`, click delegation, game functions.

## Font availability (`var AV`, defined just above `var E=`)
Maps each typeface name to `[bucket, label]` where bucket is `google | adobe | free | retail | custom`.
Verified Nov 2026 against the live Google Fonts catalogue (`fonts.google.com/metadata/fonts`) and
by checking slugs on `fonts.adobe.com/fonts/<slug>` — not guessed. Current spread across the 44
unique faces: **29 retail, 7 Adobe, 3 Google, 3 custom/historic, 2 free**. Only 3 of 18 entries have
*every* face on Google Fonts or Adobe Fonts.
- `avOf(name)` / `avLabel(name)` read it; unmapped names fall back to `retail`.
- Each entry gets a derived `e.av` (array of buckets) used by the "Can I use it" filter.
- `avPill(name)` renders the dot + label shown under each face on the card back and in the viewer.
- **`AV` must stay above `var E=`** — the `E.forEach` that derives `e.av` runs at parse time.
- Adding entries: add any new face to `AV`, or it silently shows as "Retail".

## Feed ordering
`feedList()` no longer returns a fixed array. Per open it shuffles against `SEED` (reseeded on
every load and by the shuffle button), putting **unseen entries first**, then already-seen ones.
`S.seen` is tracked in localStorage by an IntersectionObserver (`watchSeen`, 60% threshold) and
clears itself once everything has been seen. The daily pick is only pinned to the top when both
filters are at their defaults.

## Data (inside index.html, between `var AS=` and `var FILTERS=`)
- 18 entries `E`: id, slug, title, by, yr, img, k, fmt, faces ([name, role]), tags. Derived: `url`, `cardimg`, `key`. `BY` maps key to entry.
- `PAL`: id -> up to 5 hex colors extracted from the real images.
- Roles only filled in where Fonts In Use states them.
- Fonts In Use ids: 81396, 80824 (StockmasterCo, img null so it uses the cardshot), 81230, 81059, 81215, 81235, 81232, 81175, 81574, 81614, 74579, 81537, 81688, 81540, 81269, 80215, 80975, 78603.
- Image strategy: hotlink `https://assets.fontsinuse.com/static/use-media-items/.../upto-700xauto/...` with `referrerpolicy="no-referrer"`. Fallback: `https://cards.fontsinuse.com/cardshot?s=twitter&t=use&url=<entry url>&k=<key>&v=<v>`. A capture-phase `error` listener on document runs the fallback chain, then shows `.nopic` with diagnostics. A capture-phase `load` listener adds `ld`.
- Palettes were extracted by loading the real images in a browser and running canvas quantization / k-means.

## Ideas / next steps he may want
- **More entries — this is the main thing.** 18 is too few: he hit the end and it felt repetitive.
  Shuffling masks it but does not fix it. fontsinuse.com IS reachable from his machine (verified).
  When adding, bias hard toward Google Fonts / Adobe Fonts / free faces — he said the expensive
  retail-only pairings are not inspiring because he can never use them.
- Fetch real image + palette extraction as a script instead of hand-curated data.
- Verify layout with real images on iPhone Safari; check safe-area insets and the home-screen (standalone) mode.
- Tweaks to the game (explain WHY a pair works after each answer).

## Working notes
- Keep it a single file and keep the hand-made, non-"AI-y" feel: real designs first, UI chrome minimal.
- He prefers short answers and doing the work over asking questions.
- Don't hotlink anything beyond what's already used without testing it works over https.
