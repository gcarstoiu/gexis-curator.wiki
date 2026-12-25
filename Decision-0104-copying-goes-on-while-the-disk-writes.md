# 0104 Copying goes on while the disk writes, and takes everything with it

- **Date:** 2026-12-25
- **Decided by:** Claude, on George's findings the same day (paraphrased): is there a way to copy faster, as long as the files stay whole; and it isn't clear that the covers a job counts were there already, nor what else is copied, such as booklets and artist pictures. Under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review. It amends [0092](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0092-a-librarys-albums-can-come-from-another-folder) and [0101](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0101-all-at-once-and-what-stays-behind).
- **Status:** Accepted and built ([#179](https://github.com/gcarstoiu/gexis-curator/pull/179)). Drawn on the canvas page "Copying, and what couldn't be" (`Copying.dc.html`).

## Context

Release candidate 28 copied George's albums at about 42 MB a second: 571 GB in 3 hours 40 minutes, by his log. For each file it read, checked, wrote and waited for the disk, one after the other. While the new disk wrote, the old one stood still, and the other way round.

## Decision

1. **The next file is read while the last ones wait for the disk.** One file at a time is read, and one at a time is waited for: a disk that turns loses more by going back and forth than it gains.
2. **What was checked before is still checked.** Every copy is read back and compared with what was read, its audio apart from its tags where those change. A file gets its name only once the disk has it. Undo knows each file by its checksum.
3. **A copy whose tags don't change is the same file, byte for byte.** Before, its tags were read and written again, which could change how they are stored.
4. **Where a disk fails, the file is copied anew** after 2 and then 10 seconds, before the album is given up and what was written of it is put back. A disk is never asked again whether it has what it failed to take: it may say yes and have lost it.
5. **Many albums on their way have a queue of their own.** Working out where 2,079 albums go had waited two hours for the 1,128 before them, and so would have a release picked meanwhile.
6. **A restart half way through an album** puts back what was written of it, then writes it again. Before, half of it stayed in the library, and the album was refused as being there already.
7. **What goes with the tracks is counted,** by kind, on Jobs while a job runs and in Library's list of what was left: covers, booklets and scans, lyrics files, artist pictures and biographies, and other files. It says that they were in the old folder, and that none is looked for.
8. **An artist's own files go too:** a picture or a biography in the artist's folder. It is the artist's where every album in it is by the same artist, two at least, or where it has the artist's name. Copied, they go with the first album; moved, with the last. One in the new folder already stays as it is.

## What was measured

On R2D2, on 25 December 2026, with 8 made-up albums of 12 FLAC files of 20 MB and one more file each, the middle one of three runs:

| | Release candidate 28 | Now |
| --- | --- | --- |
| Reading held to 160 MB a second, writing to 60 | 43.8 s | 36.0 s |
| Reading held to 160, writing to 500 | 15.4 s | 13.4 s |
| No disk held back | 9.0 s | 5.0 s |

- 36.0 seconds is close to the least such a disk allows: 2.08 GB at 60 MB a second is 34.7. How much faster copying is on George's server isn't known. The job's last entry in the log now says how long it read and how long it waited for the disk.
- The first two lines were measured with limits the system sets on a program's disk use. They save up what isn't used, which no disk does, so two real disks may gain more.

## Consequences

- Where the new disk is the slower one, nothing in the curator makes it faster. On Unraid's array, its documentation gives 20 to 40 MB a second for the default write mode and 40 to 120 for Turbo Write, with every disk spinning ([Arrays](https://docs.unraid.net/unraid-os/using-unraid-to/manage-storage/array/overview), read on 25 December 2026).
- Moving between two mounts still goes one file at a time.
- Files in other folders than the albums' and the artists' aren't copied, and the list says so.
