# 0108 Another edition goes into a folder beside the one there

- **Date:** 2026-12-25
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review, from his log of release candidate 29.
- **Status:** Accepted. Adds to [0075](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0075-same-new-folder-setting) and [0105](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0105-what-couldnt-be-copied-says-so).

## Context

- 49 of George's albums weren't copied because a folder with their name is in the library. The curator didn't say whether that was the same release or another edition of it, and for another edition it offered no way on but Edit.
- Rename had the opposite fault. Where the other album's files had other names, such as an MP3 edition beside a FLAC one, it put both albums into one folder. Nothing was lost, and Undo took it back, but players show such a folder as one album with every track twice.

## Decision

- **Another edition** of an album there, by the release its files name, goes into the library by itself, into a folder beside the other: `2001 - Tide (deluxe edition)`.
- **The same release** stays, as 0075's default says, and its row says what both are. **Copy it beside that one** takes it along all the same. A profile set to **Keep them apart** does so by itself.
- **Rename** never puts an album into a folder that holds another's music. It gets a folder beside it in the same way.

## Claude's calls

- **What is in the brackets:** what MusicBrainz tells the edition apart by (its disambiguation), up to 60 characters; else the format, where the other album has another; else a number.
- **An album whose files name no release** isn't taken for another edition: it stays, and its row offers the choice.
- **A folder without music** in the way, such as one with only a text file, stops the album as before. The curator doesn't put music in between files it doesn't know.
- An album named so counts as named by the library's pattern, for as long as the other is there.

## Evidence

`tests/integration/test_beside.py`: five folders of one album, by copying and by moving: two other editions, one in FLAC, one in MP3 and one release twice. Undone, every file is as it was.
