# 0062 Albums of several artists filed under the first credited artist

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, checking rc.12. An artist's picture couldn't be written because one of its albums, credited on MusicBrainz to the artist presenting another, had been filed in a folder named after the whole credit, which looked like an artist of its own. He asked why the curator named it so, when MusicBrainz shows one artist presenting another, and chose the first of three options asked of him. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted

## Decision

An album credited to several artists ("X presents Y", "X & Y", "X feat. Y") is filed under the first credited artist's folder: in folder names, the album artist field stands for the first of the album's credited artists. The tags keep the whole credit, so players still show it as credited.

Claude's calls:
- It holds for every library's names, the default and a library's own: in a folder name, `%albumartist%` is the first credited album artist; in a file name, the whole credit.
- The separate artists come from MusicBrainz when an album is matched, and from the files' own tags when names are worked out again (Look up → File and folder names). Files that carry only the whole credit, written as one name, keep their folder until the album is matched again.
- What each file's name is made from keeps the separate artists, so a later change of names files them the same way.
- Settings → Libraries → Folder and file names says so in its notes.
- Asked by George how compilations and soundtracks fare: an album credited to Various Artists, as MusicBrainz credits compilations (one credit, its special artist `89ad4ac3…`), stays under Various Artists; a score credited to several composers goes under the first. Artist look-ups skip Various Artists, which is no artist to find a picture or biography for.

## Intent

An artist's albums share one folder, as they share one artist on MusicBrainz, so the artist's picture and biography have one place to go.

## Consequences

- Albums already filed under a whole credit move into the first artist's folder when their names are worked out again or they are matched again, through the preview.
