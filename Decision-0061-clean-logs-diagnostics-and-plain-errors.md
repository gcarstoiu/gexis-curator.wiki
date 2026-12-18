# 0061 Clean logs, diagnostics and errors in plain words

- **Date:** 2026-12-18
- **Decided by:** George, on 18 December 2026, after a look-up refused with a message that guessed at the cause. He asked for logs the app shows without anything about the music, tokens or keys, at several levels when a debugging option is chosen; a zip of them to download; errors explained in the toast; and left to Claude what more the app needs to show how it is doing. He agreed with Claude's strategy, then chose each of the five points below, one at a time. The rest are Claude's calls under [0029](https://github.com/gcarstoiu/gexis-curator/wiki/Decision-0029-claude-merges-and-carries-on).
- **Status:** Accepted

## Decision

1. **The log is always there**, with Error, Warning and Info. The debugging option adds Debug: each album's step, each request to an outside service, slow requests.
2. **Diagnostics is a tab in Settings**: the curator's status, its log, and a zip of both to download.
3. **Debugging switches itself off after 24 hours.** The log keeps 14 days, at most 50 MB, whichever ends first.
4. **An error's toast stays until it is closed**, with Show in log when the log has an entry for it. Other messages close by themselves.
5. **A log entry about an album can open it**, in the app only: the log names albums and artists by their number in the curator, never by name, folder or tag.

Claude's calls:
- **Clean by construction.** The same log goes to the app, the zip and the container's own output; no fuller copy is kept anywhere. The service writes albums and artists by number, and every entry passes through a filter that blanks keys, tokens and passwords, library folders and any other path or web address, IP and email addresses, and what outside services answered. A failure's traceback keeps only the curator's own files and lines, and the error's type.
- **The request log is the curator's own**: each request's kind, result and time (`GET album · 200 · 35 ms`), never what was in its address, who sent it or from which browser. Requests are Debug entries; a failed or slow one (over 2 seconds) is a Warning.
- **What each level holds.** Error: something failed and a person likely has to act. Warning: something went wrong and the curator carried on, such as a service refusing as busy. Info: what happened: jobs started and ended with their counts, settings changed (named, never their values), the service starting and stopping, and an unexpected stop noticed at the next start.
- **A test proves it clean.** It runs the service on a library with unmistakable names and made-up keys, and fails if any of them appear in the log or the zip.
- **Status** shows the version and how long the service has run, whether its workers are alive, each library's queue, each outside service's last answer and pace, free space and write access for the data folder and each library, the database's size, the models, and the watched folder's last look.
- **The zip** holds the log, the versions, the settings (keys as set or not set, folders as "library 1"), each library's counts, the recent jobs without their albums, the plugins and the status, with a README saying what is in it and what is not. A sheet says what it holds before it downloads.
- **Errors in plain words.** Every refusal the service gives says what happened, why, and what to do; one part of the screens turns any failure into its toast; an unexpected failure gets a short reference (such as E-7F3A) in its toast and its log entry. An action that does several things lists each that didn't start, and why.

## Intent

A problem can be seen and explained without sharing anything about the music, and a person reading an error knows what happened and what to do next.

## Consequences

- The settings inventory gains the debugging option and how long the log is kept.
- Settings → Diagnostics and the error toast are drawn on the design canvas before they are built.
