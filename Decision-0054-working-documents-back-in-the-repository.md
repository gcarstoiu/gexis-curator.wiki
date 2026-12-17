# 0054 The working documents are back in the repository

- **Date:** 2026-12-17
- **Decided by:** George asked for the wiki's "Working on it" pages to be removed from the wiki and made Markdown files again (paraphrased). Where each one goes is Claude's call: back where it was before [0050](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0050-documents-on-the-wiki).
- **Status:** Accepted
- **Amends:** [0050](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0050-documents-on-the-wiki)

## Decision

| Wiki page, removed | File in the repository |
| --- | --- |
| Working rules | [CLAUDE.md](https://github.com/gcarstoiu/gexis-curator/blob/main/CLAUDE.md) |
| Handoff | [HANDOFF.md](https://github.com/gcarstoiu/gexis-curator/blob/main/HANDOFF.md) |
| Lessons | [LESSONS.md](https://github.com/gcarstoiu/gexis-curator/blob/main/LESSONS.md) |
| To-do | [TODO.md](https://github.com/gcarstoiu/gexis-curator/blob/main/TODO.md) |
| Development | [docs/DEVELOPMENT.md](https://github.com/gcarstoiu/gexis-curator/blob/main/docs/DEVELOPMENT.md) |
| Weekly review | [docs/REVIEW.md](https://github.com/gcarstoiu/gexis-curator/blob/main/docs/REVIEW.md) |

Each file holds the wiki page as it last stood. Decisions, findings, the roadmap, the user guide and the reference pages (architecture, plugin contract, settings, third-party, research) stay on the wiki.

## Consequences

- The working documents change through pull requests again; decisions, findings and the roadmap are still written on the wiki and pushed.
- Links between the six are relative paths in the repository; wiki pages that pointed at them now point at the files on `main`.
- The wiki's Home and sidebar no longer have a "Working on it" section.
