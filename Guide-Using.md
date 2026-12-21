# Everyday use

The curator works in four steps: check, match, review, apply. The Library page shows every album along the way. Each step that starts a job first shows a short sheet saying what will happen, and starts only when it is confirmed.

## Check the library

**Check the library**, at the top of Home (**Check again** once it has been checked), reads every file's tags, covers and folder, and writes the health report. It changes no file. A check also runs by itself after albums are applied or put back, so Home stays current; Jobs shows it with what it follows. Later checks read only what is new or changed, unless an update keeps more about each file: the next check then reads those files once more, and **Check again** says how many.

## Home

Home shows how the library stands now, from the last check:

- **The library:** how many albums and tracks, how many hours of music, its size on disk, and how much is lossless and hi-res (more than 16 bits or above 48 kHz). Below, its facts: formats, sample rates, bit depths and the bit rates of lossy tracks, tempo, keys, moods, lyrics, covers and artist pictures, and the decades of its albums. **Key** shows every key from C up to B, major above the line and minor below; keys written in other notations (8A, 1m, A minor) count under their key. **Moods** is a profile: each point is the share of analysed tracks with that mood, opposite moods facing each other. **Lyrics** counts synced, plain only, instrumental (the lyrics look-up or the sound analysis found no voice), not found, and not looked up yet, and gives the share of the tracks with words that have lyrics. A bar, a column, a point or a mood opens the Library with the albums it counts. Tempo, keys, moods, bit rates and old tags count once the check has read a file since updating to 0.1.0-rc.10.
- **Now:** every job running, with how far it has got, and the watched folder, if the library has one.
- **To do:** what waits in the preview and in review, new albums in the watched folder, albums to try again, albums a match would take, and what only a person can fix: albums without any tags, albums split across folders, files that can't be read. Then what isn't about albums: the AcoustID key, plugin updates from the catalogue, and the space undo records use. Each opens what it needs.
- **Health:** how many albums pass every check, and each check, named after the albums it lists, with how many it found, or "none". A check that found something has an amber dot and opens its section of the report below.
- **The health report:** one line per check that found something, folded. Each opens on its albums and their buttons. Plugins can add checks of their own.

On a phone, Now, To do and Health come first.

## Actions

**Actions**, in the menu, asks what you would like to do, and Home's **What would you like to do?** opens it.

- **Recipes** come first, each a combination of actions: **Tidy new music** (identify, cover and name the albums added since the last check), **Just rename**, **Make it look good** (covers and artist pictures), **Sound and lyrics**, and **Deep clean** (check everything again, then clear old tags). A recipe opens on its steps, each ticked; untick a step to leave it out, then **Start**.
- **Or one at a time:** Check, Identify, Rename, Covers, Clean up, Sound, Lyrics and Artist pictures, each saying what it would take now, such as how many albums have no cover. Each opens the sheet that says what it does before it starts. Covers come with a match: albums without a front cover are matched again, and the cover found waits in the preview.

Everything found waits in the preview until it is applied; albums the curator isn't sure of wait in Review.

**Waiting for you**, on every page, shows how many albums wait for review and how many are ready to apply: under the top bar on a computer, at the bottom of the screen on a phone.

## Jobs

**Jobs**, in the menu, lists what was started in one timeline, each with every job it took: a check with its health report, a match with the apply of its sure matches, and each look at a watched folder with its check, match and apply, marked **Watched folder**. **Now** is what runs, with how far it has got, **Pause** and **Cancel**; **Up next**, what waits and for what; then what finished **Today**, **Yesterday** and **Earlier**, newest first, each saying in one line what it came to, such as "2 albums came in · 1 moved into Music · 1 waits in Review". Each opens one report for all its jobs, with what can be done about it: **Undo** for what an apply wrote, **Open Review** or **Open the preview** for what a match or a look-up found, **Open the health report** for the latest check. Its jobs follow, each opening its own report.

The **Jobs** button at the top of every page shows a ring for how far what runs has got and how many jobs run or wait. It opens what runs and waits, the watched folder and the last five things finished, each with **Report**; **All jobs** opens the page. On a phone it sits beside **Menu**.

## Library

The **Library** page lists every album of the library shown, as the last check read it.

