# 0074 Scores as percentages everywhere

- **Date:** 2026-12-21
- **Decided by:** George, on 21 December 2026, in Claude Code (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- The mock-ups of Library → Folders and matches ([0073](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0073-library-folders-and-matches)) showed a percentage, higher meaning closer. Review, the preview and the threshold setting ([0041](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0041-matching-settings)) showed beets' distance, lower meaning closer.
- Claude offered two options: percentages everywhere (recommended), or distance everywhere.

## Decision

Every score the app shows is a percentage: 100 × (1 − distance). The ranking and the point at which a match is sure stay the same: the default threshold, a distance of 0.04 ([0007](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0007-auto-apply-threshold)), reads "sure enough at 96% or more". George also asked for the whole-app prototype to carry the new view and percentages.

## Claude's calls

- Percentages are whole numbers, rounded down, so an album shown at 96% is always sure enough at 96%.
- The threshold setting reads "Sure enough at", from 75% to 100%, with a warning below 96%.
- Distances stay what is stored and compared; only what is shown changes.

## Consequences

- Review's queue and note, the preview's line and the setting change wording, for example a distance of 0.12 becomes 88%.
