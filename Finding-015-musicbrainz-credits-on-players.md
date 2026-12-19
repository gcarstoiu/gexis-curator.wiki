# Finding 015 — MusicBrainz credits on running players: what Lyrion, Jellyfin and Plex show

- **Date:** 2026-12-19
- **Phase:** `ph-first-release`, from [0067](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0067-more-from-musicbrainz)
- **Question:** 0067 has a match write more of what MusicBrainz gives: in step 1 the fields mediafile has (full dates, disc subtitle, composer and its sort name, lyricist, arranger, ISRC, catalogue number, barcode, ASIN, release status, media, script, language, album disambiguation), in step 2 the classical credits under Picard's tag names (conductor, performers, orchestra, producer, engineer, mixer, work, movements). Which of them do Lyrion, Jellyfin and Plex show, and as what, in FLAC, MP3 ID3v2.4 and MP3 ID3v2.3? Where a player doesn't read Picard's form, does another form work?

## Where the forms come from

- **Picard's names:** [Appendix A: Tag Mapping](https://picard-docs.musicbrainz.org/en/latest/appendices/tag_mapping.html) of the Picard v3.0 documentation, opened on 19 December 2026. Conductor: CONDUCTOR, TPE3. Performer: `PERFORMER={artist} (instrument)`, TMCL in ID3v2.4, IPLS in ID3v2.3. Producer, engineer, mixer, arranger: PRODUCER, ENGINEER, MIXER, ARRANGER; TIPL roles `producer`, `engineer`, `mix`, `arranger` in ID3v2.4, IPLS in ID3v2.3. Work: WORK; `TXXX:WORK`, or TIT1 with "Save iTunes compatible grouping and work". Movement: MOVEMENTNAME, MOVEMENT, MOVEMENTTOTAL; MVNM, and MVIN for both number and total. Disc subtitle: DISCSUBTITLE; "TSST (ID3v2.4 only)". The page has no row for an orchestra and doesn't say what Picard does with TSST in ID3v2.3.
- **Picard's code** (`metabrainz/picard`, branch `master` at `55e344d589`, 18 December 2026; opened on 19 December 2026), for what the page leaves out:
  - `picard/mbjson.py` maps MusicBrainz's "performing orchestra" relationship to `performer:orchestra`, so an orchestra is a performer with the role `orchestra`: `PERFORMER=Name (orchestra)` (`picard/formats/vorbis.py` appends the role in brackets), TMCL role `orchestra` in ID3v2.4.
  - `picard/formats/id3.py` puts performers in TIPL when it writes ID3v2.3 ("TIPL will be upgraded to IPLS"); mutagen's `update_to_v23` then joins TIPL and TMCL into one IPLS frame.
  - `picard/formats/mutagenext/compatid3.py` keeps TSOP, TSOA, TSOT and **TSST** in ID3v2.3 tags ("most applications use them also in ID3v2.3"); mutagen's own `update_to_v23` deletes them.
  - Work goes to `TXXX:WORK`, or to TIT1 with the iTunes option, which then moves the grouping to GRP1. MVNM and MVIN are written in ID3v2.3 too. In ID3v2.3 the original date is cut to its year.
- **mediafile 0.18.0** (its source in the dev venv): the keys in the table below. Saving ID3v2.3, it calls mutagen 1.48.1's `update_to_v23` first, which turns TDRC into TYER and TDAT, TDOR into TORY (year only), TIPL into IPLS, and deletes TSST among its "new frames added in v2.4". mediafile's `grouping` is TIT1.
- **Lyrion 9.1.1's code**, read in the container: `Slim/Formats/MP3.pm` maps TPE3 to CONDUCTOR, TSST to DISCSUBTITLE, TIT1 to WORK while `useTIT1AsWork` is on (its default in `Slim/Utils/Prefs.pm`, with GRP1 then the grouping), and TPE2 to BAND only while `useTPE2AsAlbumArtist` is off (default on). `Slim/Schema/Contributor.pm` has six roles, ARTIST, COMPOSER, CONDUCTOR, BAND, ALBUMARTIST and TRACKARTIST, plus user-defined roles (none by default). `Slim/Schema.pm` keeps a WORK only for a track with a composer and, with `worksScan` at its default 2, a genre in `myClassicalGenres` ("Classical, Klassik, Classique, Klassiek").
- **Jellyfin 12.4's code** (tag `v12.4` of `jellyfin/jellyfin`, opened on 19 December 2026): `MediaBrowser.Providers/MediaInfo/AudioFileProber.cs` reads tags with ATL and, for music, makes people of the album artists, artists and composers only, and passes that list to `UpdatePeople`. `ProbeResultNormalizer.cs` has conductor, lyricist, performer, arranger, engineer, mixer and remixer from ffprobe's tags; whether they reach an audio item anywhere else was not traced.
- **Plex:** closed source; only the run below.

