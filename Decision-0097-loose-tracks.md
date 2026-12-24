# 0097 Loose tracks: a folder of single tracks from many albums

- **Date:** 2026-12-24
- **Decided by:** George, on 24 December 2026, in Claude Code (paraphrased, not his exact words): kept together, with the other two ways as the library's settings, and one more setting for whether to ask for each folder. The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted and built. Drawn on the canvas page "Loose tracks" (`Loose.dc.html`).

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
- **A track missing from an album in Library** is offered to go there, before anything else, and is ticked. It takes the tags of the tracks beside it as they are now, edits by hand included; its own title, artist and credits stay. Only albums the curator identified are looked at, and not those of disc folders. One file goes for each missing track.
- **Kept together, no single track moves.** The other two ways move them at once, as the sheet says first. The collection is named after its folder, and the sheet lets the user name it otherwise. Its tracks are numbered in the order of their file names. What names a release (its IDs, label, barcode and the like) isn't written into them.
- **By artist,** the album is called Loose tracks, in a folder of that name under the artist's. A track of a compilation goes under its own artist.
- **In Library** a collection says Loose tracks. It has no year or genre of its own, and shows for each track which album it is from. Rename leaves it alone, and Covers doesn't count it as lacking one.
- **Files added to a collection later** are looked at by the next identifying. The tracks already in it keep their numbers, so only the new ones are written. Identified again with nothing new, it stays in Library.
- **A name taken where a track would go,** or a second file of the same track: that file stays, with its tags as they are, and the others go.
- **Files that aren't recognised** keep their tags and stay where they are.
- **Ask for each folder is on** until the user turns it off.
- **Undo** puts all of it back, from the Changes of any album it made; its sheet says that the whole folder goes back. What was written to one of those albums since has to be undone first.

## Consequences

- Of the sample's 76 whole albums, none was taken for loose tracks; the three folders made of loose tracks all were.
- Of the tracks whose recording was given, as AcoustID gives it, each was put on the album it was taken from: 51 of 51, 50 of 50 and 32 of 32 in the three folders. By tags alone, on a mirror that can't search recordings, 35 of 60 were recognised, and none was put on another album than its own.
- Each way was written to those files and undone: every byte came back.
- With four tracks of a ten-track album in Library and the other six among the loose ones, all six went to their places, and no album-level tag differed among the ten.
- Not tried: a folder of loose tracks with a real AcoustID key.
- The database is schema 31, so an earlier version can't open it.
- Built in three parts: recognising such a folder ([#167](https://github.com/gcarstoiu/gexis-curator/pull/167)), so that no wrong tags are written; then sorting it out ([#168](https://github.com/gcarstoiu/gexis-curator/pull/168)); then offering tracks to the albums in Library that miss them ([#169](https://github.com/gcarstoiu/gexis-curator/pull/169)).
