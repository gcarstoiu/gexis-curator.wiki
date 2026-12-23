# Libraries

A library is one music folder and how the curator treats it.

- **Its profile** says how its files are written and what is looked up for them. Several libraries can share one. Profiles are in **Settings → Profiles**.
- **What is the library's own:** its folder, what happens to the files there, where its copies go, and its watched folder. These are in **Settings → Libraries**, beside the profile it uses.

## Profiles

A profile holds:

- the players that read them, the one favoured for tracks with several artists, and the ID3 version for MP3;
- the folder and file names;
- how close a match must be to be chosen without asking, and what sure matches do;
- the sources asked for pictures, biographies and covers, in order, and whether lyrics are looked up;
- how sure the sound analysis must be before a value is written;
- the release types artist pages list.

**Making profiles:**
- **New profile** and **Make a copy** start from an existing profile, with every setting the same.
- A profile can be renamed.
- A profile can be removed. While libraries use it, **Remove** asks which profile they use instead. The last profile stays, as every library needs one.

**Changing a profile** changes every library that uses it. Albums with changes waiting to be written are worked out again, with no new look-ups. Albums already written stay as they are. Matching's settings are used from the next match.

**Which profile a library uses** is its **Profile** row in Settings → Libraries. Another one works its waiting albums out again in the same way.

**Libraries made before profiles** each got a profile of their own, named after them, holding their settings as they were.

## What happens to the files

- **Clean in place:** changes the files where they are, once you have checked what changes. The undo record keeps what each file had.
- **Build a clean copy:** leaves the originals untouched and writes a tidied copy into another folder. The originals are never written to.

**Copying into another library:** when a library's copies go into another library's folder, they are written the way that library is: its players, names and ID3 version. One folder never mixes two styles.

**Changing it later:** it is each library's own, with where its copies go, and can be changed at any time under **What happens to the files** in Settings → Libraries. Two libraries that share a profile can differ.
- Albums with changes waiting to be written are worked out again for the new place, with no new lookups.
- Albums already written stay as they are.
- Put back returns each album the way it was written: a copy is removed, and an album changed in place gets back what it had.

## Watched folder

A library cleaned in place can watch a folder for new music, such as where downloads or rips land: **Watched folder** in its settings. The folder must be inside a mounted folder, outside every library's, and writable. The curator looks there every minute, 5 minutes, 15 minutes or hour (5 at first).

- A new album is checked and identified once its files have stopped changing for 2 minutes, and its folder's listing hasn't changed for 2 minutes either, so a copy still under way is left alone.
- A sure release waits in Identify for Use, or is written when identifying ends, as the library's profile says. For the others, you pick the release in Identify.
- Applied, the album is tagged and moved into the library's folder by its names, players and ID3 version. The emptied folder is removed; the watched folder itself never is. **Put back** moves it back and returns its tags.
- Until then it stays in the watched folder. So does an album whose folder already exists in the library: it is never merged.
- The watched folder shows in the library picker as **Incoming for** the library, with its own Home, Identify and Library; the library's Home lists its new albums among the to-dos.
- Turning it off leaves the albums there as they are and drops what waits for them. It is refused while an album moved in can still be put back.

## Folder and file names

The names follow a pattern of fields. The default is:

```
%albumartist%/%year% - %album%/%track% %title%
```

For example, `AAGSF/2009 - Galaxy Sleep/01 Star.mp3`.

**The rules:**
- Folders may use album fields only: `%albumartist%`, `%album%`, `%year%`, `%original_year%`, `%albumtype%`, `%label%`, `%country%`. That way an album is never split across folders.
- The file name may also use `%artist%`, `%title%`, `%track%`, `%tracktotal%`, `%disc%` and `%disctotal%`, and needs `%track%` or `%title%`, so two tracks never get the same name.
- In a folder's name, `%albumartist%` is the first credited artist of an album credited to several: "X presents Y" is filed under `X/`. The tags, and `%albumartist%` in a file's name, keep the whole credit. Albums credited to Various Artists stay under `Various Artists/`.
- Each disc of an album is numbered from 1. On an album of several discs, a name without `%disc%` starts with the disc: `2-01 Title`.
- Track and disc numbers are written with two digits.

**Changing the pattern:** albums with changes waiting to be written take the new names, with no new lookups. Albums already written keep theirs.

## The players that read it

Tags are written so that every ticked player reads them: Gexis Player, Lyrion, Jellyfin and Plex. Gexis Player reads its library through Lyrion.

**Tracks with several artists:** the players read them in different ways.
- Where the ticked players disagree, the library favours one of them. Its sheet says what each other player then shows.
- By default, the first ticked of Gexis Player and Lyrion, then Jellyfin, then Plex, is favoured.

**ID3 version for MP3:**
- ID3v2.4 is the default, and keeps several artists apart.
- ID3v2.3 is for players that read only that version. In it, several artists can't be kept apart, except in Lyrion and Gexis Player.

**Changing the players or the ID3 version:** albums with changes waiting to be written follow at once. Albums already written keep their tags.

## Several libraries

**Release types**, in each profile under Artist pages, sets the release types an artist's page lists from MusicBrainz: albums, EPs, singles, broadcasts or other, and those that are also live, compilations, soundtracks, remixes, DJ-mixes, mixtapes, demos, spoken word or field recordings. A release shows when its type and everything else it is are ticked, so a live album needs Albums and Live. **Unofficial releases too** adds those that came out only as bootlegs, promotions or pseudo-releases. Albums, EPs, Live and Compilations are ticked at first.

**New library** is on the Library page, and in the list of libraries. It asks in three steps:
1. a profile;
2. where the music is, and what happens to the files there: cleaned in place, or a clean copy built in another folder you pick;
3. a name.

Its last step offers:
- **Load and identify:** adds the library, reads every file, then looks up on MusicBrainz each folder whose files don't name a release yet. It carries on with the browser closed. A release is written only when you use it, unless the profile writes sure releases when identifying ends.
- **Load only:** adds the library and reads every file. Nothing is looked up or changed. Albums whose files already name their MusicBrainz release show in Library; the rest wait in Identify.
- **Close:** closes the window. No library is added.

**While it loads,** the window is closed and Library shows how far it is: first the folders found so far, then how many are read and about how long is left. Library and Identify fill as the files are read. You can use the curator meanwhile, or close the page: loading carries on.

**If the library's folder can't be read,** as when its share isn't mounted, the check fails and says so. What the curator knows of the library stays as it was.

**Removing a library:** **Settings → Libraries → Remove … from the curator** makes the curator forget it: what was read and found for it, its health report, its jobs, its watched folder and its undo records. No music file is touched, and its folder can be added again. What only reads or looks things up stops by itself; while albums are being written, wait until that job has finished. Its profile stays.

**The library shown:** Home, Identify, Library and Jobs show one library.
- On a computer it is named at the top of the side menu.
- On a phone it is named in the top bar, beside the page.
- Tapping it lists every library, with **New library** and **Library settings**.
- Picking one reads or writes nothing.

**While a job of a library runs** (a match, an apply or a put back), changes to its profile wait until the job has finished.
