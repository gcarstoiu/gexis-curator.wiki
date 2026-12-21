# 0072 Audio files that fit no track stay where they are

- **Date:** 2026-12-20
- **Decided by:** George, on 20 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- **A folder is matched as one album.** Audio files in it that fit no track of the chosen release counted against the match, but went with the album when it was applied: into its new folder, under their old names. A clean copy copied them too.
- **The preview never said which files.** It named unmatched files only as one of the ways a match differs.
- **What that did.** A folder holding two albums sent the second one's files into the first one's new folder. A few tracks of another album, stored with this one, followed this one.
- The question came up while George looked at the mock-ups of the Library's folders and matches on 20 December 2026. Claude offered three options: leave the files where they are until the user decides (recommended), move them with the album as before but list them, or move them to the album AcoustID names when it is sure.

## Decision

Audio files that fit no track of the album stay where they are when it is applied. They are neither moved with it nor copied. George saw no point in carrying files that weren't matched anywhere.

## Claude's calls

- A stray file's lyrics files (the `.lrc` or `.txt` with its name) stay with it.
- Covers, booklets and other files that aren't audio still go with the album.
- The old folder is kept while those files are in it.
- A file left as it is (an unreadable one) is not matched either, so it stays too, and its mark stays with it in the index.

## Consequences

- After an apply the old folder can still hold audio files. The index drops the folder with the album, so the next check of the library reads it as a folder of its own, and the next match takes it as a new album.
- Which files stay is not shown before applying yet. That comes with the Library's view of folders and matches, still to be chosen from the canvas. (Chosen in [0073](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0073-library-folders-and-matches).)
- The folder that held two albums and the tracks stored with the wrong album are still not found by the curator. Those are open questions for George. (Decided in [0077](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0077-two-albums-in-one-folder-split) and [0078](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0078-tracks-go-to-their-album).)
