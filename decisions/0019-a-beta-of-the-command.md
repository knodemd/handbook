# 0019 - A beta of the command before the Developer ID

**Status:** accepted, 2027-01-01. Amends [0018](0018-one-maintainer.md).

## Context

0018 said there would be no release until the project has an Apple Developer ID. Since then the site tells
agents how to set Knode up, and without a release they have to build it: about 5 minutes, 2 GB and a Rust
toolchain. Most people who ask their agent for a shared memory need the `knode` command, not the Mac app.

The Developer ID is needed for the app, which people download with a browser and macOS checks before
it opens. An agent downloads the command from a terminal, and macOS does not ask for notarisation there.

## Decision

- **The command is published as a beta now**, for macOS and Linux: `0.1.0-beta.N`, as a GitHub
  pre-release. Everything else in 0018 stays.
- **The Mac command in a beta has no signature from Apple.** It is signed without a certificate, which Apple silicon
  needs to run it, and its checksum is published like the others. The release notes say so.
- **No Mac app and no Homebrew** until there is a Developer ID. The release workflow never packages an app
  without one.
- **A stable version still needs every credential.** Without them its Mac job fails, as before.
- `https://knode.md/install.sh` and `https://knode.md/agents.md` use the newest beta while there is no stable
  version, and only the stable one afterwards.

## Consequences

- An agent sets Knode up by downloading it, without Rust.
- macOS cannot tell that two betas come from the same author, so after an update it may ask again for
  permissions and for access to the Keychain.
- The Gmail, Telegram and Slack connectors have no client of their own in a beta built before
  [the services are registered](../08-service-registrations.md).
- There is outside feedback before the app is signed.
