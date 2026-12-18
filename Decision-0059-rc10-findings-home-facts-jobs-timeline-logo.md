# 0059 From rc.10: Home's moods, keys and lyrics redrawn, Jobs as one timeline, a jobs drop-down, the logo

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, after checking rc.10. He asked for options for Home's moods (a pie or something like it), its keys (from low to high) and its lyrics (instrumental tracks shown, so fewer don't seem to be missing than are), the logo in place of the word "gexis", and three mock-ups of the jobs and their reports plus one as a drop-down from the header. All were drawn on the canvas page "rc.10 findings" (version 147); he picked one of each. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amends:** [0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags) (point 4, Home's facts), [0038](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0038-unraid-template-icon-and-candidate) (where the icon is shown)
- **Amended by:** [0060](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0060-rc11-findings-jobs-grouped-toast-fixed) (points 5 and 6: jobs grouped by what started them)

## Decision

1. **Moods: a mood profile** (option B). Each point is the share of analysed tracks with that mood. Opposite moods face each other: happy and sad, relaxed and aggressive, acoustic and electronic. A track can have several moods, so a pie (option A) would have added up to the moods found, not to the tracks. Instrumental leaves the moods for Lyrics.
2. **Key: every key from C up to B** (option A): twelve columns, major above the line and minor below, with the share of each. Keys written in other notations (Camelot 8A, Open Key 1m, A minor) count under their key; those in none the curator knows are counted apart.
3. **Lyrics, as drawn:** Synced, Plain only, Instrumental, Not found, Not looked up yet. A track is instrumental when the lyrics look-up (LRCLIB) or the sound analysis found no voice in it. A track with lyrics counts by its lyrics. The share given is of the tracks with words. Lyrics found but not yet written count in a row of their own when there are any, "Found, not written yet" (Claude's call: "waiting in the preview", as drawn, isn't always true, since they stay unwritten when their edit is removed).
4. **The logo:** the curator's icon replaces the word "gexis" in the side bar, on a phone's top bar and in the menu. "Curator" keeps its colour.
5. **Jobs as one timeline** (option A): Now, Up next, then Today, Yesterday and Earlier, newest first, each job with what it did in one line; a job opens its report right under it, with what can be done about it.
6. **A jobs drop-down** (option D), as well: a Jobs button at the top of every page, with a ring for how far what runs has got and how many jobs run or wait. It opens what runs and waits, the watched folder and the last five jobs with their reports; All jobs opens the page. Home's Now card stays.

Claude's calls in building it:
- The major and minor colours, and the moods' one colour, passed a colour check for colour-blind readers on the card's background.
- On a computer, the Jobs button sits at the top right of each page, in a slim row above the page's heading, so it never covers a page's own buttons. On a phone it sits in the top bar beside Menu, and its panel drops at full width.
- Reports show what the service keeps for each job. No job keeps the drawing's per-track counts for lyrics and sound, so their reports list the albums found, waiting or failed. The drawing's "Try the failed again" waits for a way to retry, which doesn't exist yet. The health report's sections and its button show on the latest check only.
- The watched folder's line says what Home says: the folder and how often it is looked at.

## Intent

The facts say what is there without false impressions: moods as shares of tracks, keys in musical order, and instrumental tracks not counted as missing lyrics. Jobs show what runs from any page, and each report opens where its job is.

## Consequences

- The album list keeps, for each album, which tracks have no lyrics and which the sound analysis heard no voice in, for the Library's new lyrics conditions (Instrumental, Not found, Found, not written yet). It is worked out again once after updating, from the index, without reading the files.
- The menu's Jobs entry stays.
