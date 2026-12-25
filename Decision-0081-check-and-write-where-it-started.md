# 0081 Check and write where an action started; Jobs shows what runs

- **Date:** 2026-12-22
- **Decided by:** George, on 22 December 2026, in Claude Code, from the canvas page "Preview and Jobs · three ways" (paraphrased, not his exact words). The details are Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Its second go-ahead for Library's actions is replaced by [0107](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0107-one-go-found-and-written).

## Context

- After rc.19 George found that going back and forth between the preview and Jobs, every time, was confusing, and that Jobs doubling as history made no sense. He asked for three more pragmatic alternatives that still kept some protection against mistakes.
- Claude drew three: A, check and write where the action started; B, one Changes page; C, write straight away with examples before and Undo after. George picked A.

## Decision

1. **No preview page.** What one of Library's actions finds for several albums shows in the sheet that started it: Start, then Find, then Check and write. Every album is ticked; each opens on its changes, before → after; Write writes the ticked albums; Discard leaves them all as they were.
2. **Closing the sheet keeps what was found.** It waits on Library as a chip ("Rename · 12 albums · ready · Open"), which opens the sheet again.
3. **Undo is with each album.** After writing, the toast offers Undo for the whole action. Each album's panel lists its Changes (when, what), each with Undo, for as long as undo records are kept.
4. **Jobs shows only what runs.** Finished jobs are not listed there.

## Consequences

- Nothing is written before it has been seen, and each album can still be put back.
- Everything else that waited in the preview finds its place in the sheet that started it: Home's look-ups, the health report's Put together and Move aside, Edit, and an artist's pictures.

## Claude's calls while building it (#136, #137)

For George's review at the phase's end:

- **Unticked albums** are discarded when the ticked ones are written, so a run leaves nothing half-waiting.
- **The health report's Put together and Move it aside** write at once after their sheet, as Edit does, with Undo beside the message, since each concerns one album and its sheet already shows what moves.
- **A run that finds nothing** says so in its sheet, and why, from its job's albums. **A write refused** for an album (its files changed since) says why on its row.
- **An Undo that leaves files** changed since they were written names them in a message that stays until closed, as Jobs' report used to.
- **Changes on an opened row in Identify** too, for a folder written to before it is in Library (an edit, putting together, setting aside), so Undo isn't lost there with Jobs' history gone.
- **Waiting changes from older versions**, whose job is no action, are named after what they do: Rename when files move, else Edit.

