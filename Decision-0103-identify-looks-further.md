# 0103 Identify looks further before it asks

- **Date:** 2026-12-25
- **Decided by:** Claude, while building [0102](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0102-matching-by-hand), under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review. George had asked for poorly matched folders to be matched better, and named what is wrong with his: names slightly wrong, the right album in another edition, and tags that are empty or useless.
- **Status:** Accepted and built.

## Context

Identify found releases through beets 2.15.0: one search by the artist and the album in the tags, whose first five releases are compared with the files. Three things followed that nobody had seen, because the albums of the [test sample](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-002-test-sample) have rare names and are tagged well:

- **One guest was enough to look in the wrong place.** Once two tracks name different artists ("A" and "A feat. B"), beets looks among Various Artists alone, even where the album artist is set. An album with a rare title was found all the same. One called Discovery or Debut wasn't.
- **Five releases are few** for an album with 39 editions. The one that has just the folder's tracks may not be among them. One with a track more could even count as sure.
- **A wrong letter, or no tags,** left nothing to search by.

## Decision

1. **An album is looked for by its artist,** whoever its tracks name as guests: by the album artist, else by the artist most of its tracks are led by. Compilations are looked for as before.
2. **Where a tag says nothing,** the names of the folder and of its files stand in for it: `Artist/2008 - Album`, `Artist - Album [FLAC]`, `01 - Title.mp3` and the like. "Unknown artist" and "Track 01" say nothing either. This is for finding the release. What is written still comes from the release.
3. **Where the release found isn't sure, or has other tracks than the folder,** every edition of that album is compared.
4. **Where nothing near is found, or AcoustID heard something else:** the albums that most of the recognised files are on (a few files are asked about, spread over the folder); else albums whose names differ by a letter or two; else by the folder's own name, where the tags are of no use without being empty.
5. **What counts as sure is unchanged:** the score set in the profile, and AcoustID agreeing on every file it knows.
6. **Files without a title or a number** go on the track nearest in length, and among those as long, in their order. beets takes lengths up to ten seconds apart for the same. Files called alike but for a number, such as `rip_01b.mp3`, are numbered by it.

## What was measured

On 25 December 2026, against George's MusicBrainz mirror, with folders made up from 120 releases: 60 well-known albums and 60 picked at random, each as ten kinds of folder. No audio was used; what AcoustID would have heard was made up for four files in five. Each figure is how many of the 120 had the right album first, without and with fingerprints.

| The folder's tags | Release candidate 28 | Now |
| --- | --- | --- |
| Right | 118, 118 | 120, 120 |
| Two tracks with a guest | 83, 83 | 120, 120 |
| Artist and album each with a letter or two wrong | 59, 59 | 119, 120 |
| Only the artist wrong | 109, 109 | 120, 120 |
| Only the album wrong | 97, 97 | 119, 120 |
| "(Remastered)" or the like after the album | 110, 110 | 120, 120 |
| None; the folder and the files are named after the album | 0, 0 | 120, 120 |
| None; the files are called Track 01 | 0, 0 | 120, 120 |
| Of no use ("New Folder"); the folder is named after the album | 0, 0 | 120, 120 |
| Artist and album only; the files are called DSC_2034 and so on | 115, 118 | 116, 120 |

- **Sure of the release:** 473 of the 1,200 before and 873 now, without fingerprints (455 and 873 with them), all of the right album.
- **An album that isn't on MusicBrainz:** the right one was taken out of every answer, for 240 folders. One was sure of a wrong release before, and two are now: each time the same album without its bonus track, which MusicBrainz lists apart.
- **Files named after nothing** (the last row): 96% are on the right track now, 45% before, without fingerprints.
- **MusicBrainz is asked** 7.7 times a folder, or 8.4 with fingerprints; 6.6 before. The more a folder is wrong, the more: up to 13.
- **The test sample's** 76 albums of 772 files came out exactly as with release candidate 28, sure and to pick alike, and took as long: 261 seconds.

Real folders are less tidy than made-up ones: the folder names here were the albums' own. How many of George's are found is to be seen on his server.

## Consequences

- Folders identified before keep what was found for them until they are identified again. **Identify all N again…**, under Pick a release and No match ([0102](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0102-matching-by-hand)), does that for all of them.
- With MusicBrainz's own servers, at a request every two seconds, a folder poorly tagged takes up to 15 seconds longer than before.
- A folder can be sure of its release by its folder's and files' names, where it has no tags. The titles and lengths have to agree as they do for tags.
