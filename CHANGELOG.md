# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This version line is the library's own; it is independent from the
`dsviper` runtime version, which is tracked separately as a dependency.

## [Unreleased]

### Fixed

- **A commit of millions of opcodes no longer freezes the commit-program view.** The view built one
  row per opcode the moment a database opened, even hidden, and built them again at every state
  change: a commit writing 4.1 million documents held the application for hours. The rows now come
  from a table model and are formatted only when the view shows them.
- **A concept of hundreds of thousands of keys no longer stalls the documents view.** The key list
  was rebuilt row by row, each with its name read from the database, at every concept change,
  navigation and state change: with 325 000 keys each took about 19 seconds, most of it spent
  destroying the previous rows. The list and the key-selection dialog now share a table model that
  names only the rows on screen; each of these actions now costs the collection of the keys, about
  one second.
- **The commit program, the key list and the key-selection dialog are table views.** As tree
  views, they asked the model of every row whether it had children each time it was reset: with
  the commit-program panel open on a commit of 4.1 million opcodes, a state change took 4 seconds,
  and a 325 000-key list 0.3 seconds more per action. A table view reads only the rows it paints:
  0.15 seconds and less than 0.01 seconds.
- **The commits view enables Delete on a head again.** It compared the method `commit_id` with
  the head ids instead of calling it, so the button never enabled.

### Changed

- **Requires `dsviper >= 1.2.34`**, which loads a commit faster. The commit-program views already
  needed 1.2.31, the first binding to name the Commit opcodes and programs `CommitOpcode*` and
  `CommitProgram`; earlier wheels call them `ValueOpcode*` and `ValueProgram`.

## [1.2.0] - 2026-06-17

First standalone release of the shared Qt Widgets component library for the
Database / CommitDatabase tooling.

### Added
- Qt Widgets components and dialogs for browsing and administering a
  Database / CommitDatabase.
- Runs on Python 3.10–3.14; requires dsviper >= 1.2.16.
- `show_about_dialog` accepts an optional `version` argument so consuming
  applications can display their own version.
