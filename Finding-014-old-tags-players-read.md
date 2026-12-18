# Finding 014 — Old tags on running players: which ones Lyrion, Jellyfin and Plex use

- **Date:** 2026-12-18
- **Phase:** `ph-first-release`, from George's rc.13 findings ([0065](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0065-rc13-findings-preview-cover-old-tags-check-after-apply))
- **Question:** Look up → Old tags offers to clear every tag mediafile doesn't read ([0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags)). Which of those tags do Lyrion, Jellyfin and Plex show, and as what: on their own, and beside the tags the curator writes?

## The tags checked

- **George's list** from rc.13: YEAR, ORIGINALYEAR, ORGANIZATION, CATALOG, ENCODED BY, RELEASE TYPE and RETAIL DATE, as Vorbis comments in FLAC and as ID3 user text frames (TXXX) in MP3. Also TXXX:RELEASETYPE, TXXX:ENCODEDBY, TXXX:ORIGINALDATE and TXXX:DATE, which mediafile doesn't read either.
- **Picard:** [Appendix A: Tag Mapping](https://picard-docs.musicbrainz.org/en/latest/appendices/tag_mapping.html) of the Picard v3.0 documentation, opened on 18 December 2026. The Vorbis names in it that mediafile 0.18.0 doesn't read: ALBUMSORT, TITLESORT, CONDUCTOR, PRODUCER, ENGINEER, MIXER, DJMIXER, WRITER, DIRECTOR, PERFORMER, KEY, WORK, MOVEMENTNAME, MOVEMENT, MOVEMENTTOTAL, SHOWMOVEMENT, LICENSE, WEBSITE, ENCODERSETTINGS, ORIGINALFILENAME, ORIGINALYEAR, four MusicBrainz IDs (disc, composer, original album, original artist), the MusicIP PUID and three ReplayGain values (reference loudness, track and album range). In ID3: the TXXX descriptions COMPOSERSORT, DIRECTOR, LICENSE, Writer, WORK and SHOWMOVEMENT, the same IDs and values, and the frames TSOA, TSOT, TPE3, TMCL, TSSE, TOAL, TOPE, TOFN, GRP1, MVNM, MVIN, WOAR, WCOP and POPM. Left out: the deprecated TRM ID, the MusicMagic fingerprint, the rating comment, the podcast frames, and IPLS, TORY, TYER and TDAT, which mutagen turns into frames mediafile reads when it loads a file.
- **Mp3tag:** [Tag Field Mappings](https://docs.mp3tag.de/mapping/), opened on 18 December 2026. Its ID3 frames that mediafile doesn't read, besides Picard's: TDRL, TDEN, TDTG, TOLY and TXXX:DATE. The page says Vorbis comments and APEv2 tags are "not mapped internally by Mp3tag but are displayed with their actual name", so its own field names were checked as Vorbis names: ORIGYEAR, RELEASETIME, TAGGINGTIME, ENCODINGTIME, CONTENTGROUP, INVOLVEDPEOPLE, MIXARTIST, MUSICIANCREDITS, SETSUBTITLE, UNSYNCEDLYRICS, ORIGALBUM, ORIGARTIST, ORIGLYRICIST, MEDIATYPE, WWW and WWWARTIST. Which name its Year field writes in FLAC, the page doesn't say. Its podcast, rating, radio-station and other link fields were left out.
- **The Vorbis comment specification** ([xiph.org](https://xiph.org/vorbis/doc/v-comment.html), opened on 18 December 2026) proposes ORGANIZATION as the "name of the organization producing the track (i.e. the 'record label')".
- **iTunes' Sound Check** comment, COMM:iTunNORM, which 0056 lists as an old tag.
- **foobar2000:** its mapping page on the Hydrogenaudio wiki answered HTTP 403. Names only foobar2000 writes were not checked.

Each test file was read back with mutagen 1.48.1 and the curator's `tags.old_tags` before any player saw it: every tag above was listed as an old tag, and nothing else. The blank albums listed none; the control albums none either, but for YEAR in round 1's FLAC control, which mediafile itself had written (below; rounds 2 and 3 ran after the fix).

## Method and scope

Run on R2D2 on 18 December 2026, in Docker 29.9.3, with the `oldtags_*` scripts in [tools/players](https://github.com/gcarstoiu/gexis-curator/blob/main/tools/players/README.md), on fresh players as in [Finding 012](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-012-sound-tags-on-players). Each container published its ports on `127.0.0.1` only and used `127.0.0.1` as its name server. Their requests to outside hosts failed: Lyrion's and Plex's at the name lookup ("Couldn't resolve IP address", "Could not resolve host", HTTP -6), Jellyfin's for its plugin list and for musicbrainz.org with "Resource temporarily unavailable".

- Lyrion Music Server 9.1.1 (`lmscommunity/lyrionmusicserver:9.1.1`), default settings, no plugins.
- Jellyfin 12.4.0 (`jellyfin/jellyfin:latest`, image `fea863d0…`), a music library with no internet metadata, otherwise default library options.
- Plex Media Server 1.43.6.11212 (`plexinc/pms-docker:latest`, image `78be67b5…`), not signed in, with its Personal Media agent, which reads only the files.

Each player read all of a round's albums in its first scan: in Finding 006, Plex attached release types and covers only to the albums of its first scan.

**Albums:** made-up names ("Old Tag 001" by "Tag Checker"), one 30-second tone each, with a title, artist, album artist, album and track number. Each old tag had a value of its own: a year no other album used (1951 onwards; dates as that year's 4 March), or a text with the album's own token.

- **Round 1** (140 albums): each old tag alone in an album, as a Vorbis comment in FLAC (51 names), as TXXX in ID3v2.4 and ID3v2.3 (25 descriptions each), and as a frame in ID3v2.4 (19 frames). Three blank albums, one per format; three control albums with a release date, first release date, label, catalogue number, release type "ep" and encoder, written with mediafile as the curator writes them; and 14 albums with an old tag beside the one mediafile reads for the same thing (YEAR with DATE, TXXX:YEAR with TDRC, ORGANIZATION with LABEL…).
- **Round 2** (22 albums, fresh players): albums as the curator writes them, with all of the control's tags (release type "album"), each with one old tag: George's list and every tag a player showed in round 1 that the curator writes something beside. The lyrics, disc subtitle and grouping albums also had those, written with mediafile; the iTunNORM album had REPLAYGAIN_TRACK_GAIN −2.50 dB.
- **Round 3** (fresh Plex only): RELEASETIME in such an album, as only Plex had shown it in round 1.

**Read:** after the scan, everything each player's API returns, as in Finding 012:
- Lyrion: `titles` and `songinfo` with every tag letter, `albums`, the albums sorted by album and the tracks sorted by title, `years`, `artists` and each role's artists;
- Jellyfin: `/Items` for tracks and albums with every `ItemFields` value, each track's `/Items/{id}`, the albums and tracks sorted by `SortName`, `/Persons`, `/Studios`, `/Years`, `/Artists`;
- Plex: `/library/metadata/{ratingKey}` for each track and album, the albums and tracks sorted by `titleSort`, and the section's year, decade, studio, format, label, collection, mood, style and genre lists.

Each album's own value was looked for in every answer, leaving out places where the blank album of the same format held the same value. A tag counts as shown where its value appeared, where its album or track sorted by it, or, for values that can't be told apart (iTunNORM, ratings, numbers), where a field differed from the blank album's. The raw answers and tables are in `~/projects/scratch/old-tags-players` on R2D2.

## What the checks returned

**The tags the curator writes** (the control albums, every round):

| Tag | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- |
| Year | FLAC: the release date's year; MP3: the first release year (TDOR) | the release date (`ProductionYear`, `PremiereDate`) | the first release year (`year`, `originallyAvailableAt`) |
| Label (LABEL, TPUB) | none | none | `studio`, on the album |
| Catalogue number | none | none | none |
| Release type | EP | none | EP for FLAC and ID3v2.3; none for the ID3v2.4 control, in two fresh scans (below) |
| Encoder | none | none | none |

**Each old tag alone (round 1).** Only the tags some player showed; "year" is each player's year above.

| Old tag | Checked in | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- | --- |
| YEAR | FLAC | the year | none | the year |
| ORIGINALYEAR | FLAC | the year | none | none |
| RETAIL DATE | FLAC | none | the year (`ProductionYear`) | none |
| RELEASETIME | FLAC | none | none | the year |
| ALBUMSORT | FLAC | sorts albums by it | none | `titleSort`, sorts albums by it |
| TITLESORT | FLAC | sorts tracks by it | none | none |
| CONDUCTOR | FLAC | `conductor`, a contributor with its own artist entry | none | none |
| SETSUBTITLE | FLAC | `discsubtitle` | none | none |
| UNSYNCEDLYRICS | FLAC | `lyrics` | none | none |
| TXXX:YEAR | ID3v2.4, ID3v2.3 | the year | none | the year |
| TXXX:RETAIL DATE | ID3v2.4, ID3v2.3 | none | the year | none |
| TXXX:ORIGINALDATE | ID3v2.4, ID3v2.3 | none | the year | the year |
| TXXX:DATE | ID3v2.4, ID3v2.3 | none | the year | the year |
| TXXX:RELEASETYPE | ID3v2.4, ID3v2.3 | `release_type` EP | none | `Format` EP |
| TSOA | ID3v2.4 | sorts albums by it | none | `titleSort`, sorts albums by it |
| TSOT | ID3v2.4 | sorts tracks by it | none | none |
| TPE3 | ID3v2.4 | `conductor`, as CONDUCTOR | none | none |
| TDRL | ID3v2.4 | none | the year | the year |
| TDEN | ID3v2.4 | none | the year | none |
| GRP1 | ID3v2.4 | `grouping` | none | none |
| COMM:iTunNORM | ID3v2.4 | `replay_gain` −6.35 dB | none | none |

**None of the three showed** the others, in any format checked: ORGANIZATION, CATALOG, ENCODED BY and RELEASE TYPE (Vorbis and TXXX), TXXX:ORIGINALYEAR, TXXX:ENCODEDBY, PRODUCER, ENGINEER, MIXER, DJMIXER, WRITER (and TXXX:Writer), DIRECTOR, PERFORMER, TMCL, KEY, WORK, MOVEMENTNAME, MOVEMENT, MOVEMENTTOTAL, SHOWMOVEMENT, MVNM, MVIN, LICENSE, WEBSITE, WOAR, WCOP, ENCODERSETTINGS, TSSE, ORIGINALFILENAME, TOFN, the four MusicBrainz IDs, MUSICIP_PUID, the three ReplayGain values, TXXX:COMPOSERSORT, ORIGYEAR, TAGGINGTIME, TDTG, ENCODINGTIME, CONTENTGROUP, INVOLVEDPEOPLE, MIXARTIST, MUSICIANCREDITS, ORIGALBUM, TOAL, ORIGARTIST, TOPE, ORIGLYRICIST, TOLY, MEDIATYPE, WWW, WWWARTIST and POPM. For KEY, the numbers, the flag and the rating no field differed from the blank album's either.

**An old tag beside the one mediafile reads (round 1 pairs).** Lyrion showed the old tag's year for YEAR beside DATE, ORIGINALYEAR beside ORIGINALDATE, and TXXX:YEAR beside TDRC; the read tag's for RETAIL DATE and TXXX:RETAIL DATE beside the release date, and for TXXX:ORIGINALYEAR beside TDOR. Jellyfin and Plex never showed the old tag of a pair; where they showed either, it was the one mediafile reads. For release types, Lyrion and Plex showed RELEASETYPE and TXXX:MusicBrainz Album Type over RELEASE TYPE and TXXX:RELEASE TYPE; for labels, Plex showed LABEL and TPUB.

**Beside everything the curator writes (rounds 2 and 3):**

| Old tag | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- |
| ORIGINALYEAR (FLAC) | **the old tag's year**, over DATE, YEAR and ORIGINALDATE | the curator's date | the curator's year |
| TXXX:YEAR | **the old tag's year**, over TDRC and TDOR | the curator's date | the curator's year |
| UNSYNCEDLYRICS (FLAC) | **the old tag's lyrics**, over LYRICS | not the old tag | not the old tag |
| SETSUBTITLE (FLAC) | **the old tag's subtitle**, over DISCSUBTITLE | not the old tag | not the old tag |
| GRP1 | **the old tag's grouping**, over TIT1 | not the old tag | not the old tag |
| RETAIL DATE, TXXX:RETAIL DATE, TXXX:ORIGINALDATE, TXXX:DATE, TDRL, TDEN | the curator's year | the curator's date | the curator's year |
| RELEASETIME (FLAC, round 3) | not run | not run | the curator's year |
| TXXX:RELEASETYPE | the curator's release type | not the old tag | the curator's release type |
| COMM:iTunNORM, with REPLAYGAIN_TRACK_GAIN | the ReplayGain, −2.5 dB | the ReplayGain (`NormalizationGain` −2.5) | none |

The other tags on George's list showed nothing beside the curator's tags either. The sort tags and the conductor were not run beside them: the curator writes nothing in their place.

**The curator's own tags in the list.** mediafile 0.18.0 writes YEAR beside every date in Vorbis comments and APEv2 tags, and reads it when DATE is missing (the `year` option of its date field). The curator's list of the tags mediafile reads missed it, so Old tags offered YEAR in every FLAC the curator had dated. Its link, an ID3 WXXX frame with no description, was missed the same way. Setting every mediafile field on blank files in seven formats (MP3, FLAC, M4A, Ogg Vorbis, Opus, WavPack, WMA) and listing the old tags afterwards found those two and COMM:iTunNORM:eng in MP3, which mediafile writes with ReplayGain values (the curator writes none) and which stays an old tag as 0056 has it. Since the change that came with this finding, YEAR and that link are no longer offered; with it, the same run listed only COMM:iTunNORM:eng.

**Unexplained:** Plex showed no release type for the ID3v2.4 control album (TXXX:MusicBrainz Album Type "ep", written with mediafile) in round 1 or round 3, though it showed EP for the same tag in FLAC and ID3v2.3, EP for TXXX:RELEASETYPE in ID3v2.4, and Single and Album for TXXX:MusicBrainz Album Type in other ID3v2.4 albums. The cause wasn't looked for.

## Not checked

- Ogg Vorbis, Opus, APEv2 (WavPack, Musepack, Monkey's Audio), MP4 and WMA files: only FLAC and MP3. The ID3 frames other than TXXX in ID3v2.4 only.
- Names only foobar2000 writes, and Mp3tag fields left out above.
- The players' web pages: the checks read their APIs, which those pages show, as in Finding 006.
- Players' settings other than the defaults.
- The sort tags, the conductor and RELEASETIME (on Lyrion and Jellyfin) beside the tags the curator writes.

## Conclusions

- Of the tags checked, 21 were shown or used by at least one player. YEAR is mediafile's own and is no longer offered; that leaves 20, and when the service lists old tags it now says, for each of them, which player uses it and how.
- From George's list: ORIGINALYEAR is Lyrion's year, RETAIL DATE Jellyfin's year where nothing else gives one. ORGANIZATION, CATALOG, ENCODED BY and RELEASE TYPE, in either form, were used by none of the three.
- Nine of the 20 only fill a gap, and show nothing once the curator has written a match's tags: RETAIL DATE, RELEASETIME, TXXX:RETAIL DATE, TXXX:ORIGINALDATE, TXXX:DATE, TDRL and TDEN (the year), TXXX:RELEASETYPE (the release type) and iTunNORM (Lyrion's volume). So does TXXX:YEAR on Plex.
- Five are shown by Lyrion even over what the curator writes: ORIGINALYEAR and TXXX:YEAR (the year), UNSYNCEDLYRICS (the lyrics), SETSUBTITLE (the disc subtitle) and GRP1 (the grouping). Kept, Lyrion goes on showing the old value; cleared, it shows the curator's.
- The sort tags and the conductor have nothing the curator writes in their place: clearing them changes Lyrion's and Plex's sort order and drops Lyrion's conductor.
