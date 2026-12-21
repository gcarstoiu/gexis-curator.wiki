# 0077 A folder holding two albums is split

- **Date:** 2026-12-21
- **Decided by:** George, on 21 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- A folder is matched as one album. When it holds two albums, the files of the second fit no track; they count against the match, so it most likely waits in Review. Picked, the first album moves and the second's files stay where they are ([0072](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0072-audio-files-on-no-track-stay-put)).
- Claude offered three options: split them (recommended), keep them as one album as before, or a setting with splitting as the default.

## Decision

When a folder's files fit two releases, each album goes to its own folder. Files that fit neither stay where they are. Each part must be sure enough on its own, or the folder waits in Review. One apply tidies both.

## Claude's calls

- The row shows one line per album, and offers Match as one album for when the split is wrong. The label offered with the options was Keep together; it was changed because the other album's files stay behind when one album moves, so nothing would be kept together.
- Matched as one album, the folder waits in Review with the other album's files on no track; Split into two albums undoes it.

## Consequences

- Matching such a folder takes a second lookup, for the files the first release leaves over.
