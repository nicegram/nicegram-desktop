# Known issues — fork feature code

Register of open defects in the **fork-specific feature code** (the proprietary
layer on top of stock tdesktop), plus the areas that were audited and found
sound. Complements the feature map in `CLAUDE.md`; it does not cover upstream
tdesktop code.

- **Source:** read-only audit, 2026-07-18, of the fork feature surface (~85k LOC
  across AI compose, Communities, Ephemeral, Rich editor `iv/`, OCR) — the custom
  `// LAYER 228` TL in `api.tl` plus the file tree listed in `CLAUDE.md`.
- **Scope note:** there is no git divergence to diff against in this checkout —
  HEAD is a direct ancestor of `telegramdesktop/tdesktop dev`, and fork commits are
  authored to read like upstream. "Fork code" is therefore identified by *feature*,
  not by diff.
- **Status:** none of the findings below have been fixed yet. No code was changed
  by the audit. When you fix one, delete its row (or move it to a CHANGELOG).

## Summary

| Severity | Count |
|----------|------:|
| Critical | 1 |
| High     | 4 |
| Medium   | 4 |
| Low      | 22 |
| Nit      | 13 |

Dominant class is **silent degradation** (swallowed `.fail()` handlers, data loss
with no error, unvalidated edge cases) rather than crashes. No use-after-free or
memory-safety defects were found in the largest subsystems (IV editor 33k LOC, IV
markdown 43k LOC).

## Critical

### C1 — Ephemeral: null-deref crash sending media with a command caption
- **`Telegram/SourceFiles/data/components/ephemeral_messages.cpp:475`** (via
  `findCommandBot` at `:426`).
- `sendMedia()` calls `findCommandBot(history->peer, caption)` **without** the
  `isChat() || isMegagroup()` guard that every other caller uses. For a user or
  broadcast-channel peer `asMegagroup()` returns `nullptr` → `nullptr->mgInfo`
  dereference.
- **Trigger:** send any photo/sticker/GIF/file whose caption starts with a
  slash-command (e.g. `/start`) to a private chat or a channel.
- **Fix:** early-return `false` from `sendMedia` (or `nullptr` from
  `findCommandBot`) when `!peer->isChat() && !peer->isMegagroup()`, mirroring the
  guard in `wouldSend`/`hasEphemeralCommand`.

## High

### H1 — IV rich editor: silent data loss when inserting a block mid-paragraph
- **`Telegram/SourceFiles/iv/editor/iv_editor_state.cpp:5850,5858`**
  (`appendInsertedTrailingText`).
- `reuseOrInsertParagraph(insertAt + count)` reuses the existing following
  paragraph and then `target->text = std::move(text)` overwrites its content
  instead of inserting a fresh paragraph.
- **Trigger:** document `[ParagraphA(multi-line), ParagraphB]`, cursor mid-line in
  A (so `context.after` is non-empty), insert a block (Divider/Blockquote/Code/
  Heading) → ParagraphB's text is destroyed. Passes `ValidateRichMessage`, commits
  with no error.
