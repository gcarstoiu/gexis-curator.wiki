# 0076 Disc folders of one release are matched as one album

- **Date:** 2026-12-21
- **Decided by:** George, on 21 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- Every folder holding audio files is its own album, so a release kept as CD1 and CD2 folders is matched as two albums. Each lacks the other disc's tracks, which count against its match, so each may wait in Review.
- George had seen a two-CD album split into two folders.
- Claude offered three options: join them (recommended), match each folder on its own as before, or a setting with joining as the default.

## Decision

Folders that hold different tracks of the same release, such as CD1 and CD2, are matched as one album and end up in one folder. File names already carry the disc number for a release with several discs, such as 1-01 and 2-01.

## Claude's calls

- The row says Discs joined, and offers Match each folder on its own for when the join is wrong. Each folder then waits in Review with the other disc's tracks missing; Join the discs again undoes it while neither has been applied.
- Same new folder ([0075](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0075-same-new-folder-setting)) doesn't apply to discs, as they hold different tracks.

## Consequences

- A release on several discs no longer waits in Review only because its discs are in separate folders.