## Method and scope

Run on R2D2 on 19 December 2026, in Docker 29.9.3, with the `credits_*` scripts in [tools/players](https://github.com/gcarstoiu/gexis-curator/blob/main/tools/players/README.md), on fresh players set up as in [Finding 014](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-014-old-tags-players-read): ports published on `127.0.0.1` only, `127.0.0.1` as name server. Their requests to outside hosts failed: Lyrion's at the name lookup ("Couldn't resolve IP address for: opml.radiotime.com", api.lms-community.org), Jellyfin's for repo.jellyfin.org and, for the artist, musicbrainz.org ("Resource temporarily unavailable"), Plex's for servers.plex.tv ("Could not resolve host", HTTP -6).

- Lyrion Music Server 9.1.1 (`lmscommunity/lyrionmusicserver:9.1.1`, image `f7bb1d01…`), default settings, no plugins.
- Jellyfin 12.4.0 (`jellyfin/jellyfin:latest`, image `fea863d0…`), a music library with no internet metadata, otherwise default options. Its first scan, started with the library, found nothing; a library refresh read every album.
- Plex Media Server 1.43.6.11212 (`plexinc/pms-docker:latest`, image `78be67b5…`), not signed in, Personal Media agent.

**Albums:** 106 made-up albums ("Credit Check 001"…, artist and album artist "Tag Checker"), one 30-second 440 Hz tone a track; 100 albums of one track and six of three. Every name and text carries the album's own token (`Crd056 Person`, `Crd062 Work`); codes are made up and unique (ISRC `ZZCRD2600011`, barcode `9990000000012`, ASIN `B0CRD00013`); the release status, media, script and language are real values (Promotion, Cassette, Cyrl, fra). Written with mediafile 0.18.0 and mutagen 1.48.1:

- three blank albums, one per format: title, artist, album artist, album and track number only;
- **step 1**, 17 albums per format, each field written with mediafile as the curator writes (`MediaFile(id3v23=…)`, then `save()`): composer, lyricist, arranger, disc subtitle, catalogue number, album disambiguation, composer with its sort name ("Aaaa Srt010"), ISRC, barcode, ASIN, release status, media, script, language, a full release date (year-05-17), a full original date (year-09-23), and both dates together;
- **step 2**, Picard's forms written with mutagen (ID3v2.3 through `update_to_v23`, TSST added back after it as Picard does): conductor, performer with an instrument (violin), performer with a voice (soprano vocals), orchestra, producer, engineer, mixer, work (`TXXX:WORK` and TIT1 apart in ID3), movement name, number and total (47 of 53), and in ID3v2.3 TSST; 30 albums;
- **other forms**, 16 albums: the orchestra as BAND (Vorbis) and `TXXX:BAND` (ID3), `TXXX:DISCSUBTITLE` in ID3v2.3, the work in each form beside a composer with the genre Classical and without it, and `TXXX:WORK` beside a TIT1 with another value (ID3v2.4 and ID3v2.3);
- **a classical-style album** per format, twice (with the genre Classical and without): three tracks, the composer and its sort name, full release and original dates, media CD, status Official and a MusicBrainz work ID with mediafile; conductor, a violin soloist, an orchestra, a work ("Concerto Crd101 in G major") and the movements Allegro, Largo, Presto (1–3 of 3) in Picard's forms.

**Read back before any player saw them** (mutagen, raw frames; mediafile):

| Field | FLAC | ID3v2.4 | ID3v2.3 |
| --- | --- | --- | --- |
| composer, sort name | COMPOSER, COMPOSERSORT | TCOM, TSOC | TCOM, TSOC |
| lyricist | LYRICIST | TEXT | TEXT |
| arranger | ARRANGER | TIPL `arranger` | IPLS `arranger` |
| disc subtitle | DISCSUBTITLE | TSST | **nothing**: mediafile's save drops TSST |
| ISRC | ISRC | TSRC | TSRC |
| catalogue number, barcode, ASIN | CATALOGNUMBER, BARCODE, ASIN | `TXXX:CATALOGNUMBER`, `TXXX:BARCODE`, `TXXX:ASIN` | the same |
| release status | RELEASESTATUS and MUSICBRAINZ_ALBUMSTATUS | `TXXX:MusicBrainz Album Status` | the same |
| media | MEDIA | TMED and `TXXX:MEDIA` | the same |
| script | SCRIPT | `TXXX:Script` (Picard: `TXXX:SCRIPT`) | the same |
| language | LANGUAGE | TLAN | TLAN |
| album disambiguation | MUSICBRAINZ_ALBUMCOMMENT | `TXXX:MusicBrainz Album Comment` | the same |
| release date | DATE `1951-05-17` and YEAR `1951` | TDRC `1955-05-17` | TYER `1959`, TDAT `1705` |
| original date | ORIGINALDATE `1952-09-23` | TDOR `1956-09-23` | **TORY `1960` only**; mediafile reads back 1960-01-01 |

The performers and roles read back as written: TMCL `[violin, …]`, TIPL `[producer, …]` in ID3v2.4; one IPLS in ID3v2.3. Picard's TSST in an ID3v2.3 file stayed, and mediafile read it as the disc subtitle. Every header said 2.4 or 2.3 as intended.

**Read:** everything each API returns, as in Finding 014:
- Lyrion: `titles` and `songinfo` with every tag letter, `albums`, the sorted lists, `artists` unfiltered and for each of the six roles (`tags:s`), `works`, `genres`, and the settings named above;
- Jellyfin: `/Items` for tracks and albums with every `ItemFields` value, each track's `/Items/{id}`, `/Persons` (also sorted by `SortName`) and each person's items, `/Studios`, `/Years`, `/Artists`;
- Plex: `/library/metadata/{ratingKey}` for each artist, album and track, the sorted lists, and every filter the section offers for artists, albums and tracks with its entries.

Each player was read once it had finished: Lyrion's `rescan ?` at 0; Jellyfin with no task running; Plex once every track and album had ended its "Updating Metadata", since Finding 012 found reads during it incomplete. Plex's update of the artist "Tag Checker" itself was still running at both of Plex's reads, three minutes apart; they returned the same for every track, album and filter. Jellyfin's two reads returned the same people and dates.

Each value was looked for in every answer, leaving out places where the blank album of the same format held the same value; for the sort name, the composer's place in Lyrion's COMPOSER list and Jellyfin's persons sorted by name. Where a player showed nothing, its database was searched for the written names, texts and codes (raw bytes of the database and its write-ahead log), and for Lyrion its tag reader, Audio::Scan, was run on the files in the container. The raw answers are in `~/projects/scratch/musicbrainz-credits-players` on R2D2.

## What the checks returned

"All three" means FLAC, ID3v2.4 and ID3v2.3. Places in Lyrion are fields of `titles` and `songinfo`, roles are its contributor roles; in Jellyfin, `People` on the track and `/Persons`; in Plex, fields of the track or album.

**Step 1: the fields mediafile writes**

| Tag (FLAC; ID3) | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- |
| Composer (COMPOSER; TCOM) | `composer` on the track; a contributor with the COMPOSER role and an artist entry of its own. All three | a person of type Composer on the track, listed in `/Persons`. All three | none |
| Composer's sort name (COMPOSERSORT; TSOC) | **sorts the composer by it**: "Crd010 Person", sorted as "Aaaa Srt010", came first in the COMPOSER list, under the letter A, before "Crd004 Person". All three | not used: persons sorted by their names | none |
| Lyricist (LYRICIST; TEXT) | none | none | none |
| Arranger (ARRANGER; TIPL, IPLS) | none | none | none |
| Disc subtitle (DISCSUBTITLE; TSST) | `discsubtitle` in `titles` (not in `songinfo`), FLAC and ID3v2.4. ID3v2.3: nothing to show, as mediafile wrote nothing | none | none |
| ISRC, catalogue number, barcode, ASIN, release status, media, script, language, album disambiguation | none | none | none |
| Release date, full | its year (`year`), but in MP3 only when there's no original date | **the full date** (`PremiereDate`) and its year (`ProductionYear`), track and album, in FLAC and ID3v2.4. ID3v2.3: the year only (`PremiereDate` the year's 1 January): TDAT isn't used | **the full date** on the album (`originallyAvailableAt`, `year`) when there's no original date, all three: in ID3v2.3 from TYER and TDAT |
| Original date, full | its year: in MP3 over the release date; in FLAC only when there's no release date | FLAC with no release date: the year (`ProductionYear`) without a date. MP3: none | **the full date** on the album (`originallyAvailableAt`), over the release date, in FLAC and ID3v2.4. ID3v2.3: the year (1 January), all TORY holds |

