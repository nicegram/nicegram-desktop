# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Canonical instructions live in AGENTS.md + REVIEW.md

**`AGENTS.md` is the repository-wide source of truth** for build system, coding
style, API usage, `.style` UI system, localization, and RPL. **`REVIEW.md`** holds
the mechanical style/formatting rules the review pass enforces. Read both before
touching C++. This file does **not** repeat their content — it adds the big
picture that only emerges from reading across the tree: what this fork is, what it
adds on top of upstream, where those additions live, and how the autonomous
dev workflow drives changes here.

## What this repository is

A **private fork of Telegram Desktop (`tdesktop`, C++/Qt 6)** maintained by
Appvillis (the Nicegram team). `origin` is `github.com/nicegram/nicegram-desktop`,
working branch `dev`. It tracks upstream tdesktop and layers proprietary product
features on top. Notes that matter:

- **No "nicegram" branding strings in source** — the code reads as stock
  tdesktop. Identify fork code by *feature*, not by a brand grep.
- **Own version scheme.** `Telegram/build/version` and `changelog.txt` use a
  fork-local sequence (currently `7.0.1`) that does not match upstream tdesktop
  versions of the same date. Changelog dates are `DD.MM.YY`.
- **Upstream `README.md` and `docs/building-*.md` are unmodified** and point at
  `telegramdesktop/tdesktop`. Treat them as generic tdesktop build docs, not
  fork-specific truth. The real build entry points are below.

### The custom features REQUIRE a custom MTProto backend

This is the single most important architectural fact. The fork's flagship
features are **not** third-party HTTP integrations — they are new **MTProto TL
methods** added to `Telegram/SourceFiles/mtproto/scheme/api.tl` (marked
`// LAYER 228`), served by an Appvillis-operated Telegram backend. There is **no
OpenAI/Gemini/Anthropic client code** anywhere; "AI" goes over MTProto like any
other API call. Custom TL namespaces/constructors added by the fork:

- **AI compose** — `messages.composeMessageWithAI`, `messages.composeRichMessageWithAI`,
  the `aicompose.*` method namespace (tone CRUD: `createTone`/`updateTone`/
  `saveTone`/`deleteTone`/`getTone`/`getTones`/`getToneExample`), `AiComposeTone`,
  `messageEntityDiffInsert/Replace/Delete`, `webPageAttributeAiComposeTone`,
  `updateAiComposeTones`.
- **Communities** — `community`/`communityFull`/`communityForbidden`, the
  `communities.*` method namespace, `CommunityPeer`, `dialogCommunity`,
  `notifyCommunity`, `messageActionChangeCommunity`, and `linked_community_id`
  fields grafted onto `user`/`channel`.
- **Ephemeral / invisible bot messages** — `ephemeral.*` methods
  (`sendMessage`/`deleteMessage`/`reportMessage`/`getCallbackAnswer`),
  `ephemeralMessage`, `updateNew/Edit/DeleteEphemeralMessage(s)`, `reply_to_ephemeral`.
- **Rich messages** — `InputRichMessage` used by the rich editor and by
  `composeRichMessageWithAI`.

When adding to these features you will usually touch `api.tl` (regenerated types),
a `data/`/`api/` layer, and UI. Any client change that expects a new TL method to
exist depends on the backend shipping it too.

## Build & run

The configured build directory is `out/`. The canonical build command (used by
the `/task` and `/implement` workflows) is:

```
cmake --build ./out --config Debug --target Telegram
```

**Always build Debug — never Release** (Release is extremely heavy and not needed
for testing). If `out/` is not configured yet, configure first with your
`api_id`/`api_hash` (see `docs/api_credentials.md`):

- **macOS**: `cd Telegram && ./configure.sh -D TDESKTOP_API_ID=... -D TDESKTOP_API_HASH=...`,
  then build via `out/Telegram.xcodeproj` in Xcode (set `export QT=6.8`). Full
  build needs ~55 GB free.
- **Linux / devcontainer**: build through the CentOS Docker env —
  `Telegram/build/docker/centos_env/build_debug.sh` (see `.devcontainer.json`,
  image `tdesktop:centos_env`).
- **Windows (primary CI/dev target)**: Visual Studio 2022 from the matching
  Native Tools prompt; the built binary is `out/Debug/Telegram.exe`. AGENTS.md
  documents the `L:\Telegram\...` layout and the Codex-on-WSL workflow.

