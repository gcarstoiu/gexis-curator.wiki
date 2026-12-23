# 0084 Identify one artist, or one folder, at a time: the list grouped

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from the canvas page "Identify one artist · three options" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- After rc.21 George asked whether a folder of several artists, each with several releases, can be identified one artist at a time. It couldn't: Identify lists each folder that holds music, and they could only be ticked one by one, or all under a chip.
- Three options were drawn: A, the list grouped by artist or by folder; B, a field to find one artist or folder; C, a column of artists or folders beside the list. Claude recommended A.

## Decision

**Option A.** Above Identify's list, **Group by** offers Nothing, Artist and Folder. Each group's heading says how many folders it has and how they stand, folds, ticks all of its folders, and has **Identify N folders** for those not identified yet.

## Claude's calls

- **Nothing** is chosen until the user picks another; the browser remembers the choice.
- **The artist** is what the files' own tags say, as nothing is identified yet. Spellings that differ only in capitals or spaces are one group; any other difference is two. Folders without an artist come last.
- **A folder** is the one an album's folder sits in. Albums directly in the library's folder are under the library's name.
- **The chips come first:** a group holds the folders of the chip chosen.
- **The group's Identify** takes folders not identified yet and those a service didn't answer for. Folders with no match are left out, as their own button is Edit; ticked, they can still be looked up again.
- **The sheet before Identify** says "again" only of folders something was found for before.
- **Not changed:** loose files of three or more releases in one folder. Such a folder is still split into two albums at most ([0077](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0077-two-albums-in-one-folder-split)).
