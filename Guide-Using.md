# Everyday use

The curator works in three places. **Identify** holds every folder a check finds and the release it is; using a release writes its tags. **Library** holds the albums identified, and its actions rename, find covers, clear old tags, analyse the sound, find lyrics and find artist pictures. What an action finds for several albums waits in the sheet that started it, to be checked and written there. Each step that starts a job first says what will happen, and starts only when it is confirmed.

## Check the library

**Check the library**, at the top of Home (**Check again** once it has been checked), reads every file's tags, covers and folder, and writes the health report. It changes no file. A check also runs by itself after albums are written or put back, so Home stays current; Jobs shows it with what it follows. Later checks read only what is new or changed, unless an update keeps more about each file: the next check then reads those files once more, and **Check again** says how many. As it reads a file, the check plays its first seconds, without a sound, and looks for its end, so that one that can’t be opened or stops early is known before anything is done with it.

## Home

Home shows how the library stands now, from the last check. **Open Identify**, at the top, goes to where new music starts.

- **The library:** how many albums and tracks, how many hours of music, its size on disk, and how much is lossless and hi-res (more than 16 bits or above 48 kHz). Below, its facts: formats, sample rates, bit depths and the bit rates of lossy tracks, tempo, keys, moods, lyrics, covers and artist pictures, and the decades of its albums. **Key** shows every key from C up to B, major above the line and minor below; keys written in other notations (8A, 1m, A minor) count under their key. **Moods** is a profile: each point is the share of analysed tracks with that mood, opposite moods facing each other. **Lyrics** counts synced, plain only, instrumental (the lyrics look-up or the sound analysis found no voice), not found, and not looked up yet, and gives the share of the tracks with words that have lyrics. A bar, a column, a point or a mood opens the Library with the albums it counts. Tempo, keys, moods, bit rates and old tags count once the check has read a file since updating to 0.1.0-rc.10.
- **Now:** every job running, with how far it has got, and the watched folder, if the library has one.
- **To do:** first how many albums wait in **Identify**, and why: sure of their release, a release to pick, no match, edited by hand, not identified yet; it opens Identify. Then, **of the albums identified**, each of Library's actions (Rename, Covers, Clean up, Sound, Lyrics, Artist pictures) with what its tile on Library says, for the same albums; one opens Library with that action's sheet, which says what it does before anything starts, and one with nothing to do says All done. Below: new albums in the watched folder, what only a person can fix (albums without any tags, albums split across folders, files that can't be read), and what isn't about albums: the AcoustID key, plugin updates from the catalogue, and the space undo records use.
- **Health:** how many albums pass every check, and each check, named after the albums it lists, with how many it found, or "none". A check that found something has an amber dot and opens its section of the report below.
- **The health report:** one line per check that found something, folded. Each opens on its albums and their buttons. Plugins can add checks of their own.

On a phone, Now, To do and Health come first.

**Waiting for you**, on every page, shows how many folders wait in Identify: at the top on a computer, at the bottom of the screen on a phone.

## Identify

**Identify** lists every folder the check found, and the release each one is. Its chips show **To do**, then each state: **Not identified**, **Sure**, **Pick a release**, **Loose tracks**, **No match**, **Edited** and **In Library**; and, when there are any, **Ready to copy** (or **move**), **Not copied**, **Can’t be read**, **Duplicates** and **On their way**.

**Group by** puts the folders under their **Artist**, as their files' tags name it, or under the **Folder** they sit in. A group's heading says how its folders stand, folds them, ticks them all, and has **Identify N folders** to look up one artist, or one folder, at a time. The browser remembers the choice.

- **Not identified:** **Identify** looks the folder up on MusicBrainz, after a sheet saying how many folders, which services are asked, and roughly how long it takes. Tick several to identify them together. From 24 folders on, four are looked up at once. With an AcoustID key every file is asked about, and AcoustID answers three a second, so 10,000 files take about an hour at the least. Covers aren't looked for here: that is **Covers**, in Library.
- **Sure:** its best release scores at least the library's **Sure enough at**, and AcoustID agrees on every file whose fingerprint it knows. It still waits for you: **Use** writes the release's tags into the folder's files, at once, and the album moves to Library. Names, covers and the rest are done in Library, where the album's **Changes** can undo it. **Use all**, above the list, takes every sure folder at once; tick some to use only those.
- **Pick a release:** no release came close enough. The row names the best one. Open it to see why it isn't sure, and the releases it could be, with their scores. The tracks of the release chosen, each with its file, stand beside the releases, or under the one you tap on a phone; **Use** is with them. **Find the release…** looks for another one by hand, as below. **Paste a release link** takes a MusicBrainz release, or a Discogs release once the Discogs plugin is on.
- **No match:** nothing was found. **Find the release…** looks for it by hand. **Edit** sets every tag by hand. **Save** writes them into the files at once; the folder stays in Identify, marked **Edited**, until **Add to Library** moves it there.
- **Loose tracks:** the folder holds single tracks of many albums, so no release is offered for it. **Sort out…** shows what it holds and where each track would go; see [below](#loose-tracks).
- **In Library:** the folders already identified; **Open in Library** goes to the album.

Where the library's music comes from another folder ([Libraries](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Libraries)), the albums are sent on their way from here:
- **Ready to copy** (or **move**): the folder's tags name its release already, so there is nothing to look up and no tag is changed.
- **Copy all**, under **To do**, takes every album that can go: those sure of their release, which get its tags, and those that are ready. Its sheet says how many of each, where each goes, what stays, and how much there is to copy.
- **On their way:** asked for, and waiting their turn or being copied. Nothing more is needed.
- **Another edition** of an album in the library goes in by itself, into a folder beside it: `2001 - Tide (deluxe edition)`, or with its format or a number in the brackets.
- **Not copied:** it couldn't go, and says why. Nothing of it was changed.
  - Where the same release is in the library already, the row says what both are. **See the one in Library** opens that one, **Leave this one here** takes it off the list, and **Copy it beside that one** takes it along all the same.
  - Otherwise put right what is in the way, then **Try again**, or **Identify again** where a file has changed. **Try all again…** takes them together.

An opened folder that had something written to it, such as an edit, shows its **Changes**, each with **Undo** (see [Put back](#put-back)).

Under **Pick a release** and **No match**, **Identify all N again…** looks for all the folders shown again, such as after an update that finds more.

A folder that failed because a service was busy or couldn't be reached is tried again with **Identify**.

**Files that don't play** are listed under **Don't play**, each with what is wrong with it, such as "Stops early: 2:51 of 4:40 are there":
- One that can't be read is left out, and the rest of its folder is identified. One that can be read is identified with its album.
- The files stay where they are, untouched. The curator can't repair them: put a new copy from the original source in their place, then check the library again.
- **Try them again** plays each once more, from beginning to end.

**Can’t be read** lists all of them. Each is read again as the list opens, and says what is wrong: it is empty, holds only zeros, ends too soon, is another sort of file than its name says, or the disk failed. A disk's failure may pass; the others are in the file. A file that plays but is of a sort that holds no tags, such as bare AAC, says so and stays where it is. **Put them in quarantine…** puts them together in one folder, where you can look at them:
- It is `Quarantine`, beside the library's folder, unless you choose another outside the libraries. Each file is in a folder named as its album's, and `What is wrong with these files.txt` lists them.
- In a library the curator changes, they are moved there, and each album's **Changes** can undo it. Out of a folder that albums are only copied from, they are copied, as nothing there is ever changed. They are no longer listed then.

**How folders make albums.** A folder holding audio files is an album, with these exceptions, each said on its row with its choice:
- **Disc folders** (CD1 and CD2, Disc 1 and Disc 2) inside one folder are one album. **Identify each folder on its own** splits them; **Join the discs again** undoes that.
- **A folder holding two albums** is two albums when the files the best release leaves over are another album, both sure enough on their own. **Identify as one album** keeps it whole; **Split into two albums** undoes that.
- **Tracks stored in another album's folder** belong to their own album, found by their fingerprints, or without AcoustID by their tags. **Leave them there** keeps them out; **Move them here** undoes that.
- Audio files that fit no track stay where they are.

Use writes tags only, so the files stay where they are until **Rename**, in Library, puts disc folders in one folder, brings tracks from other folders, and gives each album of a folder its own.

**Same release twice.** When two folders are identified as the same release, such as a FLAC and an MP3 copy, the library's profile says what happens (**Same new folder**, under Names): **Leave one where it is**, the default, uses the better copy (lossless first, then the higher bit rate) and leaves the other as a copy, as it is; **Keep them apart** gives the second its own folder, named after its format, such as 2012 - Paper Lanterns (MP3); **Wait for you** asks on both rows, with **Choose**; **Put them together** puts both in one folder, and players show every track twice.

**What Use writes,** from the release:
- titles, artists and album artists with their sort names, track and disc numbers, the release type, label and country, and the MusicBrainz IDs;
- the release date and the first release date, whole; the disc subtitle; composers with the composer's sort name, lyricists, arrangers and remixers; the work's MusicBrainz ID and the ISRC; the catalogue number, barcode, ASIN, status, format (CD, vinyl, digital), script, language and the release's disambiguation;
- conductors, performers with what they play or sing ("Name (violin)"), the orchestra, producers, engineers and mixers; the work, and for a movement the work it belongs to, with the movement's name and number.

What MusicBrainz has no value for, the file keeps; a date's month and day change with its year. ID3v2.3 files don't take the first release's month and day, which that version can't hold; MP4 and WMA files don't take performers, WMA files no movements. The tags are Picard's names, so other programs read them as Picard's; an orchestra is also written as BAND, which Lyrion shows.

What the players show of them ([Finding 015](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-015-musicbrainz-credits-on-players)): Lyrion the composer (sorted by its sort name), conductor, orchestra, disc subtitle and, for classical albums with a composer, the work; Jellyfin the composer and the full release date; Plex the full release or first release date on the album. The rest stays in the files for other programs.

**Identify, in each library's profile (Settings → Profiles):**
- **Sure enough at**, from 75% to 100% (96% unless changed). 100% is a perfect match: every track, length and tag agrees. A lower score asks you to pick a release for fewer folders, but more of the sure ones can be the wrong release: another edition, or another album with the same songs. A higher one asks you about more.
- **Releases that are sure enough:**
  - **Wait for Use**, the default: nothing is written until you use the release in Identify.
  - **Write when identifying ends:** their tags are written as soon as identifying ends, without being shown first, as one job on **Jobs**. A wrong release is written before anyone sees it; each album can still be undone from its **Changes**, in Library.

Both hold from the next time folders are identified; folders identified already stay as they are until they are identified again. Identifying can be paused and resumed on **Jobs**, and carries on after a restart. Each outside service keeps its own limit, shared by every library.

### Loose tracks

A folder can hold single tracks of tens or hundreds of albums. The curator takes a folder for one when its files name three albums or more, none holding half of them, and no release explains the folder. Without album tags, it goes by the artists.

Each track is then recognised on its own: by its sound, with an AcoustID key, else by its tags. Its album is the one its tag names, if the track is on it; otherwise the earliest official album that isn't a compilation or a live one. That takes about two look-ups for each track, so with MusicBrainz's own servers, which allow one a second, 1,000 tracks take more than half an hour.

**Sort out…** says what was found:

- **Nearly whole albums:** three tracks or more, and at least half of the album. Each becomes an album in its own folder. Untick one to leave its tracks with the single ones.
- **Missing from albums in Library:** tracks that an album you have lacks. Each goes into that album's folder, with the tags its other tracks have, your own edits included. Untick an album to leave its tracks with the others. Only albums the curator identified are looked at, and not those of disc folders.
- **The single tracks**, one of three ways:
  - **Keep them together:** one collection by Various Artists, in the folder they are in, with the name you give it. Each track gets its title, artist and year. Players show one entry.
  - **Each in its own album:** every track goes to its album's folder, with that album's tags. Players show each album, most with a single track.
  - **By artist:** each artist gets a folder called Loose tracks.
- **Not recognised:** these files keep their tags and stay where they are.

Nothing is written before you press the button, which says how many files it writes and moves. **Undo** is in the Changes of every album it makes, and puts the whole folder back. A track whose name is taken where it would go stays, as does the second of two files of one track.

In Library, loose tracks say so. They keep their folder and file names, so **Rename** leaves them alone. When files are added to a collection, the next identifying looks at them: the folder comes back to Identify with the new tracks, and those already in it keep their numbers.

**It is one album**, in the sheet and on the row, says that the curator took the folder wrongly: it is then identified as one album. [Settings → Libraries](Guide-Libraries#loose-tracks) says which way is chosen at first, and whether you are asked.

### Find the release by hand

**Find the release…**, on a folder's opened row, opens a sheet with an artist and an album, filled in from the files' tags, or from the folder's name where the tags are empty. **Fill in from** puts in what the tags say, what the folder's name says, or the artist its sound was recognised as.

1. **Correct a name and search.** What you type is for the search alone: the files get the release's own names once you use it. A letter or two wrong is found all the same. With only the artist, the sheet lists all their albums, those with as many tracks as the folder has files first. Bootlegs and promotional releases aren't in that list; they are found by their name.
2. **Choose an album.** The edition that fits the files best is taken, and **N other editions** offers the rest, each with its score. Files without titles make every score low; the sheet says so.
3. **Check the files.** Each track names its file. Tap a file to give the track another one, or none.
4. **Use** writes the release's tags, as Use does everywhere. A file on no track stays where it is. Then the sheet offers the next folder in the list.

After you correct an artist's name, the sheet offers the other folders that name them the same wrong way: one tap identifies those again by the right name. The names you type are kept with a folder until its files change.

### What identifying goes by

Identify looks a folder up by the artist and the album in its files' tags. Where a tag says nothing, the name of the folder, such as `Artist/2008 - Album`, and of each file, such as `01 - Title.mp3`, stands in for it. Where that finds nothing sure, it compares every edition of the album found. Where nothing near is found, it goes by the albums the recognised recordings are on, by names spelled slightly differently, and by the folder's own name.

## Jobs

**Jobs**, in the menu, shows what runs now, each thing started with every job it takes: a check with its health report, identifying with the writing of its sure releases, and each look at a watched folder with its check, identifying and writing, marked **Watched folder**. **Now** is what runs, with how far it has got, **Pause** and **Cancel**; **Up next**, what waits and for what. Each job is named by what it does, such as "Write lyrics to 3 albums", and the log uses the same names. Finished jobs aren't listed: what was written is in each album's **Changes**, in Library, with **Undo**.

A job that copies or moves albums, opened, counts what has gone so far: tracks, covers, booklets and scans, lyrics files, artist pictures and biographies, and other files. They were in the old folder already, and go as they are. It also says how many albums couldn't go, and why.

The **Jobs** button at the top of every page shows a ring for how far what runs has got and how many jobs run or wait. It opens what runs and waits, and the watched folder; **All jobs** opens the page. On a phone it sits beside **Menu**.

## Library

The **Library** page lists the albums of the library shown that are identified: their files name a MusicBrainz release, or you added them from Identify after editing them by hand. An album of disc folders is one album, listed by the folder holding its discs. **New library**, at the top, adds another library.

- **Views:** Albums, Artists, Genres, Years (by decade) and Folders. Each but Artists shows covers or a list; the list's Album, Artist and Year headings sort it too.
- **Sort:** artist then year, album title, newest or oldest first, or recently added.
- **Search:** one box searches album and artist names, genres, folders, track titles and file names, in the whole library. An album found by a track or a file says which, such as "Track 3: Neon".
- **Filters:** **+ Add a condition** narrows the albums shown by what they are (artist, album artist, title, genre, year, folder, format, lossless or lossy, number of tracks, when added: in the last so many minutes, hours, days or weeks, or longer ago than that, and old tags), by their sound (sample rate, bit depth, bit rate, tempo, key and mood: an album counts when one of its tracks does), by what the curator did (cover, lyrics, tempo, key and moods, artist picture, changed by the curator), or by a section of the health report. Every condition must hold; a condition with several values takes any of them. A chip opens its condition to change it, and its × removes it. **Save as…** keeps the conditions under a name in the **Filters** menu of every library, where they can be renamed or deleted; a folder condition only finds albums in the library it was made in. Lyrics, tempo, key, moods and hi-res come from the files themselves: the first check after updating to 0.1.0-rc.8 or later reads every file once more to learn them.
- **What each album could use** shows as small icons on its card, and in the list's **Could use** column.

**Library's actions,** in one row above the albums, **Could use**: **Rename**, **Covers**, **Clean up**, **Sound**, **Lyrics**, **Artist pictures** and **Health check**, each with how many albums need it. They act on the albums shown, after search and filter; once albums are selected (**Select**), on those, in a panel that stays in view while you select. Each acts only on the albums that need it, and its sheet says first what it will do. **Start** is your go-ahead: each album is written as soon as something is found for it. All of them can run at the same time (see [Start, and see what came of it](#start-and-see-what-came-of-it)).

- **Rename:** folder and file names, by the library's names (see [Folder and file names](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Libraries#folder-and-file-names)). It puts disc folders in one folder, numbering each file by its disc (1-01, 2-01); brings an album's tracks from another album's folder; and gives each album of a folder holding two its own folder. Audio files that fit no track stay where they are. It never goes into a folder that holds another album: it then gets one beside it, such as `2001 - Tide (MP3)`. No tag is touched.
- **Covers:** the front cover of each album, from the first of your cover sources, in the order set in **Settings → Profiles**, that has one for the release its files name. Embedded in its files and saved as `cover.jpg`.
- **Clean up:** clears tags other programs left (see below).
- **Sound:** tempo, key, moods and styles (see below).
- **Lyrics:** from LRCLIB, once turned on in the library's profile (see below).
- **Artist pictures:** pictures, backgrounds and biographies for the albums' artists (see below).
- **Health check:** plays every file from beginning to end, without a sound, and writes nothing (see below).

**Edit** asks before it closes with changes that aren't saved; **Cancel** throws them away at once.

**Edit together**, with albums selected, changes their album artist, genre or year, and writes it into their files at once.

**An album** opens on a page of its own, as an artist does. The search, the filters, the actions for several albums and **New library** are on Library's list alone. **‹** at the top, or the browser's Back, returns to the same place in the list. The page shows its cover, its tag (**Identified**, or **Edited** for one added by hand), its release, its folder, its sound (format, bit depth and sample rate, bit rate; the range of its tempos, its moods and how many tracks have lyrics) and its tracks, each with its tempo, key, moods and whether it has synced (S) or plain (P) lyrics. A track opens on every tag it has, its audio and loudness, the old tags other programs left, and its lyrics, also those in a file beside it; **Edit this track** opens Edit there. **Edit** and **Identify again** come first.

**For this album**, on the album's page, lists the same actions, each saying what the album has, such as "No front cover yet", "Analysed" or "In 2 disc folders; Rename puts them in one", with its button. **Rename**, **Analyse** and **Find lyrics** do it at once, before anything else that runs, and show what was written: the folder before and now, each track's tempo, key and moods, or what LRCLIB had for each track, with **Undo**. **Clean up…** lists the album's old tags, then **Remove them** removes the ticked ones. **Find a cover…** and **Find a picture…** open the finders below.

**Changes**, on the album's page, lists what was written to the album, newest first, each with when and **Undo**, for as long as the undo records are kept (see [Put back](#put-back)).

An album's sound analysis or lyrics look-up asked for here runs at once, whatever the hours set in **Settings → Sound**.

**Artists:** each album artist with its picture, else its initials, and how many albums it has. With a filter on, only artists with an album it shows. An artist opens its page: its picture, facts, links, biography and credits; how far its albums have got (identified, covers, lyrics, sound); its albums here and the compilations it is on as a track artist; then the rest of its discography from MusicBrainz, asked when the page opens, of the release types chosen with **Release types…** there or in the library's profile (albums, EPs, live albums and compilations at first). **Select albums** selects its albums, for Library's panel to act on; **Find a picture…** finds its picture.

**Old tags,** in Clean up's sheets, lists the tags other programs left in the albums that the curator doesn't read, with how many files have each and what one holds: rip logs, old IDs, tagging dates, an ID3 comment under a description of its own such as iTunNORM. Ticked tags are cleared; what you untick is remembered for the next time. A tag Lyrion, Jellyfin or Plex was seen using says which and how, and starts unticked; the five Lyrion shows even over what the curator writes (ORIGINALYEAR, TXXX:YEAR, UNSYNCEDLYRICS, SETSUBTITLE, GRP1) start ticked, so Lyrion shows the curator's values ([Finding 014](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-014-old-tags-players-read)). Titles, artists, lyrics, moods, loudness, MusicBrainz IDs and the rest are never cleared here.

**Folders**, a view, groups the albums by the folder holding theirs, as they sit on disk. How folders make albums is shown in Identify.

## Edit

**Edit**, on an album of the Library page, a folder in Identify or a finding of the health report, changes an album's tags by hand. It opens on what the files have.

- **The album:** its title, album artist, year and genre. A field its files differ in shows Mixed, and changes only once something is typed; the same goes for several albums edited together.
- **Release:** label, catalogue number, barcode, release date, first release date, country, format, release type, status, language, script, disambiguation, ASIN, and whether it is part of a compilation. A date is typed as a year (2012), or with its month (2012-05) and day (2012-05-04). A month or day needs its year.
- **More:** album artist for sorting, grouping, comments, copyright and web address, written on every track.
- **Identifiers:** the MusicBrainz release, release group and album artist, with a link to the release. They aren't typed: they change by choosing a release in Identify, with Identify again or a pasted release link.
- **Each track:** disc, number, title and artist, and below them its tempo (BPM), key, moods and lyrics. Three quick fills number the tracks in file order, take titles from the file names, or put the album artist on every track.
  - **Key** opens the 24 keys, written as players read them: m for minor, such as Am; **No key** clears it.
  - **Moods** are chips: × removes one, and typing adds one, with the moods the sound analysis uses offered. Several moods are written as values of their own, as the analysis writes them; so are several genres typed with a semicolon between them.
  - **Lyrics** opens an editor. Synced lyrics start each line with its time, [00:12.40]; **Remove the times** makes them plain. Written, they go in the track's lyrics tag and in a `.lrc` (synced) or `.txt` (plain) file beside it, made only where no such file is there already.
  - **All tags** opens every other tag of the track: artist for sorting, tracks on the disc, discs; composer and composer for sorting, lyricist, arranger; disc title, subtitle; ISRC. Below them is what is shown but not edited: the audio (format, length, bitrate, sample rate, bit depth, channels, size), loudness values, the MusicBrainz recording, the AcoustID, and old tags other programs wrote under names the curator doesn't know.
- **The cover:** choose an image from the mounted folders, starting at the album's own, or upload one from this device. JPEG and PNG only. It is embedded in every file and saved as `cover.jpg` (or `cover.png`); the original stays where it is.

**Save** writes the changes into the files at once, and the album's **Changes**, in Library, can undo it. An edit never renames: names are Rename's, in Library. From Identify, the folder then stays there, marked **Edited**, until **Add to Library**.

Fields edited by hand stay as they were set. Identifying the album again leaves them alone. **Undo**, in the album's Changes, returns the files as they were, and the fields count as edited no longer.

An album with a file that can't be read can't be edited with it: **Leave it as it is**, at the top, keeps the file where it is, and editing and identifying skip it from then on.

## From the health report

Each finding of the health report, on Home, has a button for what can be done about it.

- **Edit:** for an album with tags missing or disagreeing, track numbers missing or shared, or no release found.
- **Albums without MusicBrainz IDs:** **Identify** for an album not identified yet, **Open Identify** for one that waits there, **Edit** otherwise.
- **Albums without a front cover:** **Add a cover** opens Edit at the album's folder.
- **Albums split across folders** hold different tracks of one album; two copies of an album are under **Duplicates** instead. **Put together** asks which folder the album goes into; the other folders' files move there at once. A file whose name is taken is kept as "name (2)". A folder emptied by the move is removed only if nothing else is in it. Not in a library that builds a clean copy: its originals are never moved. Identified as the same release, the parts land in one folder of the copy.
- **Files that don't play:** **Choose** says what is wrong with the file.
  - **Move it there** puts it in quarantine, as above. Identify has the list of all of them, with one button.
  - **Leave it, and stop flagging it:** nothing changes on disk. The file moves to "Albums with files left as they are", where **Flag it again** undoes that. Identifying and editing skip one that can't be read, so the rest of its album can be identified and edited; one that can be read stays with its album.
- **Tracks shorter than on their release,** by 20 seconds or more: a file that was cut without a trace, or another version of the track. **Open the album** shows it.
- **Artists written in several ways:** albums of one artist whose tags spell the name differently, which players show as different artists. **Use one name** writes one spelling into the albums that have another.
- **Albums in more than one format:** as when two copies became one album.

Putting folders together changes what an album is, so it is identified again.

## Start, and see what came of it

An action started for several albums, in Library's panel or from Home, runs in its own sheet:

- **Start:** for which albums, what it changes, which services it asks and how long it takes. Clean up's sheet lists the old tags to clear, with ticks.
- **While it runs:** how far it has got and how many were written, with **Stop**. **Close** leaves it running: its button on Library shows how far it has got, and opens the sheet again. A sound analysis waits for its hours, as set in **Settings → Sound**.
- **What came of it:** how many were written, how many had nothing to add, and how many couldn't be written, with the reason. **Try again** takes those once more, such as after a disk is full or a service was busy. **Undo all** puts back every album of the run. Library keeps a line for the run until you have looked, or press **Clear these**.

**Several at the same time.** Start another action while one runs: each album is taken by one action at a time, and by the next as soon as it is free. A renamed album is found again by the actions still to come.

Nothing waits to be written, and nothing is shown before it is written, but for the old tags. The undo record keeps what each file had. A small change of tags is written into the file itself, its old tags saved first; everything else into a copy that then takes the file's place.

Audio files in an album's folder that fit none of its tracks stay where they are, with their lyrics files; they are neither moved nor copied with the album. Covers, booklets and the other files that aren't audio go with it. The next check of the library reads the old folder on its own, and it waits in Identify as a new folder.

## Artist pictures and biographies

Home's to-do list says how many album artists have no picture or biography yet; **Find them** looks them up, after a sheet saying how many and from which sources. An artist is looked up when its albums carry its MusicBrainz artist, and either:
- they sit in one folder of its own, such as `Example Duo/`, holding no one else's albums, and a picture or `artist.nfo` is missing there; or
- it is credited on an album with other artists (see below).

An album credited to several artists, such as one artist presenting another, is filed under the first credited artist (see [Folder and file names](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Libraries#folder-and-file-names)), so an artist's collaborations share its folder. An artist whose albums are still in several folders is left out until they are in one, which **Rename**, in Library, does. Various Artists, which MusicBrainz credits compilations to, is never looked up.

Each picture and text comes from the first source, in the order the library's profile sets in **Settings → Profiles**, that has it (see [Services and keys](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Services)). **Artist pictures**, in Library's panel, does the same for the albums shown or selected. What is found is written at once into the artist's folder, and its page shows each picture and text with its source and licence:
- `folder.jpg` and `artist.jpg`, the same picture: Jellyfin and Plex look for the first, Lyrion and Gexis Player for the second;
- `fanart.jpg`, a background, when one was found;
- `artist.nfo`, with the biography and its credits, read by Jellyfin and Lyrion's Music & Artist Information plugin.

A file already there is never replaced, except a picture the curator wrote there that is still as it wrote it, when another is chosen. On the Library page's **Artists** view, an artist opens its page with its picture, facts, biography and credits, and **Put back** removes what the curator wrote, each file only while it is unchanged; what was found doesn't wait to be written again, and the next **Artist pictures** looks the artist up again. Gexis Player shows its own picture sources first, so a picture written here shows there only for artists they lack.

**An album credited to several artists**, such as Duets by two bands, shows each of them under its title, with their picture, else their initials; each opens that artist's page. In **Artists**, the album counts under each of them. **Shown with this album** names the artist whose picture and biography go with the album: the first credited, until **Change** picks another. Their picture and biography are written into the album's folder as `artist.jpg` and `artist.nfo`, never `folder.jpg`, which many players read as the album's cover, and never over a file of your own. Each credited artist is looked up by their own MusicBrainz artist, also one without a folder of their own: what is found is kept in the curator, and written only into the albums shown with them.

An artist's page shows its **Picture** and **Biography**, each with where it comes from and **Change**: every service's pictures, as Find a picture… shows them, and every biography found, the one shown marked; **Save** makes the ticked ones the ones shown, written again where they were written. **Put back** removes what was written for the artist, in its own folder and in the albums shown with it.

**Look for**, at the top of **Find a picture…**, changes the name that is looked for. When an artist is several, such as two names joined by "&", each name is a tap away; any other can be typed. MusicBrainz says which artists have that name: pick one, or look by the name alone. What you choose is written for the artist whose page you came from.

**The web** can be searched too, once you set how in Settings → Services and keys. **Or paste a picture's address** takes one you found yourself.

**Find a picture…** on an artist's page asks every source at once for its pictures, and for backgrounds under **Background**, and shows all they offer in one grid, largest first, with each one's size and source; Wikimedia Commons' keep their author and licence. A source without its key or switched off says so. The one chosen is written into the artist's folder at once, and **Put back** on the artist's page removes it; **Upload one** takes a picture of your own. Whatever it was, it is written as JPEG.

## Tempo, key, moods and styles

Home's to-do list says how many albums haven't been analysed; **Analyse** (or **Sound**, in Library's panel, for the albums shown or selected) works out each track's tempo and key from its sound, on your own server, after a sheet saying how many albums, and roughly how long at your settings. Nothing is sent anywhere. Moods (happy, sad, relaxed, aggressive, party, danceable, acoustic, electronic, instrumental) and about 400 styles need the mood and style models, which you download once in **Settings → Sound** (see [Services and keys](https://github.com/gcarstoiu/gexis-curator/wiki/Guide-Services)).

What is found is written at once. For one album, **Analyse** on its page shows what was written:
- a tempo or key is written only to a file that has none, in standard notation for the key ("Am");
- moods are added to the file's moods, and up to three styles to its genres; nothing already there is removed;
- a value the analysis isn't sure enough of is not written. **Written when the analysis is**, in the library's profile, sets how sure: Sure, Fairly sure or Every value.

In ID3v2.3 MP3s, which have no mood frame, moods go in a user text frame named MOOD, and several genres or moods are kept apart by a null character, the one form Lyrion, Jellyfin and Plex all show as separate genres. A track longer than 40 minutes isn't analysed.

What the players show, checked with their default settings:
- **Tempo:** Lyrion. Jellyfin and Plex have no tempo field.
- **Key and moods:** none of the three; they stay in the files for other software.
- **Styles:** as genres in all three, except in M4A files, where Lyrion and Plex show only a file's first genre.

The analysis is slow: measured on a six-core desktop processor, about 9 seconds of processor time per track with the models, 4 without. **Settings → Sound** sets:
- **When it runs:** any time, between two times you choose each day, or paused;
- **Albums at the same time:** each album uses one processor core. The sheet says how much memory the number you choose takes: 7 at once took 6.5 GB when measured. More than your processor has cores for makes it little faster;
- **Priority:** lowest, so playing and transcoding on the same server come first, or normal.

It runs beside identifying and writing, which don't wait for it, and carries on after a restart. The **Jobs** page shows it with Pause and Cancel, how many albums it does at once and which, and says when its hours hold it. It takes an album another action is on once that is done. One album asked for from its panel runs at once, whatever the hours.

## Health check

**Health check**, in Library's row of actions and on each album's page, plays every file from beginning to end, without a sound. It finds:
- files that can't be opened, or stop early;
- files damaged inside, with where, if the format tells;
- FLAC files that no longer hold what was recorded: each has a checksum of its music.

It writes nothing. Its sheet lists what doesn't play, with **Put them in quarantine…** and **Show the albums**. Home's health report keeps the list until the files play, or you say to leave them.

Every file is read whole, so a large library takes hours. It can go on beside the other actions, at low priority, and be stopped: what was played stays known, also after the curator writes or renames the files.

What it can't tell: damage inside WAV, AIFF, DSF and WMA files, which players play as noise; and an MP3 that was cut and doesn't say how long it was, unless its release says so.

## Duplicates

A release in more than one folder of a library is listed in two places:
- **Library → Duplicates**, in the same row as the actions, for albums that are in Library more than once;
- **Identify → Duplicates**, a chip, for folders that are a release Library has already, and for two folders in Identify that are the same release.

**The same release** is the same MusicBrainz release with the same tracks. Another edition is another release, and a song that is also on a compilation isn't a duplicate.

The copy to keep is chosen for you: every track first, then lossless, then the higher resolution or bit rate. Tap another to keep it instead. What a copy has that the kept one lacks is said on it, and files only it has can move into the kept one first. **Keep both** leaves them and stops listing them until another copy turns up; the **Kept copies** chip lists them again.

**Delete can't be undone; only a backup brings the files back.** It asks first, listing each folder that goes with its files and size, and works only once you tick that you understand. Just before each copy goes, the curator checks that the kept one is there and can be read, and that nothing has changed. If anything has, that copy isn't touched and a message says why.

It isn't offered in a folder the curator can't write to, a watched folder, or the folder a library's music comes from.

## Lyrics

Lyrics are off until you turn them on in the library's profile: **Settings → Profiles → Lyrics from LRCLIB**. Its sheet says first where they come from: LRCLIB, a free, crowd-sourced collection that states no licence for its lyrics, so keeping them in your files is your choice.

With lyrics on, Home's to-do list says how many tracks haven't been looked up; **Find lyrics** (or **Lyrics**, in Library's panel, for the albums shown or selected) asks LRCLIB for each track without synced lyrics, by its title, artist, album and length. What is found is written at once. For one album, **Find lyrics** on its page shows what each track got:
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

Each album's **Changes**, on its page in Library, or on its opened row in Identify, lists what was written to it: Identify's Use, a run's Write, one album's action, a cover, Edit, putting folders together or files in quarantine, each with when.

- **Undo** asks first, then puts back the album's files as they were before that write. A run's sheet offers **Undo all** for every album of the run.
- What was written to an album after that stays: only that one write is taken back. Undoing Use is the exception: it asks you to undo what came after it first.
- A file changed since by another program is left as it is, and a message names it.
- Nothing the action found waits to be written again: the album is as it was before the action, and Library counts it among the albums that could use that action. Undoing Use puts the album back in Identify, sure of its release.

The undo records are kept until they are cleared, in Settings → Undo, which shows the space they use.

## Covers

- **Covers**, in Library's panel, finds the front cover of the albums shown or selected, by the release their files name, from the first of your cover sources, in the order set in **Settings → Profiles**, that has one. What it finds shows in its sheet to check and write. From the Cover Art Archive it takes the release's front cover at 1200 pixels, else at 500, used only when its shorter side is at least 500 pixels and its sides differ by at most 5%.
- **Otherwise** the files keep the cover they have.
- **Find a cover…**, on an album's page in Library and beside the cover in Edit, asks every source at once: the Cover Art Archive (the release's front, back and booklet, then its release group's front), fanart.tv and TheAudioDB where their keys are set, and the pictures in the album's own folder. All they offer shows in one grid, largest first, each with its size, source and what it is; one smaller than 500 pixels or not square is marked. From an album's panel, **Write this cover** writes the one chosen at once, and the album's Changes can undo it; from Edit, it goes back to Edit and is written with Save. **Upload one** sits beside it. The web is asked too, once you set how in Settings → Services and keys.
- **Where it goes:** the cover is embedded in each file and saved in the album's folder as `cover.jpg` (or `cover.png`). A folder's own cover file is kept, unless the cover comes from the Cover Art Archive.

## Diagnostics and errors

**Settings → Diagnostics** shows how the curator is doing, what needs a look first: an outside service busy or refusing, a folder it can't write to or low on space, a worker that stopped. Below:
- **Debugging** adds Debug entries to the log (each album's step, each request to an outside service, slow requests) and switches itself off after 24 hours.
- **The log** shows Errors, Warnings and Info, and Debug while debugging is on; it can be searched, and an entry opens its details: an error's reference and trace, **Open the album**, **Open Jobs**. It names albums and artists by their number in the curator, never by name, folder or tag, and holds no keys, passwords or addresses. It keeps 14 days, at most 50 MB. The container's own log in Unraid is the same log.
- **Download diagnostics** gives a zip of the log, the versions, the settings (keys only as set or not set), each library's counts, the recent jobs without their albums, the plugins and the status, with a README saying what is in it. Nothing leaves the server unless it is sent.

When something doesn't happen, its message says what and why, and what to do, in a message with an amber mark that stays until **Close**. An unexpected failure carries a reference, such as E-7F3A, and **Show in log** opens its entry. When the page itself stops working, it says so the same way, with its reference: reload the page to carry on.
