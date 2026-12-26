# 0110 Small writes go side by side

- **Date:** 2026-12-26
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review. He found Clean up still very slow with release candidate 30.
- **Status:** Accepted. Adds to [0106](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0106-small-tag-changes-in-the-file-itself), changes a part of [0107](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0107-one-go-found-and-written).

## Context

- By his log, release candidate 30 cleaned 107 albums in 810 s, 7.5 s each. Release candidate 29 had taken 5.6 s.
- 0106 had made the write itself small. It said that the gain on his disks wasn't measured, and release candidate 30 was announced as fast all the same.
- What took the time: each file was opened up to 14 times, and waited for the disk alone; one album was written at a time; and each album waited for a turn to write behind Covers, which reads and writes whole files.

## Decision

- An album's files are read once each and written side by side, and the disk is waited for once for many of them. Their old tags are kept for Undo first, together.
- Clean up writes three albums at once.
- An action waits for another only where a file is written whole, such as for a larger cover.
- Which files have old tags is known from the last check, so an album without any isn't opened.

Lyrics, sound, edits and Undo are written the same way.

## Evidence

On R2D2, over a model of an array of disks that turn, with files of real size (`scratch/curator-hdd`). The model gives the time of his log first: 4.3 s an album with Covers beside it.

| What | Release candidate 30 | Now |
| --- | --- | --- |
| Clean up, 24 albums, alone | 2.08 s an album | 0.65 s |
| Clean up, 12 albums, with Covers over 12 others | 4.3 s an album | 0.75 s |
| Covers, beside it | 54 s | 46 s |
| Clean up on a solid-state disk | 0.36 s an album | 0.13 s |

How fast it is on his own disks is still to be seen. A job's last line in the log says how long it read and how long it waited for the disk.
