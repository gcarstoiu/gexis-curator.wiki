# 0098 Identifying looks for no covers, and takes four folders at once

- **Date:** 2026-12-24
- **Decided by:** Claude, on George's findings with release candidate 26 the same day (paraphrased): identifying his library was to take about five hours, which seemed slower than before; and it asked the Cover Art Archive and fanart.tv, which he expected of Covers only. Under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review. It finishes what [0079](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0079-identify-and-library-apart) began, and uses for identifying what [0096](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0096-what-the-log-showed) did for checks.
- **Status:** Accepted and built.

## Context

From his diagnostics:

- **The pace.** 448 folders in 4,645 seconds: 10.4 s a folder. Four earlier runs on his server, of 8 to 25 folders, took 7.1 to 9.4 s a folder, 8.1 on average. This run had 1,825 folders.
- **Where the time went.** In the detailed log of 18 and 19 December (56 folders, 939 files), 70% of the time was spent on the sound: for each file 0.17 s to read it and take its fingerprint, 0.07 s waiting for its turn, 0.11 s for AcoustID's answer. The rest was MusicBrainz, on his mirror: 3.3 requests a folder at 0.63 s. In the new run it was asked about 7 times a folder, which is probably why it was slower; the detailed log was off, so this isn't measured.
- **One folder at a time,** each service waited while the folder was with another. AcoustID [allows about 3 requests a second for each user](https://acoustid.org/webservice), and got 1.3.
- **Covers.** Identifying looked for a cover for each folder it was sure of, when not every file carried one: a leftover from before covers became one of Library's actions (0079). A library cleaned in place never used what it found. And 9 folders failed only because the Cover Art Archive couldn't be reached.

## Decision

1. **Identifying looks for no covers,** in any library; nor does looking up a release picked by hand. **Covers**, in Library, does. A library whose music is copied or moved in used to get the cover as the album was written; now the album arrives without it, and Library counts it under Covers. A cover that every file carries is still saved in the folder. A cover an earlier version found while identifying isn't fetched either.
2. **Four folders are identified at once,** from 24 folders on. Every service keeps its own pace, whatever the number.
3. **The Jobs page names every service**: "MusicBrainz (your mirror)" and "fanart.tv" rather than their addresses.

## Consequences

- 76 freely licensed albums of 772 files, against George's mirror, with a stand-in for AcoustID that answers as fast as his log shows and is held to 3 requests a second: 393 s one folder at a time, 262 s with four at once, of which AcoustID's pace alone takes 257. Every folder came out the same.
- AcoustID is asked about every file, so at 3 a second the 25,000 or so files of George's 1,825 folders take about 2.4 hours at the least. One at a time they were to take 5.3. On his server it took 2 hours 40 minutes with release candidate 27, 5.3 s a folder (his log of 24 December 2026).
- Not used: AcoustID's server [can take up to 20 fingerprints in one request](https://github.com/acoustid/acoustid-server/blob/master/acoustid/api/v2/__init__.py) (read on 24 December 2026), but its documentation doesn't offer that for look-ups, and the code calls the number temporary. It would get round the limit its page asks for. AcoustID would have to be asked first.
- With MusicBrainz's own servers, which allow one request a second, four folders at once help less: that is the slowest part there.
