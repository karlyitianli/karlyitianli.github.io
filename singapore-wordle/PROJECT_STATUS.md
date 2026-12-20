# Singapore Wordle — PROJECT_STATUS

Last updated: December 20, 2026 (afternoon PT)

A Singapore-flavored daily Wordle, cloned from vancity-wordle and reworded
city by city: one 5-letter word a day, six guesses, every word a little piece
of Singapore. Live at https://karls.design/singapore-wordle.

## Stack

- Single `index.html`, no framework, no build step, no dependencies
- Daily word flips at midnight Singapore time (America/Singapore), so the
  new word lands at 8am Vancouver time
- Self-hosted Phosphor icons (inlined as a data URI), merlion favicon and
  apple-touch icon, same engraving style as the Vancouver crow
- Streaks and stats saved in the browser (localStorage keys
  `singapore-wordle:*`)
- Analytics: Google tag G-V860QR9DCR in the head, same GA4 property as the
  rest of karls.design

## Deploy path

The live page is served from the `singapore-wordle/` folder of
karlyitianli/karlyitianli.github.io, matching the vancity-wordle pattern
(its live copy lives in the same repo under `wordle/`). This repo is the
source of truth; its `index.html` and the live copy are kept byte-identical.

## Word list notes

- 365 Singapore-flavored 5-letter words, each with a clue and most with a
  fact, mirroring the Vancouver structure
- Today's puzzle (#354, Sun Dec 21 Singapore time) is SATAY
- Word categories: places (BEDOK, TELOK, TIONG), transport (TAPIN, FARES),
  food (LAKSA, PRATA, BAKWA), Singlish (KIASU, SHIOK, DULAN, TAHAN),
  culture (LUNAR, GETAI, KOLAM), nature (OTTER, VANDA, CIVET), urban life
  (DECKS as in void decks, LIFTS, FLOOR G)

## Milestones

1. **Clone and retheme.** index.html copied from vancity-wordle; WORDS,
   CLUES, FACTS replaced with the Singapore set; title, help text, storage
   keys and fallback clue reworded; daily clock moved to
   America/Singapore; merlion favicon replaces the crow.
