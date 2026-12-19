# 0067 More of what MusicBrainz gives, written into the files

- **Date:** 2026-12-19
- **Decided by:** George, on 19 December 2026, after Claude listed what a match writes and what MusicBrainz's release answer holds besides; he chose both steps and a release after them. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted

## Context

A match wrote 27 fields: names, numbers, the year and original year, release type, label, country and the MusicBrainz IDs. beets 2.15.0 asks MusicBrainz for each release with its artist credits, labels, recording and work relationships, ISRCs, links, genres and tags, in one request; most of that was dropped. A lookup of a freely licensed sample release (Vivaldi, *The Four Seasons*, on 19 December 2026) returned its full date, status, script, language and format, and for each track its conductor, soloist, orchestra and work with its composer.

## Decision

1. **Step 1, what beets already reads:** the full release and first-release dates, disc subtitle, composer (and its sort name), lyricist, arranger, ISRC, catalogue number, barcode, ASIN, release status, media format, script, language and the album's disambiguation, written as mediafile writes them.
2. **Step 2, the classical credits:** conductor, performers with their instrument or voice, orchestra, producer, engineer and mixer; the work, and a movement's parent work and number. Under [Picard's tag names](https://picard-docs.musicbrainz.org/en/latest/appendices/tag_mapping.html), from the same answer.
3. **Then a release candidate.**

Claude's calls:
- MusicBrainz genres aren't written: often missing (none on the sample release), and the sound analysis fills genres.
- Albums already matched get the new fields when matched again; a refresh from MusicBrainz would be a job of its own.
- The preview shows a date as one value ("Release date 2011-11-03"), not year, month and day apart.
- What the curator writes is never offered among the old tags.
- How Lyrion, Jellyfin and Plex show the new fields is checked on running players ([Finding 015](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-015-musicbrainz-credits-on-players)).
