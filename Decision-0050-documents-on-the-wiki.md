# 0050 The documents live on the wiki

- **Date:** 2026-12-17
- **Decided by:** George (paraphrased, not his exact words), in Claude Code
- **Status:** Accepted
- **Amended by:** [0054](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0054-working-documents-back-in-the-repository): the working documents are back in the repository
- **Amends:** [0009](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0009-roles-and-working-agreement) (the documents kept in the repository) and [0013](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0013-roadmap-in-repo) (the roadmap in the repository)

## Decision

1. **Every Markdown document moves to this wiki except the READMEs.** The roadmap now carries the phases, as [Roadmap](https://github.com/gcarstoiu/gexis-curator/wiki/Roadmap).
2. **What stays in the repository** (Claude's calls, for George's review):
   - CLAUDE.md, as a short pointer here, since Claude Code reads it only from the repository;
   - the pull request template, which GitHub reads from the repository;
   - the READMEs beside tools, tests and test data;
   - `ui/licences/README.md`, which ships with the screens.
3. **The plugin contract's test** reads [Plugin contract](https://github.com/gcarstoiu/gexis-curator/wiki/Plugin-contract) from a clone of the wiki that CI makes, so the document and the code are still checked against each other (Phase 10, criterion 1).

## Intent

George wants the roadmap and the project's documents read on the wiki, as Gexis Player's roadmap is, with the repository's README as its only document.

## Consequences

- Decisions, findings, the handoff, lessons and the to-do list are written here from now on. Sessions keep a clone in `~/projects/gexis-curator-wiki`, pull before reading and push after writing.
- The wiki isn't tied to releases, so the guide describes the newest release, not each tag.
- Code comments name wiki pages where they named files.
