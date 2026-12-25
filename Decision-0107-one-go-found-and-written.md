# 0107 One go: an action finds and writes, several at the same time

- **Date:** 2026-12-25
- **Decided by:** George, on 25 December 2026, in Claude Code (paraphrased, not his exact words): what he starts is his go-ahead, so covers, artist pictures and lyrics are written as they are found, and so are Clean up, Sound and Rename; and actions that don't touch the same album have no reason to wait for each other. The details are Claude's calls, under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review.
- **Status:** Accepted. Replaces the second go-ahead of [0081](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0081-check-and-write-where-it-started) for Library's actions, the waiting of an album another action found something for ([0086](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0086-jobs-say-what-they-do-and-leave-nothing-out-in-silence)), and the preview of [0044](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0044-artist-pictures-and-biographies).

## Context

- An action's sheet asked twice: before it started, and before it wrote. What it had found kept its albums from every other action until it was written.
- A library wrote one job at a time. With release candidate 29, jobs queued behind a Clean up that took hours.

## Decision

- **Start is the go-ahead.** The sheet says what the action does, what it asks and how long it takes. Each album is then written as soon as something is found for it.
- **All six run at the same time.** An album one action is on is taken by the next as soon as it is free.
- **Undo** takes back one action, for all its albums or one, also when others wrote to them since. Those stay.
- **Identify's Use is as it was:** which release an album is stays the user's to say.

## Claude's calls

- **Files are written by one action at a time in a library.** Looking up and analysing go on beside it. Two writers would take turns at the disk anyway.
- **One album's own action, from its page, goes first,** and is written at once without a list to confirm. Clean up still lists the old tags with ticks before it starts.
- **Artists:** the look-up writes the artist's files, and those of the albums shown with it, before the next one. An artist without a folder of its own has them kept in the curator, and isn't asked about again.
- **An Undo under later changes** is worked out on a copy of the file: the later changes are taken off by their records, then this one, and the later ones are put on again. A file somebody else changed since is left as it is. An Undo of Use still asks to undo what came after it first, as those changes were made for that release.
- **Edit together** writes at once too.
- **What a run came to** is on its sheet and on Library until it is looked at: how many were written, how many had nothing to add, how many couldn't be written and why, with **Try again**. The same reason for many albums is one line.
- **At the first start after an update,** what an older version had found and left waiting is written, as each was asked for; lyrics that waited for an album to be free are looked up.
- **Albums by Various Artists** are not counted as lacking an artist's picture. MusicBrainz has none for it.
- **An album in disc folders is one album** in the health report too, for a track's title in Search, and in Clean up. The report counted it once for each disc, and called the other discs missing.

## Evidence

- Six actions at once over a made-up library, whole folders and a clean copy, undone in different orders: every file as it was, byte for byte. Each pair of actions once, in both orders (`tests/integration/test_every_action.py`).
- The service stopped at a random moment with all six running, 84 times: each time everything was written once after the start, and could be put back. This test found three faults first: a transaction left open by an error, after which nothing more could be kept; an artist's files taken for the user's own when the stop came just after they were written; and files looked for in the folder an artist no longer has.
- Five actions at once on 3,000 made-up albums (38,000 files), on R2D2, with the service stopped twice on the way: the slowest answer to any page took 1.8 seconds, half of the album lists 0.36 seconds or less.
- Release candidate 29's own code left finds of four actions waiting over a small library; the new version wrote them at its first start, and all of it was undone byte for byte.

## Consequences

- Nothing is shown before it is written, but for the old tags. Undo stands in for the check.
- The service has more to write in a short time. It keeps the undo records until they are cleared, as before.
