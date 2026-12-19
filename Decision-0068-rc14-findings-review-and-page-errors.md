# 0068 rc.14 findings: Review opens every album; errors in the page are logged and said

- **Date:** 2026-12-19
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review. George reported on 19 December 2026 that on rc.14 the Review page sometimes didn't open, and that when it did he couldn't open the albums waiting there, after he had picked a release for two of them.
- **Status:** Accepted, for George's review

## Context

George's diagnostics showed every request answered, in milliseconds. The fault was in the page. Svelte 5 stops drawing a list whose items repeat a key, and in a built page it throws an error and nothing else. Review keyed each candidate by its title, year, country and track count, which two editions of a release share. From then on the album shown stayed as it was, and when such an album came first, Review opened without its candidates. Nothing of it reached the log, so the diagnostics couldn't show it.

The same could happen in three other places:

- the preview's Sound tab, where 16 style names sit under two genres in the model;
- Home's Years card, where the 1920s and the 2020s both read "20s";
- Edit, for a file whose moods repeat one.

## Decision

Claude's calls:

1. **Lists whose items may repeat are kept apart by their place**, not by what they show: Review's candidates, the Sound tab's styles and moods, Home's bars and columns, Edit's moods, and the lines of the confirming, Find a cover and plugin sheets.
2. **An error in the page is logged and said.** The page sends it to the service, which logs it in the area Page with a reference. The log keeps the message and the built page's frames, nothing else of their address, at most ten a minute. The page shows the error toast of [0061](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0061-clean-logs-diagnostics-and-plain-errors): "The page stopped working: reload the page to carry on. Settings → Diagnostics shows what happened, under reference E-…", with Show in log.
3. **A style under two genres is named once** in the Sound tab, as it is written.
4. **Home's Years card writes decades in full** ("1920s", "2020s") when two would read alike.
5. **The diagnostics zip blanks a service named by its address**, such as a MusicBrainz mirror on the home network, as the log does. Settings → Diagnostics still shows it.

## Consequences

- Albums with two alike candidates open, and both candidates show.
- The next such failure is in the diagnostics, with its reference and where it happened.
- Edit's image upload says the curator can't be reached when it can't be, instead of failing silently.
