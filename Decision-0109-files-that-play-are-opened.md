# 0109 Files that play are opened, and mended when they are written

- **Date:** 2026-12-25
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review. He asked whether so many files that can't be read is the curator's doing.
- **Status:** Accepted. Adds to [0105](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0105-what-couldnt-be-copied-says-so) and [0106](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0106-small-tag-changes-in-the-file-itself).

## Context

- In part it was. The curator goes by what mutagen can open. Of 20 odd files made as other programs leave them and that the curator refused, a decoder (ffmpeg) played 14 in full. The curator called most of them damaged.
- They were: an MP3 whose tag states a wrong length, so that its picture stands before the music; more than a megabyte of something else before the music; a tag version that never was; a FLAC file with something before it, or with a broken picture or comment; and FLAC and MP3 files with each other's ending.
- How many of George's are like these isn't known: his log didn't say why each was refused. The next one does, without names.

## Decision

- **Such a file is opened,** identified, copied and tagged like any other. Its music is found by its own frames, and what can be made out of its tags is kept.
- **When its tags are written,** the file that takes its place begins as it should. The music is byte for byte the same. Undo brings back the file as it was.
- **A file with another sort's ending** is opened as what it is, and Rename gives it the right one.
- **A file that plays but holds no tags,** such as bare AAC, is said to play. It stays where it is, and isn't put in quarantine with the damaged ones.

## Claude's calls

- **Nothing is changed by looking.** Only a write that was asked for anyway, or a copy, mends a file.
- **How sure it is that it is music:** six MP3 frames in a row, and frames through four fifths of what follows; a FLAC's first frame by its number and checksum. A video with MP3 sound isn't taken for one.
- Before a file is called damaged, the decoder that makes fingerprints is asked whether it plays.
- Files that couldn't be read are tried once more at the next check.

## Evidence

- `tests/unit/test_mend.py`: eight kinds of such files are read, written, copied and put back byte for byte; noise, pictures, web pages, zeros and cut headers are still refused.
- Of the 14 that play, 10 are now opened. The other 4 are bare AAC or FLAC in an Ogg file, which the library the curator builds on has no tags for.

## Consequences

- An album's tracks that were left out as unreadable can come back at the next check, and Identify can then find more of the album.