- **Views:** Albums, Artists, Genres, Years (by decade) and Folders, as they sit on disk. Each but Artists shows covers or a list; the list's Album, Artist and Year headings sort it too.
- **Sort:** artist then year, album title, newest or oldest first, or recently added.
- **Search:** one box searches album and artist names, genres, folders, track titles and file names, in the whole library. An album found by a track or a file says which, such as "Track 3: Neon".
- **Filters:** **+ Add a condition** narrows the albums shown by what they are (artist, album artist, title, genre, year, folder, format, lossless or lossy, number of tracks, when added: in the last so many minutes, hours, days or weeks, or longer ago than that, and old tags), by their sound (sample rate, bit depth, bit rate, tempo, key and mood: an album counts when one of its tracks does), by what the curator did (matched, cover, lyrics, tempo, key and moods, artist picture, changed by the curator), or by a section of the health report. Every condition must hold; a condition with several values takes any of them. A chip opens its condition to change it, and its × removes it. **Save as…** keeps the conditions under a name in the **Filters** menu of every library, where they can be renamed or deleted; a folder condition only finds albums in the library it was made in. **Actions for these…** looks up the albums shown, as Actions… does for chosen ones. Lyrics, tempo, key, moods and hi-res come from the files themselves: the first check after updating to 0.1.0-rc.8 or later reads every file once more to learn them.
- **Artists:** each album artist with its picture, else its initials, and how many albums it has. With a filter on, only artists with an album it shows. An artist opens its page: its picture, facts, links, biography and credits; how far its albums have got (matched, covers, lyrics, sound); its albums here and the compilations it is on as a track artist; then the rest of its discography from MusicBrainz, asked when the page opens, of the release types chosen with **Release types…** there or in the library's profile (albums, EPs, live albums and compilations at first). **Actions…** there looks up the whole artist: its albums and the artist itself. **Select albums** chooses its albums, to edit them together.
- **An album** opens beside the list, or in its place on a phone. It shows its cover, what matching made of it, its release, its folder, its sound (format, bit depth and sample rate, bit rate; the range of its tempos, its moods and how many tracks have lyrics) and its tracks, each with its tempo, key, moods and whether it has synced (S) or plain (P) lyrics. A track opens on every tag it has, its audio and loudness, the old tags other programs left, and its lyrics; **Edit this track** opens Edit there. Its buttons depend on what matching made of it: Open in Review, Open the preview, Match it, or Match again.
- **Select** picks several albums. **Match again** matches exactly those, after a sheet saying how many and roughly how long. Anything they wait with in review or the preview is replaced. **Actions…** does again for them what is ticked: matching, tempo, key, moods and styles, lyrics, their artists' pictures, **File and folder names**, which renames their files by the library's names, and **Old tags**, which clears tags other programs left that no player uses. What it finds waits in the preview.
- **Old tags** lists the tags other programs left in the chosen albums that the curator doesn't read, under **Tags to clear**, with how many files have each and what one holds: rip logs, old IDs, tagging dates, an ID3 comment under a description of its own such as iTunNORM. Ticked tags are cleared when the preview is applied; **Clear all** and **Keep all** tick or untick them all, and the button says how many are cleared. What you untick is remembered for the next time. A tag Lyrion, Jellyfin or Plex was seen using says which and how, and starts unticked; the five Lyrion shows even over what the curator writes (ORIGINALYEAR, TXXX:YEAR, UNSYNCEDLYRICS, SETSUBTITLE, GRP1) start ticked, so Lyrion shows the curator's values ([Finding 014](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-014-old-tags-players-read)). Titles, artists, lyrics, moods, loudness, MusicBrainz IDs and the rest are never cleared here. The preview shows each tag going; **Put back** returns them. **Edit together** changes their album artist, genre or year.

**Folders** shows how the curator grouped the library's folders into albums: one row per album, with its folder, the score, the release and where its files will go. Anything not plainly sure says why, with its choices. Opened, a row lists the releases the album could be, with their scores, to pick another, then each track beside its file and the files that stay where they are. Nothing moves until the preview is applied.

## Edit

**Edit**, on an album of the Library page or a finding of the health report, changes an album's tags by hand. It opens on what the files have, or on what already waits in the preview for them.

