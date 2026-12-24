# 0093 A library being loaded shows how far it is and nothing else, and one removed is gone at once

- **Date:** 2026-12-24
- **Decided by:** George, on 24 December 2026, in Claude Code, from his findings on rc.25 (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Changes parts of [0088](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0088-a-large-library-loads-while-you-go-on) and [0091](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0091-a-library-and-a-profile-can-be-removed).

## Context

George's findings on rc.25:

- **Removing a library took very long,** and its control read as a line of text, not a button.
- **Removing every library seemed to remove the AcoustID key** too.
- **The last step's buttons** were not the ones he expected.
- **The jobs panel** stayed open when he tapped outside it.
- **While files are loaded,** Identify and Library showed lists that were still filling, so actions could be started on part of a library.

What Claude found:

- A library of 10,000 made-up albums with its proposals and undo records is a database of about 500 MB. Its rows were deleted while the request, and every other page, waited: on a slowed disk another page waited 58 seconds.
- The AcoustID key was never removed. With no library left the curator went back to first start, whose third step asked for a key without looking whether there was one.
- On a phone, the panel's click-away layer filled the top bar only, since that bar is blurred: a fixed element inside a blurred one is held by it.

## Decision

1. **While a library is loaded for the first time, Identify and Library show how far it is, and nothing else.** No list, no action.
2. **Removing is a button that says Remove.**
3. **The last step is Back, Load and identify (the main one), and Load only.**
4. **The jobs panel closes with a tap anywhere outside it.**
5. **Keys and settings stay** when libraries go.

## Claude's calls

- **Home does the same as Identify and Library** while the library loads: its To do list starts Library's actions. The bar with what waits for you is hidden meanwhile. Jobs, Settings and Plugins work as always, and another library, loaded before, can be used.
- **A library is gone from every page as soon as Remove is pressed.** Its folder, its name and its profile are free at once. What the curator kept of it is cleared afterwards, a little at a time, and carries on after a restart.
- **After the last library is removed, the curator stays open** and offers New library, with the profiles that are there. First start asks for a library only where none was ever added.
- **First start ends the same way as New library.** Opening the curator without loading anything is gone. If an AcoustID key is there already, first start says so and keeps it.
- **More albums coming into a library in use** from another folder don't block it: its Library stays usable, with a card that says how far the other folder is.
- **A message at the bottom of the screen lets a tap through** to what is under it.

## Consequences

- Removing the library of 10,000 albums answers in 0.02 seconds, and no other page waits longer than that. Clearing its records took 9 seconds in the background on the development machine.
- The lists of a library being loaded are no longer read again and again while they fill.
