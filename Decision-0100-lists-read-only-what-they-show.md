# 0100 Lists read only what they show

- **Date:** 2026-12-24
- **Decided by:** Claude, from the diagnostics George sent with release candidate 27 on 24 December 2026. Under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted and built, in two steps: first with the small columns moved to the front, which was never released, then with two tables.

## Context

After 1,825 folders were identified, Library, Identify and Home took 2.5 to 5.7 seconds to get their lists each time something had changed. The log's times show two causes:

- **Every page waited for one thing.** Three requests ended within 19 milliseconds of each other, 5.3 seconds after a job had ended and as the next one began. When a match ends, and after every pick, the curator looks for copies of one release bound for one folder ([0075](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0075-same-new-folder-setting)). It read every album's proposal whole for that, on the thread that answers all pages.
- **Each list read the whole database.** SQLite reads a row from its start. A proposal's large columns, the releases it could be and what each would change, stood before the small ones the lists show. With 1,824 made-up proposals, a list read 17,267 pages, 71 MB. George's database is 184 MB.
- **Each new state wrote an album's whole record again.** Using 1,272 folders at once held every page up for 6.2 seconds. And an album edited in Library kept a second copy of its changes, for Undo, where the lists read.

On the development machine that takes 0.15 seconds. With each read held back by 60 microseconds it took what George's log shows. That his storage is that slow for each read isn't known: it is the explanation that fits.

## Decision

1. **A proposal is kept in two tables** (schema 32). The first has what the lists show. The second has the large parts: the releases, the changes, what AcoustID heard of each file, and what the album had before an edit, a pick or a pair. The lists get a mark in the place of those.
2. **Which albums share a folder is read from their summaries.** Only those that do are read whole, and only what changes is written.
3. **What needs an album's state reads its state:** the sound analysis, lyrics and Use read every proposal whole.
4. **A mirror that refuses a request as busy is given a rest** of half a second, doubled each time: it is asked without a gap, and twice nothing was nothing. A request sent again is said once, in the service's name.

## Consequences

- With 1,824 proposals and each read held back by 60 microseconds, in the running service:

| | Before | After |
| --- | --- | --- |
| The longest any page waits as a match ends | 7.3 s | 0.6 s |
| Library's, Identify's and Home's lists, asked for together | 2.6 s | 0.6 s |
| Using 1,272 folders at once, during which no page answers | 6.2 s | 0.2 s |
| What a list reads of the proposals | 17,267 pages | 505 pages |

- Release candidate 27 can't open a database of schema 32.
- The first start after the update writes the proposals anew: 0.4 seconds for 1,824 on the development machine.
- What is large goes into the second table; a new large part of a proposal's detail is named in `proposals.LARGE`.

## Not changed

- George's mirror didn't answer within 10 seconds 28 times in the 2 hours 40 minutes, and refused some at 6 moments. Each was asked again, and no folder failed for it. At most four requests are with it at once, one for each folder being identified.