- **The album:** its title, album artist, year and genre. A field its files differ in shows Mixed, and changes only once something is typed; the same goes for several albums edited together.
- **Release:** label, catalogue number, barcode, release date, first release date, country, format, release type, status, language, script, disambiguation, ASIN, and whether it is part of a compilation. A date is typed as a year (2012), or with its month (2012-05) and day (2012-05-04). A month or day needs its year.
- **More:** album artist for sorting, grouping, comments, copyright and web address, written on every track.
- **Identifiers:** the MusicBrainz release, release group and album artist, with a link to the release. They aren't typed: they change by choosing a release, with Match again or a pasted link in Review.
- **Each track:** disc, number, title and artist, and below them its tempo (BPM), key, moods and lyrics. Three quick fills number the tracks in file order, take titles from the file names, or put the album artist on every track.
  - **Key** opens the 24 keys, written as players read them: m for minor, such as Am; **No key** clears it.
  - **Moods** are chips: × removes one, and typing adds one, with the moods the sound analysis uses offered. Several moods are written as values of their own, as the analysis writes them; so are several genres typed with a semicolon between them.
  - **Lyrics** opens an editor. Synced lyrics start each line with its time, [00:12.40]; **Remove the times** makes them plain. Applied, they go in the track's lyrics tag and in a `.lrc` (synced) or `.txt` (plain) file beside it, made only where no such file is there already.
  - **All tags** opens every other tag of the track: artist for sorting, tracks on the disc, discs; composer and composer for sorting, lyricist, arranger; disc title, subtitle; ISRC. Below them is what is shown but not edited: the audio (format, length, bitrate, sample rate, bit depth, channels, size), loudness values, the MusicBrainz recording, the AcoustID, and old tags other programs wrote under names the curator doesn't know.

The Library page shows an album's release beside its tracks: label, catalogue number, release date and country, first release, format, barcode, with a link to the release on MusicBrainz.
- **The cover:** choose an image from the mounted folders, starting at the album's own, or upload one from this device. JPEG and PNG only. It is embedded in every file and saved as `cover.jpg` (or `cover.png`); the original stays where it is.
- **Names:** an edit that changes a field the library's folder and file names are made from renames the album's files by them: by default the album, album artist, year, or a track's title or number. The editor shows where the first file goes. A label, a genre or a cover alone moves nothing. Without an album artist, the names take the album's most common track artist.

Nothing is written by Edit. **Add to the preview** works the changes out from the files, and the album waits in the **preview**, marked "Edited by you". There it can be applied, edited again, or have its edit removed, after which it waits as it did before.

Fields edited by hand stay as they were set once applied. A later match of the album leaves them alone. **Put back** returns the files as they were, and the fields count as edited no longer.

An album with a file that can't be read can't be edited until that file is set aside or left as it is.

## From the health report

Each finding of the health report, on Home, has a button for what can be done about it.

- **Edit:** for an album with tags missing or disagreeing, track numbers missing or shared, or no release found by matching.
- **Albums without MusicBrainz IDs:** **Match it** for an album not matched yet, **Open in Review** for one that waits there, **Edit** otherwise.
- **Albums without a front cover:** **Add a cover** opens Edit at the album's folder.
- **Albums split across folders:** **Put together** asks which folder the album goes into. When the preview is applied, the other folders' files move there. A file whose name is taken is kept as "name (2)". A folder emptied by the move is removed only if nothing else is in it. Not in a library that builds a clean copy: its originals are never moved. Matched to the same release, the parts land in one folder of the copy.
- **Albums with files that can't be read:** **Choose** between two things.
  - **Move it aside:** into `.set-aside`, a hidden folder in the library's folder, when the preview is applied. Put back returns it. The curator's checks skip hidden folders; whether a player shows them depends on the player, which wasn't checked.
  - **Leave it:** nothing changes on disk. The file moves to "Albums with files left as they are", where **Flag it again** undoes that. Matching and editing skip it, so the rest of its album can be matched and edited.

Putting folders together and setting a file aside each change what an album is, so the next **Match new music** matches it again.

## Match new music

**Match new music** looks up albums on MusicBrainz. It takes:

- albums not matched before;
- albums whose files changed since they were matched or written;
- albums a busy service couldn't finish;
- albums skipped in review.

