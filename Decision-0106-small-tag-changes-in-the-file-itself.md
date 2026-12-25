# 0106 Small tag changes are written into the file itself

- **Date:** 2026-12-25
- **Decided by:** George, on 25 December 2026, in Claude Code (paraphrased, not his exact words), from Claude's proposal with its measurement. The details are Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Amends [0018](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0018-write-a-copy-then-swap).

## Context

- 0018 has every change written to a copy, which then takes the file's place: a stop in the middle never damages the original.
- Clearing old tags took 5.8 seconds an album on George's server: 2,188 albums in 3 hours 30, by his log of 25 December 2026. Each file was read, copied whole, read again and swapped in, to remove a few bytes.

## Decision

A change of tags that fits in the space the old tags took is written into the file itself. The old tags are saved first, and put back after a power cut. The audio is never written to. Everything else is copied and swapped in, as before.

## Claude's calls

- **Copied as before:** a change that doesn't fit, such as a first cover; a file with another name on the disk (a hard link, such as a download program's), so that the other keeps what it has; a file the service may not write to; a link.
- **How:** the change is worked out on a stand-in, an empty file as long as the music file with its two ends and the first and last 256 KB of its audio. It is taken only if the audio stays where it was. Only the bytes that differ are written, then read back.
- **What is checked:** the file is the one the change was worked out for; its ends hold what was to be written; the first and last 64 KB of the audio are as they were. The whole audio isn't read again, as nothing writes to it.
- **Undo** knows such a file by its length, its ends and those pieces of its audio. A write or an Undo cut short is put right when the curator starts again: its record says so before the file is touched.

## Evidence

- In every format the curator writes, a file changed this way and put back is the same byte for byte; 20 changes one after another give the same tags as copies do; and a write stopped at any point is put back whole (`tests/unit/test_in_place.py`).
- 48 made-up FLACs of 16.7 MB, on R2D2 with its disk held to 160 MB/s reading and 60 MB/s writing: 17 seconds before, 0.3 seconds now, the sound the same. What it brings on spinning disks isn't measured yet.

## Consequences

- A program reading a file in the moment its tags are written can read them half changed. With a copy it read the old ones.
- Release candidate 29 can't undo what is written this way.
