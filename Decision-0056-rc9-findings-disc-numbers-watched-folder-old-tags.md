# 0056 From rc.9: discs numbered from 1, a watched folder, clearing old tags

- **Date:** 2026-12-17
- **Decided by:** George, after checking rc.9 on 17 December 2026: he asked for a watched folder for new music and a way to clear old tags, and chose points 1 to 3 when asked. For point 4 he picked option C of the three drawn on the canvas page "rc.9 findings" (version 136), and had everything on that page built for the next release candidate. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), as drawn there.
- **Status:** Accepted
- **Amended by:** [0057](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0057-the-health-report-names-a-missing-disc) (the health check), [0058](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0058-health-checks-named-by-the-albums-they-count) (the health checks' names), [0059](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0059-rc10-findings-home-facts-jobs-timeline-logo) (Home's moods, keys and lyrics)
- **Amends:** [0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound) (Home; every tag shown), the [Roadmap](https://github.com/gcarstoiu/gexis-curator/wiki/Roadmap)'s S1 (inbox folders) and S4 (bulk fix rules, its unwanted fields)

## Decision

1. **Each disc numbered from 1.** Matching numbers the tracks of a release of several discs per disc, as MusicBrainz and Picard do, with each disc's own total, instead of straight through the release, which is beets' default (`per_disc_numbering: no`).
   - So that names don't clash, a file name on an album of several discs starts with its disc, 1-01 Title, 2-01 Title, unless the library's names already use `%disc%`.
   - The health check accepts both numberings: an album numbered straight through its discs is complete. When the files' own total is higher than the tracks there, the check says so.
2. **A watched folder for new music**, set for each library. A new album that lands there is matched once its files have stopped changing, like any album of the library: a sure match waits in the preview or is applied, as Settings → Matching says, and the others wait in Review. Applied, it is tagged and moved into the library's folder by the library's names. Until then, and when it has no match, it stays in the watched folder.
3. **Clearing old tags** offers only tags the curator doesn't know: those written by other programs under names it doesn't read, which Edit lists as Other tags. Each tag name is listed with how many files have it, all ticked; any can be unticked. The change waits in the preview and Put back returns the tags. It runs on chosen albums, from Look up.
4. **Home, the library first** (option C): the library's facts fill the page (formats, sample rates, bit depths and the bit rates of lossy tracks, tempo, keys, moods, lyrics, covers and artist pictures, decades), each bar opening its albums in the Library; what runs, what to do and the health checks sit in a rail beside them, above them on a phone; the history goes.

## Intent

George found two albums the health report called incomplete though MusicBrainz shows them whole, wanted new music processed as it arrives, and old information cleared from the files. He asked for a Home that shows how things stand, and for every field to be visible and editable where it makes sense.

## Consequences

- Albums matched before this keep their numbering until matched again; the check no longer reports them.
- The two single-disc albums George found are not explained by point 1. On 18 December 2026 one turned out a misreading and the other the first CD of a release of two; the report now names a missing disc ([0057](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0057-the-health-report-names-a-missing-disc)).
- Tempo, key, moods and lyrics are shown on every track in the Library's album panel and edited in each track's row in Edit. In Edit they sit on a second line under each track's title and artist, rather than in one long row as drawn, so the row fits a sheet.
- Several moods or genres typed in Edit, "Relaxed; Sad", are written as values of their own, as the sound analysis writes them; before, they would have been written as one value.
- Lyrics typed in Edit also get a `.lrc` or `.txt` file beside the track, as LRCLIB's do, and only where no such file is there.
- The Library has filters for sample rate, bit depth, bit rate, tempo, key, mood and old tags, which Home's bars open.
- The check keeps each file's tempo, key and moods as values, its bit rate and the names of its old tags: the first check after updating reads every file once more.
- A watched folder is a library of its own, in a mode that moves its albums into the library it serves when applied, named "Incoming for" that library. A library that builds a clean copy can't have one: its folder holds the originals. Turning one off is refused while an album moved in can still be put back.