The release status "Promotion", media "Cassette", script "Cyrl" and language "fra" appeared nowhere, and no field of their albums differed from the blank album's, on any of the three. Plex gave every track, the blank ones too, the day of the scan (2026-12-19) as its date; the dates above are the albums'.

**Step 2: Picard's forms**

| Tag | Written (FLAC; ID3v2.4; ID3v2.3) | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- | --- |
| Conductor | CONDUCTOR; TPE3; TPE3 | **`conductor`** on the track; a contributor with the CONDUCTOR role and an artist entry of its own. All three | none | none |
| Performer, instrument | `PERFORMER=Crd056 Person (violin)`; TMCL `violin`; IPLS `violin` | none | none | none |
| Performer, voice | `PERFORMER=… (soprano vocals)`; TMCL; IPLS | none | none | none |
| Orchestra | `PERFORMER=Crd058 Orchestra (orchestra)`; TMCL `orchestra`; IPLS | none | none | none |
| Producer, engineer, mixer | PRODUCER, ENGINEER, MIXER; TIPL `producer`, `engineer`, `mix`; IPLS | none | none | none |
| Work | WORK; `TXXX:WORK` or TIT1; the same | alone: none. **Beside a composer and the genre Classical**: `work` on the track (in `titles`; `songinfo` gave `work: null`) and an entry in `works` with its composer, in every form and format. Beside a composer without the genre: none | none | none |
| Movement name, number, total | MOVEMENTNAME, MOVEMENT, MOVEMENTTOTAL; MVNM, MVIN `47/53`; the same | none | none | none |
| Disc subtitle in ID3v2.3, as Picard keeps it | TSST in a 2.3 tag | **`discsubtitle`** | none | none |

