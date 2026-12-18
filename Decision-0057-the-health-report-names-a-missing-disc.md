# 0057 The health report names a missing disc

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, after finding which album the report still called incomplete: he asked for the report to say that a disc is missing, and to number each disc's tracks from 1 rather than on from where the first disc ends. The word "disc" is Claude's call under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amends:** [0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags) (point 1, the health check)

## Decision

1. **A missing disc is named.** When the files' own disc total names a disc that none of the album's files is on, the report says so: "disc 2 missing". Only files that carry disc numbers can say this; without them every file counts as disc 1.
2. **Each disc's tracks are numbered from 1**, missing and shared ones alike, also on an album numbered straight through its discs. When a track is missing exactly where two such discs meet, the report can't tell the end of one from the start of the next, and gives the files' own numbers.
3. **With a disc missing, the count instead of numbers.** The files' track total may then be the album's or the disc's, so the report lists no track numbers past a disc's highest one and gives the count: "disc 2 missing: the files say 8 tracks, 3 are here".
4. **"Disc", not "CD"** (Claude's call): the report already says "on disc 2", and it applies to vinyl and other media too. The index doesn't keep a file's medium; keeping it would mean reading every file once more.

## Intent

Of the two albums George found in rc.9, one was a misreading. The other is the first CD of a release of two. It was matched under rc.9 and numbered straight through, so its files carry the whole release's track total, and the report listed the second CD's tracks as the first CD's, from its last number on.

## Consequences

- An album numbered straight through and missing its last disc, as beets writes such files, is reported as missing that disc.
- Files without a disc total, whose track total is higher than the tracks there, are still reported with track numbers and the count.
- The report's lines are worked out at each check: after updating, **Check again** shows the new wording.
