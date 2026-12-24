# 0095 Library shows its albums first, and what a check of every page found

- **Date:** 2026-12-24
- **Decided by:** Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review, from the thorough check of user experience he asked for on 24 December 2026. Drawn on the canvas page "rc.25 findings" (`Better25.dc.html`).
- **Status:** Accepted, for review. Changes how [0079](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0079-identify-and-library-apart) shows Library's actions, which George had chosen.

## Context

Every page was looked at on a computer (1280 by 900) and on a phone (390 by 844), with every sheet opened and closed by a tap outside it.

- **Library** showed no album without scrolling. Five rows of controls and the panel "What the albums could use" came first.
- **The jobs button** took a row of its own on a computer, and touched Settings' tabs.
- **"28 to identify"** also stood at the top of Identify itself.
- **The card "Now"** showed a full bar and the last check's time while nothing ran.
- **Identify's rows** said the best release's percentage twice, and not which release it was.
- **Settings on a phone:** its tabs took three rows, and values broke in the middle of a word.
- **The editor** closed on a tap outside it or on Escape, and everything typed was lost.
- **The Filters menu** stayed open when tapped outside, as the jobs panel did.

## Decision

1. **Library:** search and view in one row; filters, sort, layout and Select in the next; what the albums could use in a third, each action with how many albums need it. Its sheet says the rest, as before. The number of albums shows once a search or filter is on. While albums are selected, the panel is as it was.
2. **The jobs button is in the bar at the top** on a computer. What waits isn't said on the page it opens.
3. **Now** shows only while something runs or is paused.
4. **Identify names the best release** in the row. Why it isn't sure enough is in the opened row.
5. **Settings on a phone** has its tabs in one row, and each value under its name. The Identify tab is gone: its one line said what Services and keys says.
6. **The editor asks** before it throws changes away; Cancel still does so at once.
7. **The Filters menu** closes with a tap outside it.
8. **Jobs** is titled Jobs, as every page is by its name in the menu. Home no longer says twice how much the library holds.

## Consequences

- At 1280 by 900 the first albums show at once; on a phone they start on the first screen.
- Every sheet was closed by a real tap outside it in the walk before the merge, but for three that fill a phone's screen (the editor and the two finders), which have Close at the top.
