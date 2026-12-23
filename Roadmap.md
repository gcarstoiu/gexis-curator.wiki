# Roadmap

The service is one Docker install with one web interface. It cleans, tags and organises a large music library with minimal supervision, so that any player shows complete, consistent information: Gexis Player, Lyrion, Navidrome, Jellyfin, Plex or Kodi.

How the work towards the first release is split into phases, and how each phase lands. Roles and what needs George's go-ahead: [Working rules](https://github.com/gcarstoiu/gexis-curator/blob/main/CLAUDE.md) and [0009](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0009-roles-and-working-agreement). Scope: [Outcomes](#outcomes). The approach follows [Gexis Player's](https://github.com/gcarstoiu/gexis-player/blob/main/docs/DEVELOPMENT.md), adapted.

**Status:** accepted on 13 December 2026 ([#2](https://github.com/gcarstoiu/gexis-curator/pull/2)). Phase 0 started the same day, on George's go-ahead.

*Last updated: 17 December 2026.*

## Now

| Phase | ID | What it covers | Where it stands |
| --- | --- | --- | --- |
| [18 — First release](#phase-18--first-release) | `ph-first-release` | M1 One install, one interface; M16 Licences cleared for public release | Started on 16 December 2026, beside Phase 11. Criteria 1 (licences) and 2 (the user guide) met on 16 December 2026. Release candidate 6 tagged on 17 December 2026, with Phases 13 to 17; George is checking it on Unraid. The release waits for his end-to-end check and his go-ahead. |

## Next

Nothing planned between the first release and the phases below.

## Later

| Phase | ID | What it covers | Where it stands |
| --- | --- | --- | --- |
| [19 — Consistent genres](#phase-19--consistent-genres) | `ph-genres` | S6 Consistent genres | First after the first release ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)). |
| [21 — Offline Discogs](#phase-21--offline-discogs) | `ph-offline-discogs` | C7 Offline Discogs | After Phase 19 ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)). |

**Not numbered yet.** Not numbered until George orders them: the [candidates](#not-numbered-yet) among the Should outcomes, and sound-based mixes, parked.

| Phase | ID | What it covers | Where it stands |
| --- | --- | --- | --- |
| [Sound-based mixes (parked)](#parked-sound-based-mixes) | `ph-sound-mixes` | C2 Sound-based mixes | Parked on 17 December 2026 ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)); numbered 17 until then. |

## Done

| Phase | ID | What it covers | Where it stands |
| --- | --- | --- | --- |
| [0 — Evidence before code](#phase-0--evidence-before-code) | `ph-evidence` | M4, M5, M12; decisions [0007](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0007-auto-apply-threshold) and [0011](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0011-test-data-freely-licensed-only) | Complete on 14 December 2026. |
| [1 — Architecture](#phase-1--architecture) | `ph-architecture` | M2, M3, M12, M14; the plugin contract's first draft | Complete on 14 December 2026 (pull request #8). |
| [2 — Interface design](#phase-2--interface-design) | `ph-design` | the screens of M1, M2, M6, M10, M11, M12, M14 and M18, and the Plugins settings | Complete on 15 December 2026; George approved the whole-app design ([0024](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0024-whole-app-design-approved)). |
| [3 — Foundations](#phase-3--foundations) | `ph-foundations` | M1, M12, M14, M16 | Complete on 15 December 2026 (pull requests #10 to #15). |
| [4 — Library health report](#phase-4--library-health-report) | `ph-health-report` | M10; groundwork for M13 | Complete on 15 December 2026 (pull requests #16 to #18). |
| [5 — Matching and the review queue](#phase-5--matching-and-the-review-queue) | `ph-matching` | M4, M5, M6 and the preview half of M2 | Merged on 15 December 2026 (pull request #19); complete on 16 December 2026 with its accuracy run ([Finding 008](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-008-sample-on-a-mirror)). |
| [6 — Apply and undo](#phase-6--apply-and-undo) | `ph-apply-undo` | M2 (apply), M3, M7, M8, M9; decisions [0003](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0003-all-common-formats), [0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library) and [0006](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0006-artwork-embedded-and-folder) | Complete on 15 December 2026 (pull request #20). |
| [7 — Player profiles](#phase-7--player-profiles) | `ph-player-profiles` | M9, M15; decision [0002](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0002-first-release-players) | Merged on 15 December 2026 (pull request #22); George's own look at the players, which the criteria ask for, is offered in its report. |
| [8 — Library scale](#phase-8--library-scale) | `ph-scale` | M11, M12, M13 | Merged on 15 December 2026 (pull request #23); complete on 16 December 2026. |
| [9 — Plugins from the web interface](#phase-9--plugins-from-the-web-interface) | `ph-plugin-catalogue` | M18 | Complete on 16 December 2026 (pull request #24). |
| [10 — Plugin contract proven and frozen](#phase-10--plugin-contract-proven-and-frozen) | `ph-plugin-contract` | M17 | Complete on 16 December 2026 (pull request #25); version 1 of the contract is frozen. |
| [11 — A local MusicBrainz mirror](#phase-11--a-local-musicbrainz-mirror) | `ph-mirror` | S10 ([0032](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0032-local-musicbrainz-mirror-now)) | Complete on 16 December 2026. |
| [12 — Albums and editing in the browser](#phase-12--albums-and-editing-in-the-browser) | `ph-edit-in-browser` | S3 ([0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now)) | Complete on 16 December 2026 (pull requests #39 to #44). |
| [13 — Home with the health report](#phase-13--home-with-the-health-report) | `ph-home-health` | M5, M11 on Home ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Built on 16 December 2026 (pull request #55); complete once George has seen it in release candidate 6. |
| [14 — Every tag shown and editable](#phase-14--every-tag-shown-and-editable) | `ph-every-tag` | S3, widened ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Built on 16 December 2026 (pull request #56). |
| [15 — Artist pictures and biographies](#phase-15--artist-pictures-and-biographies) | `ph-artist-info` | S7 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Complete on 16 December 2026, for George's review (pull requests #58 and #60 to #64). |
| [16 — Tempo, key, moods and styles](#phase-16--tempo-key-moods-and-styles) | `ph-sound-analysis` | C10, C1 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Complete on 17 December 2026 (pull requests #68 to #71). |
| [17 — Lyrics](#phase-17--lyrics) | `ph-lyrics` | C3 | Complete on 17 December 2026 (pull request #76; [Finding 013](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-013-lyrics-on-players)): off until turned on, synced lyrics in the tag and a .lrc file ([0049](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0049-lyrics-off-until-turned-on)). |

## How phases work

- **Ordered by what cannot be added later.** Undo has to exist before the first write, the plugin contract before features are built on it, and measured accuracy before anything is applied automatically. Screens and wording can change at any time.
- **Each phase has an ID** (`ph-…`) that never changes. Other documents refer to a phase by its ID. Numbers follow the order: a phase that comes later has a higher number. Closed phases keep their numbers, and a number left behind is not reused.
- **A phase is done when every acceptance criterion can be shown** through "How to check" steps George follows, not when the code looks finished. Criteria marked *draft* are settled with George when the phase starts.
- **One phase at a time**, started on George's go-ahead. [Handoff](https://github.com/gcarstoiu/gexis-curator/blob/main/HANDOFF.md) names the phase in progress and what is left.
- **One change per pull request**, each leaving `main` working. George sees a change running before it is released.
- **Findings** record what a measurement or a code reading returned, with its scope and method, apart from conclusions: one wiki page each, `Finding-NNN-title`, numbered, listed in [Findings](https://github.com/gcarstoiu/gexis-curator/wiki/Findings).
- **A settings inventory** lists every setting and its default. Claude proposes a row and adds it only after George confirms, since defaults need his go-ahead. It starts in Phase 1.

## Phases to the first release

### Phase 0 — Evidence before code

**ID:** `ph-evidence` · **Covers:** M4, M5, M12; decisions [0007](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0007-auto-apply-threshold) and [0011](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0011-test-data-freely-licensed-only)

**Complete on 14 December 2026.** Started on 13 December 2026. Criterion 1: [Finding 001](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-001-acoustid-user-keys). Criterion 2: 76 albums proposed in [tests/sample](https://github.com/gcarstoiu/gexis-curator/blob/main/tests/sample/README.md), found as [Finding 002](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-002-test-sample) describes, with MusicBrainz's licence accepted where the source states none ([0016](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0016-sample-licence-from-musicbrainz)) and albums from Russia, China, Iran or North Korea taken out ([0017](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0017-sample-excludes-four-countries)); approved by George on 14 December 2026. Criterion 3: [Finding 003](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-003-expected-answers) and [answers.json](https://github.com/gcarstoiu/gexis-curator/blob/main/tests/sample/answers.json). Criteria 4 and 5: [Finding 004](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-004-beets-on-the-sample).

**Why first.** AcoustID requires a user key for lookups from 1 January 2027, and beets 2.15.0 sends only its own application key on lookups (`beetsplug/chroma.py`, lines 43 and 120–121, re-checked on 13 December 2026). No independent accuracy benchmark was found, and the first-scan times are upper bounds read from code ([research](https://github.com/gcarstoiu/gexis-curator/wiki/Research-2026-12-13-planning-research), sections 1 and 8). How matching is built depends on all three.

**Acceptance (draft)**

1. A finding on AcoustID user keys: whether beets or pyacoustid upstream has or plans user-key lookups, and what the curator does from 1 January 2027 if not.
2. A proposed sample of about 100 freely licensed albums, each in MusicBrainz with AcoustID fingerprints, with licence, source and checksums recorded.
3. A hand-checked answer for each album: the MusicBrainz release it should match.
4. A prototype runs beets 2.15.0 over the sample with every outgoing request logged. A finding reports requests per album for each service, accuracy at distance 0.04 and at other thresholds, and the time taken.
5. The prototype shows whether beets' matching functions (`tag_album` and `tag_item` in `beets/autotag/match.py`) return candidates without writing files. The preview (M2) depends on this: `beet import --pretend` only lists the files it would import (`beets/importer/session.py`, line 200).

The audio stays out of Git; the list, the answers and a download script go in. The prototype is for measuring, not the start of the product.

**Needs George:** the sample list; the project AcoustID application key, asked once criterion 1 is done.

### Phase 1 — Architecture

**ID:** `ph-architecture` · **Covers:** M2, M3, M12, M14; the plugin contract's first draft

**Complete on 14 December 2026,** started the same day on George's go-ahead. Criterion 1: [Architecture](https://github.com/gcarstoiu/gexis-curator/wiki/Architecture), with George's [0018](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0018-write-a-copy-then-swap) and [0019](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0019-password-at-first-start). Criterion 2: [Plugin contract](https://github.com/gcarstoiu/gexis-curator/wiki/Plugin-contract). Criterion 3: [Third-party](https://github.com/gcarstoiu/gexis-curator/wiki/Third-party). Criterion 4: [Settings](https://github.com/gcarstoiu/gexis-curator/wiki/Settings). All four were merged in pull request [#8](https://github.com/gcarstoiu/gexis-curator/pull/8).

**Acceptance (draft)**

1. Technical decisions logged and explained in chat: the service layer around beets; how beets runs, given one global configuration per process and settings that differ per library; a job queue with one rate limiter per outside service, shared by every library and job, since MusicBrainz counts requests per IP address; storage for proposals, settings and the undo record; the web stack; one Docker image.
2. `docs/PLUGIN-CONTRACT.md` at version 0: the extension points, the manifest, settings and switch, and the two forms.
3. Every chosen dependency's licence checked against GPL-3.0 (M16 started).
4. The settings inventory started, each proposed default marked for George.

**Needs George:** the defaults in the inventory; anything that changes how users' files are written.

### Phase 2 — Interface design

**ID:** `ph-design` · **Covers:** the screens of M1, M2, M6, M10, M11, M12, M14 and M18, and the Plugins settings

**Complete on 15 December 2026,** started on 14 December 2026 on George's go-ahead. Criterion 1: the screens on the Claude Design canvas. Criterion 2: George approved the whole-app design, with review layout A ([0024](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0024-whole-app-design-approved)); the files are in [design](https://github.com/gcarstoiu/gexis-curator/blob/main/design/README.md). Criterion 3 was met in Phase 3: every screen is built, and each part not yet wired is marked with the phase that wires it.

**Acceptance (draft)**

1. Design options in Claude Design for each first-release screen: health report, review queue, preview, job progress and report, settings with keys and plugins, and the plugin catalogue for finding, installing, updating and removing plugins.
2. George picks and approves. The approved export is committed under `design/` for reference.
3. The whole approved design is built, wired phase by phase, with parts not yet wired marked in the code, as in Gexis Player.

**Needs George:** every choice in this phase.

### Phase 3 — Foundations

**ID:** `ph-foundations` · **Covers:** M1, M12, M14, M16

**Complete on 15 December 2026,** started the same day on George's go-ahead. Criteria 1, 2 and 7, and the whole approved design built with the parts not yet wired marked (Phase 2, criterion 3): #10. Criterion 4: #11, merged into #10. Criterion 3: #12. Criterion 5: #13. Criterion 6: #14. Changing the password, the last screen part marked for this phase: #15. From #13 on, Claude merged ([0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on)).

**Acceptance (draft)**

1. CI on GitHub Actions runs test tiers 0 to 2 on every pull request.
2. A Docker image is built on GitHub, for releases and for previews of a branch, and starts with the approved interface's shell.
3. API keys are entered once in settings, stored outside Git and never logged. Every outgoing request names the app in its User-Agent.
4. The web page asks for a password at first start, and needs it afterwards ([0019](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0019-password-at-first-start)).
5. The job queue holds each service to its published limit, and a job interrupted by a restart carries on.
6. A plugin placed in the plugins folder is found and listed with its switch, and its settings appear.
7. Each source file starts with an SPDX `GPL-3.0-or-later` line, and CI generates the dependency licence list.

**Needs George:** where previews run, so he can check changes: on R2D2, started by Claude ([0025](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0025-previews-run-on-r2d2)).

### Phase 4 — Library health report

**ID:** `ph-health-report` · **Covers:** M10; groundwork for M13

**Why here.** It only reads, so the first result in the interface comes without any risk to files.

**Complete on 15 December 2026,** started the same day; George said to start. Criteria 2 and 3: #16 (libraries, the file index and the scan). Criteria 1 and 4: #17 (the report's checks under the plugin contract) and the screens in the last pull request of the phase. Claude merged them ([0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on)).

**Acceptance (draft)**

1. A scan of a copy of the test library shows completeness, inconsistencies, unmatched, split and incomplete albums, and missing artwork, as designed.
2. A test shows that no file changed: checksums before and after match.
3. A second scan reads only files that are new or changed.
4. Each report section is a check under the plugin contract, and a check from a test plugin appears in the report.

### Phase 5 — Matching and the review queue

**ID:** `ph-matching` · **Covers:** M4, M5, M6 and the preview half of M2

Nothing is written to files in this phase.

**Merged on 15 December 2026** (pull request #19). **Complete on 16 December 2026:** criterion 5 from the sample matched against George's MusicBrainz mirror ([Finding 008](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-008-sample-on-a-mirror)): all 53 albums chosen without asking were right, as all 54 were in Finding 004, with one album fewer chosen. AcoustID was off for want of a user key.

**Acceptance (draft)**

1. Albums are matched against MusicBrainz on tags, track count and durations. Matches within the threshold (0.04, or the value Phase 0 supports, per 0007) are chosen without asking and wait in the preview ([0021](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0021-sure-matches-wait-in-preview)). The rest go to the review queue.
2. AcoustID lookups use the user's own key.
3. The review queue shows ranked candidates and why; the user picks one, pastes a MusicBrainz link, or skips.
4. The preview shows every proposed tag, artwork and path change per album.
5. Accuracy on the sample, scored as in [Finding 004](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-004-beets-on-the-sample), is at least what the curator's scoring gave when tried on that finding's recorded results.
6. The MusicBrainz and AcoustID sources are plugins under the contract.

### Phase 6 — Apply and undo

**ID:** `ph-apply-undo` · **Covers:** M2 (apply), M3, M7, M8, M9; decisions [0003](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0003-all-common-formats), [0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library) and [0006](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0006-artwork-embedded-and-folder)

**Why together.** No code writes a user's file before recording what it replaces.

**Complete** (15 December 2026, pull request #20), carried on from Phase 5 under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).

**Acceptance (draft)**

1. Applying writes tags in each format's own scheme, with ID3v2.3 or ID3v2.4 by choice for MP3, for every format mediafile 0.18.0 lists. Generated test files cover formats the sample lacks.
2. Artwork is embedded and saved in the album folder by default, with the size and squareness rules.
3. One naming template for folders and files, with the resulting paths previewed. The base folder is never deleted.
4. Undo restores tags and names for any folder, including after a restart. The audio data stays the same throughout, by checksum.
5. Both library modes work: in place, and building a clean copy with the originals untouched. Copies that land in another library's folder are written with that library's settings ([0023](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0023-copies-follow-the-library-they-land-in)).

**Needs George:** the default naming template and tag choices.

### Phase 7 — Player profiles

**ID:** `ph-player-profiles` · **Covers:** M9, M15; decision [0002](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0002-first-release-players)

**Merged on 15 December 2026** (pull request #22), under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on). Criterion 1: the four profiles are built-in plugins. Criteria 2 and 3: Claude checked Lyrion 9.1.1, Jellyfin 12.4.0 and Plex 1.43.6 in Docker ([Finding 006](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-006-players-checked)); the files the curator wrote for six sets of players showed in every player as the profiles predict. George's own look at the players, which the criteria ask for, is offered in the Phase 7 report.

**Acceptance (draft)**

1. Profiles for Gexis Player, Lyrion, Jellyfin and Plex, each a plugin.
2. Sample files written with each profile show correctly in that player, checked by George. Gexis Player takes its library from Lyrion ([research](https://github.com/gcarstoiu/gexis-curator/wiki/Research-2026-12-13-planning-research), section 11), so its check runs through Lyrion.
3. A library that ticks several players ([0022](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0022-players-that-read-a-library)) gets tags every one of them shows correctly. Where they can't agree, as [Finding 005](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-005-what-players-read) found for several artists with Plex, the favoured player's form is written and the settings say what the others show; checked on each ticked player, including what Plex shows for several artists.

**Needs George:** where Jellyfin and Plex run for these checks. If Plex needs an account, that is a new outside service. Which player is favoured by default when ticked players disagree on several artists.

### Phase 8 — Library scale

**ID:** `ph-scale` · **Covers:** M11, M12, M13

**Merged on 15 December 2026** (pull request #23), under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on). Criterion 1: 100,000 generated tracks matched against a stand-in for MusicBrainz, paused, restarted and followed per service ([Finding 007](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-007-library-scale)). Criterion 2: a later match takes only new, failed, skipped and changed albums. Criterion 3: each match job's report counts what that run did. Criterion 4: the estimate for 100,000 tracks follows from Phase 0's measurements on the sample. **Complete on 16 December 2026:** the sample timed again with this phase's counts per service, against George's MusicBrainz mirror since the public one kept refusing ([Finding 008](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-008-sample-on-a-mirror)): 2.9 seconds an album, about 10 hours for 100,000 tracks.

**Acceptance (draft)**

1. A 100,000-track run can be paused and resumed, and shows progress and time left per service. It is tested with generated files and recorded service answers, since the freely licensed sample has about 100 albums.
2. Later runs touch only new or changed files, and skipped albums are retried (beets' `incremental_skip_later`, research section 9).
3. A job report after every run: what changed, what was skipped and why, and what waits for review.
4. A finding gives the time measured on the sample and how the estimate for 100,000 tracks follows from it.

### Phase 9 — Plugins from the web interface

**ID:** `ph-plugin-catalogue` · **Covers:** M18

**Complete on 16 December 2026** (pull request #24). George asked for its three decisions to be taken as Claude's calls under 0029, for his review at the phase's end: [0030](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0030-a-plugin-catalogue) records them and the catalogue's shape. Criterion 1: [gexis-curator-plugins](https://github.com/gcarstoiu/gexis-curator-plugins), its first listing taken through pull requests #1 to #4. Criterion 2: the Plugins page lists, installs, updates and removes, checked in a browser against the real catalogue. Criterion 3: a changed byte and an older serial were each refused, and the page said why.

**Decisions come before anything is built**, as in Gexis Player's catalogue phase ([its ADR-0168](https://github.com/gcarstoiu/gexis-player/blob/main/docs/decisions/0168-a-plugin-catalogue.md)): the catalogue's format and how it is signed; what a plugin needs to be listed, and who reviews it; how the service lists, installs, updates and removes plugins; and whether plugins in container form are installed from the interface or by the user.

**Acceptance (draft)**

1. A catalogue of plugin listings: each listing is added by pull request and reviewed before it is published as part of a signed index.
2. The web interface lists the catalogue's plugins, and installs, updates and removes them, as designed in Phase 2.
3. An index whose signature does not check out is refused, and the interface says why.

**Needs George:** whether the catalogue is shared with Gexis Player's (`gcarstoiu/gexis-plugins`) or separate; who reviews listings; whether plugins from outside the catalogue can still be added by hand.

### Phase 10 — Plugin contract proven and frozen

**ID:** `ph-plugin-contract` · **Covers:** M17

**Complete on 16 December 2026** (code in pull request #25; catalogue listings gexis-curator-plugins #6 and #7, serial 5). Criterion 1: [Plugin contract](https://github.com/gcarstoiu/gexis-curator/wiki/Plugin-contract) at version 1 and `tests/unit/test_contract_doc.py`. Criterion 2: Discogs, installed from the published catalogue, gave real candidates: a pick by a pasted Discogs link (11 tracks, distance 0.149), and a Discogs candidate joining MusicBrainz's for an album MusicBrainz wasn't sure of. Criterion 3: Notifications, installed from it, sent a test message to a local Gotify server. Criterion 4: version 1 is frozen. George chose the plugins that prove it: Discogs (S8) and notifications through Apprise or Gotify inside the curator's container (S13), both in the first release ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)).

**Acceptance**

1. `docs/PLUGIN-CONTRACT.md` at version 1, derived from the built-in plugins, with a test that fails when the document and the code differ.
2. Discogs, from a separate repository and installed from the catalogue, adds a metadata source with no change to the service.
3. The notifier, a plugin of a different kind, from a separate repository and installed from the catalogue, works the same way.
4. Then the contract is frozen; later changes make version 2. The container form is left out of version 1, as nothing proves it ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)).

**Needs George:** a Discogs personal access token for the live check.

### Phase 11 — A local MusicBrainz mirror

**ID:** `ph-mirror` · **Covers:** S10 ([0032](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0032-local-musicbrainz-mirror-now))

**Started on 16 December 2026**, the day George moved S10 into the first release. **Complete the same day:** criterion 1 in Settings → Services and keys (the sheet checks a lookup and a search before saving), criterion 2 by the limiter giving a mirror no gap, and criterion 3 in [Finding 008](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-008-sample-on-a-mirror): the test sample against George's mirror, 2.9 seconds an album, every album chosen without asking right.

**Acceptance (draft)**

1. A setting chooses the public MusicBrainz (the default) or a mirror by its address; the curator checks that the mirror answers lookups and searches before saving it, and says why when it doesn't.
2. Against a mirror, requests go at the pace the mirror allows, not the public limit, and every other rule stays: the User-Agent, refusals slowing the lane, failures failing the album.
3. The test sample matched against George's mirror (musicbrainz-docker, v-2026-12-03.0) gives Phase 5's accuracy run (criterion 5), with each service's requests and time, for Finding 007's estimate.

**Needs George:** his mirror's address on the home network once its search indexes are built.

### Phase 12 — Albums and editing in the browser

**ID:** `ph-edit-in-browser` · **Covers:** S3 ([0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now))

**Started on 16 December 2026**, the day George moved S3 into the first release, from designs drawn on the canvas first (versions 77 to 83).

**Built on 16 December 2026**, in pull requests #39 (the folder explorer), #40 (the Library page, with #41 fixing its tests' types), #42 (Edit) and #43 (putting albums together, and files that can't be read). Each criterion below was shown on generated libraries, in tests with real workers and in a browser at desktop and phone widths. **Complete on 16 December 2026:** George reviewed the calls in 0040 the same day, naming the page Library (#44) and agreeing with the rest.

**Acceptance (draft)**

1. A folder explorer chooses a library's folder, where its copies go and a cover image, only inside the mounted folders. A library is any folder in them, never one inside another library or holding one.
2. A Library page lists every album of the library shown, from the index: by album, artist, genre, year or folder, as covers or a list, sorted, and searched across album and artist names, track titles and file names. An album opens with its state, folder and tracks.
3. Edit changes an album's tags, its tracks' tags and its cover by hand, alone or several albums together. Each change goes to the preview like a match's, is written with an undo record, and stays when the album is matched again.
4. From the health report, an album with no release found opens in Edit, an album split across folders is put together, and a file that can't be read is set aside or no longer flagged; each through the preview.
5. Each part is checked end to end in a browser, on generated libraries, at desktop and phone widths.

### Phase 13 — Home with the health report

**ID:** `ph-home-health` · **Covers:** M5, M11 on Home ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound))

**Started on 16 December 2026**, when George chose option A of three drawn on the canvas (version 98).

**Built on 16 December 2026** in pull request #55, checked in a browser at desktop and phone widths on a generated library. Complete once George has seen it in release candidate 6.

**Acceptance (draft)**

1. Home shows, as drawn in option A:
   - the library's facts;
   - five health meters, each with what changed since the last check and what the preview would bring;
   - what to do, each with its action, and upkeep;
   - the latest changes;
   - the full health report, folded one line per check, each opening on its albums and their fixes.
2. Health leaves the menu, and its old address opens Home at the report. Check again is on Home.
3. Checked in a browser at desktop and phone widths, on generated libraries.

### Phase 14 — Every tag shown and editable

**ID:** `ph-every-tag` · **Covers:** S3, widened ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound))

**Drawn on 16 December 2026** (canvas version 100) and **built the same day** in pull request #56, checked in tests with the real workers and in a browser at desktop and phone widths.

**Acceptance (draft)**

1. An album's release information and every other tag its files carry are shown on the Library page, for the album and for each track, with a link to the release on MusicBrainz. The release information covers label, catalogue number, country, dates, format, status, type, barcode and disambiguation.
2. Every tag can be edited in Edit, for the album and for each track, except those 0042 keeps read-only:
   - the audio's own properties;
   - identifiers, which change by choosing a release;
   - loudness values.
3. Each change goes to the preview and is written with an undo record, as Phase 12's edits are.
4. Drawn on the canvas before it is built, and checked in a browser at both widths.

### Phase 15 — Artist pictures and biographies

**ID:** `ph-artist-info` · **Covers:** S7 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound))

**Started on 16 December 2026**, from research ([0044](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0044-artist-pictures-and-biographies)). Built on 16 December 2026: the fanart.tv key (#58); the look-up, TheAudioDB's key and the order of sources (#60, #61); album covers in that order (#62); writing and putting back the files (#63); the screens (#64): Home's to-do, the preview's Artists, and the artist on the Library page. Checked end to end in a browser against the live services. **Criterion 4 met** in [Finding 009](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-009-artist-files-on-players): Lyrion, Jellyfin and Plex show the picture, Jellyfin and Plex the background, Jellyfin the biography. **Complete on 16 December 2026**, for George's review.

**Acceptance**

1. Each album artist's picture, background and biography come from fanart.tv, TheAudioDB, Wikimedia Commons and Wikipedia, looked up by its MusicBrainz artist. For each topic the user sets the order of sources. Each source's credit and licence is kept and shown.
2. They are saved in the artist's own folder, where the library's players read them (`folder.jpg`, `artist.jpg`, `fanart.jpg`, `artist.nfo`), through the preview, with an undo record, never replacing a file.
3. The Library page and the preview show them, with their credits.
4. What each player shows is checked on running players.

### Phase 16 — Tempo, key, moods and styles

**ID:** `ph-sound-analysis` · **Covers:** C10, C1 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound))

**Started on 16 December 2026**, from research and a measurement of the tools on the test sample; George chose Essentia inside the image ([0046](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0046-sound-analysis-with-essentia)), with MTG's models downloaded by each user ([0045](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0045-mood-and-style-models-downloaded-by-the-user)). Measured in [Findings 010](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-010-tempo-and-key-tools) and [011](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-011-essentia-in-the-image); the schedule and cut-offs are [0047](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0047-sound-analysis-scheduling-and-cut-offs).

**Complete on 17 December 2026** (pull requests #68 to #71): criterion 3 in Finding 011 and 0047, criterion 4 in [Finding 012](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-012-sound-tags-on-players).

**Acceptance**

1. Tempo and key are measured from the audio with Essentia on the user's own server, each with its confidence, and written to the BPM and key tags (standard notation) through the preview. Doubtful values are shown, not written.
2. Moods and styles come from MTG's models through Essentia, after the user has downloaded them; styles are written as extra genre values, moods to the MOOD tag (TXXX:MOOD in ID3v2.3 MP3s), through the preview.
3. The CPU time and memory are measured on the test sample, in a finding; the analysis is scheduled so it doesn't overload the server if the measurements call for it.
4. What each player shows is checked on running players.

### Phase 17 — Lyrics

**ID:** `ph-lyrics` · **Covers:** C3 · numbered 20 until 17 December 2026, when George moved it before the next release and parked sound-based mixes ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked))

**Started on 17 December 2026**, from research. Synced lyrics come first (George).

**Acceptance** (settled from research on 17 December 2026; [0049](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0049-lyrics-off-until-turned-on))

1. Off until the user turns it on, saying first where lyrics come from and that LRCLIB states no licence for them.
2. Plain and synced lyrics from LRCLIB, for tracks without synced lyrics, wait in the preview and are written with an undo record: synced ones in the tag and a `.lrc` file, plain ones in the tag and a `.txt` file. Synced lyrics already there are never touched.
3. What each player shows is checked on running players ([Finding 013](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-013-lyrics-on-players)).

**Built on 17 December 2026** in pull request #76.

### Phase 18 — First release

**ID:** `ph-first-release` · **Covers:** M1, M16 · numbered 12 when it started, 13 from 16 December 2026 when Phase 12 came before it, and 18 from that evening when Phases 13 to 17 did ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound))

**Started on 16 December 2026**, beside Phase 11 while George's mirror imports: everything that doesn't need the mirror. Library settings ([0037](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0037-libraries-changed-through-sheets)): adding a library, its mode and copy folder, its names, and the library shown, all changeable.

**Criterion 2 met on 16 December 2026:** the user guide, [Guide](https://github.com/gcarstoiu/gexis-curator/wiki/Guide). It covers installing, first start, everyday use, libraries, services and keys, plugins and access, and was checked against the code that day.

**Criterion 1 met on 16 December 2026**, in [Third-party](https://github.com/gcarstoiu/gexis-curator/wiki/Third-party):
- Every part that runs in the curator's own process is under a licence compatible with GPL-3.0.
- The Debian packages ship beside it as an aggregate (GPL-3.0, section 5), all from Debian's main area, and none under the AGPL.
- Each build lists all three kinds of part. The release carries the Debian sources ([0036](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0036-debian-sources-with-each-release)).

**Acceptance (draft)**

1. Every bundled component's licence is listed and compatible with GPL-3.0. AGPL components are bundled only with their source offered beside the release (Essentia, [0046](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0046-sound-analysis-with-essentia)); none other is.
2. Documentation for installing and using it: keys, first run, library modes and plugins.
3. George checks a release candidate end to end, plugins installed from the catalogue included. Release candidate 6 comes once Phases 13 to 17 are built (0042), Phase 17 now being lyrics ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)).
4. The release is built on GitHub and published.

**Needs George:** the Unraid check (waiting since 13 December 2026); whether to try a copy of his own library, only with his consent, since the tests use freely licensed music only (0011).

## After the first release

George ordered the first of them on 16 December 2026 ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)). Each starts with research, its UI drawn on the canvas first, and reuses what is built where it can.

### Phase 19 — Consistent genres

**ID:** `ph-genres` · **Covers:** S6

**Acceptance (draft, settled when the phase starts):** genres from MusicBrainz and Last.fm, limited to an allowed list and merged into canonical names, written through the preview with an undo record.

### Phase 21 — Offline Discogs

**ID:** `ph-offline-discogs` · **Covers:** C7

**Acceptance (draft, settled when the phase starts):** a local copy of Discogs' monthly data dumps, so Discogs matching isn't held to its per-minute limit. Builds on the Discogs plugin ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)).

### Not numbered yet

Not numbered until George orders them. The candidates from the outcomes below: inbox folders (S1), duplicates (S2), bulk rules (S4), classical browsing (S5), Discogs (S8), more player profiles (S9), the local MusicBrainz mirror (S10), broken characters (S11), ReplayGain (S12) and notifications (S13). Nine of the thirteen Should outcomes fit an extension point in the table above; S3, S7, S8, S10 and S13 have since moved into the first release, with C1, C2 and C10.

#### Parked: sound-based mixes

**ID:** `ph-sound-mixes` · **Covers:** C2 · numbered 17 until George parked it on 17 December 2026 ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)); its research of that day found the players' own routes: Bliss for Lyrion, Plex's sonic analysis, AudioMuse-AI for Jellyfin

**Acceptance (draft, settled from research when the phase starts)**

1. A sound-analysis service the user runs, such as AudioMuse-AI, is connected by its address, checked before it is saved.
2. Its analysis of a library is started and followed from the curator.
3. Similar-track mixes reach the players that can use them; the guide says which.

## Outcomes

As of 13 December 2026 · Product owner: George · Single source of truth for scope (moved from the planning doc in claude.ai)

### How to read this
- **Outcome**: what a user can do or see once it ships. Not a feature or a component.
- **Must**: without it the service fails its goal. This is the first release.
- **Should**: important, but the first release works without it.
- **Could**: worth having when Must and Should are done.
- **Not now**: deliberately left out, so nobody builds it by accident.
- **Sizing target**: 100,000 tracks, 6,000 albums, 1,000 album artists and 10,000 artists. These are the figures used for the first-scan estimate.
- **Origin**: each outcome names where it came from: the planning conversation of 13 December 2026, or a similar tool listed under Similar tools reviewed. "Conversation" in the Seen in column means that planning conversation between George and Claude; its decisions are recorded in [Decisions](https://github.com/gcarstoiu/gexis-curator/wiki/Decisions).

### Must have

The first release has 26 outcomes: the 18 Musts, S8 and S13, which George moved in on 16 December 2026 to prove the plugin contract ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)), S10, the local MusicBrainz mirror, moved in the same day ([0032](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0032-local-musicbrainz-mirror-now)), S3, editing in the browser, moved in later that day ([0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now)), and S7, C1, C2 and C10, artist pictures, moods, mixes, tempo and key, moved in that evening ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)); on 17 December 2026 George parked C2 and moved C3, lyrics, in ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)). They keep their IDs. Together they identify, tag and organise a 100,000-track library safely and with little supervision, all from one web interface.

| ID | Outcome | What the user gets | Seen in |
| --- | --- | --- | --- |
| M1 | One install, one interface | A single Docker stack, such as an Unraid template, with every task and setting in one browser UI | Conversation; [SongKong](https://community.jthink.net/t/other-things-you-can-do-with-songkong/14273) Docker web UI; [beets-flask](https://beets-flask.readthedocs.io/en/latest/) |
| M2 | Nothing changes without a preview | Every proposed tag, artwork and path change is shown before it is written: in place for one album, before the user writes it, and in the preview for several ([0079](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0079-identify-and-library-apart)). Each library is set to clean in place or to build a clean copy; originals stay untouched until changes are applied. Copies that land in another library are written the way that library is ([0023](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0023-copies-follow-the-library-they-land-in)). A user may choose to have sure matches written when the match ends, without the preview ([0041](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0041-matching-settings)) | SongKong Preview and Apply Preview; beets-flask previews; conversation (copy mode, backups) |
| M3 | Undo | Previous tags and file names restored for any folder, even after a restart | SongKong Undo Fixes; beets-flask undo; conversation (beets has no undo) |
| M4 | Unattended matching with a confidence bar | Albums matched against MusicBrainz on tags, track count and durations; only strong matches applied automatically, the rest wait for review. Strong matches are chosen without asking, then applied from the preview ([0021](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0021-sure-matches-wait-in-preview)), or when the match ends if the user sets it so; the distance is a setting ([0041](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0041-matching-settings)) | [beets](https://docs.beets.io/en/latest/reference/config.html) quiet mode; beets-flask auto-import; Lidarr import matcher |
| M5 | Identify songs by sound | Files with missing or wrong tags identified from AcoustID fingerprints, using the user's own [AcoustID](https://acoustid.org/webservice) key | [Picard](https://picard-docs.musicbrainz.org/en/about_picard/introduction.html); SongKong; conversation (key change on 1 January 2027) |
| M6 | Review queue | Each album not applied automatically shows ranked candidates and why; the user picks one, pastes a MusicBrainz link, or skips | beets-flask; SongKong Match to One Album; Picard |
| M7 | Correct cover art | Front cover from the Cover Art Archive with fallbacks, size and squareness rules, embedded in each file and saved as a folder image by default | Picard; beets [fetchart](https://docs.beets.io/en/latest/plugins/fetchart.html); conversation |
| M8 | Clean folders and file names | One naming template for folders and files, a preview of the resulting paths, and the base folder never deleted | SongKong Rename Files; Picard naming scripts; beets paths |
| M9 | Tags every player reads | MusicBrainz IDs, album artist, sort names, original year, release type, disc and track numbers, multi-value artists, in all common formats. Each format gets its own tag scheme (ID3 for MP3, Vorbis comments for FLAC, Ogg and Opus, MP4 atoms for M4A); ID3v2.3 or ID3v2.4 by choice | Conversation ([Lyrion](https://lyrion.org/reference/getting-the-most-out-of-metadata-in-lyrion/) tag list); Lidarr tag reference |
| M10 | Library health report | Completeness, inconsistencies, unmatched, split and incomplete albums, and missing artwork, before and after a run, without changing anything | SongKong [Status Report](https://community.jthink.net/t/the-songkong-tutorial/11614) |
| M11 | Job report | After each run: what changed, what was skipped and why, and what waits for review | SongKong Fix Songs report; conversation |
| M12 | Runs at library scale | 100,000 tracks go through a resumable, pausable queue that respects each service's rate limit and shows progress and time left per service | Conversation (first-scan estimate) |
| M13 | Incremental runs | Later runs touch only new or changed files; skipped albums are retried, not forgotten | Conversation (beets incremental setting) |
| M14 | Keys and identity in settings | Each user enters their own API keys once; the service identifies itself correctly to every API | Conversation (MusicBrainz and Wikimedia User-Agent rules) |
| M15 | Player profiles for the first four players | Tag conventions such as artist separators and release types set correctly for Gexis, Lyrion, Jellyfin and Plex, and checked with sample files on each. Each library ticks the players that read it, and the curator writes tags all of them read; where they disagree, the user picks which to favour ([0022](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0022-players-that-read-a-library)) | SongKong Lyrion profile; decision on first-release players |
| M16 | Licences cleared for public release | Every bundled component's licence is checked and listed before release; AGPL parts are bundled only with their source offered (Essentia, [0046](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0046-sound-analysis-with-essentia)), otherwise they stay optional, separate containers | Decision on a public open-source release |
| M17 | Extend with plugins | A documented, versioned plugin contract that the built-in sources and player profiles use. A plugin from another repository adds a source with no change to the service | Gexis Player [plugin contract](https://github.com/gcarstoiu/gexis-player/blob/main/docs/PLUGIN-CONTRACT.md); [decision on plugins](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0014-extensible-through-plugins) |
| M18 | Install plugins from the web interface | Plugins found, installed, updated and removed in the web interface, from a catalogue whose listings are reviewed | Gexis Player plugin catalogue; [decision on plugins](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0014-extensible-through-plugins) |
| S3 | Edit in the browser | A song's or album's tags and artwork fixed by hand, one album or several together, from a Library page of every album with views, sorting and a search; moved from Should on 16 December 2026 ([0040](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0040-edit-in-the-browser-now)) | SongKong Manual Edit; conversation |
| S8 | Second source for missing albums | Albums MusicBrainz lacks matched against Discogs, as a plugin from the catalogue; moved from Should on 16 December 2026 ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)) | beets Discogs plugin; SongKong Discogs matching; conversation |
| S10 | Fast scans with a local mirror | An optional local MusicBrainz copy removes the public limit of one request per second; moved from Should on 16 December 2026 ([0032](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0032-local-musicbrainz-mirror-now)) | Conversation (up to 18.3 hours of the first scan; 60 hours measured, [Finding 007](https://github.com/gcarstoiu/gexis-curator/wiki/Finding-007-library-scale)); beets [custom server setting](https://docs.beets.io/en/latest/plugins/musicbrainz.html) |
| S13 | Notifications | A message when a long job finishes or albums wait for review, sent through Apprise from inside the curator, as a plugin from the catalogue; moved from Should on 16 December 2026 ([0031](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0031-discogs-and-notifications-prove-the-contract)) | Proposed in this document |
| S7 | Artist pictures and biographies | Artist images and bios saved in each artist's own folder, where Lyrion, Gexis Player, Jellyfin and Plex read them, from sources in the user's order (fanart.tv, TheAudioDB, Wikimedia Commons, Wikipedia; [0044](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0044-artist-pictures-and-biographies)); moved from Should on 16 December 2026 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Conversation (fanart.tv, TheAudioDB) |
| C1 | Mood and style tags | Moods and detailed styles from on-device audio analysis with Essentia models, each written as a separate tag value; moved from Could on 16 December 2026 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | Conversation; essentia-autotagger |
| C2 | Sound-based mixes | Players offer similar-track mixes, through their own tools; moved from Could on 16 December 2026 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)), **parked on 17 December 2026** ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)) | Conversation; AudioMuse-AI |
| C10 | Tempo and key | BPM and musical key added from audio analysis; moved from Could on 16 December 2026 ([0042](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0042-home-every-tag-and-sound)) | beets autobpm and keyfinder [plugins](https://docs.beets.io/en/latest/plugins/index.html) |
| S1 | Inbox folders | New music dropped into a library's watched folder is matched under the same preview and confidence rules, and moved into the library when applied; moved from Should on 17 December 2026 ([0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags)) | [SongKong](https://community.jthink.net/t/other-things-you-can-do-with-songkong/14273) Monitor Folder; [beets-flask](https://beets-flask.readthedocs.io/en/latest/) multiple inboxes; conversation |

### Should have

Seven outcomes follow the first release: ongoing intake, cleanup tools, richer metadata for browsing, and faster scans. George set what comes first on 16 December 2026 ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)): S6, consistent genres, and C3, lyrics, then C7, offline Discogs.

| ID | Outcome | What the user gets | Seen in |
| --- | --- | --- | --- |
| S2 | Duplicates found and quarantined | Duplicates found by MusicBrainz ID, fingerprint or checksum; a keep rule (bitrate, format, completeness); the other copies moved to a quarantine folder, not deleted. Built on 23 December 2026 with the copies deleted from disk, after warnings, at George's request; by MusicBrainz release only ([0087](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0087-duplicate-releases-deleted-from-disk)) | SongKong Delete Duplicates; beets [duplicates](https://docs.beets.io/en/latest/plugins/duplicates.html); [Picard](https://picard-docs.musicbrainz.org/en/about_picard/introduction.html) lists this as something it cannot do |
| S4 | Bulk fix rules | Capitalisation, find and replace, extra spaces and unwanted fields fixed across many files at once (clearing tags no player uses moved into the first release on 17 December 2026, [0056](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0056-rc9-findings-disc-numbers-watched-folder-old-tags)) | SongKong Auto Edit, Scripter and Meta Grater; beets [plugins](https://docs.beets.io/en/latest/plugins/index.html) |
| S5 | Classical browsing | Composer, work, movement, conductor and orchestra written so players such as [Lyrion 9](https://lyrion.org/getting-started/beginners-guide-to-classical-music-on-lms/) can browse by work | Conversation; SongKong classical options; Picard Classical Extras plugin |
| S6 | Consistent genres | Genres from MusicBrainz and Last.fm, limited to an allowed list and merged into canonical names; **next after the first release: Phase 19** ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)) | beets lastgenre; Picard genres; conversation |
| S9 | More player profiles | Tag conventions for players beyond the first four (M15), such as Navidrome and Kodi | SongKong Lyrion profile; conversation |
| S11 | Fix broken characters | Text stored with the wrong character encoding is repaired | SongKong Fix Charset Encoding |
| S12 | Volume-levelling tags | ReplayGain values written for players that use them, never applied to the audio itself | Conversation (Lyrion reads ReplayGain; Gexis plays bit-perfect) |

### Could have

Seven outcomes add richer browsing and let the service give back to the open databases, once the core is solid.

| ID | Outcome | What the user gets | Seen in |
| --- | --- | --- | --- |
| C3 | Lyrics | Plain and synced lyrics from LRCLIB saved for players that show them; **in the first release, Phase 17** ([0048](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0048-lyrics-before-the-release-mixes-parked)) | Conversation |
| C4 | Bandcamp matching | Albums sold on Bandcamp identified from their release page | [SongKong](https://community.jthink.net/t/other-things-you-can-do-with-songkong/14273) Bandcamp Match; beets beetcamp plugin |
| C5 | Give back to MusicBrainz | Help adding an album that MusicBrainz lacks, pre-filled from the files | SongKong Add Album to MusicBrainz; Picard submit cluster as release |
| C6 | Give back to AcoustID | Fingerprints of confidently matched files submitted to AcoustID | [Picard](https://picard-docs.musicbrainz.org/en/about_picard/introduction.html) fingerprint submission |
| C7 | Offline Discogs | A local copy of the monthly Discogs data dumps, so Discogs matching is not held to its per-minute API limit; **after S6: Phase 21** ([0043](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0043-after-the-first-release-s6-c3-c7)) | Conversation |
| C8 | Metadata spreadsheet | All stored metadata exported as a spreadsheet | SongKong Status Report |
| C9 | Power-user terminal | A web terminal for advanced commands | [beets-flask](https://beets-flask.readthedocs.io/en/latest/) |

### Not now

Seven things stay out, so the early releases focus on organising music the user already owns.

- **Downloading or watching for new releases.** That is Lidarr's job; this service organises what is already on disk.
- **Playing or streaming music.** Players such as Gexis, Lyrion, Navidrome and Jellyfin do that.
- **Converting or transcoding audio formats.**
- **Rebuilding an Albunack-style database from AcoustID data.** AcoustID does not support running its lookup server yourself.
- **CD ripping and disc IDs.** Picard already covers this.
- **Naim WAV metadata import and high-resolution release detection.** Not needed for the first releases; worth revisiting now that all common formats are in scope ([0003](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0003-all-common-formats)).
- **Commercial or hosted use.** [AcoustID](https://acoustid.org/webservice) and other free tiers allow non-commercial use only.

## Constraints and risks

The most urgent risk is AcoustID's key change on 1 January 2027: fingerprint lookups through beets may stop working that day.

| Risk | Effect | Response |
| --- | --- | --- |
| AcoustID will require a user key for lookups from 1 January 2027 ([AcoustID](https://acoustid.org/webservice)). beets 2.15.0's chroma plugin sends only beets' built-in application key, and pyacoustid 1.3.1 has no user-key parameter on lookups (found by reading their source code) | Fingerprint lookups may fail from that date | M5 calls AcoustID directly with the user's own key |
| Public rate limits set the first-scan time | For the sizing target, MusicBrainz takes up to 18.3 hours and AcoustID about 9.3 hours. These are upper bounds from request counts read in the code, not measured | M12 queue; S10 local mirror; measure on a 100-album sample before release |
| MusicBrainz counts requests per IP address | Other tools on the same connection share the allowance | One scheduler for all calls; a warning when another tool is active |
| Free API tiers are non-commercial | Sharing the tool with other people means each needs their own keys | M14; commercial use stays out of scope |
| No independent accuracy benchmark was found for these taggers | Automatic changes could be wrong without anyone noticing | Measure accuracy on a hand-checked sample of freely licensed albums before trusting auto-apply ([0011](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0011-test-data-freely-licensed-only)) |
| Claude Code's rewind does not restore files changed by shell commands ([Claude Code docs](https://code.claude.com/docs/en/checkpointing)) | A buggy script during development could damage real files | Develop against copies; M2 preview and M3 undo |
| Players read different tags. Lyrion's documented list has no MOOD, and Works browsing needs LMS 9.0 ([Lyrion](https://lyrion.org/reference/getting-the-most-out-of-metadata-in-lyrion/)) | Tags may be written that a player never shows | S9 player profiles; test sample files on each target player |
| Essentia and AudioMuse-AI are listed as AGPL-licensed | Obligations apply if they are bundled and distributed | M16 licence check before release; keep them as optional separate containers |

## Similar tools reviewed

SongKong and beets supplied most outcomes. beets-flask showed how a web review flow sits on top of beets.

| Tool | What it is | Outcomes taken |
| --- | --- | --- |
| [SongKong](https://community.jthink.net/t/other-things-you-can-do-with-songkong/14273) (JThink) | Commercial automatic tagger with a Docker web interface ([pricing](https://jthink.net/songkong/buy.jsp)) | M1–M3, M6, M8, M10, M11, M15, S1–S5, S8, S9, S11, C4, C5, C8 |
| [beets](https://docs.beets.io/en/latest/plugins/index.html) 2.15.0 | Open-source command-line library manager and auto-tagger | M4, M7, M8, M13, S2, S4, S6, S8, S10, C10 |
| [beets-flask](https://beets-flask.readthedocs.io/en/latest/) | Open-source web interface and Docker image around beets | M1–M3, M6, S1, C9 |
| [MusicBrainz Picard](https://picard-docs.musicbrainz.org/en/about_picard/introduction.html) | The official MusicBrainz desktop tagger | M5–M8, S2, S5, C5, C6 |
| Lidarr | Collection manager that watches for and downloads releases | M4, M9; downloading stays out of scope |
| [Lyrion Music Server](https://lyrion.org/getting-started/beginners-guide-to-classical-music-on-lms/) | Music server; a target for the tag conventions | M9, M15, S5, S9, S12 |
| AudioMuse-AI, Essentia, LRCLIB | Open-source building blocks for sound analysis and lyrics | C1–C3 |

Sources opened for this document:

- [SongKong: other things you can do](https://community.jthink.net/t/other-things-you-can-do-with-songkong/14273)
- [SongKong tutorial](https://community.jthink.net/t/the-songkong-tutorial/11614)
- [SongKong pricing](https://jthink.net/songkong/buy.jsp)
- [beets configuration](https://docs.beets.io/en/latest/reference/config.html), [plugins](https://docs.beets.io/en/latest/plugins/index.html), [fetchart](https://docs.beets.io/en/latest/plugins/fetchart.html), [duplicates](https://docs.beets.io/en/latest/plugins/duplicates.html), [MusicBrainz plugin](https://docs.beets.io/en/latest/plugins/musicbrainz.html)
- [beets-flask documentation](https://beets-flask.readthedocs.io/en/latest/)
- [Picard introduction](https://picard-docs.musicbrainz.org/en/about_picard/introduction.html)
- [Lyrion metadata reference](https://lyrion.org/reference/getting-the-most-out-of-metadata-in-lyrion/) and [classical guide](https://lyrion.org/getting-started/beginners-guide-to-classical-music-on-lms/)
- [AcoustID web service](https://acoustid.org/webservice)
- [Claude Code checkpointing](https://code.claude.com/docs/en/checkpointing)

## Scope decisions

The open questions from planning were all answered on 13 December 2026. Each answer is a decision record:

- [0001](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0001-public-open-source) Public open-source release
- [0002](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0002-first-release-players) First-release players: Gexis, Lyrion, Jellyfin and Plex
- [0003](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0003-all-common-formats) All common audio formats from the first release
- [0004](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0004-library-mode-per-library) Clean in place or build a clean copy, chosen per library
- [0005](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0005-build-on-beets) Build on beets as the matching engine
- [0006](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0006-artwork-embedded-and-folder) Artwork embedded and saved as a folder image by default
- [0007](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0007-auto-apply-threshold) Auto-apply starts at beets' default threshold
- [0008](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0008-musicbrainz-mirror-later) Local MusicBrainz mirror in a later release
- [0014](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0014-extensible-through-plugins) Extensible through plugins (13 December 2026, after planning)
