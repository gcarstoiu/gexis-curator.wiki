# 0070 Library profiles; a new library from the Library page; the switcher in the top bar

- **Date:** 2026-12-19
- **Decided by:** George, on 19 December 2026, from the canvas page "Library profiles". The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), listed below for his review.
- **Status:** Accepted; what a profile does with the files is the library's again since [0090](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0090-folders-are-the-librarys-alone)

## Context

- **Profiles:** George asked for profiles that set the specifics of a library. Users make profiles, and each library they add uses one.
- **New libraries:** he asked for libraries to be made in the Library view, from a profile.
- **The switcher:** he asked to move the library switcher, above all on a phone. There it was the card at the bottom of the menu: three taps away, and out of sight outside the menu.
- **Settings today:** a library sets what it does with the files, its players, tracks with several artists, its ID3 version and its folder and file names ([0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library), [0022](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0022-players-that-read-a-library), [0037](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0037-libraries-changed-through-sheets)). Matching's settings, the sources' order, lyrics, the sound analysis's level and the artist pages' release types were the same for every library.

## Decision

1. **Profiles are kept in Settings, on a Profiles tab.** George chose this over a "Libraries and profiles" page in the Library view.
   - Each profile lists the libraries that use it. Several libraries can share one.
   - A profile opens on its settings, grouped as drawn: files, players and tags, names, matching, look-ups, sound, artist pages.
2. **What a profile holds:** the settings that exist today. George chose this over also building three new ones, and over a profile of the per-library settings only.
   - **Set per library until now:** what it does with the files (in place or a clean copy), the players that read it, tracks with several artists, the ID3 version for MP3, folder and file names.
   - **The same for every library until now:** sure enough below distance, what sure matches do, the sources in order, lyrics, how sure the sound analysis must be to write, and the release types on artist pages.
   - **Left for later** (to-do list): the album cover (embedded, cover.jpg or both), whether credits, works and movements are filled, and which old tags Look up starts with ticked.
3. **A new library is made from the Library page,** with a sheet in three steps (option A): a profile, the folder, the name. George chose this over a page of its own (B) and a list of the mounted folders (C).
4. **The switcher is in the top bar on a phone** (option A). The top bar names the library and the page, and one tap opens the list. On a computer, the library sits at the top of the sidebar, above the sections. George chose this over a row of libraries (B) and a chip under each page's title (C).

Claude's calls:

- **Settings → Libraries stays,** for what is each library's own: its profile, where its tidied files end up (its folder and where copies go), and its watched folder. Everything else moves to its profile.
- **Existing libraries each get a profile of their own,** named after them. It holds the library's settings and the shared ones as they were, so nothing changes in how files are written. First start makes the first library's profile the same way.
- **The folders stay with the library.** A profile that builds a clean copy asks, for each library that uses it, where that library's copies go. A copy that lands in another library's folder is still written as that library says ([0023](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0023-copies-follow-the-library-they-land-in)), now through that library's profile.
- **Changing a profile, or a library's profile, works as changing a library's settings did** ([0037](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0037-libraries-changed-through-sheets)). Albums waiting in the preview of every library concerned are worked out again with no new look-ups, and albums already written stay as they are. The change waits while a match, pick, apply or put back of one of those libraries runs.
- **Managing profiles:**
  - A new profile starts as a copy of one, named by the user.
  - A profile can be renamed.
  - A profile can be removed only while no library uses it.
- **A watched folder follows** the profile of the library it is watched for.
- **Add a library leaves Home and Settings.** It is on the Library page and in the switcher's list, beside Library settings, which opens Settings → Libraries.
- **What stays the same for the whole curator:**
  - Settings → Matching keeps the gap between MusicBrainz requests.
  - Settings → Sound keeps when the analysis runs, on how many cores, its priority and the models.
  - Services and keys keeps the keys and the MusicBrainz server.

## Consequences

- The canvas page "Library profiles" holds the approved drawings and Claude's calls, drawn before they are built.
- The database gains a profiles table. Each library names its profile.
- Settings → Matching and Settings → Sound get shorter. Their notes say the rest is set per profile.
