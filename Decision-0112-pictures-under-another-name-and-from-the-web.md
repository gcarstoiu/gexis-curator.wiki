# 0112 Pictures under another name, and from the web

- **Date:** 2026-12-26
- **Decided by:** George asked to change the name an artist's picture is looked for by, and for a plain picture search for the hard cases. How is Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Adds to [0044](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0044-artist-pictures-and-biographies).

## Decision

- **Look for,** in Find a picture: the names a compound one is made of are a tap away, and any other can be typed. MusicBrainz says which artists have that name; one is picked, or the name alone is looked for. What is chosen belongs to the artist the page is of.
- **The web,** as one more source, for artists and covers. It is off until the user sets how:
  - their own SearXNG server, which is free and runs beside the curator;
  - or Brave's search, with their key.
- **A picture's address** can be pasted.

## Why these two searches

Checked on 26 December 2026:

- Google's Custom Search JSON API is closed to new customers and ends on 1 January 2027.
- Brave's Search API costs $5 (US) for 1,000 searches, gives $5 of credit each month, and wants a payment card.
- SearXNG gives its results as JSON once its settings allow it (`search.formats`).
- Deezer's terms forbid keeping copies of what its API gives.

## Claude's calls

- Only the name looked for is sent, and only while the user looks. No look-up of many artists asks the web.
- Whatever is fetched comes from a public address. An address on the server's own network is refused, also when a name or a redirect leads there: a pasted address would otherwise reach what only the server can.
- A picture is written as JPEG, whatever it was.
- The web's pictures say which site they are from. Whether one may be used is the user's to know: a search doesn't say.
- TheAudioDB is asked by the exact name where it doesn't know the MusicBrainz artist.

## Evidence

- Tried on R2D2 with a SearXNG server, Wikimedia Commons and the MusicBrainz mirror.
- **[UNVERIFIED]** Brave's answers, which need a key, and TheAudioDB's search by name, which needs a paid one: built from their documentation.
