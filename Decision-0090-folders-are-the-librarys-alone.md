# 0090 Folders are asked for once, with the library; a profile never asks for one

- **Date:** 2026-12-23
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review, from his finding on rc.23 on the same day (paraphrased, not his exact words). It reverses part of what he chose in [0070](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0070-library-profiles).
- **Status:** Accepted

## Context

George found the folders' set-up strange: he was asked for one with a profile, then again with a library, and didn't see why the first was needed.

- A profile held "What it does with the files": clean in place, or build a clean copy. Changed to a clean copy, it asked each library that used it where its copies go.
- New library then asked for its folder, and for its own copies' folder when the profile chosen built copies.
- Settings → Libraries asked for the copies' folder a third time, in the sheet that picks the profile.

## Decision

1. **What happens to the files is the library's,** with its folder and where its copies go. New library asks for the three together, in its second step.
2. **It is changed in Settings → Libraries,** under What happens to the files.
3. **A profile never asks for a folder.** It holds how files are written (players, tags, names) and what is looked up.

## Consequences

- **Libraries of before keep what they do:** each takes over what its profile said, and its copies' folder stays. The database goes to schema 28, so an earlier release can't open it again.
- **Two libraries of one profile** can differ: one cleaned in place, another building a clean copy.
- **Picking another profile** no longer changes where a library's files end up.
- **A folder mounted read-only** starts New library's step on a clean copy, the only way it can be used.