Before it starts, the sheet says how many albums, which services are asked, and roughly how long it takes: at the pace of the library's last match, or else at the public MusicBrainz's pace.

**What a match writes,** from the release chosen:
- titles, artists and album artists with their sort names, track and disc numbers, the release type, label and country, and the MusicBrainz IDs;
- the release date and the first release date, whole; the disc subtitle; composers with the composer's sort name, lyricists, arrangers and remixers; the work's MusicBrainz ID and the ISRC; the catalogue number, barcode, ASIN, status, format (CD, vinyl, digital), script, language and the release's disambiguation;
- conductors, performers with what they play or sing ("Name (violin)"), the orchestra, producers, engineers and mixers; the work, and for a movement the work it belongs to, with the movement's name and number.

What MusicBrainz has no value for, the file keeps; a date's month and day change with its year. ID3v2.3 files don't take the first release's month and day, which that version can't hold; MP4 and WMA files don't take performers, WMA files no movements. The tags are Picard's names, so other programs read them as Picard's; an orchestra is also written as BAND, which Lyrion shows. Albums matched before get these on their next match.

What the players show of them ([Finding 015](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-015-musicbrainz-credits-on-players)): Lyrion the composer (sorted by its sort name), conductor, orchestra, disc subtitle and, for classical albums with a composer, the work; Jellyfin the composer and the full release date; Plex the full release or first release date on the album. The rest stays in the files for other programs.

**How sure a match must be:**
- An album is **sure** when its best release scores at least the score set in the library's profile, in **Settings → Profiles** (96% unless changed), and AcoustID agrees on every file whose fingerprint it knows. 100% is a perfect match: every track, length and tag agrees.
- Sure albums wait in the **preview**, unless the library's profile says to apply them when matching ends.
- Every other album waits in **review**.

Nothing is written to a file during a match.

**Matching, in each library's profile (Settings → Profiles):**
- **Sure enough at**, from 75% to 100%. A lower score sends fewer albums to review, but more of those chosen without asking can be the wrong release: another edition, or another album with the same songs. A higher one sends more to review.
- **Matches that are sure enough:**
  - **Wait in the preview**, the default: nothing is written until the preview is applied.
  - **Apply when matching ends:** once the match ends, its sure albums are written without being shown first, as one job on **Jobs** ("Applying sure matches"). A wrong release is written before anyone sees it; each album can still be put back from Jobs. Albums picked in review or edited by hand always wait in the preview.

Both apply from the next match; a match holds to the settings it started with. Albums matched already stay where they wait until they are matched again.

**How folders make albums.** A folder holding audio files is an album, with these exceptions:
- **Disc folders** (CD1 and CD2, Disc 1 and Disc 2) inside one folder are matched as one album and end up in one folder, each file numbered by its disc (1-01, 2-01).
- **A folder holding two albums** is split when the files the best release leaves over are another album, and both are sure enough on their own: each goes to its own folder.
- **Tracks stored in another album's folder** go to their own album's folder when it is applied, found by their fingerprints, or without AcoustID by their tags.
- Audio files that fit no track stay where they are.

Each can be turned off for one album in **Library → Folders**: Match each folder on its own, Match as one album, Leave them there.

**Same new folder**, in each library's profile (Names): when two albums match the same release, such as a FLAC and an MP3 copy, both would be renamed into one folder.
- **Leave one where it is**, the default: the better copy moves (lossless first, then the higher bit rate); the other keeps its folder, names and tags, and is neither in the preview nor in review.
- **Keep them apart:** the second copy gets a folder of its own, named after its format, such as 2012 - Paper Lanterns (MP3).
- **Wait for you:** neither moves until you choose for the two, in review or in Library → Folders.
- **Put them together:** both go into one folder, and players show every track twice.

Matching can be paused and resumed on **Jobs**, and carries on after a restart. Each outside service keeps its own limit, shared by every library.

## Review

Each album in review shows its candidates, ranked, with why: the score, the track count and lengths, and the fingerprints. For each album:

- **pick** a candidate, which sends it to the preview;
- **paste a link** to a MusicBrainz release, or to a Discogs release once the Discogs plugin is on;
- **skip** it, and it is asked again in the next match.

