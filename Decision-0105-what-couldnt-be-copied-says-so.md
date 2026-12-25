# 0105 What couldn't be copied says so, and files that can't be read have a place

- **Date:** 2026-12-25
- **Decided by:** Claude, on George's findings the same day (paraphrased): more albums came up under Sure while the sure ones were being copied; albums asked for could be asked for again; those ready to copy were in Library while the others were in Identify; the files that can't be read should be somewhere he can look at them, with what is wrong with them; and the log was full of warnings. Under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review. It amends [0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now), [0092](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0092-a-librarys-albums-can-come-from-another-folder), [0099](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0099-a-damaged-file-is-left-out-of-identifying) and [0101](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0101-all-at-once-and-what-stays-behind).
- **Status:** Accepted and built ([#179](https://github.com/gcarstoiu/gexis-curator/pull/179)). Drawn on the canvas page "Copying, and what couldn't be" (`Copying.dc.html`).

## Context

- **The new ones under Sure had failed.** An album that couldn't be written went back to where it was, without a word. In the log, the two times 3 albums were asked for again are the first six that had failed, and they failed again.
- **27 of the 41 albums that failed fit faults of the curator's own,** though the messages blamed the files. Each was made again with made-up files, and refused by release candidate 28:
  - 17 were said to be unreadable. The hidden name a file has while it is written had an ending of its own, and a FLAC file that begins with ID3 tags was then taken for an MP3.
  - 8 were said to have changed since they were identified. A tag such as "Ann; Bob" was read as two names when identifying, and as one when writing.
  - 2 were said to have audio that would change. An ID3v1 tag a few bytes short, or a FLAC block that states a wrong length, was taken for audio.
- The other 14 had a folder in the library already.
- **A file the disk failed for once** was never read again while nothing changed it. So the curator couldn't tell a passing failure from a damaged file.

## Decision

1. **Not copied** (Not moved, Not written) is a state of its own in Identify. Each album says why. One whose folder is in the library already opens that one, or can be left where it is. Others can be tried again, alone or all at once.
2. **Identify is where albums are sent on their way,** all with one button: those sure of their release, which get its tags, and those whose tags name it already, which keep theirs. Library had a button of its own for the second kind; it now points to Identify.
3. **On their way** holds those asked for. Nothing offers to copy them again.
4. **Can't be read** lists the files. As it opens, each is read again from beginning to end. It says in words what is wrong: empty, only zeros, cut short, another sort of file under a wrong ending, or a disk that failed. One that can be read now is counted in again.
5. **Quarantine** puts them together in one folder, beside the library's folder unless another is chosen, each in a folder named as its album's, with a list of what is wrong with each.
   - In a library the curator changes, they are moved there. Changes can undo it.
   - Out of a folder that albums are only copied from, they are copied: George decided that such a folder is never changed ([0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library)). They are no longer listed.
   - It takes the place of `.set-aside`, the hidden folder in the library. Files there stay there.
6. **A file the disk failed for is read again** at once, and at each check.
7. **The log says once for each job** how many albums it couldn't write, and why, as a warning. Which ones is at Info. A slow answer is at Info too: it is for making the curator faster, and nothing to act on.
8. **A track shows the lyrics it is marked with,** also where they are in a `.lrc` or `.txt` file beside it, and says which.

## Consequences

- Albums that failed with release candidate 28 are under Not copied after the update, with the old reason. **Try again** is what to do with them.
- Which players would show a file in a folder beside the library depends on what folders they are given, which wasn't checked.
- A FLAC file named .mp3 is named as such, but not renamed.
