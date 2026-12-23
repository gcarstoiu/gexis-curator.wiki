# 0087 Duplicate releases: found where each copy is, and deleted from disk after the warnings

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from the canvas page "Duplicates · three takes" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- George asked for duplicate releases, not duplicate songs, to be found in Identify and in Library, with the option to delete one from disk and every warning that calls for. A song that is on an EP, an album and a compilation is not a duplicate.
- Three takes were drawn: A, each copy where it is found; B, a page of its own; C, set aside first and deleted later. George picked A, and asked what happens when both copies are in Identify. That case was then drawn too.
- The roadmap's S2 moved copies to a quarantine folder and deleted nothing. This goes further, at George's request.

## Decision

1. **The same release is the same MusicBrainz release**, in one library, with the same tracks. Another edition is another release; the discs of one release are one album ([0076](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0076-disc-folders-joined)).
2. **In Identify**, a Duplicates chip shows folders that are a release Library already has, and pairs both still in Identify, each with the copies compared.
3. **In Library**, a Duplicates tile opens a sheet with each release that is there more than once.
4. **The copy to keep is chosen for the user:** every track first, then lossless, then the higher resolution or bit rate. The user can choose the other. What the other copy has that the kept one lacks is said, and files only it has can be moved across first.
5. **Delete asks first:** which folders go, with their files and size; that only a backup brings them back; that every file in them goes; that players stop finding them; that their Changes go; and a box to tick.
6. **Keep both** leaves them, and is remembered.

## Claude's calls

**What counts**

- Tracks are the same by their disc and number, or by the recording each names. One more than 10 seconds shorter doesn't stand in for another. Of equal copies, the one in Library is kept.
- Not listed: two copies that each lack something the other has, albums without track numbers, and a folder holding two albums.
- With three or more copies, several can be kept.

**What goes, and what moves**

- Files about a copy's own files (rip logs, cue sheets, playlists, `.nfo`, `.lrc`, checksums, the artist's picture) go with it and aren't offered to the other; the confirmation names them.
- A larger cover takes the cover's name in the folder kept, and the smaller one stays beside it as `cover (before).jpg`. Any other file whose name is taken gets "(2)". Nothing is replaced.
- A folder inside a copy that holds other music is left alone. Music the curator can't account for stops the delete.

**Checked again just before each copy goes**

- The copy kept is there, unchanged since it was shown, and read to its end. This is slow for large albums, and it is the only way to know the disk still gives it back.
- The two are two places on the disk: not one folder reached twice, nor the same files under two names.
- Neither folder has changed. Otherwise that copy isn't touched, and a message says why.
- A read-only file stays, and is named.

**Where it isn't offered:** a library that builds a clean copy, a read-only folder, a watched folder.

**On the screens, beyond the drawing**

- In Identify, "Delete the one in Library…" where the folder there is the better copy.
- A Kept copies chip, to list again what was kept with Keep both.
- "Can't go", with why, on a copy that is being looked up, edited or written, or has finds waiting.
- The warning about Changes shows only where something could still be undone.
- Library's tiles sit in two rows on narrower screens, as seven don't fit in one.

**After a stop:** a delete that was confirmed carries on after a restart, by the plan the user was shown. A cancelled one finishes the copy it is on. No notification is sent.

**Red** is used for Delete alone. The design had none.

## Consequences

- This can't be undone by the curator; only a backup brings the files back.
- The database goes to schema 27, so an earlier release can't open it again.
- Not tried on a network share.
