# 0018 - One active maintainer: no release yet, the Mac first, then the iPhone

**Status:** accepted, 2026-12-22. Amended by [0019](0019-a-beta-of-the-command.md): the command has a beta.

## Context

The roadmap was planned for two maintainers. The project now has one. On this date about 40 pull
requests were open, most of the open issues belonged to someone who can no longer take them, and no
version had been published: signing the Mac app needs an Apple Developer ID the project does not
have.

## Decision

- **Everything pending is merged together.** The open pull requests go to `main` through one
  integration pull request per repository, after the full test suites pass and an independent review
  of the parts that touch permissions and moving data.
- **No release for now.** Knode is installed from source. Signing, notarisation, Homebrew and the
  service registrations that need a published app wait until there is a Developer ID.
- **The Mac first, then the iPhone.** Open bugs of v0.2 to v0.4 come first, then v0.5 with iCloud
  sync and the iPhone app.
- **Knode Cloud, remote access and teams move to v0.6.** Decisions 0014 and 0015 are accepted as
  the design; 0014 placed remote access in v0.5, and this decision moves it.
- **The rest is Later:** the web app, the public beta, the launch, plugins, integrations, Android
  and Windows stay on the roadmap with no version being worked on and nobody assigned.

## Consequences

- With one maintainer, pull requests are merged by their author. Changes to permissions, encryption
  or anything that moves or deletes data still get an independent review first.
- Without a signed app, nobody outside the project can install Knode easily, so there is no outside
  feedback until that changes.
