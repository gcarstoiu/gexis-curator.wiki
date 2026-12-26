# 0113 Whether a file plays

- **Date:** 2026-12-26
- **Decided by:** George asked that files be checked for whether they play as they are loaded, before anything is identified, that all that don't be shown, and that the same be an action of the library. How is Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Adds to [0105](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0105-what-couldnt-be-copied-says-so) and [0109](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0109-files-that-play-are-opened).

## Decision

- **While loading,** each file's first 5 seconds are decoded, and its end is looked for: how much music the file itself says there is, and how much is there. The loading page counts those that don't play.
- **Identify lists them** under Don't play, in place of Can't be read, each with what is wrong: "Stops early: 2:51 of 4:40 are there". They can be tried again or put in quarantine. A file that can be read is identified with its album all the same.
- **Health check,** an action of Library, plays every file from beginning to end, without a sound, and writes nothing. It finds damage inside, and FLAC files that no longer match the checksum they were made with.
- **The health report** lists what doesn't play, as it is now. It has two more checks: tracks much shorter than on their release, and albums in more than one format.

## Claude's calls

- Loading doesn't play whole files: his library would be read from beginning to end, which takes hours, before he could start.
- What is known of a file goes with it when the curator writes, renames, moves or copies it.
- "Leave it, and stop flagging it" leaves a file that can be read in its album: it is still tagged and renamed.
- An album that loses a file to quarantine is identified again, if the file was on one of its tracks.
- Two albums are played at once, at low priority: a disk that turns gives one file at a time best, and albums are often on several disks.
- A track counts as shorter than on its release from 20 seconds and a tenth of its length.
- FLAC's own program is added to the image (`flac` 1.5.0, 441 KB installed, GPL-2.0-or-later): the decoder that was there doesn't compare a file with its checksum.

## Evidence

- One track in 11 forms, whole, cut, damaged and ending in zeros, 44 files in all, and 50 more from other encoders and with other programs' tags. All damage was found but for what is listed below, and nothing whole was called damaged.
- 780 freely licensed files of the test music: two were said to stop early. Both do: 280 of 284 seconds and 223 of 364, by their releases on MusicBrainz.
- Loading took 21 ms a file where it took 15, on the model of a disk array ([0110](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0110-small-writes-side-by-side)).
- On the same model, a health check read 1.4 GB in 27 s, about 50 MB a second. Clean up beside it took 0.7 s an album, as it does alone.
- Three actions at once over 1,007 albums (Health check, Clean up and Rename), the service killed half way and started again: every album was played, renamed and cleaned, and nothing known of a file was lost.
- The versions checked: `fpcalc` 1.5.1 with FFmpeg 7.1, as in the image, and `flac` 1.5.0.

## What it doesn't find

- An MP3 that doesn't say how long it is and was cut between two frames. Its release's track length tells, once it is identified.
- Damage inside WAV, AIFF, DSF and WMA files, which players play as noise.
- A few damaged bytes inside an MP3's frame, which plays as a click.
