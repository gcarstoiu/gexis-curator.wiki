# 0088 A large library loads while you go on, and no page says it is done before it is

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from his findings on rc.23 after loading his whole library for the first time (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted, changed in part by [0093](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0093-a-library-loading-has-its-pages-to-itself): Library and Identify no longer fill while a library loads

## Context

George's findings on rc.23:

- **New library seemed frozen** after its last button, for a good while, before the library or any progress showed.
- **Identify and Library, opened again while the library loaded,** said for a second or two that every folder was identified and in Library.
- **Every page was slow** while the library loaded. Settings and Plugins took seconds.
- **"Just load"** was the wrong name, and it confused that albums and artists showed in Library at once.

What Claude found, on 10,000 made-up albums (100,000 files):

- New library's request listed the whole library, file by file, before it answered. With 1 ms for each file and a third of a processor core, it took 126 seconds; with each folder's listing and each forced write to the disk slowed too, 376 seconds.
- The service listed each folder again itself as its turn came, waited for the disk several times for each, and worked out the whole library's lists again for almost every page. While it did, no page was answered.
- Identify took a list that hadn't arrived for an empty one.

## Decision

1. **New library closes at once.** Library then shows the new one loading: first how many folders are found so far, then how many are read and about how long is left.
2. **A page whose list isn't there yet says it is reading it.** "Every folder is identified" shows only when the library is loaded and it is true. While it loads, Library and Identify fill as files are read, and say which albums go where.
3. **Load only** replaces Just load. Its line says where the albums will show: in Library those whose files already name their release, in Identify the rest.
4. **Every page answers while a library loads.**

## Claude's calls

- **Library and Identify read their list again every 5 seconds while it fills,** less often on a slow server, and not while you are further down the page, have a folder or album open, or are selecting.
- **Identify shows 200 folders at a time,** with Show more, as Library does with 240 albums. Ticking all still ticks every folder of the list.
- **A library whose folder can't be read,** as when its share isn't mounted, keeps what the curator knows of it. The check fails and says why; before, it forgot every album.
- **A power cut** may lose the last moments of a check, which are read again. What is kept before a file is written or deleted still reaches the disk first.

## Consequences

- The same 10,000 albums, on the slowest of the two set-ups: New library answers in 0.05 seconds, no page waits more than 0.7 seconds (4.8 before), and in the first four minutes 3,300 to 4,900 folders are read, where rc.23 had read none.
- An album's summary now holds whom its files credit. Summaries from before are worked out again once, the first time a page asks.
- A large library's first load is still as slow as its disk: every file is opened once.
