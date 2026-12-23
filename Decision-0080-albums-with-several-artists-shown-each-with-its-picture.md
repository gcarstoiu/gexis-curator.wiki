# 0080 An album with several artists shows each, with its own picture

- **Date:** 2026-12-22
- **Decided by:** George, on 22 December 2026, in Claude Code, from his findings on rc.19 (paraphrased, not his exact words).
- **Status:** Accepted. It is drawn on the design canvas before it is built.

## Context

- An album credited to several artists is filed under the first of them ([0062](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0062-collaborations-filed-under-the-first-credited-artist)).
- Library shows its credit as one name, and the artist look-up writes a picture and a biography into one artist's own folder.
- George asked for such albums to be shown the way Discogs shows them: each artist named, each with a picture.
- Claude asked where the second artist's picture should go when that artist has no folder of their own. George answered that the user decides, case by case. Asked whether he meant per album or per artist, he chose both.

## Decision

1. **Each artist is shown.** An album credited to several artists shows each of them, as Discogs does, and each has their own picture, biography and artist page. In Artists, the album is listed under each of them.
2. **Per album, the user picks the default artist.** That artist's picture and biography are the album's default: shown with the album, and written into its folder. Until the user picks, it is the first artist's.
3. **Per artist, the user picks the default picture and biography.** The user chooses from those found, rather than the curator taking the first source's.

4. **In the album's folder:** the picture of the artist shown with the album is written as `artist.jpg` and their biography as `artist.nfo`. No `folder.jpg` goes there, because many players read it as the album's cover (George, 22 December 2026).

## Drawn

The canvas page "Albums with two artists" shows these screens:
- the opened album, with both artists as chips and "Shown with this album";
- the Artists view, with the album under each artist;
- an artist's page, with its picture and biography and their chooser.

## Consequences

- The index keeps the album artists each file credits (read version 4, #135), which the screens need to show each artist.
- The artist look-up asks for each credited artist by their own MusicBrainz artist ID.
- Pictures and biographies found are kept for each artist, with the user's choice of default.

## Claude's calls while building it (#138, #139)

For George's review at the phase's end:

- **Only albums credited to several artists** get `artist.jpg` and `artist.nfo` in their own folder; an album of one artist keeps today's files in the artist's folder.
- **The choice is kept by release**, so it holds when Rename moves the album, and two copies of one release share it.
- **Written when the artist's pictures are written** (Write in Artist pictures) and when another artist is picked; never the background, which stays in the artist's own folder.
- **An artist with no folder of their own**, credited on an album, is looked up too; with no album shown with them, what is found is kept, with nothing waiting to be written.
- **Change on an artist's page** asks the services afresh for pictures, as Find a picture… does; the picture shown now is in the sheet's head rather than ticked among them. Every source's biography is kept by the look-up, for the choice.
- The drawing's "Jobs can undo it" became **Put back, on the artist's page**, which removes what was written into the album's folder too.
- **Only albums in Library are written into** (23 December 2026, #140): an album waiting in Identify, identified again for instance, gets nothing new, and an artist's page doesn't count it, as Library acts only on its own albums ([0079](Decision-0079-identify-and-library-apart)). The artist picked for it is kept and applies once it is back in Library; Put back still removes what was written into it before.

