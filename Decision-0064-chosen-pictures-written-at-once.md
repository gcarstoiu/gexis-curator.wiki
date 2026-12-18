# 0064 A picture chosen by hand is written at once; pictures apart from the biography

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, checking Find a cover… and Find a picture…: a portrait, background or cover he chose himself shouldn't wait in the preview, since he has already chosen it; and the pictures should be separate from the biography. He also asked whether the automatic look-up fetches backgrounds, and should if it doesn't. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amends:** [0063](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0063-find-a-cover-or-picture-from-every-service) (the choice waited in the preview)

## Decision

1. **A cover, picture or background chosen in Find a cover… or Find a picture…, or uploaded there, is written at once**, without the preview.
2. **An artist's picture, background and biography are separate** in the preview: what the automatic look-up found for each waits on its own, and is applied or removed on its own.

Claude's calls:
- Written at once means a job, as applying is: what it replaces is kept in the undo record, and Jobs can put it back. The sheet says what it writes before the button is pressed ("Write this cover": into the album's files and cover.jpg; "Write this picture": into the artist's folder).
- Opened from Edit, Find a cover… fills Edit's cover, which is saved with Edit's other changes as Edit saves them.
- The automatic look-up already fetches a background, from fanart.tv and TheAudioDB (Wikimedia Commons has none), when their keys are set, and writes it as `fanart.jpg`. An artist for whom only a background was found was counted as having nothing; a background alone now waits in the preview too.
