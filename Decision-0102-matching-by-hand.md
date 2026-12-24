# 0102 Matching by hand, and releases found by sound

- **Date:** 2026-12-24
- **Decided by:** George, in an interview he asked for in Claude Code on 24 December 2026 (paraphrased, not his exact words). The proposals under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted, not built yet. It comes after release candidate 28, and is drawn on the canvas first.

## Context

With release candidate 27, 683 of George's 1,825 folders waited for a release to be picked. Many have a poor match. He wants those matched better, and an easy way to match a folder by hand where the curator can't. What he sees most often is wrong:

- the artist or the album in the tags is slightly wrong;
- the right album is found, but another edition of it;
- the tags are empty, and only the folder or the file names say what it is.

That a release isn't on MusicBrainz at all is not what he sees.

## Decision

1. **One sheet to find the release:** an artist and an album, filled in from the tags or the folder's name. Correcting either and searching gives the releases. With only the artist, it lists all their albums.
2. **Editions:** the curator takes the one that fits the files best, says which it is, and offers the others below it.
3. **The same mistake elsewhere:** once an artist's name was corrected, the other folders with the same wrong name are offered, to be identified again with one tap.
4. **Files and tracks:** a file can be given another track of the release, or none.
5. **Finishing:** Use, from the same sheet. Then it offers the next folder to pick.

## Claude's calls

- **Releases are found by sound too.** What AcoustID hears of a folder's files only ranks the releases found by name today. Where the names find nothing close enough, the releases that most of the recognised recordings are on are tried as well. What was heard is kept from the last time, so AcoustID isn't asked again.
- **A corrected name is for the search alone.** What is written into the files is the release's, once it is used.
