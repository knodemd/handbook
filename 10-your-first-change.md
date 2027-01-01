# 10 - Your first change

From nothing to an open pull request.

## What you need

| To work on | You need |
|---|---|
| The core, the `knode` command, Knode Service | [Rust](https://rustup.rs), stable. macOS or Linux |
| The Mac app | A Mac with Xcode 27, and Rust |
| The app for iPhone, iPad and Apple Watch | The same, with the iOS and watchOS platforms of Xcode: `xcodebuild -downloadPlatform iOS` and `watchOS` |
| Documentation, this handbook, the format | A text editor |
| The website | Node. Its README has the commands |

No Apple developer account is needed: local builds are signed ad hoc and run in the simulator.

## Get the code

If you can't push to the repository, fork it first and clone your fork.

```sh
git clone --recurse-submodules https://github.com/knodemd/knode.git
```

Or only what you will work on, which is faster:

```sh
git clone --filter=blob:none --sparse https://github.com/knodemd/knode.git
cd knode
git sparse-checkout set core                       # the core, the command and the service
git sparse-checkout set core mac apple scripts     # or the Mac app
git sparse-checkout set core ios mac apple         # or the app for iPhone, iPad and Apple Watch
git submodule update --init                        # the brand, which the apps need
```

Each app is built from more than its own folder, so leave none of them out.

## Build and test

**The core**, from `core/`. The first time takes some minutes.

```sh
cargo test
cargo clippy --all-targets -- -D warnings
cargo fmt --all --check
```

**The Mac app**, from `mac/`:

```sh
xcodebuild -scheme Knode -destination 'platform=macOS' build test
```

**The app for iPhone and iPad**, from `ios/`, with a simulator you have (`xcrun simctl list devices`):

```sh
xcodebuild -project Knode.xcodeproj -scheme Knode -destination 'platform=iOS Simulator,name=iPhone 18 Pro' test
```

## Try it without touching your own notes

If you use Knode, give what you build a folder of its own, or it opens your real spaces:

```sh
export KNODE_HOME="$(mktemp -d)"    # its settings, its service and its spaces
export KNODE_KEY_STORE=file      # not the keychain
export KNODE_EMBEDDINGS=off      # no download of the search model; not for `cargo test`
cargo run -p knode-cli -- init Test
cargo run -p knode-cli -- search hello
```

## Send it

1. **Find an issue**, or open one that explains the problem. `good first issue` marks the small ones and
   `help wanted` the ones that stand on their own. Say in it that you take it.
2. **Make a branch** from `main`: `fix/empty-map-crash`.
3. **Commit** with [Conventional Commits](https://www.conventionalcommits.org), in English:
   `fix(map): open an empty space`.
4. **Run the checks** above. CI runs them again.
5. **Open the pull request.** Say why, what changed and how you tested it, with `Closes #n`.
   Add a line to `CHANGELOG.md` if people will notice the change, and open another pull request in
   [docs](https://github.com/knodemd/docs) if it changes a command, a tool, an app or the format.

A maintainer answers, and squash-merges it when the checks pass. [How we work](03-how-we-work.md) has the
rules in full, and [Support and security](09-support-and-security.md) where to report a vulnerability, which
is never in an issue.