**Other forms**

| Tag | Written | Lyrion 9.1.1 | Jellyfin 12.4.0 | Plex 1.43.6 |
| --- | --- | --- | --- | --- |
| Orchestra as a band | BAND; `TXXX:BAND`; `TXXX:BAND` | **`band`** on the track; a contributor with the BAND role and an artist entry of its own. All three | none | none |
| Disc subtitle, ID3v2.3 | `TXXX:DISCSUBTITLE` | **`discsubtitle`** | none | none |
| Work beside another TIT1 (composer, Classical) | `TXXX:WORK` "Crd093 Work" and TIT1 "Crd093 Grouping"; ID3v2.4 and ID3v2.3 | **TIT1's value** as the work; `TXXX:WORK`'s nowhere | none | none |

**The classical-style albums** (composer and its sort name, conductor, violin soloist, orchestra, work, three movements, full dates):
- Lyrion: the composer, sorted by its sort name, and the conductor, on each track and in the role lists; the work on each track and in `works` only on the albums with the genre Classical. No soloist, orchestra or movement. The year: the release date's in FLAC, the original date's in MP3, as Finding 014 found.
- Jellyfin: the composer, and the full release date in FLAC and ID3v2.4, its year in ID3v2.3. Nothing else of these.
- Plex: the full original date on the album in FLAC and ID3v2.4, its year in ID3v2.3, and the genre. Nothing else of these.

**Where nothing showed**
- **Lyrion:** its reader, Audio::Scan, run in the container on 14 of the files, returned PERFORMER, TMCL, TIPL (the ID3v2.3 IPLS as TIPL), ISRC and TSRC, SCRIPT (from `TXXX:Script`), WORK, the MusicBrainz work ID, the movement tags of FLAC, and TSST in ID3v2.3 with their values, and MVNM and MVIN as undecoded bytes. Its database (`library.db` and its write-ahead log) held, of the written names, texts and codes, only the composers, conductors, bands, disc subtitles and the works it showed. Lyrion reads these tags and keeps none of the others.
- **Jellyfin:** its database (`jellyfin.db` and its write-ahead log) held, of the written names, texts and codes, only the composers.
- **Plex:** its databases (`com.plexapp.plugins.library.db`, `…blobs.db` and their write-ahead logs) held none of the 127 written names, texts and codes, in UTF-8 or UTF-16, and no `Crd` token at all, though they held the album titles ("Credit Check 101" on 84 lines). The section offers no filter for a person or a work: genre, mood, style, country, collection and unmatched for artists; genre, mood, style, year, decade, record label, format, type, collection, labels and unmatched for albums; mood, genre, rating, audio codec and folder location for tracks.
- The MusicBrainz work ID, written in the classical albums, appeared in none of the answers.

**Lyrion's `titles` gives some tracks another contributor as their artist.** For 15 of the 118 tracks, all with a composer, conductor or band, `titles` gave that contributor as `artist` ("Crd038 Person" for "Track 038"), also when asked for the artist alone (`tags:a`); `songinfo` gave "Tag Checker" for all of them. Lyrion's unfiltered `artists` answer listed the composers, conductors and bands too: with the unified artists list off (its default), that query takes every default role (`artistsQuery` in `Slim/Control/Queries.pm`). Whether Lyrion's own menus show them there was not checked.

