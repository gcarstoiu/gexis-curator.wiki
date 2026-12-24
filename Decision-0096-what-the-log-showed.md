# 0096 Folders read side by side, small covers kept, and what else George's log showed

- **Date:** 2026-12-24
- **Decided by:** Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review, from the diagnostics he sent on 24 December 2026 and asked to have looked through.
- **Status:** Accepted

## Context

The log covers 18 to 24 December 2026, release candidate 25 among them. It showed:

- **Loading the library** took 17 minutes for 4,049 albums and 62,454 files: 16 ms for each file. The same work takes half a millisecond on the development machine, so nearly all of it is waiting for the disks, one folder at a time.
- **Four pages failed** with "database is locked" when release candidate 24 was first opened. The new version kept more in each album's summary; each page made all of them again, and waited for the others' writes until the database gave up.
- **How much undo takes up** was added up from every record each time a job moved on: 2 to 6 seconds, 70 times, while no other page was answered.
- **A cover** took 2 to 3.5 seconds: it was sent whole, and read from the music's disk each time, as often as not out of an audio file.
- **Library failed once:** an album's page was left before its Changes had arrived, and the answer looked for an album that was no longer there.
- **The database** was 963 MB, though the libraries it had held were removed.

## Decision

1. **A check reads four folders at once,** each in a worker of its own, from 24 folders on. A shorter one reads them one by one, as before.
2. **Lists get small covers,** 360 pixels wide, kept in `/config/covers`. A kept one is given at once, and compared with its file behind it, at most every 10 minutes. An album's own page shows the whole cover.
3. **Summaries are made once,** however many pages ask, and never over a newer one.
4. **Undo's space** is added up from the records that are new.
5. **What a sheet was opened with stays** for what it still does after it is closed (`Held`).
6. **The database is made smaller as the service starts,** when at least half of it, and 64 MB, is empty.

## Consequences

- Loading 1,400 made-up albums, each file held back by 16 ms, took 68 seconds, not 266. On George's server the gain was much smaller: 12 minutes 21 seconds for the 4,049 albums with release candidate 26, against 16 minutes 54 before (his log of 24 December 2026).
- A check uses up to four workers' memory, some 58 MB each, while it reads.
- 240 made-up covers of 1,400 pixels are 11 MB for a list, not 106. The covers kept take some 25 to 50 KB for each album.
- A cover changed by another program under the same name shows in the lists at most 10 minutes after they are next opened.
