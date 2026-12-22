# 0079 Identify and Library apart: a release used is written at once, Library acts on identified albums

- **Date:** 2026-12-22
- **Decided by:** George, on 22 December 2026, in Claude Code, from the canvas pages "Identify and Library · three takes" and "Identify and Library · A and C" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- **After rc.18, George asked to keep identifying apart from the library:**
  - Library shows only the albums identified as a release.
  - A new page holds every folder and file of the library's folder. Each folder is identified there, one at a time or several at once.
  - A release the user picks goes straight to Jobs, without the preview.
  - The recipes go. Check and Identify stay on the new page; the other actions move to Library, for one album or several.
- **Three takes** were drawn on the design canvas with the same made-up library: A, one list of every folder by its state; B, the folder tree beside the folder opened; C, lanes from new to identified. Claude recommended A's Identify with C's Library.
- **On A and C, George asked:**
  - that Library keep today's page: genres, years and folders, the whole filter, the sort, covers or list, and an album opening on its tracks with Edit and the other actions;
  - where a new library is added, since the drawing had left it out;
  - about the actions at the top acting on the whole library while selected albums needed another place: a user could select albums and then start an action on every album.
- **Claude's questions, and George's answers:**
  - Does a sure release still take a click on Use? Yes: the page must show the folder and what it is identified as.
  - Do Library's actions still wait in the preview? For several albums, yes; for one album, where the user sees the result and applies it, no.
  - Are disc folders and albums in two folders joined at Rename? Yes.
  - Where do albums with no release go? They can be edited by hand, every field, and go to Library when the user says so.
  - The page's name: Identify.

## Decision

1. **Identify** lists every folder of the library's folder, one row each: the folder, what it is identified as, and its state (not identified, sure, pick a release, no match, edited). A row opens on the releases it could be, with the chosen one's tracks beside the folder's files. Check and Identify are on this page.
2. **Use** writes the release's tags to the folder's files at once, as a job, without the preview. Jobs can undo it. A sure release still takes a click on Use; several can be used together. The album then moves to Library.
3. **A folder with no match** can be edited by hand, every field. It stays in Identify, marked Edited, until the user adds it to Library.
4. **Library** shows identified albums only, as today's page: Albums, Artists, Genres, Years and Folders; the filter with saved filters; the sort; covers or list; Select; an album opening beside the list with its release, folder, sound and tracks; Edit. New library stays in Library and in the library menu.
5. **Library's actions** are Rename, Covers, Clean up, Sound, Lyrics and Artist pictures. For several albums, what they find waits in the preview until applied. For one album opened, what an action finds is shown, and written when the user says so, without the preview.
6. **Rename** joins disc folders, albums spread over two folders and tracks sitting in another album's folder.
7. **The Actions page and its recipes go, and so does Review**: releases are picked in Identify. Waiting for you stays.
8. **Roadmap outcome M2** is reworded: every change is shown before it is written, in place for one album and in the preview for several.

## Claude's calls

- **One place acts on several albums**: a panel above the albums, "What the 12 albums could use". It acts on the albums shown, after search and filter, or, while albums are selected, on the selected ones, and its heading says which. The filter's Actions for these… and the selection's Actions… go, so no other buttons act on several albums.
- Each action of the panel acts only on the albums that need it. Doing again what an album has is done from the opened album.
- The filter's Matched condition goes: every album in Library is identified.
- Library's Folders view groups the albums by their folder in the library's folder; the view of each folder's match is Identify.
- Edit in Library writes at once, as the other actions for one album do.
- Identify again sends an album back to Identify; nothing is written until a release is used there.
- Home's main button opens Identify.

## Consequences

- [0021](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0021-sure-matches-wait-in-preview) no longer holds: nothing a match finds waits in the preview. The preview holds what Library's actions find for several albums.
- [0071](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0071-actions-as-recipes)'s Actions page and recipes go; Waiting for you stays.
- [0073](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0073-library-folders-and-matches)'s rows move to Identify.
- The joins of [0076](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0076-disc-folders-joined) and [0078](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0078-tracks-go-to-their-album), and the split of [0077](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0077-two-albums-in-one-folder-split), happen at Rename: Use writes tags only.
