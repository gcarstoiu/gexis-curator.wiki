# 0111 One artist, whatever its albums write

- **Date:** 2026-12-26
- **Decided by:** Claude, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for George's review. He found artists shown twice, with one MusicBrainz link.
- **Status:** Accepted.

## Context

- The service knew an artist by its MusicBrainz identity, the screens by the name in the tags. Two spellings, such as a straight and a curly apostrophe, made two artists of one.
- Players go by the name too: Lyrion, Jellyfin and Plex would show two.

## Decision

- **Library shows one artist,** with all its albums, and says that they are written in several ways.
- **Use one name,** on the artist's page and in the health report, writes one spelling into the albums that have another. Undo puts them back.
- **The health report** has a check for it: Artists written in several ways.

## Claude's calls

- The name offered first is the one most of its albums have, and with as many, the one MusicBrainz writes.
- Nothing is written by itself: which spelling is right is a matter of taste.
