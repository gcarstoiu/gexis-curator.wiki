# 0063 Find a cover or an artist's picture from every service

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026: he asked for a look-up on demand for an album's cover and an artist's picture, offering what every available service has to choose from, and for three mock-ups. He picked option A of those drawn on the canvas page "Find covers and pictures" (version 161). The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted
- **Amended by:** [0064](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0064-chosen-pictures-written-at-once) (a choice is written at once)

## Decision

**Find a cover…** for an album, and **Find a picture…** for an artist (with its background), ask every service at once and show what they offer in one grid, largest first, each with its size, its service and what it is (front, back, booklet; the release itself or another of the album's). Chips narrow the grid to one service; a service still answering says so. The one chosen waits in the preview, as every other change; nothing is written until the preview is applied. **Upload one** stays beside it.

Claude's calls:
- The services are those the curator already asks, each in its own way: for covers the Cover Art Archive (this release, then its release group), fanart.tv and TheAudioDB where their keys are set, Discogs where its plugin is on, and the album's own files and folder; for artists fanart.tv and TheAudioDB (pictures and backgrounds) and Wikimedia Commons (pictures, with their licence and author kept with the picture). No new service is added.
- A service without its key, or that refuses, says so in the grid instead of being left out silently.
- A picture smaller than 500 pixels, or a cover not square, is marked as such.
- Find a cover… opens from the album's panel in the Library and from Edit's cover; Find a picture… from the artist's page.

## Intent

The best picture is the person's choice when the automatic one isn't right, without leaving the curator to look for it.
