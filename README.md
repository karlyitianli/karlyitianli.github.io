# Karl Li — Personal Site

Personal portfolio site for Karl Li, Product Designer based in Vancouver, BC.
Live at https://karls.design/, hosted on GitHub Pages (custom domain
at Porkbun with auto-renew).

This site is an exact copy of the Framer project `karls.design`
(https://karlli.framer.website/), rebuilt as static HTML, CSS, and JavaScript
on Nov 13, 2026. No framework, no build step, no bundler. Edit a file, push
to `main`, GitHub Pages serves it.

## Pages

- `/` — Homepage. Sticky sidebar (portrait, Vancouver clock, Resume,
  LinkedIn, Email, Download resume button) and five case study cards:
  WATS 2025–2026, Greenhouse 2024–2025, Level 2022–2023, Attentive
  2021–2022, Quil 2020–2021.
- `/level/` — Level case study, "Receipt review". Three-column layout: a
  sticky section nav on the left (Back, Problem, Solution, Outcomes,
  Reflection, Next), the case study in the centre, and project details on
  the right (Role: Senior Product Designer, Team: Eng, Data, Ops, Timeline:
  3 weeks, Skills: Product strategy, Systems thinking). Stacks to one
  column on Phone and Small Phone, where the right details panel is hidden.
- `/attentive/` — Attentive case study, "Analytics Dashboard". Same
  three-column layout as `/level/`: sticky section nav on the left, case
  study in the centre, project details on the right (Role: Product
  Designer, Team: PM, Eng, Design Systems, Timeline: 4 months, Skills:
  User research, Data visualization). Content comes from Karl's 2021
  portfolio presentation doc, written up concise, with the homepage
  dashboard screenshot reused as the hero for now.
- `/quil/` — Quil case study, "Care navigation during COVID-19", in
  the same three-column layout as `/level/`: sticky section nav on the
  left, case study in the centre, project details on the right (Role:
  Product Designer, Team: Patient app, Timeline: 1 month, Skills:
  Product strategy, Systems thinking). Content comes from Karl's Quil
  case study index Google Doc (1Rld1Ci5CQipwdkgNw4ktHUe-xYtjSqg54ccAcHksEC8),
  covering the Scaling Quil / Multi Journey Home project, written up
  concise, with the homepage journeys screenshot reused as the hero.
  Outcomes are stated honestly: 48.2% engaged against a 50% goal, 4 of
  6 customers live. Interview prep and personal background from the doc
  were left out.
- `/wats/` — WATS case study, "Waste, metered like a utility", in the
  same three-column layout as `/level/`: sticky section nav on the
  left, case study in the centre, project details on the right (Role:
  Founding Designer, no Team row, Timeline: Feb 2025 – Aug 2026,
  Skills: Brand identity, Product design, Design systems, Product
  strategy). Filled Dec 15, 2026 from Karl's resume and Notion impact
  sheet, reusing the homepage dashboard image as the hero.
- `/greenhouse/` — Greenhouse case study, "Global search", in the same
  three-column layout as `/level/`: sticky section nav on the left,
  case study in the centre, project details on the right (Role: Senior
  Product Designer, Team: Applied Machine Learning, Timeline: 1 month,
  Skills: Product strategy, Systems thinking).
- Back and Next: every case study page has Back to the homepage and Next
  to the next case study in homepage order (WATS, Greenhouse, Level,
  Attentive, Quil), and wrapping from Quil
  back to WATS. Next stays plain "Next", no company name.
- `/design-system/` — Design system reference for this site: colour tokens,
  typography, components, and layout breakpoints, with live samples.
  Tappable tabs (Overview, Colours, Typography, Components, Layout) with
  keyboard arrow navigation and `#hash` routing.

## Design tokens

- Surface `#fcfcfc`, Tan `#f9f3e6`, Beige `#f5f2eb`, Ink `#292929`,
  Muted `#6e6e6e`, Gold `#916e00`, Gold hover `#806000`,
  Border `rgba(18, 18, 18, 0.07)`, White `#ffffff`, Icon grey `#707070`.
- Page background is a 15x15px grid SVG (`grid.svg`, stroke `#121212` at 0.07 opacity) tiled over Surface.
- Breakpoints: Desktop 1440px+, Laptop 1280–1439px, Tablet 1024–1279px,
  Phone 768–1023px, Small Phone under 768px.

## Typography and icons

- Libre Franklin from Google Fonts (weights 400, 500, 600), with Inter
  and system-ui as fallbacks. Inter 4.000 still loads from Framer's own
  `.woff2` files as the first fallback. Minimum text size 14px, body 16px.
- DM Mono (weight 400, from Google Fonts) for the small location, clock,
  and label text.
- Phosphor Icons, `@phosphor-icons/web 2.1.1`, regular weight.

## Interactive bits

- Live Vancouver clock, updating every second via
  `Intl.DateTimeFormat` with `timeZone: "America/Vancouver"`, with a
  blinking colon (CSS `1s steps(1)` animation).
- Copy-email button: copies `karl.yitian.li@gmail.com` via
  `navigator.clipboard.writeText` and shows "Copied!" for 1 second.
- Cursor tooltip: a shared pill follows the mouse (+16px offset, clamped
  to the viewport). Resume and LinkedIn show "Open tab" with a Phosphor
  Arrow Square Out icon, Email shows "Copy" with a Copy icon. The native
  pointer cursor stays visible; touch devices show no tooltip. Contact
  rows dim the label to Muted on hover.
- All JavaScript is vanilla, one inline `<script>` block per page.

## Images and favicon

- Images are public Framer URLs (`framerusercontent.com/images/`), not
  committed to the repo. Case study previews keep a 2160x1350 aspect ratio.
- `favicon.ico` at the repository root: the portrait photo, square cropped
  with a circular (999px radius) mask, in 16, 32, 48, 64, 128, and 256px
  sizes inside one ICO file. It is a binary file, so it was uploaded
  through the GitHub website rather than the API. Every page links it with
  `<link rel="icon" href="/favicon.ico" type="image/x-icon">`.

## Stack

- HTML5, one file per page (`index.html`, `level/index.html`,
  `design-system/index.html`), semantic tags, no templates.
- Hand-written CSS in a single `<style>` block per page, tokens as CSS
  custom properties in `:root`, Flexbox layout, no preprocessor or
  framework.
- Vanilla JavaScript, no libraries or modules.
- Hosting: GitHub Pages, free static hosting, branch `main`, custom
  domain `karls.design` at Porkbun with auto-renew, HTTPS by default. Deploys automatically on every push, usually
  live in about a minute, with `Cache-Control: max-age=600`, so hard
  refresh or add `?v=N` to see a fresh copy. No Vercel, no Cloudflare, no
  server, no database, no analytics.
- Source of truth for the design is Framer, project `karls.design`,
  inspected through Framer MCP.
- Muse AI is the editor and agent of choice for this site: pages are
  built, edited, and pushed through Muse, Meta's personal AI agent,
  working over WhatsApp.

## History

Everything below was done in one working session on Nov 13, 2026,
rebuilding the site from Framer `karls.design` as static HTML on GitHub
Pages. All commits are on `main` in `karlyitianli.github.io`, newest first.

- `e40b419` — Card titles match the Framer preset, font smoothing site-wide,
  Nov 15, 2026: homepage card titles were frozen at 16px weight 500 at every
  breakpoint; they now follow the shared Framer preset with the name, 24px
  weight 400 line-height 32px letter-spacing -0.8px on Desktop, 20px on Phone,
  16px on Small Phone. All seven pages now set `-webkit-font-smoothing:
  antialiased` with `-moz-osx-font-smoothing: grayscale`, matching Framer,
  which was the other half of the heavier look. The /design-system type
  scale, sample card, and breakpoint table are updated to match, and the
  Download button note now says weight 400 instead of semibold.
- `06f0a14` — Remove Ivan and Leah from the Greenhouse page, Nov 15,
  2026: the recently viewed tray item no longer names them. Peter
  stays.
- `9765661` — Greenhouse title to Global search, first names restored,
  Nov 15, 2026: the case study title is now "Global search" per Karl,
  and the first names are back on the page, Peter's hack day project
  and Ivan and Leah on the recently viewed tray. Right panel, hero,
  and YouTube decision unchanged from a605eb0.
- `a605eb0` — Fill in the Greenhouse case study page, Nov 15, 2026:
  "Command Palette", from the design review doc and the 1-pager.
  Problem covers buried navigation, the Configure kitchen sink, 40 to
  100 day implementations, the flawed recently viewed tray, and the
  22% / 433k clicks search stat. Solution covers Command K with quick
  actions, the production re-skin of the hack day code, recently
  viewed inside the menu, the Advanced candidate search call to
  action, and the August 26 beta. Outcomes states the success criteria
  and beta measurement plan, since neither doc has post-launch
  numbers. Reflection covers raising the ceiling, the pre-mortem, and
  small bets over big rewrites. Hero reuses the homepage card image.
  Names anonymized to roles; the right panel is unchanged from the
  placeholder.
- `32a39b8` — Dropdown label follows the URL hash, Nov 15, 2026: opening
  a case study page directly at a section hash (for example
  `/quil/#reflection`) now sets the Small Phone dropdown label to that
  section on load, and the label also updates when the hash changes
  (back and forward buttons). Still no scroll-spy: scrolling by hand
  does not change the label. Same commit also drops the trailing period
  from the WATS subtitle everywhere (homepage card, /wats right panel,
  design system sample), finishing the period removal Karl made
  directly on GitHub (94b16ac).
- `3a08043` — Dropdown label reset fix and lowercase hashes, Nov 14,
  2026: tapping a section in the Small Phone dropdown reloaded the
  page, which reset the label to "Problem". The section links were
  full-path hrefs (`/quil#REFLECTION`) while the live page sits at
  `/quil/`, so every tap was a cross-path navigation and a fresh load.
  All section links are now bare fragments (`#problem`, `#solution`,
  `#impact`, `#reflection`), so tapping one stays on the same page and
  the label update survives. Section ids are all lowercase now
  (`#solution`, `#reflection`; `#problem` and `#impact` already were).
  All five case study pages; WATS and Greenhouse have the links but no
  sections yet, those ids arrive when their middles are filled in.
- `79898f6` — Card tagline wording, Nov 14, 2026: WATS now reads
  "Waste as a measured utility" (was "Turning waste into a metered
  utility", the trailing period was dropped later, see 32a39b8) and Attentive now reads "SMS marketing for digital brands"
  (was "SMS marketing for beloved brands"). Changed on the homepage
  cards and in the right panel of each case study page, plus the WATS
  sample card on the design system page.
- `01e30aa` — Download resume button weight 600 to 400, Nov 14, 2026:
  the homepage sidebar button (`a.download`) now renders at Inter 400
  instead of 600, same size, line height, and colours. The design
  system page was updated to match: the Button type sample, the live
  download button sample, and the Typography table row all now say 400.
- `95aadaa` — Sticky right panel at Tablet and up, Nov 14, 2026: the
  right project details panel is now `position: sticky; top: 24px`,
  the same top spacing as the left nav, so it stays visible while the
  case study scrolls. It is a base rule, so it applies at Tablet
  (1024px) and up; at Phone and Small Phone the panel stays hidden.
  All five case study pages.
- `573ce7b` — Sticky nav top offsets from Framer, Nov 14, 2026: the case
  study nav is now sticky at Phone too (it was `position: static` and
  scrolled away), with `top: 24px` and the same frosted blur
  (`backdrop-filter: blur(10px)`, transparent background, transparent
  pills) as Small Phone, so the bar reads as one frosted strip. At Small
  Phone the sticky offset changed from `top: 0` to `top: 8px`, so on
  scroll there is 8px of space above the bar. All five case study pages.
- `2fe8719` — Phone nav centering: at 768 to 1023px the section pills are now
  centered and Next sits flush right, matching Framer. The middle
  `.nav-links` group takes all free space (`flex: 1`) and centers its
  pills (`justify-content: center`), while Back and Next keep their
  natural width at the edges. Below 768px the dropdown layout is
  unchanged.
- `50c255a` — Frosted sticky nav below 768px: the left panel is
  sticky at the top with a transparent background and backdrop-filter
  blur(10px), plus the Safari prefix, and transparent pills inside so
  the bar reads as one frosted strip.
- `4ef6c26` — Small Phone section nav dropdown: below 768px the four section
  pills collapse into a single dropdown in the middle of the nav, between
  Back and Next, showing the current section with a chevron. It starts
  on "Problem" and updates to whichever section is tapped. Tapping it
  opens a 2 by 2 menu of the four sections; tapping a section navigates,
  updates the label, and closes the menu. Tapping outside or pressing
  Escape also closes it. At 768px and up the four pills stay inline.
  Applied to all five case study pages. Frosted nav on Small Phone:
  below 768px the left panel is sticky at the top with Framer's exact
  treatment, transparent background with backdrop-filter blur(10px)
  (plus the Safari prefix), so page content blurs as it scrolls beneath
  it, and the pills inside are transparent so the bar reads as one
  frosted strip. At 768px and up the nav stays static with a solid
  white panel.
- `8fbc21f` — `/quil/` case study page filled in, "Care navigation
  during COVID-19", from the Quil case study index doc, covering the
  Scaling Quil / Multi Journey Home project, with the homepage journeys
  screenshot as hero and the outcomes stated honestly. Interview prep
  and personal background from the doc were left out.
- `a7f1e43` — Left and right panels populated on `/wats/`,
  `/greenhouse/`, and `/quil/`. Left nav has Back, the four section
  pills, and Next. Right panel has the logo (reused from the homepage
  card), the homepage tagline, Role, Team, Timeline 1 month, and the
  Level skills for now. WATS has no Team row. Middle column still blank.
- `e3818d6` — Homepage `.page` gap removed at 1279px and below: Tablet
  (1024-1279.98px), Phone (768-1023.98px), and Small Phone (under
  768px) all set `.page { gap: 0; }`, so the sidebar and the cards stack
  with no gap between them. Desktop and Laptop (1280px and up) keep the
  24px gap between the sidebar and the cards.
- `5687769` — Root-relative links: every internal link on the site changed from
  `./slug` to `/slug` and Back from `./` to `/`. The relative links
  broke on the case study pages because they live in subdirectories:
  Next on `/greenhouse/` resolved to `/greenhouse/level` (404) and Back
  resolved to the same page. Root-relative links always resolve from
  the domain root, so Back always lands on the homepage and Next always
  lands on the next case study. The section pills on `/level/` and
  `/attentive/` (`/level#problem` etc.) and the Design System breadcrumb
  were fixed the same way.
- `c909fe9` — Back and Next wired on all case study pages. Back goes
  to the homepage. Next follows homepage order (WATS, Greenhouse, Level,
  Attentive, Quil), lands on placeholders too, and wraps from Quil back
  to WATS. Next stays plain "Next". The three placeholder pages now use
  the same three-column layout as `/level/`, with blank middle and right
  columns for now.
- `60369c9` — `/attentive/` case study page added, "Analytics
  Dashboard", in the same layout as `/level/`, with concise copy written
  from Karl's 2021 portfolio presentation doc (Google Doc
  12cBcqKUov3rqaenvKNEiURhKeKQC41LFkjjZ1LcY_lw). Hero is the homepage
  dashboard screenshot reused for now. Project details: Product
  Designer, PM / Eng / Design Systems, 4 months, User research and Data
  visualization. Salary, leaving reasons, and interview prep from the
  doc were left out.
- `9426ccb` — Small Phone breakpoint: the About text collapses into one
  flowing paragraph too, matching Framer's Small Phone frame.
- `ddb158f` — Phone breakpoint (768–1023.98px): the About text collapses
  into one flowing paragraph with no line breaks. Framer's Phone frame
  already holds it as a single text node; the copy had split it into
  three paragraphs.
- `38d9425` — Pill hover states on `/level/` use `--border` instead of
  `--tan`.
- `5a55d30` — README notes the four empty case study placeholder pages.
- `c11a367` — Empty placeholder pages for WATS, Greenhouse, Attentive,
  and Quil (`/wats/`, `/greenhouse/`, `/attentive/`, `/quil/`), each the
  company name, "Coming soon.", and a Back link, and their homepage cards
  are now links to them.
- `0eeeb96` — Page background changed to a new 15x15px `grid.svg` in the
  repo root (stroke `#121212` at 0.07 opacity), tiled over Surface on
  every page, replacing the 21x21px Framer Grid.svg.
- `574a639` — Circular portrait `favicon.ico` uploaded (binary, 155 KB,
  16–256px sizes inside one ICO file) through the GitHub website, after
  Karl signed in and completed 2FA himself. Verified live 200.
- `8b61af5` — README rewritten as a summary of the whole site as rebuilt
  (pages, tokens, typography, interactive bits, stack, history),
  replacing the stale "based in Philly / currently at Greenhouse" text.
- `16fd72e` — `/level/` case study page added, copied from the Framer
  Level page (`/level`, node `QCxVJJyTA`): "Receipt review", hero
  level.png 2160x1350 radius 16, Problem, Solution, Outcomes, and
  Reflection sections with exact copy and numbered lists, sticky left
  nav 128px and right project details 256px, white panels with 1px
  Border, radius 8, stacking on Phone and Small Phone.
- `20db197` — Live sample cards on `/design-system/` changed from tan to
  a white fill with the Border token border, matching the tables.
- `653cba2` — Table outer border fixed: `border-collapse: separate` with
  `border-spacing: 0`, so the 1px Border shows all around. The first push
  timed out in the tool result but had actually landed.
- `36c6d61` — Tables changed to a white fill with the Border token
  border, and the Stack section now names Muse AI as the editor and
  agent of choice.
- `d210cf6` — Stack section on `/design-system/` expanded with the exact
  HTML, CSS, JS, fonts, icons, images, favicon, hosting, and editing
  details.
- `7c1ead9`, `fbfc991` — `<link rel="icon" href="/favicon.ico">` added
  to the homepage and the design system page.
- `c9a69cf` — `/design-system/` page added, with tabs Overview, Colours,
  Typography, Components, and Layout, keyboard arrow navigation, hash
  routing, and live samples.
- `59517b5` — Cursor tooltip added: a shared pill follows the mouse
  (+16px offset, clamped to the viewport), native pointer cursor kept,
  "Open tab" for Resume and LinkedIn, "Copy" switching to "Copied!" for
  1 second on Email, rows dim the label to Muted on hover, nothing special
  on touch devices.
- `acdf381` — Extra 24px removed from the sidebar: Framer's Sidebar gap
  is 0, the 24px before the Download button comes from Contact
  padding-bottom alone. All three contact rows now have the 1px
  `rgba(18, 18, 18, 0.07)` bottom border with 4px 0 padding.
- `7e8447a` — Typography root cause fixed: Framer serves full Inter 4.000
  with all character variant features, Google Fonts' static Inter strips
  them, so the site now loads Framer's Inter 4.000 latin files (weights
  400/500/600). In Inter 4 the single-storey "a" is `cv11`, not `cv03`.
- `23df0ea` — Case study cards got the 1px Border token, icons switched
  from hand-drawn SVGs to Phosphor (`@phosphor-icons/web 2.1.1`, Framer's
  icon set is literally named "Phosphor"), and the clock colon blinks via
  a CSS 1s steps animation.
- `d028006` — First attempt at the single-storey "a": `font-feature-settings`
  `cv03/cv04/cv09/cv11/blwf` added. Later found insufficient, fixed properly
  in `7e8447a`.
- `4cbf3d1` — Homepage replaced with the exact Framer copy: sticky tan
  sidebar, portrait, live Vancouver clock, Resume/LinkedIn/Email,
  Download resume button, and the five case study cards (WATS,
  Greenhouse, Level, Attentive, Quil), with images via public
  Framer URLs.
- `b6444e0` — GitHub connected as karlyitianli and a hello world page
  pushed, live at https://karlyitianli.github.io/.

## Old content

- `test-storybook/` — an earlier Storybook experiment, left as is.
