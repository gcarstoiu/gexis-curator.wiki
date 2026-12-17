# 0052 Album 33 of the test sample replaced

- **Date:** 2026-12-17
- **Decided by:** George chose to replace the album rather than keep it (paraphrased). How the replacement was found is Claude's call under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amends:** the sample of [Finding 002](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-002-test-sample)

## Decision

1. **Out:** Kellee Maize's *Age of Feminine*. The archive item and MusicBrainz state CC BY 3.0, but every file's own copyright tag states CC BY-NC-ND 3.0 ([#73](https://github.com/gcarstoiu/gexis-curator/pull/73)).
2. **In:** Glenn Brown's *3 Crows and the Moon*, a 2007 EP of 8 MP3 tracks, CC BY 2.5 Australia. The archive item and MusicBrainz both state it, and the files state no licence.
3. **How it was found:** no eligible album was left under the first run's rules. All 96 left over are by artists who already have 2 albums in the sample. So Finding 002's method ran again, unchanged, on the licence addresses it had left out: CC BY and BY-SA 1.0, and every country port of 2.0, 2.5 and 3.0.
   - 374 addresses, with https only, which is how MusicBrainz stores them.
   - 168 releases; 37 qualified; 24 items hold the album; 22 were eligible.
   - The first eligible album in the same seeded order was taken; albums whose licence the item states come first.
   - It passed [0017](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0017-sample-excludes-four-countries): MusicBrainz places the artist in Australia, the label has no area, and the archive description names none of the four countries.
4. **Every file in the sample** was read for a licence of its own. No other file states a non-commercial or no-derivatives licence.

## Intent

Keep the sample free-culture, as [0011](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0011-test-data-freely-licensed-only) asks, without loosening a rule George set: the per-artist cap and the licence rules stay as they were.

## Consequences

- The sample now has 769 tracks instead of 772, and takes 9.4 GB. MusicBrainz lists 62 of its releases as albums and 13 as EPs.
- Expected answers, run again: the other 75 albums' answers are unchanged. The new album pairs by track tags, all 8 titles match, the largest length gap is 0.9 s, AcoustID links all 8 files to their recordings, and no other release fits.
- Album 33's title tags named other tracks on 7 tracks. It was one of only 2 albums whose tags mislead a matcher, and that test is lost. The new album's files carry two album tags (tracks 6 to 8 add "EP").
- Findings 003 to 005, 010 and 011 measured the sample as it was. They are not re-run. Phase 5's accuracy run, still to come, uses the new sample.
- `collect_candidates.py --ported` repeats the second run. `select_sample.py --ported-out` rebuilds albums.json from both runs, byte for byte.
