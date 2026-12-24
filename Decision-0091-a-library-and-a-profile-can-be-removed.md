# 0091 A library can be removed from the curator, and so can a profile in use

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from his findings on rc.24 (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted, changed in part by [0093](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0093-a-library-loading-has-its-pages-to-itself): a library is gone at once, and the curator stays open after the last one

## Context

George couldn't delete a library, nor a profile. He asked for the library to go without the files it holds. A profile's Remove was greyed out while a library used it, with nothing to say why; as no library could be removed, a library's own profile couldn't either.

## Decision

1. **A library can be removed,** in Settings → Libraries. Everything the curator keeps of it goes. No music file is read, changed, moved or deleted by it.
2. **A profile can be removed while libraries use it,** by choosing the profile they use instead, in the same sheet.

## Claude's calls

- **The sheet says first** what goes, that no file is touched, and how many albums can't be undone any more: the undo records go with the library.
- **What only reads or looks things up stops** by itself, so a library loaded by mistake can go at once. While an album is being written, removing is refused; the sheet names the job.
- **Its watched folder goes with it.** Its profile stays, as another library may be made from it.
- **The last library can be removed.** The curator then asks for a first library, as at first start.
- **The last profile stays,** as every library needs one, and the sheet says so.

## Consequences

- Its folder can be added again as a new library, which is read from the start.
- A library's number is never used again, so a page still open on the old one can't show the new one in its place.
