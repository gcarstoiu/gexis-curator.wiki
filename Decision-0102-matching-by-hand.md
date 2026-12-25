# 0102 Matching by hand, and releases found by sound

- **Date:** 2026-12-24
- **Decided by:** George, in an interview he asked for in Claude Code on 24 December 2026 (paraphrased, not his exact words). The proposals under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted and built, after release candidate 28. Drawn on the canvas page "Matching by hand" (`Hand.dc.html`), which George agreed to on 25 December 2026.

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
- **Where it is.** **Find the release…** is on every folder identified and not yet used: to pick, without a match, failed, or sure of the wrong one. Without a match it takes Edit's place on the row. A folder that holds two albums or loose tracks doesn't have it.
- **Names nearly right are enough.** Where nothing has the names as typed, they are looked for with a letter or two wrong.
- **Several artists of one name:** the likeliest is listed, and the others are offered by what MusicBrainz says of them.
- **An artist's albums** leave out bootlegs, promotional releases and the like, as MusicBrainz's own pages do. Searched for by name, they are found.
- **What was typed is kept** with the folder while its files stay as they are, so identifying it again goes by it. A folder whose files changed since, such as by Edit, goes by its tags again.
- **What AcoustID told of a file is kept** the same way. Identifying again asks it only about the files it didn't know.
- **All at once:** under Pick a release and under No match, one button identifies all the folders shown again.

## Consequences

- The sheet asks MusicBrainz alone. A Discogs release is still given by its link.
- A search is answered by a worker of its own, ahead of what jobs ask, and nothing of it shows in Jobs. The worker stays for a minute, as beets takes a second or two to start.
- An album's editions come in one request for about 30 of them. With George's mirror a search and the first scores took about a second; an artist with 515 releases took about a second too, once the mirror had read them. With MusicBrainz's own servers, at a request every two seconds, scoring the first ten albums takes some 20 seconds by that count; the list is there meanwhile.
- An artist's first 1,000 releases are read. For one with more, the albums with as many tracks as the folder are asked for as well, and the sheet says that not every album is listed.
