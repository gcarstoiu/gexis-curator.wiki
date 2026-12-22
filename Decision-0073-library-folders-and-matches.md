# 0073 Library → Folders and matches: one row per album, with its candidates

- **Date:** 2026-12-20
- **Decided by:** George, on 20 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted; its rows moved to Identify by [0079](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0079-identify-and-library-apart)

## Context

- **No overview of how folders became albums.** A user could not see, before applying, which folders the curator had grouped into an album, which release each matched, or where its files would go. George had undone renames that joined albums from different folders. He liked how Picard shows this.
- **Five mock-ups** were drawn on the design canvas, with the same made-up library:
  - a: two panes, as in Picard;
  - b: one row per album;
  - c: folders, albums and releases joined by lines;
  - d: the folder tree now and after applying;
  - e: a map with one tile per album.
- Claude recommended b. It shows where the files will go, keeps an album in two folders on one row, gives space only to the albums that need the user, and stacks on a phone without tabs.
- On b, a row first showed only the release it was matched to. George noticed the other releases and their scores were missing. Claude offered two options: list them in an opened row and allow a pick there (recommended), or keep them in Review only.

## Decision

1. **Layout b.** A third view in Library, next to Albums and Artists. Each row shows the album's folder or folders, how close the match is, the release, and the folder it goes to. A row that isn't plainly sure says why, with its choices. Opened, it lists each track beside its file, with a match level in five bars.
2. **An opened row lists the candidates**, best first, as Review does, each with its score and what its fingerprints, track order and differences say. Picking one shows the files against it, and Use this release changes the match. The row then says Picked by you, with Undo. An album waiting in Review can be settled from its row.

## Claude's calls

- A state of its own for a folder holding two albums, with its own colour and icon.
- An applied album shows as Tidy, and one not identified yet as Not identified.
- An album with no match waits in Review, as in the app today, so it counts among those to review.

## Consequences

- The cases b brought up were decided one at a time: scores as percentages ([0074](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0074-scores-as-percentages)), two albums for one new folder ([0075](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0075-same-new-folder-setting)), disc folders ([0076](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0076-disc-folders-joined)), a folder holding two albums ([0077](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0077-two-albums-in-one-folder-split)) and tracks in another album's folder ([0078](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0078-tracks-go-to-their-album)).
- The whole-app prototype on the canvas carries the view, Library → Folders, before it is built.