**The curator's old-tags list.** Read back with `tags.old_tags` (on `main` at `64849ad`), the Picard forms CONDUCTOR, PERFORMER, PRODUCER, ENGINEER, MIXER, WORK, MOVEMENTNAME, MOVEMENT, MOVEMENTTOTAL, TPE3, TMCL, `TXXX:WORK`, MVNM and MVIN are listed as old tags today, as are BAND, `TXXX:BAND` and `TXXX:DISCSUBTITLE`. TIPL, IPLS and TIT1 are not: mediafile reads TIPL for the arranger and TIT1 as the grouping.

## Not checked

- Formats other than FLAC and MP3: Ogg Vorbis, Opus, M4A, APEv2 and WMA, where Picard's names differ (the tag mapping page lists them).
- Players' settings other than the defaults. In particular: Lyrion's user-defined contributor roles (whether a PERFORMER or PRODUCER role would take these tags), its works for every genre (`worksScan`), and TIT1 as the grouping; Jellyfin with its MusicBrainz plugin or other metadata; Plex signed in, with its online music agent.
- The players' web pages and apps: how Lyrion's skins lay out works and roles, and whether its artist menus list composers and conductors. The checks read the APIs, as Finding 006 did.
- Several values in one tag: several performers, composers or conductors, and how each player splits them.
- Files the players had scanned before the curator rewrote them: here every file was tagged before the first scan.
- Gexis Player and other software that reads these tags.

## Conclusions

- **The composer** reaches Lyrion and Jellyfin, in all three formats; **its sort name** only Lyrion, which sorts the composer by it. Plex shows neither.
- **The conductor** reaches Lyrion only, in Picard's forms (CONDUCTOR, TPE3), in all three formats.
- **The work** reaches Lyrion only, in each of Picard's forms, and only on tracks with a composer and, with Lyrion's defaults, a genre in its classical list. Where a file has both, Lyrion takes TIT1 over `TXXX:WORK`, and mediafile reads TIT1 as the grouping: a work written to TIT1 becomes the file's grouping for mediafile and the curator and replaces a grouping already there, while a grouping left in TIT1 beside `TXXX:WORK` shows in Lyrion as the work.
- **The disc subtitle** reaches Lyrion only. In ID3v2.3, mediafile writes none: its save goes through mutagen's `update_to_v23`, which deletes TSST. Picard keeps TSST in ID3v2.3; Lyrion showed that form, and `TXXX:DISCSUBTITLE`, and mediafile read TSST back.
- **The orchestra:** Picard's form, a performer with the role "orchestra", reached none of the three. Lyrion showed an orchestra written as BAND or `TXXX:BAND`, as a contributor with the BAND role, in all three formats. That is the one tag form found where Picard's name isn't what a player reads but another form is.
- **Dates:** the full release date is shown by Jellyfin (not in ID3v2.3) and by Plex (on the album, also in ID3v2.3); Lyrion shows years. Only Plex shows the full original date, on the album, in FLAC and ID3v2.4; in ID3v2.3 mediafile, like Picard, writes only its year.
- **Shown by none of the three, in any form tried:** performers with an instrument or voice, the orchestra in Picard's form, producer, engineer, mixer, lyricist, arranger, movements, ISRC, catalogue number, barcode, ASIN, release status, media, script, language, album disambiguation and the MusicBrainz work ID. Lyrion's reader returned those it was run on, and Lyrion keeps none; Jellyfin's and Plex's databases hold none. Written, they stay in the files for other software.
- mediafile writes the script as `TXXX:Script`, Picard as `TXXX:SCRIPT`; no player read either.

## What the curator does with this

Under [0067](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0067-more-from-musicbrainz), Claude's calls from these results:
- Picard's forms stay: they are what other software reads, and Lyrion shows the composer, conductor, work and disc subtitle in them.
- An orchestra is also written as BAND (`TXXX:BAND`), the one form Lyrion showed it in.
- An ID3v2.3 file keeps its disc subtitle in TSST, as Picard does, written again after mediafile's save and kept through later changes. Its first release's month and day aren't offered: ID3v2.3's TORY holds a year.
- The work goes to `TXXX:WORK`, never to TIT1, which mediafile reads as the grouping.
- What the curator writes isn't offered among the old tags: CONDUCTOR, PERFORMER, PRODUCER, ENGINEER, MIXER, WORK, MOVEMENTNAME, MOVEMENT, BAND and their ID3 frames.
