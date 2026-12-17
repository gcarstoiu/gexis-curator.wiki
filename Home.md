# gexis-curator

A self-hosted service that identifies, tags and organises a music library, so that any player shows complete, consistent information: Gexis Player, Lyrion, Jellyfin, Plex and others. One Docker install, one web interface.

- **Identifies albums** on MusicBrainz, by their tags, track counts and lengths, and by sound with AcoustID.
- **Shows every change first:** tags, covers, folder and file names. Nothing is written before it is applied, and every applied album can be put back.
- **Cleans in place, or builds a clean copy** and leaves the originals untouched.
- **Writes tags the way each player reads them.**
- **Grows with plugins** from a signed catalogue, such as Discogs and notifications.

**Status:** the first release, 0.1.0, is being prepared. Until it is published, the image can be built from [the repository](https://github.com/gcarstoiu/gexis-curator).

- **[Roadmap](https://github.com/gcarstoiu/gexis-curator/wiki/Roadmap)** — what is being worked on now, what comes next, every phase, and the outcomes we pursue, by priority (Must, Should, Could, Not now).

## Using the curator

- [Guide](https://github.com/gcarstoiu/gexis-curator/wiki/Guide) — installing, first start, everyday use, libraries, services and keys, plugins and access.

## How it works

- [Architecture](https://github.com/gcarstoiu/gexis-curator/wiki/Architecture) — how the curator is built, and why.
- [Plugin contract](https://github.com/gcarstoiu/gexis-curator/wiki/Plugin-contract) — what a plugin declares and may do (version 1, frozen).
- [Settings](https://github.com/gcarstoiu/gexis-curator/wiki/Settings) — every setting and its default, as George confirmed it.
- [Decisions](https://github.com/gcarstoiu/gexis-curator/wiki/Decisions) — every decision: George's as short records, Claude's technical ones as one line each.
- [Findings](https://github.com/gcarstoiu/gexis-curator/wiki/Findings) — what measurements and code readings returned, numbered.
- [Planning research, 13 December 2026](https://github.com/gcarstoiu/gexis-curator/wiki/Research-2026-12-13-planning-research) — evidence gathered during planning: tools, limits, estimates.

## Working on it

- [Working rules](https://github.com/gcarstoiu/gexis-curator/wiki/Working-rules) — working rules for Claude sessions.
- [Development](https://github.com/gcarstoiu/gexis-curator/wiki/Development) — the plugin approach and the test tiers.
- [Handoff](https://github.com/gcarstoiu/gexis-curator/wiki/Handoff) — where the project stands now and what comes next.
- [Lessons](https://github.com/gcarstoiu/gexis-curator/wiki/Lessons) — mistakes and dead ends, so they are not repeated.
- [To-do](https://github.com/gcarstoiu/gexis-curator/wiki/To-do) — open tasks, split between George and Claude.
- [Weekly review](https://github.com/gcarstoiu/gexis-curator/wiki/Weekly-review) — the weekly review checklist.

## About

- [Third-party](https://github.com/gcarstoiu/gexis-curator/wiki/Third-party) — every third-party component, its licence, and its compatibility with GPL-3.0.

The code, its issues and its releases are in the repository, [gcarstoiu/gexis-curator](https://github.com/gcarstoiu/gexis-curator).
