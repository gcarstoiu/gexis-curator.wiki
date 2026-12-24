# 0099 A damaged file is left out of identifying, and what else the log of release candidate 27 showed

- **Date:** 2026-12-24
- **Decided by:** Claude, from the diagnostics George sent with release candidate 27 on 24 December 2026 and asked to have checked and fixed. Under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), for his review. It amends [0078](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0078-tracks-go-to-their-album).
- **Status:** Accepted and built ([#173](https://github.com/gcarstoiu/gexis-curator/pull/173)).

## Context

George identified 1,825 folders with release candidate 27. It took 2 hours 40 minutes, 5.3 seconds a folder, against 10.4 before. The log also showed:

- **11 folders failed,** each because of an MP3 that can't be read ("can't sync to MPEG frame"). He tried again three times, with the same end. Identify said that the look-up had failed and that Identify tries again; the plan said that a busy service couldn't finish.
- **The way out wasn't in reach.** Such a file can be moved aside or left as it is from the health report. A folder that music is copied or moved from has no health report.
- **"Identify again 2 folders"** followed every job. A file that fits a track two albums miss was given to both, one after the other, and one that fitted no track after all was tried again each time.
- **A track shown as an album's own was left out** when a release was picked for the album. Of the 18 albums that tracks were gathered for, 15 waited for a pick.
- **Two track names were in the log,** which promises to hold none: an apostrophe in a name ended the path early.

## Decision

1. **A file that can't be read is left out,** and the rest of its folder is identified. The file isn't touched and stays where it is. Identify says how many files of a folder can't be read, and names them in the opened row. A folder where none can be read says so, and offers nothing.
2. **A disk that gives nothing is something else:** where a file can't even be opened, as when a share is away, the folder fails as before and is tried again.
3. **Edit offers to leave such a file as it is.** Editing still asks first, as [0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now) has it.
4. **A track in another album's folder goes to one album,** isn't tried again where it fitted no track of the same release, and comes along when that release is picked.
5. **A path in the log ends at the quote that closes it, else after its file's ending, else with the line.** The days kept from before go into the diagnostics without what was left of a name.

## Consequences

- An album with a damaged file has a track with no file, so it is most likely not sure enough and waits for a release to be picked.
- The curator can't repair the file. A new copy put in its place is found by the next check, and the folder is identified again.
- What a damaged file held stays unknown: it isn't recognised by its name.
