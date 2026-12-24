# 0097 Loose tracks: a folder of single tracks from many albums

- **Date:** 2026-12-24
- **Decided by:** George, on 24 December 2026, in Claude Code (paraphrased, not his exact words): kept together, with the other two ways as the library's settings, and one more setting for whether to ask for each folder. The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted; being built. Drawn on the canvas page "Loose tracks" (`Loose.dc.html`).

## Context

George asked how to handle files stored together that belong to no common release, but to tens or hundreds.

- **What happened until now.** A folder is matched as one album, or as two at most ([0077](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0077-two-albums-in-one-folder-split)). A folder made of one track each from 60 freely licensed albums was offered a compilation none of them is on, at 32%. Use would have written its tags into 48 files.
- **Whether a track's album can be told.** Given the right recording, 50 of the sample's tracks were tried on George's MusicBrainz mirror. The earliest official album that isn't a compilation, live or a remix was the right one for all 50; the album tag pointed at the right one for 46. For six well-known recordings, each on 35 to 267 releases of which most are compilations, the same rule gave the original album. Not tried: whether AcoustID recognises the tracks of such a folder, as there was no key for the test.
- **What others do.** beets tags such files one by one and files them under `Non-Album/artist/title` ([its documentation](https://beets.readthedocs.io/en/stable/reference/config.html)). Users of Picard report an album folder for each track ([forum](https://community.metabrainz.org/t/what-to-do-with-unclustered-tracks/553497)).
- **Claude offered** three things that could become of the single tracks: A, each in its own album; B, kept together as one collection (recommended); C, a folder of loose tracks for each artist.

## Decision

1. **Kept together (B) is the default.** The folder is one collection by Various Artists. Each track gets its title, artist and year; its album is the collection.
2. **Each in its own album (A) and by artist (C)** are the library's other choices, in Settings → Libraries.
3. **Ask for each folder**, a setting of its own, says whether another way can be chosen as a folder is sorted out.

## Claude's calls

- **When a folder counts as loose tracks:** its files name three albums or more and none holds half of them; or, where few files name an album, the same of their artists. A release that explains the folder decides first: one within half of a perfect score with at least half of the files on it, or one AcoustID hears half of the files on. **It is one album**, on its row, overrules it.
- **No release is offered for such a folder,** and none can be used, until the user says that it is one album.
- **Each track is recognised on its own,** by its sound first, then by its tags. Its album is the one its tag names, if the recording is on it; else the earliest official album that isn't a compilation, live or a remix.
- **Tracks that make up at least half of an album, and three or more,** become that album, whichever way is chosen for the rest.
- **Kept together, no single track moves.** The other two ways move them at once, as the sheet says first.
- **Files that aren't recognised** keep their tags and stay where they are.
- **Ask for each folder is on** until the user turns it off.
- **Undo** puts all of it back.

## Consequences

- Of the sample's 76 whole albums, none was taken for loose tracks; the three folders made of loose tracks all were.
- Built in parts: recognising such a folder first, so that no wrong tags are written; then sorting it out.
