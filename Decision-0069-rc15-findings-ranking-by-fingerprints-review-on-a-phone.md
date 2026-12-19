# 0069 rc.15 findings: candidates ranked with their fingerprints; Review's note and files on a phone

- **Date:** 2026-12-19
- **Decided by:** George, on 19 December 2026, checking rc.15 on his phone, from the canvas page "rc.15 findings" and a simulation of the ranking. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted

## Context

- **The note:** Review's "Two editions within 0.002" showed on an album 0.422 away. The screen showed it whenever the top two candidates were 0.002 or less apart, however far both were. It never compared them with "sure enough", and the album was waiting for its distance.
- **The ranking:** on another album, the Best fit had 0 of 9 files confirmed by AcoustID, while the next candidate had all 9.
  - The curator ranked by beets' distance alone. beets 2.15.0 leaves AcoustID out of it ([Finding 004](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-004-beets-on-the-sample)) and doesn't call its AcoustID plugin's track distance at all.
  - The files most likely already held the first release's MusicBrainz IDs. beets weighs those most (5 each).
- **On a phone,** the chosen candidate's files were listed below every candidate.

## Decision

1. **The note says why the album waits:** "Closest is 0.422 away". A tie is shown where the choice is made:
   - a candidate as close as the best (within 0.002) is marked "As close as the best";
   - the sentence below the note says two editions are as close as each other and what they differ in.
2. **Fingerprints weigh in the distance.** For a file AcoustID knows, a MusicBrainz candidate's recording is judged by what AcoustID heard, in place of the recording ID in the file's tags.
   - George chose this over adding the fingerprint beside the tags' ID, as beets' plugin did. On made-up data shaped like his album, beside the tags' ID the wrong release stayed first (0.391 against 0.510); in its place the right one came first (0.396 against 0.458).
   - The distances shown change.
3. **On a phone, the chosen candidate unfolds its files** beneath its measurements. Another candidate's "Its files ›" opens it and folds the first. Use this release stays at the bottom with Paste a link and Skip. On a computer nothing changes.

Claude's calls:
- The release-track ID in a known file's tags is set aside with its recording ID: both name the release the tags came from. The release ID in the tags still counts.
- Only MusicBrainz candidates are judged by fingerprints: AcoustID names MusicBrainz recordings.
- beets pairs files with tracks by the same measure, so the fingerprints pair them too.
