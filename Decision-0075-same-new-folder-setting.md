# 0075 Two albums for one new folder: a profile setting, Same new folder

- **Date:** 2026-12-21
- **Decided by:** George, on 21 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- **Two albums can be renamed into one folder.** A FLAC copy and an MP3 copy of one release, for example, get the same new folder from the naming template. The curator doesn't notice before applying. Files in different formats end up side by side, every track twice. With the same format, the second album stops at its first file, as a move never replaces a file, and is put back as it was.
- Claude offered four options and recommended Keep them apart: keep them apart, wait for the user, put them together, or leave one where it is.

## Decision

A setting in each library profile, **Same new folder**, with all four choices:

- **Leave one where it is**, the default. The better copy moves; the other keeps its folder, file names and tags.
- **Keep them apart.** The second copy gets a folder of its own, named after its format, or numbered when both are the same format.
- **Wait for you.** Neither moves until the user chooses for the two; both wait in Review.
- **Put them together.** Both go into one folder, and players show every track twice.

## Claude's calls

- The better copy is the lossless one, then the one with the higher bit rate.
- A copy left where it is isn't counted as ready to apply, as nothing changes for it.
- The setting covers copies that hold the same tracks. Two folders that hold different tracks of one release are discs ([0076](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0076-disc-folders-joined)), and end up in one folder with no track twice.
- With Wait for you, the two rows and Review offer the other three choices for that pair, with Undo. Under the other three, the rows point to the setting.

## Consequences

- The clash is found before applying, and the rows in Library → Folders say what will happen.
