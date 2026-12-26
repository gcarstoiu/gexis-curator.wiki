# 0092 A library's albums can come from another folder, moved or copied into its own

- **Date:** 2026-12-24
- **Decided by:** George, on 23 December 2026, in Claude Code, from his findings on rc.24 (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted; amends [0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library), [0023](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0023-copies-follow-the-library-they-land-in), [0079](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0079-identify-and-library-apart) and [0090](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0090-folders-are-the-librarys-alone)

## Context

George had a library set to Build a clean copy, whose 2,000 albums named their release from the start. Rename offered 900 of them. He expected every identified album to reach the new folder, and expected them to be moved there, not copied.

Tried on made-up albums, release candidate 24 did this:

- Rename copied only the albums named differently. No action copied the others.
- An album could be written only once: a second action was refused, as its files were in the new folder already.
- The copies showed nowhere in the curator.

This came with 0079 and 0081, which made each of Library's actions a step of its own, on the library's own files.

## Decision

1. **A third way for a library's files: Move into another folder,** beside Clean in place and Build a clean copy.
2. **Every identified album goes,** whatever it is named.

## Claude's calls

- **The new folder is the library.** Library, its actions, Duplicates and the health report are about the albums there. The folder they come from is kept for the library: its folders are identified in Identify, and it is never a library to pick.
- **An album goes when you say so.** Library offers all that are ready at once, after a sheet that lists each folder now and after. A release used in Identify takes its album along at once, as from a watched folder.
- **An album edited by hand** isn't identified by that: it stays in the old folder, with its new tags, until it is added. With a clean copy the original isn't written to, so a copy is made and waits instead.
- **Each gets the names of the library's pattern as it goes.** No tag is changed by it. What an action found and hasn't been written yet is written with it; the sheet says so.
- **What is in an album's folder goes too:** covers, booklets, scans. Where a name is taken, as by the cover of another disc, the second gets a number. A music file that can't be read stays.
- **An album folder that is there already is never written into.** The album stays, and Library says which stayed and why.
- **Undo** takes an album back, or removes its copy. What was written to it since is undone first; before, that later change could no longer be undone.
- **Into a library there already:** its albums become that library's, written its way (0023), and no second library is made.
- **A change of mind:** while nothing has gone, the library can be its old folder again, or another folder. After that the library stays where it is, and the old folder can be let go of; its files stay on disk.
- **Libraries that build a clean copy are brought over as the new version starts:** the folder of the copies becomes the library, with its name and profile. No file is touched, and albums copied before aren't offered again.

## Consequences

- The database is schema 29: an earlier release can't open it.
- Measured on made-up albums of ten tracks, on R2D2: 4,040 moved on one mount in 11 minutes and back in 7; copying went at about 4 albums a second. Unraid's disks weren't measured.
- A check of a library leaves out other libraries' folders inside it, so the new folder may hold the old one.
