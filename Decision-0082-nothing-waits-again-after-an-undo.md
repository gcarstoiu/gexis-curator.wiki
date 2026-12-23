# 0082 After an Undo, nothing waits to be written again

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, answering a question from the walk before release candidate 20 (paraphrased, not his exact words). The details are Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- Before [0081](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0081-check-and-write-where-it-started), an Undo put what an action had found back in the preview, to be written again or taken out. 0081 kept that: after an Undo, what the action found waited again in its run, as a chip on Library.
- The walk before rc.20 showed it: undoing a Rename brought the Rename run back on Library. George was asked whether an undone action's finds should wait again, or be dropped. He said they shouldn't wait again.

## Decision

1. **After an Undo, the album is as it was before the action found anything.** Nothing of that action waits to be written, and no run comes back on Library.
2. The action can be started again for the album from Library, as for any album that needs it.

## Consequences

- Library's tiles and Home count an undone album as needing that action again.
- Sound proposes an undone album's values again from what it kept, without analysing it again; Lyrics looks it up again.

## Claude's calls

For George's review:

- **An Undo of Use** puts the album back in Identify, sure of its release, as it was before Use: Identify keeps what it found for each folder, and has no run.
- **Put back of an artist's files** (an artist's page, and the album files shown with it): what the look-up found doesn't wait to be written again either. The artist counts as without a picture until Artist pictures runs for it again. A picture chosen by hand was already dropped ([0064](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0064-chosen-pictures-written-at-once)).