An album that failed because a service was busy or couldn't be reached can be tried again with **Retry now**.

## Preview

The preview shows every change, album by album, before anything is written:

- tags, from and to;
- the cover, and where it comes from;
- the new folder and file names.

Untick an album to leave it out, or send it back to review to pick another release.

**Apply** writes the ticked albums. Its sheet says how many albums and files are written. Each file is written as a copy first, then swapped in, and the undo record keeps what each file had. An album whose files changed since it was matched is not applied: match it again. While a sound analysis or a lyrics look-up is still to do on some of the albums, a note above the list says so, with the time it should take, and each such album is tagged; the Apply sheet offers **Wait**, so the albums are applied once. Results that came while an album was busy are proposed by themselves once it is free.

Audio files in an album's folder that fit none of its tracks stay where they are, with their lyrics files; they are neither moved nor copied with the album. Covers, booklets and the other files that aren't audio go with it. The next check of the library reads the old folder on its own, and the next match takes it as a new album.

## Artist pictures and biographies

Home's to-do list says how many album artists have no picture or biography yet; **Find them** looks them up, after a sheet saying how many and from which sources. An artist is looked up when:
- its albums carry its MusicBrainz artist;
- they sit in one folder of its own, such as `Example Duo/`, holding no one else's albums;
- a picture or `artist.nfo` is missing there.

