# 7 - Releasing

How a version of Knode is cut, built, signed, notarised and published, so every release is done the
same way. The installs it produces are described in [decision 0007](decisions/0007-distribution.md).

## One version

The `knode` binary (the CLI, the MCP server and Knode Service) and the apps share **one version**.
It lives in one place, `version` under `[workspace.package]` in `knode/core/Cargo.toml`, and the apps
read the same number.

Versions follow [semantic versioning](https://semver.org): `MAJOR.MINOR.PATCH`.

- **Before 1.0**, the minor number is the milestone: `0.1.0` is v0.1, `0.2.0` is v0.2. Anything may
  still change between minor versions, including the `.knode` format and the MCP tools, and the
  release notes say how to move across.
- **Patch releases** (`0.1.1`) fix bugs and change nothing people rely on.
- **Pre-releases** add a suffix: `0.2.0-beta.1`, `0.2.0-rc.1`. They are published as pre-releases and
  Homebrew does not offer them.
- **From 1.0**, a breaking change to the format, the MCP tools or the CLI means a new major version.

## Changelog

`CHANGELOG.md` in the `knode` repository follows [Keep a Changelog](https://keepachangelog.com).

- Every pull request people would notice adds a line under `## [Unreleased]`, in the same pull
  request: what changed for them, not how it was built.
- Lines go under `Added`, `Changed`, `Fixed`, `Removed` or `Security`.
- When a version is cut, `## [Unreleased]` becomes `## [X.Y.Z] - YYYY-MM-DD` and a new empty
  `## [Unreleased]` goes on top.
- That section becomes the release notes. Notes are written for people: start with what is new and
  why it matters, then the details.

## Tagging

A release is a tag on the default branch of `knode`: `vX.Y.Z` (or `vX.Y.Z-beta.N`).

1. Open a pull request `chore(release): X.Y.Z` that sets the version in `core/Cargo.toml`, updates
   `core/Cargo.lock` and moves the changelog entries under the new version.
2. When it is merged, tag that commit with an annotated tag and push the tag:

   ```sh
   git tag -a vX.Y.Z -m "Knode X.Y.Z"
   git push origin vX.Y.Z
   ```

Tags are never moved or deleted once pushed. A broken release is fixed by a new patch version. There
are no release branches before 1.0; if an older version ever needs a fix, a `release/X.Y` branch is
cut from its tag.

## The release workflow

Pushing a tag runs `.github/workflows/release.yml` in the `knode` repository:

1. **Check the version.** The tag must match the version in `core/Cargo.toml`, or the release stops.
2. **Build** the `knode` binary with `cargo build --release --locked -p knode-cli`:

   | Target | Runner | Archive |
   |---|---|---|
   | `aarch64-apple-darwin` | macOS, Apple silicon | `knode-vX.Y.Z-aarch64-apple-darwin.tar.gz` |
   | `x86_64-apple-darwin` | macOS, Apple silicon (cross) | `knode-vX.Y.Z-x86_64-apple-darwin.tar.gz` |
   | `universal-apple-darwin` | both Mac builds joined with `lipo` | `knode-vX.Y.Z-universal-apple-darwin.tar.gz` |
   | `x86_64-unknown-linux-gnu` | Ubuntu 22.04, x86_64 | `knode-vX.Y.Z-x86_64-unknown-linux-gnu.tar.gz` |
   | `aarch64-unknown-linux-gnu` | Ubuntu 22.04, arm64 | `knode-vX.Y.Z-aarch64-unknown-linux-gnu.tar.gz` |
   | `x86_64-unknown-linux-musl` | Ubuntu 24.04, x86_64, static | `knode-vX.Y.Z-x86_64-unknown-linux-musl.tar.gz` |
   | `aarch64-unknown-linux-musl` | Ubuntu 24.04, arm64, static | `knode-vX.Y.Z-aarch64-unknown-linux-musl.tar.gz` |

   The glibc builds run on the oldest supported Ubuntu so the binary works with older versions of
   glibc. The static musl builds are for musl systems such as Alpine and for older glibc.
3. **Sign and notarise** the Mac binaries (see below).
4. **Package** each binary with `LICENSE`, `NOTICE` and `README.md` as a `.tar.gz`, with a `.sha256`
   file next to it.
5. **Draft the GitHub Release** for the tag, with every archive, its `.sha256` and one `SHA256SUMS`
   file for all of them. The notes come from the changelog section for that version.

The release stays a **draft** until a maintainer has checked it and publishes it by hand. Nothing is
published automatically.

The Mac job uses macOS 26 and checks out the brand submodule. Its first step checks that all six
signing and notarisation secrets below are set, naming any that are missing, and fails the Mac job
instead of preparing an unsigned Mac release. The Linux jobs do not depend on it: when every Linux
build passes and the Mac job does not, the draft release is still created, with the Linux archives
only and no Mac file at all. Its title ends in "(Linux only, do not publish)" and its notes start
with the same warning. Once the secrets are set, **Re-run failed jobs** on that workflow run: the
Mac job runs again and the same draft gets the Mac builds, a new `SHA256SUMS` and its normal title.
Its notes are kept as they are, edits made by hand in the draft included; only the Linux-only
warning is removed. The workflow never changes a published release. If a Linux-only draft is
published anyway, the Homebrew update refuses it: both `homebrew.yml` in `knode` and the tap's
`bump` workflow stop with an error naming the missing Mac archives. To recover, turn the release
back into a draft with `gh release edit vX.Y.Z --draft=true`, set the secrets, **Re-run failed
jobs** on the release workflow run of that tag, and publish the draft again, which runs the
Homebrew update. GitHub re-runs a workflow run only within 30 days of it; after that, or if the
release should not be withdrawn, release a new patch version instead. Each secret is passed only to
the steps that use it, and no secret value is printed.

The same job builds a universal Release app with Xcode, sets its marketing version from the tag
and its build number from the workflow run, and embeds the `knode` command. The app and the embedded
command are signed with Developer ID, the hardened runtime and a secure timestamp, and the job
checks all three before it notarises and staples the app and checks it with Gatekeeper. `mac/scripts/package-app.sh` verifies the app and
helper versions, both architectures, Developer ID signature and stapled ticket, then creates
`Knode-X.Y.Z.dmg` with an Applications link, LICENSE and NOTICE. The workflow signs, notarises and
staples the DMG too, and computes the checksum **after** its final modification. The image and its
`.sha256` are attached to the draft, and `SHA256SUMS` covers every archive and the DMG.

The local `--allow-adhoc` packaging check is described in the product's `mac/README.md`. It does
not install or launch the app and never runs in the public release workflow. The Developer ID,
notarisation and Gatekeeper steps still need checking with the project's real credentials before
the first release can be published.

## Signing and notarisation

Everything that runs on a Mac is signed with the project's **Developer ID** and notarised by Apple,
so Gatekeeper opens it without warnings.

- **The binary** is signed with `codesign --options runtime --timestamp` (the hardened runtime) and
  sent to `notarytool`. A bare binary cannot be stapled; Gatekeeper checks its notarisation online.
- **The app** is signed with a Developer ID Application certificate, including the `knode` binary it
  carries, notarised, and the ticket is stapled to the app and the `.dmg`, so it opens offline too.
- **Notarisation** uses an App Store Connect API key, not a personal Apple ID password.

Signing material lives only in **GitHub Actions secrets** on the `knode` repository, never in a
repository, an issue or a log ([chapter 4](04-building-in-public.md)):

| Secret | What it holds |
|---|---|
| `MACOS_CERTIFICATE_P12` | The Developer ID Application certificate and its key, as a base64 `.p12` |
| `MACOS_CERTIFICATE_PASSWORD` | The password of that `.p12` |
| `MACOS_SIGNING_IDENTITY` | The identity to sign with, for example `Developer ID Application: Name (TEAMID)` |
| `APPLE_API_KEY_P8` | The App Store Connect API key, as a base64 `.p8` |
| `APPLE_API_KEY_ID` | The key's id |
| `APPLE_API_ISSUER_ID` | The issuer id of the App Store Connect team |

A stable version has no unsigned Mac path: when any of these secrets is missing, the Mac job fails with
a message naming it, and the draft has the Linux builds only. Set all six before pushing its tag, or
before re-running the failed jobs.

**A pre-release with none of the six is a beta of the command**
([decision 0019](decisions/0019-a-beta-of-the-command.md)): the Mac job builds the binaries, signs them
without a certificate and packages them, and makes no app. With some of the six and not all, it fails, as
a stable version does. Publish it as a pre-release, then run the deploy workflow of `web`, so that
`agents.md` and the install page offer it.

The workflow imports the certificate into a temporary keychain. A final step, which runs even when
an earlier one fails, deletes the keychain and any certificate or key file written during the job.
If a certificate or key leaks, revoke it at Apple first, then replace the secret.

## Service clients

The Gmail, Telegram and Slack connectors sign in as Knode's own registered apps. Their client ids
are embedded in release builds from **GitHub Actions secrets** on the `knode` repository; how to
register each service and get the values is in [chapter 8](08-service-registrations.md).

| Name | Kind | What it holds |
|---|---|---|
| `KNODE_GOOGLE_CLIENT_ID` | secret | The OAuth client id of the Google Cloud project's desktop client |
| `KNODE_GOOGLE_CLIENT_SECRET` | secret | That client's secret (not confidential for a desktop client, but kept out of the repository) |
| `KNODE_TELEGRAM_API_ID` | secret | Knode's Telegram `api_id` |
| `KNODE_TELEGRAM_API_HASH` | secret | Knode's Telegram `api_hash` |
| `KNODE_SLACK_CLIENT_ID` | secret | The client id of the Knode Slack app (no Slack secret is needed: PKCE) |
| `KNODE_SLACK_LIMITS` | variable | `marketplace` once the Slack app is listed in the Marketplace; unset before |

The workflow passes them to `cargo build` and `xcodebuild`, where the connectors read them with
`option_env!`, then checks them with `scripts/check-service-clients.sh`, which never prints a
value: before the build, that each is set and has the right shape; after it, that the binaries
embed them. For a stable version a problem fails the job; for a pre-release it is a warning, so
a beta can ship before every service is registered. A connector without its client still works
when the person sets the variable when Knode Service starts.

Developer builds take the same names from `core/.env.services`, a copy of
`core/.env.services.example` that git ignores; the Mac build scripts load it.

## Homebrew

`knodemd/homebrew-tap` holds two files, both pointing at the release assets:

- `Formula/knode.rb`: the `knode` binary, from the per-platform archives (Apple silicon, Intel and
  Linux).
- `Casks/knode.rb`: the Mac app, from `Knode-X.Y.Z.dmg`. It has no `binary` stanza, so it never links
  a second `knode` when the formula is installed.

The tap is updated by a pull request, opened automatically:

1. The release workflow only drafts the release. A maintainer checks the draft and **publishes** it.
2. Publishing runs `.github/workflows/homebrew.yml` in `knode`, which sends a `knode-release`
   `repository_dispatch` with the version to `knodemd/homebrew-tap`. Pre-releases are skipped.
3. The `bump` workflow in the tap downloads the release's `SHA256SUMS`, sets the version and every
   `sha256` in the formula and the cask with `scripts/bump.py`, runs `brew style` and
   `brew audit`, installs and tests the formula on macOS and Linux and the cask on macOS, and opens
   a pull request. It never pushes to `main`. While the release has no `.dmg`, the cask is left as
   it is.

The dispatch needs one secret on the `knode` repository:

| Secret | What it holds |
|---|---|
| `TAP_DISPATCH_TOKEN` | A fine-grained token with "Contents: read and write" on `knodemd/homebrew-tap` only |

Without it, publishing still works and the workflow warns that the tap was not updated. Either way,
the tap's `bump` workflow can be run by hand from its Actions tab with the version. The tap's
repository must allow GitHub Actions to create pull requests.

Before the pull request is merged, it is tested on a Mac:

```sh
brew tap knodemd/tap
cd "$(brew --repository knodemd/tap)" && gh pr checkout <number>
brew reinstall knode && brew test knode
brew audit --strict knode
brew reinstall --cask knode
```

## The download on knode.md

knode.md links to the latest release's `.dmg`, and `knode.md/install` lists every install command.
`https://knode.md/install.sh` (from v0.2) downloads the right archive for the platform from the latest
release and checks it against `SHA256SUMS` before installing. A new install method changes the page and
decision 0007 together.

## Checklist

Before the tag:

- [ ] The milestone's issues are closed or moved to the next one.
- [ ] `main` is green: the core checks and the app build pass.
- [ ] `CHANGELOG.md` has a section for the version, written for people.
- [ ] The version is set in `core/Cargo.toml` and `core/Cargo.lock`, merged through a pull request.
- [ ] For a stable version, the five service-client secrets are set ([Service clients](#service-clients)).

The release:

- [ ] Annotated tag `vX.Y.Z` on the merged commit, pushed.
- [ ] The release workflow passed and signed and notarised the Mac builds (no "not signed" warning).
- [ ] The draft release has every archive, every `.sha256`, `SHA256SUMS` and the app's `.dmg`, and
      its title does not say "Linux only".
- [ ] Download one archive, check it with `shasum -a 256 -c`, and run `knode --version`.
- [ ] On a Mac, `spctl --assess` accepts the app, and the app opens without a warning.
- [ ] Notes reviewed, then the release is published.

After:

- [ ] The tap's `bump` pull request is open (or the `bump` workflow was run by hand), tested, merged.
- [ ] `brew upgrade knode` and `brew upgrade --cask knode` install the new version.
- [ ] knode.md download and install page point at the new version.
- [ ] The milestone is closed and the release is announced.
