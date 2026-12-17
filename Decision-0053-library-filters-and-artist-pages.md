# 0053 Library filters, an Artists view with artist pages, and Look up for a whole artist

- **Date:** 2026-12-17
- **Decided by:** George asked for all three on 17 December 2026, and chose two things: filters made of conditions and saved by name, with many fields, folder and covers among them; and an artist page listing its albums in the library, then the rest of its discography from MusicBrainz. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), drawn on the canvas page "Filters and artists" (version 127), which George approved before it was built.
- **Status:** Accepted

## Decision

1. **Filters** replace the Library's three fixed ones (All, Not matched, Without a cover), on the Albums, Artists, Genres, Years and Folders views.
   - A condition is about the album (artist, album artist, title, genre, year, folder, format, lossless or lossy, number of tracks, when added), what the curator did (matched, cover, lyrics, tempo, key and moods, artist picture, changed by the curator), or a section of the health report.
   - Every condition must hold; a condition with several values takes any of them.
   - A filter is saved by name, for every library. A folder condition only finds albums in the library it was made in.
   - **Look up these…** opens the Look up sheet for the albums shown.
2. **Lyrics, tempo, key, moods, sample rate and bit depth come from the files.** The check reads them with each file's tags, so a file read before this is read once more by the next check (schema 21, a read version per file). Match signatures are unchanged by it.
3. **Artists view:** each album artist as a round picture: the one a look-up found, else the one already in its folder, else its initials. Sorted by name, most albums or recently added.
4. **An artist's page,** in place of the list: picture, facts, links, biography and credits; how far its albums have got; its albums here, and the compilations it is on as a track artist; then its other release groups from MusicBrainz, without bootlegs (`release-group-status=website-default`), grouped as albums, EPs, singles (folded), live, compilations and other. Asked when the page opens, at most 300, kept for an hour, from the mirror when one is set. An artist without a MusicBrainz artist gets no discography.
5. **Look up… on an artist's page** covers the whole artist: its albums in the library and its picture and biography.

## Intent

George wanted to find albums by what they lack and look them up again in one go, and to browse by artist with their pictures and what is missing from their discography.

## Consequences

- The first check after updating reads every file again once. It only reads.
- The old By artist view and its inline artist card are gone; the artist page holds Put back and Open the preview.
- Saved filters are a list in the settings, at most 100, each with at most 30 conditions.