An album credited to several artists, such as one artist presenting another, is filed under the first credited artist (see [Folder and file names](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Libraries#folder-and-file-names)), so an artist's collaborations share its folder. An artist whose albums are still in several folders is left out until they are in one, which **Actions… → File and folder names**, or matching again, does. Various Artists, which MusicBrainz credits compilations to, is never looked up.

Each picture and text comes from the first source, in the order the library's profile sets in **Settings → Profiles**, that has it (see [Services and keys](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Services)). What is found waits in the **preview**, under **Artists**, with its source and licence. Applying it writes into the artist's folder:
- `folder.jpg` and `artist.jpg`, the same picture: Jellyfin and Plex look for the first, Lyrion and Gexis Player for the second;
- `fanart.jpg`, a background, when one was found;
- `artist.nfo`, with the biography and its credits, read by Jellyfin and Lyrion's Music & Artist Information plugin.

A file already there is never replaced, except a picture the curator wrote there that is still as it wrote it, when another is chosen. On the Library page's **Artists** view, an artist opens its page with its picture, facts, biography and credits, and **Put back** removes what the curator wrote, each file only while it is unchanged. Gexis Player shows its own picture sources first, so a picture written here shows there only for artists they lack.

**Find a picture…** on an artist's page asks every source at once for its pictures, and for backgrounds under **Background**, and shows all they offer in one grid, largest first, with each one's size and source; Wikimedia Commons' keep their author and licence. A source without its key or switched off says so. The one chosen waits in the preview, as above; **Upload one** takes a JPEG of your own.

## Tempo, key, moods and styles

Home's to-do list says how many albums haven't been analysed; **Analyse** works out each track's tempo and key from its sound, on your own server, after a sheet saying how many albums, roughly how long at your settings, and that nothing is written yet. Nothing is sent anywhere. Moods (happy, sad, relaxed, aggressive, party, danceable, acoustic, electronic, instrumental) and about 400 styles need the mood and style models, which you download once in **Settings → Sound** (see [Services and keys](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Services)).

What is found waits in the **preview**, as an album's edit does, with a **Sound** tab listing each track's values:
- a tempo or key is written only to a file that has none, in standard notation for the key ("Am");
- moods are added to the file's moods, and up to three styles to its genres; nothing already there is removed;
- a value the analysis isn't sure enough of is shown in grey and not written. **Written when the analysis is**, in the library's profile, sets how sure: Sure, Fairly sure or Every value.

In ID3v2.3 MP3s, which have no mood frame, moods go in a user text frame named MOOD, and several genres or moods are kept apart by a null character, the one form Lyrion, Jellyfin and Plex all show as separate genres. A track longer than 40 minutes isn't analysed.

What the players show, checked with their default settings:
- **Tempo:** Lyrion. Jellyfin and Plex have no tempo field.
- **Key and moods:** none of the three; they stay in the files for other software.
- **Styles:** as genres in all three, except in M4A files, where Lyrion and Plex show only a file's first genre.

The analysis is slow: measured on a six-core desktop processor, about 9 seconds of processor time per track with the models, 4 without. **Settings → Sound** sets:
- **When it runs:** any time, between two times you choose each day, or paused;
- **Albums at the same time:** each album uses one processor core and, on very long tracks, up to 2.4 GB of memory;
- **Priority:** lowest, so playing and transcoding on the same server come first, or normal.

It runs beside matching and writing, which don't wait for it, and carries on after a restart. The **Jobs** page shows it with Pause and Cancel, and says when its hours hold it.

## Lyrics

Lyrics are off until you turn them on in the library's profile: **Settings → Profiles → Lyrics from LRCLIB**. Its sheet says first where they come from: LRCLIB, a free, crowd-sourced collection that states no licence for its lyrics, so keeping them in your files is your choice.

With lyrics on, Home's to-do list says how many tracks haven't been looked up; **Find lyrics** asks LRCLIB for each track without synced lyrics, by its title, artist, album and length. What is found waits in the **preview**, with a **Lyrics** tab showing each track's result and the text:
- **synced lyrics** are saved in the track and in a `.lrc` file beside it, with the same name;
- **plain lyrics** are saved in the track and in a `.txt` file;
- lyrics already synced are never changed, and plain ones are replaced only by synced ones;
- instrumental tracks get nothing, and lyrics over 20,000 characters are skipped.

A lyrics file is never written over one already there, and it goes with its track when the curator renames it.

What the players show, checked with their default settings:
- **Plex** shows only the `.lrc` or `.txt` file beside a track, synced where it is a `.lrc`;
- **Jellyfin** shows both, synced, and prefers the file. Lyrics changed inside a track show only after a full metadata refresh;
- **Lyrion** shows the lyrics in the track, with the timestamps as text; with the Music & Artist Information plugin, and Material, they are synced.

## Put back

On **Jobs**, each apply job has a report: the albums written, those not applied and why, and the covers saved.

- **Undo** puts back one album, or every album of the job.
- A file changed since it was written is left as it is, and the report says which.

The undo records are kept until they are cleared, in Settings → Undo, which shows the space they use.

## Covers

- **From the Cover Art Archive:** the release's front cover at 1200 pixels, else at 500. It is used only when its shorter side is at least 500 pixels and its sides differ by at most 5%.
- **Otherwise** the files keep the cover they have.
- **Find a cover…**, in an album's panel on the Library page and beside the cover in Edit, asks every source at once: the Cover Art Archive (the release's front, back and booklet, then its release group's front), fanart.tv and TheAudioDB where their keys are set, and the pictures in the album's own folder. All they offer shows in one grid, largest first, each with its size, source and what it is; one smaller than 500 pixels or not square is marked. The one chosen waits in the preview with the album's other changes. **Upload one** sits beside it.
- **Where it goes:** the cover is embedded in each file and saved in the album's folder as `cover.jpg` (or `cover.png`). A folder's own cover file is kept, unless the cover comes from the Cover Art Archive.

## Diagnostics and errors

**Settings → Diagnostics** shows how the curator is doing, what needs a look first: an outside service busy or refusing, a folder it can't write to or low on space, a worker that stopped. Below:
- **Debugging** adds Debug entries to the log (each album's step, each request to an outside service, slow requests) and switches itself off after 24 hours.
- **The log** shows Errors, Warnings and Info, and Debug while debugging is on; it can be searched, and an entry opens its details: an error's reference and trace, **Open the album**, **Open Jobs**. It names albums and artists by their number in the curator, never by name, folder or tag, and holds no keys, passwords or addresses. It keeps 14 days, at most 50 MB. The container's own log in Unraid is the same log.
- **Download diagnostics** gives a zip of the log, the versions, the settings (keys only as set or not set), each library's counts, the recent jobs without their albums, the plugins and the status, with a README saying what is in it. Nothing leaves the server unless it is sent.

When something doesn't happen, its message says what and why, and what to do, in a message with an amber mark that stays until **Close**. An unexpected failure carries a reference, such as E-7F3A, and **Show in log** opens its entry. When the page itself stops working, it says so the same way, with its reference: reload the page to carry on.
