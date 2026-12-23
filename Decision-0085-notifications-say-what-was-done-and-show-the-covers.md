# 0085 Notifications say what was done, and show the albums' covers

- **Date:** 2026-12-23
- **Decided by:** George, on 23 December 2026, in Claude Code, from the canvas page "rc.21 findings" (paraphrased, not his exact words). The details under "Claude's calls" are Claude's, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted

## Context

- After rc.21 George asked for notifications that say more, with pictures where possible. They said only "Changes written" and how many albums.
- Three options were drawn: A, one message for each job with one cover; B, one message for each job with a strip of covers; C, one message once nothing more runs. Claude recommended C.

## Decision

**Option B.** One message for each finished job. The title says what was done and in which library; the text names up to three albums and says what waits for the user; one picture shows up to six of the albums' covers, with how many more there are.

## Claude's calls

- **What failed** is in the title and the text, never left out because the rest went well.
- **Which jobs send a message** is as before: a check, identifying, writing and an Undo, each with its own setting. A check that follows a write still sends its own.
- **The picture** is made from covers the curator already has; no service is asked for one. If it can't be made, or the service refuses it, the words go alone.
- **An album without a cover** counts in the picture's "+N".
- **Plugin contract:** a message has a new field, `picture`, added within version 1. A notifier that doesn't know it works as before.
- **Pillow** (13.0.0) is added to draw the picture, in a worker of its own, as covers are files from anywhere. It only ever opens JPEG, PNG, WebP and GIF, and refuses very large pictures. An open advisory for that version (GHSA-rr9w-vmjp-9cg9) is in a part of Pillow the curator doesn't use.

## Consequences

- **The services the user set see the names of the library and of up to three albums for each kind of thing said, and the covers.** Before, they saw the library's name and counts. The notifier's settings and the guide say so.
- Apprise 2.4.0 sends pictures to ntfy, Telegram, Discord, Pushover, email and Matrix, among others; Gotify and Home Assistant get the words.
- The covers need version 0.2.0 of the notifications plugin; the new words come with the curator alone.
