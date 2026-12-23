# 0087 Duplicate releases: found where each copy is, and deleted from disk after the warnings

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from the canvas page "Duplicates · three takes" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted; being built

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

- **The service checks again just before deleting**, and refuses a folder when anything differs from what was shown: the kept copy gone or with fewer tracks, either folder changed, or both being the same folder.
- **Not offered** for a library that builds a clean copy, a read-only folder, or a watched folder.
- **Red** is used for Delete alone. The design had none.
