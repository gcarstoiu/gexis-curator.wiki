# 0056 From rc.9: discs numbered from 1, a watched folder, clearing old tags

- **Date:** 2026-12-17
- **Decided by:** George, after checking rc.9 on 17 December 2026: he asked for a watched folder for new music and a way to clear old tags, and chose points 1 to 3 when asked. Point 4 is waiting for his pick of the three options for Home, drawn on the canvas page "rc.9 findings" (version 136), with the screens for points 2 and 3 and for tempo, key, moods and lyrics.
- **Status:** Accepted (points 1 to 3); point 4 open
- **Amends:** [0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound) (Home; every tag shown), the [Roadmap](https://github.com/gcarstoiu/gexis-curator/wiki/Roadmap)'s S1 (inbox folders) and S4 (bulk fix rules, its unwanted fields)

## Decision

1. **Each disc numbered from 1.** Matching numbers the tracks of a release of several discs per disc, as MusicBrainz and Picard do, with each disc's own total, instead of straight through the release, which is beets' default (`per_disc_numbering: no`).
   - So that names don't clash, a file name on an album of several discs starts with its disc, 1-01 Title, 2-01 Title, unless the library's names already use `%disc%`.
   - The health check accepts both numberings: an album numbered straight through its discs is complete. When the files' own total is higher than the tracks there, the check says so.
2. **A watched folder for new music**, set for each library. A new album that lands there is matched once its files have stopped changing, like any album of the library: a sure match waits in the preview or is applied, as Settings → Matching says, and the others wait in Review. Applied, it is tagged and moved into the library's folder by the library's names. Until then, and when it has no match, it stays in the watched folder.
3. **Clearing old tags** offers only tags the curator doesn't know: those written by other programs under names it doesn't read, which Edit lists as Other tags. Each tag name is listed with how many files have it, all ticked; any can be unticked. The change waits in the preview and Put back returns the tags. It runs on chosen albums, from Look up.
4. **Home** shows the state of things now: what runs, what needs doing, the health checks, and the library's facts (formats, sample rates, bit depths and rates, tempo, keys, moods, lyrics, covers); the history goes. Three layouts were drawn: a status board, needs-you-first and library-first. George picks one.

## Intent

George found two albums the health report called incomplete though MusicBrainz shows them whole, wanted new music processed as it arrives, and old information cleared from the files. He asked for a Home that shows how things stand, and for every field to be visible and editable where it makes sense.

## Consequences

- Albums matched before this keep their numbering until matched again; the check no longer reports them.
- The two single-disc albums George found are not explained by point 1. Their cause is still open.
- Tempo, key, moods and lyrics are shown on every track in the Library's album panel and edited in each track's row in Edit (Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), drawn on the same page).
