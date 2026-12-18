# 0060 From rc.11: jobs grouped by what started them, the toast fixed

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, after checking rc.11. He found the jobs hard to tell apart and asked for them in groups, each opening one report for everything in it, with three mock-ups to choose from. He picked option A of the three drawn on the canvas page "rc.11 findings" (version 151). He also found the toast odd on a phone: a long message turned it into a bubble, its text touching the edges. The fix is Claude's call under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), drawn on the same page, as are the other calls listed below.
- **Status:** Accepted
- **Amends:** [0059](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0059-rc10-findings-home-facts-jobs-timeline-logo) (points 5 and 6: the timeline's rows and the drop-down's finished jobs)

## Decision

1. **Jobs in groups, by what started them** (option A). A group is one thing started, by a person or by a watched folder, with every job it took: a check with its health report; a match with the apply of its sure matches; each look at a watched folder with its check, match and apply, called "New music in" the folder and marked **Watched folder**. Any other job is a group of its own. The timeline stays as it was: Now, Up next, Today, Yesterday and Earlier.
2. **A group's row** says in one line what it all came to, such as "2 albums came in · 1 moved into Music · 1 waits in Review", and lists its jobs in order with how each went. It opens one report for all of them: their figures together; the albums moved in, waiting in Review, not applied, or with no answer; and what can be done about them (Open Review, Open the preview, Undo). Its jobs follow.
3. **The toast** is as wide as its text needs, centred, up to 16 pixels from each edge of a phone and 760 pixels wide on a computer. It is rounded by half a line's height, so one line stays a pill and more lines make a rounded box. A message shows for 2.8 seconds, plus a second for every 20 characters past 50, up to 8 seconds.

Claude's calls in building it:
- The header's drop-down lists the last five groups, as the page shows them; Report opens that group. What runs and waits stays job by job there, with Pause and Cancel.
- A group's jobs each open their own report under it, as before (the drawing listed them without), so an apply's albums keep their own Undo.
- Up next's Cancel cancels each of the group's jobs that can be cancelled.
- A watched folder's job names its folder, such as "Match · /incoming", wherever it shows on its own. A library's name is added only when there are several libraries, not counting watched folders.
- Open Review and Open the preview in a report show the job's own library: a watched folder's albums wait in its own.
- A health report queued before this version names no check; it joins the check queued just before it.

## Intent

Each row is something that happened, not one step of it. A look at the watched folder is one row that says what came of the albums, instead of three rows that each say part of it.

## Consequences

- A health report's job names its check, and a watched folder's match names the check it follows (`group` in their params). An apply of sure matches already named its match (`after`).
