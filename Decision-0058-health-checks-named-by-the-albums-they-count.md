# 0058 Health checks named by the albums they count

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, checking rc.10: he found the Health card's names confusing, a ✓ beside "No tags at all" reading as if the problem were there. Of three options shown to him as drafts in the question itself, he picked the first. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amends:** [0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags) (point 4, Home's health rail)

## Decision

1. **Each check is named after the albums it lists**, and shows how many it found, or "none":
   - Albums with no tags
   - Albums with tags missing
   - Albums that disagree with themselves
   - Albums with track numbers missing or shared
   - Albums split across folders
   - Albums without MusicBrainz IDs
   - Albums without a front cover
   - Albums with files that can't be read
   - Albums with files left as they are (Claude's call, in the same form)
2. The same names head the full report's sections and the Library's health filter. A report kept from before shows the new names at once, without a new check (Claude's call).
3. A check that found something has an amber dot, as drawn on the canvas page "rc.9 findings" (version 136). The build had left its colour out, so it showed grey (a fix, not a new choice).
4. **Check again says when it reads files once more** (Claude's call, under [0035](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0035-say-what-happens-first)): after an update that keeps more about each file, its sheet says how many files the check reads again, with the time a full read takes, instead of "Usually a few seconds".

## Intent

Every row reads the same way: a number is always a count of albums with that problem.

## Consequences

- Plugins' checks keep the names their plugins give them.
- The options were drawn as text in the question, not on the design canvas; the canvas's Home page still shows the earlier names.
