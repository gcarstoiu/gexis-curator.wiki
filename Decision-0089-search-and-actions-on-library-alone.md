# 0089 Search, filters and actions are on Library alone; an artist and a release have pages of their own

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from his findings on rc.23 (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

On Library, the search, the filters, the sort, the actions and New library stayed on the screen when an artist or a release was open. George asked for them only at the root, where the list is.

## Decision

The search, the views, the filters, the sort, Select, the actions and New library show with Library's list only. They don't show with an artist or a release open.

## Claude's calls

- **A release opens on a page of its own on a computer too,** as an artist did. Until now it opened beside the list there. With the search and filters gone from that view, a filtered list beside it would have had nothing to say why it was short.
- **The way back** says where it leads: ‹ Library, or the artist or release it was opened from. It returns to the same place in the list, with the search and filters as they were. The browser's Back does the same.
- **Reloading** stays on what is open. Its name is not put in the page's address, which would carry it into logs and proxies.
- **A release renamed while it is open** stays open in its new folder.
- **Its own actions stay on its page:** Edit, Identify again, and each action for that album.

## Consequences

- This changes the side panel of the Library page as it was drawn on 16 December 2026 ([0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now)).