**Build-failure hard stop:** on file-lock errors (`C1041`, `LNK1104`, "cannot open
… .exe", access denied) do **not** retry or delete — a running `Telegram.exe`/
debugger holds the file. Stop and ask the user to close it (AGENTS.md → Troubleshooting).

There is **no unit-test suite** as the primary gate. Correctness is verified by
running the Debug build against a **golden test account in portable mode** —
see the dev workflow below.

## Architecture: upstream layout + where the fork lives

`Telegram/SourceFiles/` follows the standard tdesktop layout — `api/` (MTProto
wrappers, `apiwrap.*`), `data/` (session data models), `history/` (chat + compose
area), `dialogs/`, `info/`, `boxes/` (modal dialogs), `settings/`, `ui/` (widgets
+ `.style`), `window/`, `media/`, `mtproto/`, `platform/`, plus `iv/` (Instant
View), `editor/` (image editor), `tde2e/` (call E2E). ~2.7k `.cpp`/`.h` files;
15 desktop-app submodules under `Telegram/lib_*` and `Telegram/ThirdParty/` (see
`.gitmodules`). The fork's custom code concentrates in these areas:

### AI compose ("AI Editor" — Translate / Style / Fix)
Client sends text over MTProto; server returns transformed text + an edit diff.
Custom **tones** (reusable prompt styles) are user-created, shareable via
`tone://` links, and bindable to an in-place apply hotkey. No external LLM.
- API: `api/api_compose_with_ai.{cpp,h}` (`ComposeWithAi`, diff parsing,
  `TriggerAiApplyInPlace`); data/cache: `data/data_ai_compose_tones.{cpp,h}`.
- UI: `boxes/compose_ai_box.*`, `boxes/create_ai_tone_box.*`,
  `boxes/preview_ai_tone_box.*`, `boxes/create_ai_box.*`;
  button widget `history/view/controls/history_view_compose_ai_button.*` +
  `ui/controls/compose_ai_button_factory.*`; tooltip
  `history/view/controls/history_view_compose_ai_tooltip.*`.
- Hooks: compose area (`history/history_widget.cpp`,
  `history/view/controls/history_view_compose_controls.cpp`), caption editors
  (`boxes/edit_caption_box.cpp`, `boxes/send_files_box.cpp`), IV editor
  (`iv/editor/iv_editor_box.cpp`).
- Toggles: `base::options` flags `"hide-ai-button"` and `"ai-apply-tone-slug"`;
  shortcut `ComposeAiApplyInPlace` (`core/shortcuts.h`); surfaced in
  `settings/settings_experimental.cpp` and `settings/sections/settings_shortcuts.cpp`.
- Lang: ~72 `lng_ai_*` keys in `Telegram/Resources/langs/lang.strings`.

### Rich Text Editor — built inside `iv/` (Instant View), the largest custom area
A block-based WYSIWYG editor for rich messages with media, tables, and LaTeX math.
- Editor: `iv/editor/` (16 files) — `iv_editor_session.*` (lifecycle;
  `ShowComposeBox`/`ShowEditBox`; premium/permission gating
  `CheckRichMessagesPremium`/`CanAuthorRichMessages`), `iv_editor_widget.*`,
  `iv_editor_state.*`, `iv_editor_box.*`, `iv_editor_clipboard.*`, toolbar/text-entity files.
- Layout/render + parsing: `iv/markdown/` (66 files) — article layout/paint,
  media blocks (`iv_markdown_media_block.*`), math
  (`iv_markdown_math.*`, `iv_markdown_math_renderer.*`, `iv_markdown_microtex.*`
  backed by the **MicroTeX** submodule), native-block prep.
- Wire format: `iv/iv_rich_message_serializer.*` (RichPage ↔ `InputRichMessage`);
  editing hook `api/api_editing.cpp` (`richMessage` param); compose-area draft
  preview `history/view/controls/history_view_rich_draft_preview.*`.
- Style: `iv/iv.style`.

### Communities (grouped collections of chats)
- Data model: `data/data_community.{cpp,h}` (`CommunityInfo`, linked peers,
  collapsed-in-dialogs state, a `Dialogs::MainList` for the grouped view).
- UI: `info/community/` and `info/community_requests/`; dialogs-list integration
  (`dialogCommunity`/`inputDialogPeerCommunity`). ~128 `lng_community*` keys.

### Ephemeral / invisible bot messages
- `data/components/ephemeral_messages.{cpp,h}` (`EphemeralMessages` manager;
  per-`History` storage; `ephemeralId` distinct from `msgId`); send/receive via
  `api/api_sending.cpp` + `api/api_updates.cpp`.

### Text recognition (OCR) in the media viewer
- `media/view/media_view_recognition_selection.{cpp,h}` (selection over recognized
  regions) driven by platform backends `platform/{win,linux,mac}/text_recognition_*`
  (macOS uses the system Vision framework); rendered by the media overlay widget.

## The autonomous AI-agent development workflow

This repo is set up for **agent-driven, tested implementation**. The workflow is
harness-neutral (Claude Code slash commands in `.claude/commands/`, Codex skills
in `.agents/skills/`, shared protocol in `.agents/shared/test-loop.md`).

- **`/task <desc>`** — multi-phase implementation of one change via fresh subagent
  spawns (context → plan → assess → implement → build → 3-round review). State
  lives under `.ai/<project>/` (`about.md` blueprint, per-task `a/`,`b/`… folders
  with `context.md`/`plan.md`/`review*.md`).
- **`/implement <desc|project|tasks-file>`** — the tested superset of `/task`:
  splits work into independently-testable tasks (`.ai/<project>/implementing.md`)
  and drives each through an isolated per-task runner that also runs the
  **test loop** to approval. Resumable; runs sequentially in one checkout.
- **`/reflect [project]`** — diffs the agent's staged work vs the user's unstaged
  corrections and distills any general lesson into AGENTS.md or REVIEW.md (with
  approval). This is how the guideline files stay authoritative — keep them lean.
- **`/release [version] [beta]`** — generates the `changelog.txt` entry from
  commits, runs `set_version`, and commits. Version numbers are shared across
  beta/stable (a beta "uses up" its number). **`/icon`** — SVG icon generation.

**Autonomous testing model (`.agents/shared/test-loop.md`).** After an impl is
committed, a test-author subagent writes a throwaway `#ifdef _DEBUG` overlay,
launches the Debug build with `-testagent` (suppresses the Abort/Retry/Ignore
dialog; turns asserts/hangs into a diagnosable crash report), drives an in-app
debug overlay, and adversarially checks screenshots/logs. Verdicts:
`APPROVED` / `TEST_FLAW` (fix overlay) / `IMPL_BUG` (fix impl, new attempt) /
`BLOCKED`. Overlays are never committed; the checkout resets to the impl commit.

**Golden test account (portable mode).** The Debug build runs portable out of
`out/Debug/`. `test_TelegramForcePortable` is the read-only golden auth folder
(user-prepared; its absence is a hard launch gate); `TelegramForcePortable` is the
live copy recreated each run; `real_TelegramForcePortable` preserves the user's
real data. Never modify the golden folder; never issue account-fatal calls
(logout / session termination / account deletion) against the test account.

## Non-obvious gotchas (beyond AGENTS.md/REVIEW.md)

- **Commits read like upstream history.** Concise plain-language subject
  (~50–60 chars); no body unless needed; **never** add `Co-Authored-By:` or any
  tool/attribution trailer, and no `Autotask:`/attempt markers. (Overrides the
  default assistant-attribution behavior — pass this to any committing subagent.)
- **Local-storage serialization is append-only.** `Core::Settings` and
  `Main::SessionSettings` use sequential `QDataStream`; new fields go at the **end**,
  guarded by `!stream.atEnd()` with a default. Prefer the KV `writePref`/`readPref`
  facility for simple flags. Inserting mid-stream breaks older saves.
- **Line endings:** LF in WSL/Linux checkouts, CRLF only for native Windows;
  never write UTF-8 with BOM.
- **`.ai/` is agent scratch state**, not shipped code. It is currently empty
  (no in-flight projects committed).
- **Open defects live in `docs/known-issues.md`** — a register of audited
  fork-feature bugs (severity, `file:line`, trigger, fix) plus the areas already
  verified sound. Check it before touching a feature area; when you fix an entry,
  remove it. Notable open items: a crash in ephemeral `sendMedia` (missing peer
  guard), silent data loss in the rich editor's `appendInsertedTrailingText`, and a
  remote DoS via unbounded LaTeX nesting in the MicroTeX bridge.