- **Fix:** force insertion of a new paragraph (don't reuse), or prepend `text` to
  the existing paragraph rather than assigning over it.

### H2 — IV markdown: remote DoS via unbounded LaTeX nesting
- **`Telegram/SourceFiles/iv/markdown/iv_markdown_microtex.cpp:280`**.
- Untrusted LaTeX (up to 64 KB/formula, **no nesting-depth limit**) is passed to
  the recursive-descent `tex::LaTeX::parse`. A stack overflow is not a C++
  exception, so the surrounding `try/catch` does not catch it.
- **Trigger:** receive a rich message / IV page containing a deeply nested formula
  (`\frac{`×N, `{{{…}}}`, `^{^{^{…}}}` with N in the thousands, still < 64 KB) →
  one-message process crash.
- **Fix:** cheap pre-scan of brace/subscript/superscript/`\begin` nesting depth
  (reject above ~64–128) before `parse`; consider lowering `maxFormulaBytes`.

### H3 — OCR: photo recognition selection is offset/scaled
- **`Telegram/SourceFiles/media/view/media_view_recognition_selection.cpp:39`**
  (renderers `media_view_overlay_opengl.cpp:1244`, `_rhi.cpp:1324`).
- For photos, OCR runs on the `Large` image (capped at 2560px) but the selection
  and hit-test scale is derived from `_staticContent` at display size. They match
  only when `Large` == full/display size. The document path is self-consistent.
- **Trigger:** open any photo whose full size differs from its Large image (very
  common), toggle OCR → highlight boxes and click/drag hit-testing land on the
  wrong text.
- **Fix:** scale `item.rect` by `staticContent_logical / recognized_logical`, or
  normalize the photo OCR input to the same size the document path uses.

### H4 — Communities: request row stuck permanently on RPC failure
- **`Telegram/SourceFiles/info/community_requests/info_community_requests_widget.cpp:1111`**.
- `performNow` removes the action from `_pending` and sets `stage=Performed`
  before the RPC; the `.fail()` handler only shows a toast and never calls
  `setPending(false)`, and the `PendingAction` is already gone, so the greyed-out,
  disabled row can never recover until the box is reloaded.
- **Trigger:** approve/decline a request while offline or on any server error.
- **Fix:** in the fail lambda, reset the row —
  `if (const auto row = delegate()->peerListFindRow(id)) static_cast<Row*>(row)->setPending(false);`.

## Medium

### M1 — Communities: minimal peer update unlinks the community
- **`Telegram/SourceFiles/data/data_session.cpp:689,1121`**.
- `setLinkedCommunityId(value_or_empty())` is outside `if (!minimal)`.
  `linked_community_id` is optional and absent from min-constructors, so any
  minimal peer update (e.g. a message author from an unrelated chat) sets it to 0
  and tears the history out of the grouped list until the next full fetch.
- **Fix:** guard the call with `if (!minimal)`. (Adjacent upstream
  `linked_monoforum_id` uses the same unguarded pattern, but for a fork-critical
  field this is a real risk.)

### M2 — Rich serializer: `AuthorDate` block fails the whole serialization
- **`Telegram/SourceFiles/iv/iv_rich_message_serializer.cpp:1648`**.
- `BlockKind::AuthorDate` has no serialize case → `FailedSerializeBlock()`, but
  normalization keeps it (marked "meaningful" when `date != 0`), so
  `SerializeInputRichMessage` returns Failed.
- **Trigger:** edit a rich page that contains an `AuthorDate` block (produced by
  `ParseRichPage` from an incoming/cloud RichMessage) → the cloud draft silently
  won't save, edit shows a generic toast, unrecoverable.
- **Fix:** drop `AuthorDate` in normalization (`value.reset()`) or make
  `BlockHasOwnMeaningfulContent` return false for it.

### M3 — AI compose: tone edit Save has no error handler
- **`Telegram/SourceFiles/boxes/create_ai_tone_box.cpp:632`**.
- `EditAiToneBox` calls `aiComposeTones().update(...)` with a `done` callback but
  no `fail` handler (unlike the create path, which handles `TONES_SAVED_TOO_MANY`
  and generic errors).
- **Trigger:** edit a tone, Save while offline / on server rejection → the box
  hangs, no feedback.
- **Fix:** pass a `crl::guard(box, ...)` fail handler mirroring create.

### M4 — AI compose: `deleteTone` swallows all errors
- **`Telegram/SourceFiles/data/data_ai_compose_tones.cpp:212`**.
- `remove()` sends `deleteTone` with an empty `.fail([]{})`; `refresh()` runs on
  success only and the confirm box is already closed before the RPC resolves.
- **Trigger:** delete an owned tone on a network failure → no feedback, local list
  out of sync.
- **Fix:** report via toast / accept an optional fail callback like the other CRUD
  methods.

## Low

| Feature | Location | Problem → fix |
|---------|----------|---------------|
| Ephemeral | `ephemeral_messages.cpp:600` | Local-media adopt skipped when `updateNew` is deferred to `_pending` → bubble flicker/re-create. → don't destroy local while `_convertLocalMediaTarget` is armed. |
| Ephemeral | `ephemeral_messages.cpp:600` | Single shared `_convertLocalMediaTarget` slot, no history/random_id match → wrong local adopted if server reorders replies. → match on `random_id`. |
| AI compose | `api_compose_with_ai.cpp:161` | `tones.resolve(slug)` fires `getTone` per call, no dedup/cancel → hotkey/link spam queues RPCs, applies stale result. → store/cancel request id, coalesce. |
| AI compose | `compose_ai_box.cpp:2039` | Background `refresh()` while the style menu is open can reorder rows → right-click hits a different tone. → freeze index→tone at menu-open. |
| AI compose | `api_compose_with_ai.cpp:302` | Raw MTProto error type (`FLOOD_WAIT_30`, …) shown to user (also `preview_ai_tone_box.cpp:498,624`, `create_ai_box.cpp:644`). → map to localized message. |
| Communities | `info_community_requests_widget.cpp:1301` | Header/button counts use `max(count,1)` → "1 request" after the last is handled. → drop the floor / hide the bar at zero. |
| Communities | `data_community.cpp:109` | `CommunityInfo::_chatsList` invariant unenforced: history holds a raw back-ptr; dangling if the community is ever destroyed first. → null `_communityInfo` in `~CommunityInfo`. |
| Rich serializer | `iv_rich_message_serializer.cpp:596` | `text.mid(pos,1)` fallback splits surrogate pairs (astral emoji) → malformed UTF-16 on the wire. → advance by a full code point. |
| Rich serializer | `iv_rich_message_serializer.cpp:1739` | `noautolink` flag never set though the TL declares it → lost on every send/edit/draft. → thread the bit from `RichPage`. |
| OCR | `media_view_recognition_selection.cpp:102` | `_boundsCache` invalidated on image `cacheKey` but not on `_result` change → latent stale per-char bounds. → add a result generation counter to the key. |
| OCR | `text_recognition_mac.mm` | Vision error silently discarded → a failing backend is invisible in diagnostics. → log `error.localizedDescription`. |
| IV lifecycle | `iv_editor_session.cpp:139` | Static `ComposeThreads()` keyed on raw `Main::Session*`, never purged + inserts on read → after logout/login pointer reuse aliases a stale entry; unbounded growth. → erase entries on `sessionDataAboutToBeCleared`; lookup without insert. |
| IV lifecycle | `iv_editor_session.cpp:1083` | Edit-from-field closes with no confirm and no draft save → silently discards edits (context-menu edit does confirm). → call `showCloseConfirmation()` when changed. |
| IV lifecycle | `iv_editor_session.cpp:4427` | `ShowEditFromFieldBox` has no own gate; relies on callers. → gate inside for defense-in-depth. |
| IV widget | `iv_editor_widget.cpp:9336` | Shift+Up/Down at last node commits the field + repositions selection but returns `false` → event falls through, cursor jumps with no visible selection. → return `true` after commit. |
| IV widget | `iv_editor_widget.cpp:11224` | Dead Structural→Text branch would build a selection at segment `-1` if the invariant is ever broken. → explicit `dragSegment >= 0` guard. |
| IV state | `iv_editor_state.cpp:9570` | Empty-titled table has a text node but no boundary step → forward-delete/navigation from the empty title is a dead no-op. → emit the step unconditionally. |
| IV state | `iv_editor_state.cpp:4459` | `plannedFocus` computed with pre-erase (stale) indices → usually misses; `postMutationFocus` saves it. → recompute after rebuild. |
| IV markdown | `iv_markdown_article_layout_blocks.cpp:4332` | Cell uses clamped `column` for `columnLefts` but unclamped for `TableSpanWidth` → cell collapses when `cell.column >= count` (no crash). → pass clamped column. |
| IV markdown | `iv_markdown_article_paint.cpp:3234` | `break` below clip skips `AdvanceRevealLinesForBlock` for lower blocks → transient reveal-band mis-index. → only `break` when `!context.reveal`. |
| IV markdown | `iv_markdown_prepare.cpp:249` | Formula cache grows unbounded across repeated paragraph edits (orphaned slots) → memory leak over a long session. → rebuild cache from the current tree. |
| IV markdown | `iv_markdown_history_view_media.cpp:367,821` | Latent: media-block ctor calls `_host->view()` with no `alive()` guard (safe today — built synchronously). → guard with `if (_host->itemAlive())`. |

## Nit

- `iv_markdown_article_layout_structure.cpp:2088…2376` — 5× `Expects(bottom.has_value())`: defense-in-depth, **unreachable** in the fresh-layout path (verified). Originally mis-flagged CRITICAL; downgraded.
- `ephemeral_messages.cpp:172` — delete silently dropped when the history is unloaded; harmless. Worth a comment.
- `iv_editor_state.cpp:1545` — dead ternary in `commitCheckedMutation` (both branches = `FullRebuild`).
- `iv_editor_state.cpp:3566` — `splitTableCell` inserts identical empty cells in reverse visual order (semantically invisible).
- `iv_editor_widget.cpp:12048` — "resume from anchor" lost on release outside the field band; matches the commit's intent, fix optional.
- `iv_editor_toolbar_pill.cpp:106` — `radius = pill.height()/2` guards the outer height, not `pill.height()` (always > 0 in practice).
- `iv_markdown_history_view_media.cpp:1027` — `%`/`+` precedence in `stepActiveIndex` is correct only for `delta = ±1`.
- `iv_markdown_prepare_formulas.cpp:172` — a fresh `MathRenderer()` per incremental measure → cold cache on every keystroke touching a formula.
- `text_recognition_mac.mm:38` — `CIImage *image` shadows the `QImage &image` parameter.
- `media_view_recognition_selection.cpp:27` — `_result`/`_image` dereferenced without a null guard (safe: `setSources` runs in the ctor).
- `data_channel.cpp:280` — `collapsedChanged()` runs on the initial `Flag::Community` transition (redundant relist, idempotent).
- `api_editing.cpp:619` — empty serialization error indistinguishable from a server error; not a bug (empty content is caught upstream as `EmptyContent`).
- `data_ai_compose_tones.cpp:33` — no correctness issue; `parseTone` / hash flow / pending-refresh coalescing are correct.

## Audited and found sound

Do not re-chase these — they were checked against their worst-case failure modes
and hold:

- **Branding:** 0 `nicegram`/`appvillis` strings in source.
- **AI diff application:** server offsets/lengths clamped with `std::clamp`,
  monotonic; `old_text` is display-only. No OOB.
- **AI async lifetime:** weak-ptr + request token, cancel on teardown
  (`CreateAiBox` fix `fb0faa9eba` is complete).
- **Ephemeral ID model:** `ephemeralId` (int32) never mixed with `MsgId` (int64);
  `_pending` force-drained, `pruneOld` bounds growth.
- **Communities:** the pinned-chat grouping-toggle and uninitialized-fields fixes
  are correct; all `communities.*` RPCs have `.fail()`; `unlinkStale` iterates a
  `base::duplicate` copy.
- **Rich serializer:** media referenced by server id (not index) — no parallel-
  vector desync; full `.fail()` coverage with `FILE_REFERENCE_*` retry.
- **OCR:** async UAF guarded (weak + `stillSame`); rotation, zero-size divide,
  Win/Linux stub degradation all handled.
- **IV markdown layout/paint/selection:** parser↔layout desync → `nullopt` → full
  relayout; all index/geometry/division sites bounds-checked; RTL geometry guarded.
- **IV editor widget:** no memory-safety defects — every mutation through
  `recordMutationTransaction`, pointers re-looked-up in deferred callbacks,
  weak/QPointer on async.
- **IV editor lifecycle:** no memory-safety defects; premium gating enforced on the
  submit path (not UI-only) and not bypassable from these files.
- **IV editor state:** undo/redo is a full deep copy (no shared refs); COW mutation
  can't corrupt live state on failure; clipboard paste is not an untrusted-input
  surface (in-process origin-keyed round-trip).
- **IV markdown native→wire:** media use self-contained generated ids, math travels
  by value — no positional-index desync that could corrupt `InputRichMessage`.
