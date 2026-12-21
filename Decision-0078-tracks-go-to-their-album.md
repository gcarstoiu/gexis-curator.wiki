# 0078 Tracks in another album's folder go to their album

- **Date:** 2026-12-21
- **Decided by:** George, on 21 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- A few tracks of one album can sit in another album's folder. Each folder is matched on its own: the extra files count against the album they sit with, and the album they belong to has those tracks missing, so it most likely waits in Review. When the first album moves, the files stay in its old folder ([0072](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0072-audio-files-on-no-track-stay-put)), and the second has gaps until the user moves them by hand.
- Claude offered three options: move them to their album (recommended), leave them where they are as before, or a setting with moving as the default.

## Decision

Files that fit no track of their own folder's album, but fit missing tracks of another album in the same library, go to that album's folder when it is applied. That album then counts as complete.

## Claude's calls

- Both rows say what happens. Leave them here, on the album they sit with, or Leave them there, on the album they belong to, turns it off: the album then has those tracks missing and waits in Review. Move them here puts it back, until the album is applied.
- They are found by their AcoustID fingerprints, which the curator already takes for every file in a folder when a key is set, so no extra lookups are needed. Without a key, only their tags can tell.

## Consequences

- If the album they sit with is applied first, the files wait in its old folder until their own album is applied.
