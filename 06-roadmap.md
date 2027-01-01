# 6 - Roadmap

Where Knode is and what comes next. Each version is a milestone in the repositories it touches, and
each line below becomes an issue. Dates after v0.1 are set when the version before closes.

## Foundation - done

Brand kit, handbook, licences, knode.md.

## v0.1 - You use it - built

Knode working with Claude Code every day.

**Status:** built and checked end to end with Claude Code. It waits for its first release: signing,
notarisation and Homebrew ([knode#69](https://github.com/knodemd/knode/issues/69)).

- **Format:** draft specification v0: the `.knode` package, `manifest.json`, tables for nodes, links
  and provenance, time-ordered ids (ULID), an example space.
- **Core:** create and open a space; create, read, edit and delete nodes and links; full-text search.
- **Knode Service:** in the menu bar; the only process that opens a space; the app and the agents talk
  to it over a local socket.
- **MCP:** search, read, write, link and recent; installed in Claude Code with one command.
- **Capture:** every Claude Code and Codex conversation becomes a node, with its project and date.
- **Mac app:** open a space, list nodes, read and edit a note, search.
- **CLI:** `knode init`, `knode search`, `knode import`, `knode connect`; the MCP server is `knode mcp`.
- **Distribution:** the `knode` binary with Homebrew; the Mac app with Homebrew and from knode.md,
  signed and notarised, offering to install the `knode` command; every command on knode.md/install.

Done when: it is used for a week straight and Claude finds what was worked out days before.

## v0.2 - Spaces and permissions - built

**Status:** built: several spaces, folders, permissions with agent keys, history and undo, Markdown
out and back with Obsidian, a live Markdown folder, every agent connected and all but Windsurf's
Cascade captured, Linux builds and `install.sh`. Left: checks on real data (an Obsidian vault, real
session files of each agent), Homebrew on Linux, and the release
([knode#69](https://github.com/knodemd/knode/issues/69), the first one, which also carries v0.1 and v0.3).

- **Spaces:** several `.knode` files, switched like Apple Music libraries; create, rename, icon.
- **Folders:** which projects and folders feed each space; capture off per project.
- **Permissions:** per agent and per space: read, write or nothing; each agent has its own key.
- **Capture:** every agent: Gemini CLI, Cursor, Copilot CLI, OpenCode, Amp, Windsurf, Cline, Aider.
- **Markdown:** `.knode` to Markdown and back; import an Obsidian vault; an optional live folder of
  `.md` files, written out from the space.
- **History:** every change kept; undo, and see who changed what.
- **Linux:** the `knode` binary for Linux, with Homebrew and `install.sh`.

Done when: a work agent sees nothing personal, and an Obsidian vault goes in and out unchanged.

## v0.3 - Map and import - built

**Status:** built: graph, canvas and typed links in the Mac app; attachments; editing together with
Loro; search by meaning and hybrid search in the app, Knode Service, MCP and the CLI; every importer in
`knode import`; the Markdown folder both ways; musl builds for Linux. Left: Readwise through its API,
checks against real exports, and the release ([knode#69](https://github.com/knodemd/knode/issues/69)).

- **Map:** graph and canvas with saved positions; typed links and backlinks.
- **Search:** local semantic search (a small model and sqlite-vec) and hybrid search for agents.
- **Import:** Claude, ChatGPT, Gemini and Perplexity exports; Apple Notes, Bear, Notion, Evernote;
  PDF, web pages, Kindle and Readwise.
- **Import chats and mail:** WhatsApp ([knode#222](https://github.com/knodemd/knode/issues/222)), Telegram Desktop ([knode#223](https://github.com/knodemd/knode/issues/223)) and Slack workspace
  ([knode#224](https://github.com/knodemd/knode/issues/224)) exports; Gmail through Google Takeout and Apple Mail ([knode#225](https://github.com/knodemd/knode/issues/225)).
- **Together:** you and your agents editing one note at once, merged with Loro.
- **Markdown folder both ways:** edits made in the live `.md` folder come back into the space.
- **Attachments:** images, PDFs and files inside the space.

Done when: everything already written comes in and is found by meaning, not by words.

## v0.4 - Capture life - built

Sources that bring chats, mail, meetings, calendar, messages and personal media into a space by
themselves, on the device (decisions [0010](decisions/0010-sources-and-plugins.md),
[0011](decisions/0011-meetings-on-the-device.md) and [0013](decisions/0013-live-connectors.md)).

**Status:** built: every source below, in the Mac app and in `knode sources`; recordings written by
models that run on the device and tell the voices apart. Left: checks with real accounts, and the
registrations of Knode with Telegram, Google and Slack
([knode#301](https://github.com/knodemd/knode/issues/301),
[knode#302](https://github.com/knodemd/knode/issues/302),
[knode#303](https://github.com/knodemd/knode/issues/303)): until then a build without them shows
Telegram and Slack as coming soon, and Gmail comes in through Apple Mail or an app password.

- **Sources:** one interface for importers and connectors, switched on per space in Settings >
  Sources ([knode#226](https://github.com/knodemd/knode/issues/226)), with connect, pause and
  exclude in the app and `knode sources` in the CLI ([knode#299](https://github.com/knodemd/knode/issues/299)).
- **Live chats and mail:** connect once and what is new arrives by itself, through the v0.3
  importers. On the Mac, read-only: Apple Mail with every account added to it
  ([knode#294](https://github.com/knodemd/knode/issues/294)), WhatsApp for Mac
  ([knode#295](https://github.com/knodemd/knode/issues/295)) and iMessage
  ([knode#232](https://github.com/knodemd/knode/issues/232)). Through official APIs, on Linux too:
  Telegram ([knode#296](https://github.com/knodemd/knode/issues/296)), Gmail by IMAP and Sign in
  with Google ([knode#297](https://github.com/knodemd/knode/issues/297)) and Slack as a Marketplace
  app ([knode#298](https://github.com/knodemd/knode/issues/298)).
- **Calendar:** events through EventKit, linked to the notes and meetings they belong to ([knode#227](https://github.com/knodemd/knode/issues/227)).
- **Meetings:** recorded on the device with a visible indicator and consent per meeting
  ([knode#228](https://github.com/knodemd/knode/issues/228)), transcribed on the device ([knode#229](https://github.com/knodemd/knode/issues/229)) and summarised on the device into a linked note
  with decisions and action items ([knode#230](https://github.com/knodemd/knode/issues/230)).
- **Voice Memos:** new memos brought in as they happen
  ([knode#231](https://github.com/knodemd/knode/issues/231)).
- **Granola:** for people who already record with it, its meetings come in with their summary and
  transcript ([knode#460](https://github.com/knodemd/knode/issues/460)).
- **Personal media:** photos, videos and audio added to a space with the original kept
  ([knode#236](https://github.com/knodemd/knode/issues/236)), audio and video transcribed ([knode#237](https://github.com/knodemd/knode/issues/237)), photos read with OCR and on-device labels,
  with date and place as properties ([knode#238](https://github.com/knodemd/knode/issues/238)), and the Photos library for chosen albums
  ([knode#239](https://github.com/knodemd/knode/issues/239)).
- **Storage:** a storage view per space and limits for large files, counted in sync and Knode
  Cloud ([knode#241](https://github.com/knodemd/knode/issues/241)).

Done when: a WhatsApp message, an email and a Telegram message arrive within a minute without
exporting anything; a meeting, a voice memo and a whiteboard photo are found by what was said or written
in them, and nothing left the device.

## v0.5 - Sync and iPhone - built

**Status:** built: sync through iCloud, a folder or a server; the app for iPhone and iPad, and the one
for Apple Watch. Left: the App Store, and checks on real devices
([knode#33](https://github.com/knodemd/knode/issues/33)).

- **Sync:** Loro updates between devices, never the database itself.
- **iCloud:** free, through CloudKit, for Mac, iPhone and iPad.
- **iPhone and iPad:** read, search and edit; save from the share sheet.
- **In-person meetings:** record on the iPhone into a space, with the same consent rules as on the
  Mac ([knode#240](https://github.com/knodemd/knode/issues/240)).
- **Apple Watch:** record a voice note or a conversation from the wrist; the iPhone turns it into
  text ([knode#461](https://github.com/knodemd/knode/issues/461)).

Done when: a note written on the Mac is on the iPhone at once.

## v0.6 - Knode Cloud, remote access and teams - in progress

**Status:** in: the server, that anyone can host, with end-to-end encryption; shared spaces with roles;
read-only links; remote access for agents, which reaches the person's Mac through Tailscale. Left: the
repository of the server, which opens with the first release; Knode Cloud run by us, with its
payments; and answers when every device is off.

- **Knode Cloud:** a Rust server with accounts, sync and end-to-end encryption (`cloud`)
  ([decision 0014](decisions/0014-sync-cloud-and-remote-access.md)).
- **Remote access for agents:** Claude on the phone, claude.ai and other remote agents use Knode
  through a remote MCP connector: mode A asks the person's Mac through a relay that cannot read
  anything; mode B, switched on per space, answers from Knode Cloud when every device is off.
- **Sharing:** read-only links, shared spaces and team spaces with roles and admin
  ([decision 0015](decisions/0015-teams.md)).
- **Payments:** Knode Cloud subscription, personal and per team.

Done when: the server cannot read a synced note, Claude on the phone finds it by asking, and two
people edit one space, each from their own device.

## Later

Not scheduled, and not assigned to anyone, until v0.6 is done
([decision 0018](decisions/0018-one-maintainer.md)). The versions below keep their order.

- **Web app:** app.knode.md ([knode#41](https://github.com/knodemd/knode/issues/41)), with the core in
  WebAssembly ([knode#39](https://github.com/knodemd/knode/issues/39)) and the same encryption. Both
  issues are closed until then, as those of [After v1.0](#after-v10) are.

### v0.9 - Public beta

- **Quality:** search 10,000 nodes in under 10 ms; no data loss under stress tests.
- **Security:** a review of the encryption and the server.
- **Onboarding:** create a space, connect your agents, import.
- **Format:** specification 1.0 frozen and published.
- **Libraries:** published on their own: crates.io, a Swift package and npm.
- **Documentation:** knode.md/developers covers the format, MCP, CLI and libraries.

Done when: ten people use it for a week without help and without losing anything.

### v1.0 - Launch

The Mac app through Homebrew and knode.md, the iPhone app on the App Store, Knode Cloud open.

Done when: anyone installs it, connects their agents and starts in five minutes.

### After v1.0

Not scheduled. Their issues are closed as not planned, so the open ones are only what is being done. Each
is opened again when its turn comes, or when someone wants to take it: say so in the issue.

- **Plugins:** an API in the core, run in WebAssembly and sandboxed
  ([knode#61](https://github.com/knodemd/knode/issues/61)), with `plugin-template` and a `plugins` registry
  ([knode#62](https://github.com/knodemd/knode/issues/62)). Plugins implement the same source interface as
  built-in sources.
- **Plugin sources:** a browser highlights extension
  ([knode#234](https://github.com/knodemd/knode/issues/234)), and podcast and video transcripts
  ([knode#235](https://github.com/knodemd/knode/issues/235)).
- **Integrations:** Raycast ([knode#63](https://github.com/knodemd/knode/issues/63)), Obsidian
  ([knode#64](https://github.com/knodemd/knode/issues/64)) and VS Code
  ([knode#65](https://github.com/knodemd/knode/issues/65)).
- **Platforms:** Android ([knode#66](https://github.com/knodemd/knode/issues/66)) and Windows
  ([knode#67](https://github.com/knodemd/knode/issues/67)), native on the same core.
- **Windsurf's conversations** ([knode#280](https://github.com/knodemd/knode/issues/280)), if Windsurf
  offers a copy that can be read.
