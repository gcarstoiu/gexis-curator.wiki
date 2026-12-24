# 0094 Long lists are kept, compressed, and sent again only when they changed

- **Date:** 2026-12-24
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), from the thorough check of performance George asked for on 24 December 2026.
- **Status:** Accepted

## Context

The screens read whole lists: every album, every folder, every proposal, the health report. With 10,000 made-up albums:

- opening Home sent 28 MB, and Settings and Plugins 7 MB, 6.4 of it a list of proposals that no page showed more than a few of;
- nothing was compressed, neither the lists nor the screens' own script (600 KB);
- moving from page to page read the same lists again, 8 to 18 MB each time;
- every request about a library counted its files first;
- each open tab held a connection to hear of changes. A browser keeps six to one address, so a seventh tab never opened.

## Decision

1. **Answers are compressed,** the lists and the built scripts and styles alike.
2. **A list carries a tag.** A screen that holds the list asks with its tag, and is told that it is the same rather than sent it again.
3. **An answer that comes from the database alone is kept** as it was sent, until anything in the database changes.
4. **Proposals are asked for by state:** the screens get those that wait to be written, and the counts of the rest.
5. **How many proposals are in each state, and which albums can be undone,** are counted from indexes (schema 30).
6. **Rows handed to the database together are kept together,** with one wait for the disk, not one for each.
7. **A tab nobody looks at stops listening** after 5 seconds, and asks at most once a minute. Looked at again, it reads what may have changed.

## Consequences

- Home sends 1.1 MB on its first opening with the same library, and nothing when it is opened again and nothing changed. Real tags compress less well than made-up ones: how much depends on the library.
- With 2,300 albums on a set-up slowed to a third of a processor core, against release candidate 25: Library opens in 0.6 seconds, not 3.0; Identify in 0.4, not 1.5; Home in 3.2, not 4.9. With 10,000, Home's first opening after a change still took 18 seconds there.
- The screens keep long lists as they came, without following each field of each row.
- Release candidate 25 can't open a database of schema 30.
- A new long list goes through `worked_out` in `answers.py`, with `lasting=True` only where it reads nothing but the database.
