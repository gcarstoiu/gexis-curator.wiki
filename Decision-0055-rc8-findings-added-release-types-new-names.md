# 0055 From rc.8: Added in minutes to weeks, release types on artist pages, new names from Look up

- **Date:** 2026-12-17
- **Decided by:** George asked for all three after checking rc.8 on 17 December 2026, and chose the release types ticked at first: Albums, EPs, Live and Compilations. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on), drawn on the canvas page "rc.8 findings" (version 133), which George approved before it was built.
- **Status:** Accepted
- **Amends:** [0053](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0053-library-filters-and-artist-pages), points 1 and 4

## Decision

1. **Added**, a Library filter condition, is "in the last" or "more than … ago" a number of minutes, hours, days or weeks, with quick picks for 5 minutes, 1 hour, 2 hours, 24 hours, 7 days and 30 days. A saved filter keeps the span, not a time of day. While the Library is open, the time it counts from moves on once a minute. Filters saved with the earlier choices (7, 30 or 90 days, or earlier) keep working.
2. **Release types on artist pages** is a setting for every library, in Settings → Libraries → Artist pages and behind **Release types…** on an artist's page. It holds MusicBrainz's primary types (Album, EP, Single, Broadcast, Other) and secondary types (Live, Compilation, Soundtrack, Remix, DJ-mix, Mixtape/Street, Demo, Field recording, and Spokenword, Interview, Audiobook and Audio drama as one choice), from its [Release Group/Type](https://musicbrainz.org/doc/Release_Group/Type) page.
   - A release group shows when its primary type and each of its secondary types are ticked. One without a primary type counts as Other; a secondary type MusicBrainz adds later hides nothing.
   - **Unofficial releases too** asks MusicBrainz with `release-group-status=all` instead of `website-default`, which leaves out release groups of only promotional, bootleg or pseudo-releases ([MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API), Browse).
   - Ticked at first: Albums, EPs, Live and Compilations, without unofficial releases (George). The page says how many are hidden by the choice.
3. **File and folder names** in Look up renames the chosen albums' files by the library's names (Settings → Libraries), from the tags they have, or will have once what waits in the preview is applied. It is an edit that changes no field: it waits in the preview, is written by applying it, and undone like any other.
   - Off until ticked; greyed out while Match again is ticked, which names them already.
   - An album already named that way is left as it waited ("already named"). One whose tags would leave a whole folder or file name empty is left as it is, rather than filed under Unknown; so is one where two tracks would get the same name.
   - The Jobs page lists these runs, with how many wait in the preview, were named already, or were left as they are.

## Intent

George wanted recently added albums by the minute or hour, artist pages without release types he doesn't want, and the chosen albums' files renamed without matching them again.

## Consequences

- Release types are kept in the settings as `artists.release_types`. The discography an artist's page asks for is kept for an hour for each of the two MusicBrainz filters.
- The edit route takes `rename: true` with no field changed.
