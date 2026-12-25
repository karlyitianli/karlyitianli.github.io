# karls.design — PROJECT_STATUS

Last updated: December 18, 2026 (afternoon PT)

Karl Li's personal portfolio site. An exact copy of the Framer project
`karls.design` (https://karlli.framer.website/), rebuilt as static HTML, CSS,
and JavaScript on Nov 13, 2026. No framework, no build step, no bundler. Edit
a file, push to `main`, GitHub Pages serves it at https://karls.design/
(custom domain at Porkbun, auto-renew).

## Stack

- Static HTML/CSS/JS; every page is a self-contained `index.html` in its folder
- Libre Franklin (400/500/600, Google Fonts) with Inter and system-ui
  fallbacks; DM Mono for the small clock/label text; Phosphor Icons 2.1.1
- Deploy: `main` → GitHub Pages → karls.design (CNAME in repo root)
- Analytics: Google Analytics 4, property tag `G-V860QR9DCR` (Google tag
  snippet in every page's `<head>`, added Dec 18, 2026)

## Milestones

1. **Framer rebuild as static HTML (Nov 13, 2026).** Homepage with sticky
   sidebar (portrait, Vancouver clock, Resume, LinkedIn, Email) and five
   case study cards; five case study pages in a shared three-column layout
   (sticky section nav / case study / project details), stacking to one
   column on phone.
2. **Case studies filled in.** Attentive (2021–2022), Quil (2020–2021,
   from the Quil case study Google Doc), WATS (Feb 2025 – Aug 2026, filled
   Dec 15, 2026 from Karl's resume and Notion impact sheet), Greenhouse,
   Level. Back/Next links chain the five in homepage order, wrapping from
   Quil back to WATS.
3. **Design system reference page** (`/design-system/`): colour tokens,
   typography, components, and layout breakpoints with live samples;
   tappable tabs with keyboard arrow navigation and `#hash` routing.
4. **Typography pass:** Libre Franklin, minimum 14px text, body 16px,
   title weight 500, body line-height 24px; design-system Fonts and
   Hosting rows updated to match.
5. **WCAG AA fixes across all pages**, WATS case study filled.
6. **Resume link** to the Drive folder/December 2026 file.
7. **Analytics (Dec 18, 2026).** Google Analytics 4 (`G-V860QR9DCR`) added
   to all nine pages; the older GTM-W5CLH2X2 container snippet removed
   (commits e1346b9/f1a73e0 covered index and attentive, bb3d924 finished
   the remaining seven). `vancity-wordle/` left as a plain redirect stub
   to `../wordle/`.

8. **Vancouver Connections word de-dupe (Dec 24, 2026).** Seven words
   appeared in two different puzzles (Lost Lagoon, Granville, Market,
   Seymour, Tsawwassen, Whistler, Victoria). Kept the better-fitting
   occurrence and swapped in fresh words: Lafarge Lake (park lakes),
   Stadium (skytrain stations), Water Park (Granville Island spots),
   Mosquito Creek (north shore rivers), Earls Cove (ferry terminals),
   Sunshine Coast and White Rock (day trips). Post-fix check: 115
   puzzles, zero duplicate words within any puzzle, zero repeats across
   puzzles, 1,840 distinct words. Today's puzzle (#358) is untouched.

9. **Wordle dictionary check (Dec 24, 2026).** Both Wordles now reject
   non-dictionary guesses: submit() flashes "not in the word list" and the
   guess consumes no turn. dict.js (~15.9k five-letter words: the dwyl
   english-words list, every answer word, and six Singlish staples on the
   Singapore game) loads before the game; if it fails to load the game
   falls back to the old any-letters behaviour. Help text now reads
   "guesses must be real words". Sources patched: karlyitianli/vancity-wordle
   and karlyitianli/singapore-wordle; copies here are deploy mirrors.

10. **Connections grid actually shuffles (Dec 24, 2026).** Bug from
   Karl's screenshot: the board always rendered in group order. The
   shuffle code ran and saved an order array, but renderGrid() iterated
   the raw item list and never read it. Fix: renderGrid() now walks the
   saved order; the shuffle button rebuilds it over the unsolved items;
   and each page load reshuffles the unsolved tiles (solved groups stay
   as bands), so a refresh never shows a grouped board. Per-day progress
   (solved groups, mistakes) still persists.

## Tasks

### Done

- [x] Rebuild the Framer site as static HTML; deploy to karls.design
- [x] Five case study pages written up (WATS, Greenhouse, Level, Attentive, Quil)
- [x] Design-system reference page with live samples and hash routing
- [x] WCAG AA fixes across all pages
- [x] Typography: Libre Franklin, min 14px, body 16px, title 500, line-height 24px
- [x] Resume links to the December 2026 Drive file
- [x] Card logo border
- [x] GA4 `G-V860QR9DCR` on all nine pages, GTM-W5CLH2X2 removed (Dec 18, 2026)
- [x] PROJECT_STATUS.md (this file)
- [x] GA4 confirmed receiving hits: Karl checked Reports → Realtime in
      Google Analytics on Dec 18 and saw the visits (the first real-time
      visits were generated shortly after deploy)

### Open

- [x] Vancouver Wordle lives in `wordle/` (deployed at karls.design/wordle);
      its status is tracked in its own repo, not here
- [x] Singapore Wordle lives in `singapore-wordle/` (deployed at
      karls.design/singapore-wordle), added Dec 20, 2026; a retheme of
      vancity-wordle, source of truth in karlyitianli/singapore-wordle
