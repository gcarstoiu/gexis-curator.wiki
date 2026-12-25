# 0086 Jobs say what they do, nothing is left out in silence, and a new library loads and identifies

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from his findings on rc.21 and the canvas page "rc.21 findings" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Albums no longer wait for what another action found ([0107](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0107-one-go-found-and-written)).

## Context

George's findings on rc.21, read with his diagnostics:

- **A job was called only "Apply".** He asked that every job have a clear description.
- **Lyrics looked inconsistent:** three albums seemed not found, then one was, then the other two. Lyrics had been started while the sound analysis ran, and an album with finds waiting to be written is left out of the other actions ([0081](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0081-check-and-write-where-it-started)). Nothing said so. Library also read its list of finds again only about once a minute, so a run that had found three could show one.
- **The sound analysis ran as two jobs:** Lyrics had changed eight albums while they were analysed, and what was kept for them was proposed by a second job.
- **The end of New library:** he asked for Load and identify, Just load, and Close, which closes the window and adds nothing.

## Decision

1. **Each job is named by what it does, on what and how many**, such as "Write lyrics to 3 albums", with the same words in Jobs, on Home, in messages on screen, in the log and in the diagnostics.
2. **Lyrics and Sound keep the albums they have to leave for later.** Their tile, sheet and job say how many wait and for what. Once what waits is written or discarded, they are looked up, or analysed, without another click. The other actions still leave such albums out, and say so.
3. **The sound analysis is one job.** An album that changed while it was analysed is proposed again in the same job, without analysing it again. Jobs says how many albums it does at once, and which.
4. **New library ends with** Load and identify, Just load, or Close.

## Claude's calls

- **Load and identify** carries on with the browser closed. It leaves out folders whose files name a MusicBrainz release already: those are in Library, and identifying them again would take them back out. Where the library's profile writes sure releases when identifying ends, so does this, and its line says so.
- **Albums left for later** are listed in Jobs under Up next, with Cancel. Cancelling the run they were asked for with forgets them too.
- **An album found by both Sound and Lyrics** waits in one sheet, that of the action that found last, and is written once.
- **A new library's first check** is called Load; later ones stay Check.
- **First start** still ends with its own check step; whether it should end like New library is a question for George.

## Consequences

- **Two faults found on the way are fixed:** Undo in the message after a write failed every time, and undoing two finds written together left the first waiting again, against [0082](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0082-nothing-waits-again-after-an-undo).
- The database goes to schema 26. A release candidate from before can't open it again.
