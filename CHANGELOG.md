# Changelog

Track new features, improvements, and bug fixes in **Antimetro** for Google Antigravity App 2.0.

---

## v1.5.6

**December 31, 2026**

### Chat Export to Markdown, Reliable Quota Reset & Session Delta Fixes, and Antigravity 2.43.1

This update adds one-click **Export chat** to Markdown directly from the info card, fixes three quota tracking issues (missing session deltas at turn end, incomplete weekly deductions on delayed billing, and sluggish 5-hour quota reset updates), and verifies compatibility with **Antigravity App 2.0 (v2.43.1)**. It includes **2 improvements** and **3 fixes**.

### Improvements (2)

- **Export chat to Markdown:** Added an **Export chat** button right next to **Your messages** that exports user prompts and assistant replies (respecting branch rewinds, `/compact` filtering, and undone compactions) in clean English Markdown via a native Save As dialog defaulting to your Downloads folder.
- **Antigravity 2.43.1 compatibility:** Verified compatibility and updated **About** metadata for **Antigravity App 2.0 (v2.43.1)**.

### Fixes (3)

- **Fixed sluggish 5-hour quota reset updates:** Scheduled a targeted `forceRefresh` timer right after any non-full quota bucket's `reset_time` expires and replaced the 5-minute retry lockout with progressive short retries (`5s`, `15s`, `30s`, `60s`) until the backend rolls over.
- **Fixed incomplete per-session weekly quota deductions:** Post-turn quota refresh now always runs its follow-up settle checks (`+2.5s`, `+10.5s`, `+22.5s`) even after `5h` already drops, and tracks background tasks finishing so late weekly billing drops (`-2%` instead of `-1%`) are captured accurately.
- **Fixed disappearing per-session quota deltas at turn end:** Added monotonic quota snapshot sequencing (`seq`), guarded negative session deltas against stale cross-tab snapshots unless `reset_time` actually advances, and persisted per-chat session deltas in `sessionStorage` across panel reloads.

---

## v1.5.5

**December 19, 2026**

### Reliable Quota Tracking & Late Billing Catch-Up, Large Notes Save Fix, and Antigravity 2.42.0

This maintenance release hardens **Quota** ring stability against transient Language Server delays and delayed quota updates after short turns, fixes saving large **Notes** (`> 64 KB`) when switching tabs or minimizing, prevents accidental update checks when the local state endpoint is unreachable, and updates compatibility for **Antigravity App 2.0 (v2.42.0)**. It includes **2 improvements** and **5 fixes**.

### Improvements (2)

- **Single-flight quota refresh & resilient quota cache:** Concurrent `/api/quota` requests across open tabs are now serialized behind a dedicated lock (`quota_fetch_lock`) with an 8-second LS timeout, preserving the last known valid quota snapshot during transient backend hiccups so quota rings never disappear mid-turn.
- **Antigravity 2.42.0 compatibility & safer installers:** Verified compatibility with **Antigravity App 2.0 (v2.42.0)**, switched Unix installers to atomic binary replacement (`mv -f`), added error checks to `Install.bat`, and scoped GitHub Release workflow write permissions strictly to the `release` job.

### Fixes (5)

- **Fixed missing per-session quota deltas after short turns and delayed billing:** Post-turn quota refresh now waits `2.5s`, schedules one follow-up `forceRefresh` (`+8s`) if billing has not updated yet, keeps a same-chat late-arrival window (`65s` when no spend was recorded yet) so delayed quota drops still update the `-N%` delta instead of silently changing the ring, triggers on fast turns that finish between polls, starts cleanly on the first prompt of a brand-new chat, and resets message tracking downward after undo.
- **Fixed saving Notes larger than 64 KB on tab hide/close:** Removed `keepalive: true` on `visibilitychange` and limited `pagehide` `keepalive` payloads to `<= 60 KB` so Chromium's 64 KB `keepalive` cap no longer rejects saves for notes up to `256 KB`.
- **Fixed update-check opt-out bypass on transient local error:** If `/api/update-state` fails to load on startup, Antimetro now aborts the check instead of falling back to enabled and contacting GitHub.
- **Fixed Auto-compact rollback & Search note titles:** Failed `/api/settings` writes now roll back both in-memory store and UI controls, and current-chat notes in global **Search** display the real chat title when available.
- **Hardened LS stream parsing & background-task protection:** Truncated or timed-out Language Server reads now fail cleanly instead of returning partial payloads, a failed `ListBackgroundTasks` call no longer clears active background-task status from the transcript, and `RevertCutoff` auto-clears if a transcript is truncated.

---

## v1.5.4

**December 9, 2026**

### Quota Session Reset on Plugin Compaction, Opt-Out Update Check, Numbered List Fix, and Antigravity 2.39.0

This maintenance release resets per-session **Quota** deltas to `0%` when starting compaction via **Compact now** or **Auto-compact** (while leaving native Antigravity auto-compaction undisturbed), adds an **Auto-check updates** toggle in **About**, fixes a duplicate-line bug when pressing `Enter` between numbered list items in **Notes**, refreshes the light screenshot and social preview to showcase card drag-and-drop reordering, and updates compatibility for **Antigravity App 2.0 (v2.39.0)**. It includes **3 improvements** and **1 fix**.

### Improvements (3)

- **Reset quota session deltas on plugin compaction:** Launching **Compact now**, **Auto-compact**, or `/compact` now resets the active pool's per-session quota delta back to `0%` (just like starting a new prompt), while native Antigravity auto-compaction mid-turn preserves the ongoing turn's quota delta.
- **Opt-out update check toggle in About:** Added an **Auto-check updates** switch inside **About** (enabled by default, persisted in `settings.json`) so you can disable the 24-hour GitHub Releases check at any time with zero external network requests.
- **Antigravity 2.39.0 compatibility & refreshed visuals:** Verified compatibility with **Antigravity App 2.0 (v2.39.0)** and updated the light screenshot, README captions, and social preview to highlight the **Notes** drag-and-drop reordering handle.

### Fixes (1)

- **Fixed duplicate numbered items on `Enter` between list lines in Notes:** Pressing `Enter` or `Shift+Enter` to insert a new item between existing numbered items (`1.` and `2.`) no longer triggers the fallback insertion after live renumbering, preventing two blank items (`2.` and `3.`) from appearing and pushing `2.` to `4.`.

---

## v1.5.3

**December 2, 2026**

### Per-Session Quota Deltas, Smart 1-Click Short Notes, Numbered List Auto-Renumbering, and Antigravity 2.37.0

This maintenance release refines **Quota** tracking with per-session percentage deltas (`0%`, `-1%`, `-6%`), makes short note cards (`<= 5` lines) immediately editable on the first click while preserving two-step expansion for longer notes, adds automatic renumbering for numbered lists in **Notes**, and updates compatibility for **Antigravity App 2.0 (v2.37.0)**. It includes **4 improvements**.

### Improvements (4)

- **Per-session quota deltas:** Added subtle color-coded session consumption counters (`0%`, `-1%`, `-6%`) next to each `W` and `5h` quota percentage. They reset to `0%` on the active model pool when you send a new message, track drops across the turn without showing spurious positives after a quota reset, and appear on the secondary pool as well whenever its quota decreases during the session.
- **Direct 1-click editing for short note cards (`<= 5` lines):** Note cards that fit within 5 lines without clipping now show a text cursor and place the caret directly at the clicked position on the first click, dynamically adapting as you resize the Side Panel width. Longer cards (`6+` lines) continue to use the two-step expand-then-edit flow.
- **Automatic renumbering for numbered lists in Notes:** Deleting an item from the middle (or inserting a new item with `Enter` / `Shift+Enter`) in `1. ` or `1) ` lists automatically renumbers subsequent items while preserving your cursor position, `Ctrl+Z` undo history, nested sub-lists, and independent lists separated by blank lines.
- **Antigravity 2.37.0 compatibility:** Verified and updated compatibility metadata for **Antigravity App 2.0 (v2.37.0)**.

---

## v1.5.2

**December 1, 2026**

### Conversation-Bound Notes Safety, Unicode Search Highlighting, Atomic Undo Sync, and Concurrency Hardening

This maintenance release hardens **Notes** against rapid conversation-switching races, fixes **Search** highlighting and snippet slicing for case-changing Unicode characters, eliminates DOM stutter when highlighting frequent short terms in large messages, makes post-compaction **Undo** state updates atomic, deduplicates concurrent Language Server live-status polls, and adds default request timeouts across UI API calls. It includes **2 improvements** and **4 fixes**.

### Improvements (2)

- **Single-flight Language Server status refresh & `apiFetch` timeout:** Concurrent context polls across open chat tabs now share a single `GetAllCascadeTrajectories` refresh instead of issuing duplicate requests, and UI API calls without a custom signal now enforce a 15-second timeout so transient sidecar restarts never leave action spinners stuck.
- **Cleaner license policy (`deny.toml`):** Trimmed unused external license entries from `deny.toml` to match Antimetro's zero-crate `Apache-2.0` dependency tree with zero warnings.

### Fixes (4)

- **Protected Notes against rapid conversation-switch races:** Note cards and editor events (`input`, `blur`, `click`, `Pin`, `Delete`, drag reorder) now bind strictly to the conversation they were rendered for, preventing a detached or blurred starter card (`is-solo`) from overwriting or clearing another chat's notes during fast chat switches.
- **Full Unicode support in Search highlighting & note snippets:** Replaced the length-mismatch bailout in `highlightHtml` and `searchLocalNotes` with exact UTF-16 character index mapping, keeping `<mark>` highlights, auto-centering, and snippet offsets accurate even when characters like `İ` change length under `toLowerCase()`.
- **Eliminated Search expand stutter on frequent short words:** Raised multi-term closest-window accuracy (`512` hits per term) and capped rendered `<mark>` nodes per card at `200` centered around the focused match so expanding long logs stays smooth.
- **Atomic post-Undo context sync:** `POST /api/undo-compact` now returns the refreshed post-revert context snapshot directly, updating `step_index` and `baselineStep` atomically without racing concurrent background `poll()` cycles.

---

## v1.5.1

**November 29, 2026**

### Auto-Lists in Notes, Draft Promotion Race Fix, Context Breakdown Clarity, and Startup Polish

This maintenance release adds automatic list continuation in **Notes**, clarifies the `Files & tools` context breakdown category, removes accidental chat-switching clicks from **Search**, and fixes three subtle edge cases around cold startups, expired quota checks, expanded note focus, and empty-chat draft promotion. It includes **3 improvements** and **4 fixes**.

### Improvements (3)

- **Auto-continuing lists in Notes (`Enter` / `Shift+Enter`):** Pressing `Enter` or `Shift+Enter` inside a bulleted (`- `, `* `, `• `) or numbered (`1. `, `1) `) line automatically inserts the next list item (`2. `, `3. `, etc.), while pressing it on an empty item exits the list cleanly with full `Ctrl+Z` undo preservation.
- **Clearer context breakdown (`Files & tools`):** Renamed `Tools` to `Files & tools` in the token breakdown tooltip to accurately reflect file reads, search outputs, and command logs, and moved `SYSTEM_MESSAGE` entries into `System`.
- **Calmer Search result headers:** Removed clickable chat-jumping links from global **Search** result titles so clicking anywhere in a result card reliably expands it without accidentally switching conversations.

### Fixes (4)

- **Prevented resurrected empty-chat drafts (`draft_epoch`):** Added a server-side draft generation counter (`draft_epoch`) and cross-window `BroadcastChannel` sync so delayed autosave requests from an empty chat never recreate `__draft__.json` after notes have been promoted into a started conversation (any remaining unsaved edits are routed straight to the new chat).
- **Fixed collapsed note card not closing on outside host click:** Clicking a collapsed note card to read it now transfers focus to the card frame without focusing the text editor, ensuring clicks anywhere in empty Antigravity space collapse the card reliably before entering edit mode.
- **Eliminated false busy rainbow flash on cold Antigravity startup:** On startup before the Language Server finishes loading trajectories, older unmodified transcript files (`>= 20s`) no longer trigger a brief false busy/thinking flash or spurious turn-completion triggers when switching from an active chat to an idle one.
- **Immediate refresh for expired quota buckets on startup & wake:** Opening Antimetro, switching chats, or returning from sleep now immediately forces a fresh server quota check if any non-full quota bucket's `reset_time` has already passed instead of waiting up to 60 seconds for the background loop.

---

## v1.5.0

**November 28, 2026**

### Context Breakdown Tooltip, Drag-and-Drop Notes Reordering, Clearer Delete Confirmation, and Versioned Release Archives

This release adds a live context breakdown tooltip on the main token counter, smooth drag-and-drop card reordering in **Notes**, a two-step read/select and edit click flow for note cards, instant color-highlighted delete confirmation buttons, native desktop cursor hygiene, zero-reflow note expansion, versioned release archive filenames, clearer clean-uninstall guidance, and updated **Antigravity 2.36.0** compatibility. It includes **8 improvements** and **2 fixes**.

### Improvements (8)

- **Context breakdown on hover:** Hovering the main token counter now shows a clean tabular breakdown of what fills your current context window (`Tools`, `System`, `Replies`, `Summary`, `You`) with exact token counts and percentages, computed incrementally with zero extra parsing overhead.
- **Two-step read/select & edit flow for Notes:** Clicking a collapsed note card now expands it with its blue active border and `Copy` action ready for reading or text selection without forcing a cursor at the start; clicking anywhere inside the expanded card then places the editing cursor exactly where you clicked (and clicking the bottom padding jumps cleanly to the end).
- **Drag-and-drop Notes reordering:** Hovering the top-center header area of any note card in a group of 2+ cards reveals a subtle drag handle so you can smoothly reorder cards within your pinned or unpinned sections with live FLIP animations, strict group bounds, and automatic persistence.
- **Clearer & smoother card deletion (`✓` / `×`):** Clicking the trash icon on a note card now immediately highlights the confirm checkmark in green and cancel cross in red, and smoothly animates card removal with remaining cards gliding into place.
- **Native desktop cursor & selection hygiene:** Eliminated stray I-beam text cursors over counters, dates, scale ticks, and labels, and blocked accidental text selection when dragging across collapsed note cards.
- **Antigravity 2.36.0 compatibility:** Updated compatibility verification metadata for **Antigravity App 2.0 (v2.36.0)**.
- **Versioned release archives:** GitHub Release downloads now include the release tag in filenames (`Antimetro-v1.5.0-Windows-x64.zip`, `Antimetro-v1.5.0-macOS-arm64.zip`, `Antimetro-v1.5.0-macOS-x64.zip`, `Antimetro-v1.5.0-Linux-x64.tar.gz`) so updates never collide in your Downloads folder.
- **Clearer clean-uninstall instructions:** Added a concise **Uninstalling** section to `README.md` and matching notes in `Uninstall.bat` / `Uninstall.command` explaining that user notes and per-chat settings in `~/.gemini/antigravity/sidecar_data/antimetro` are preserved for safety and can be deleted manually for a clean removal.

### Fixes (2)

- **Quota refresh after minimized turn:** If a model finished its reply while the Antigravity window was minimized or hidden, the post-turn quota refresh is now queued and executed immediately when you restore or focus the window instead of being silently dropped.
- **Zero-reflow note card expansion:** Compensated the `3px` inner scrollbar width (`7px` vs `4px` right padding) so expanding a long note card never shifts line wraps when its scrollbar appears.

---

## v1.4.1

**November 27, 2026**

### Instant Cross-Chat Quota Sync, Idle Reset Auto-Refresh, Active Model Highlight, and Cleaner Card Ergonomics

This maintenance release keeps model quota rings instantaneously synchronized across all open chats, automatically refreshes expired quota buckets even while idle, subtly highlights which quota pool (`Gemini` or `Other`) the active chat is using, and removes visual tooltip clutter from self-explanatory card icons. It includes **2 improvements** and **2 fixes**.

### Improvements (2)

- **Active quota pool highlight:** The **Gemini** or **Other** label above the quota rings now subtly highlights to match the model family currently responding in the open conversation, so you can tell at a glance which quota pool your active chat draws from.
- **Quieter Notes & Search cards:** Removed redundant hover tooltips on self-explanatory card header icons (`Pin`, `Copy`, `Delete`, `Confirm`, `Cancel`) while keeping `aria-label` accessibility and keeping helpful tooltips everywhere they add information (quota reset countdowns, `Undo`, search scope, Auto-compact handle, and `About` link URLs).

### Fixes (2)

- **Instant quota sync across all open chats:** Quota updates are now broadcast immediately across all open Antimetro side-panel tabs via `BroadcastChannel` (with zero extra network calls) and refreshed from the local in-memory cache on conversation switch and window focus, eliminating stale quota numbers when switching between chats.
- **Idle quota reset auto-refresh & `1.5s` post-turn settle:** When any visible quota bucket's `reset_time` passes while Antigravity is idle, the 60-second background check now triggers a single `forceRefresh` so the ring resets to `100%` automatically without needing to send a prompt; adjusted post-turn refresh delay from `1s` to `1.5s` so server-side quota accounting settles reliably before the final read.

---

## v1.4.0

**November 26, 2026**

### 1-Click Jump to Chat from Search, Update Notifications, Color & Quota Refinement, and Notes Polish

This release turns cross-chat **Search** into an instant conversation navigator, adds a lightweight once-a-day update indicator on **About**, refines the amber warning palette, button proportions, and live quota refresh timing, and eliminates **Notes** header focus flicker, layout shifts, and stuck compaction states on quota errors. It includes **6 improvements** and **6 fixes**.

### Improvements (6)

- **1-click conversation jump in Search:** Clicking any conversation title (`↗`) in global **Search** (`All`) now opens that conversation directly in Antigravity while keeping the Antimetro side panel open alongside it.
- **Quiet daily update indicator:** Antimetro now checks GitHub Releases at most once every 24 hours (with zero user data sent and local state persisted across restarts), displaying a subtle blue accent dot on **About** (with a gentle double pulse once per minute) and a direct download link inside the popover whenever a newer release is available.
- **Refined About drawer & unified `28px` button proportions:** Added smooth slide-open / slide-close animation to **About**, added a dedicated **Feedback** button linking straight to GitHub Issues alongside **GitHub** and a full-width **♥ Support / Donate** button, added destination URL tooltips on hover for all external links, and unified all action buttons (`Compact now`, `Undo`, `About`, and `About` links) to a crisp `28px` height matching the Auto-compact threshold input.
- **Cleaner warm amber-orange indicator color:** Tuned `--am-warn1` in both light (`#ea680c`) and dark (`#fb8c24`) themes and unified progress bar saturation with the quota rings for crisp contrast without muddy yellow-brown tones.
- **Faster post-turn quota refresh (`1s`):** Reduced the post-turn quota refresh delay from `2s` to `1s` (with an `800ms` server deduplication window) so final session quota rings settle faster right after a reply finishes.
- **Antigravity 2.35.2 compatibility & manifest sync:** Updated compatibility metadata for **Antigravity App 2.0 (v2.35.2)** and refreshed `plugin.json` / `sidecar.json` descriptions across all installers.

### Fixes (6)

- **Fixed `Compact now` button getting stuck on `Working...` after a quota or model error:** When `/compact` fails immediately (e.g., quota exhausted), the button now resets cleanly back to `Compact now` as soon as the conversation returns to idle (or on the pending timeout), and `ERROR_MESSAGE` transcript steps now explicitly clear `compact_in_flight`.
- **Eliminated Copy icon & border flicker in Notes:** Prevented card header action buttons (`Pin`, `Copy`, `Delete`, `Confirm`, `Cancel`) from stealing or briefly triggering focus, tying `Copy` visibility and the active card border strictly to active text editing (including across animated `Pin` reordering).
- **Fixed horizontal layout shift when opening About:** Hidden the root document scrollbar while preserving wheel scrolling on shorter viewports so opening **About** never narrows cards or shifts the right margin.
- **Fixed missed mid-turn quota updates inside the 15s throttle window:** Token increases occurring during the 15-second cooldown now schedule a deferred refresh at the end of the window (and track brand-new chat creation on the first step) instead of dropping the update until a later step.
- **Unified Notes & messages ranking in global Search:** Combined note matches and transcript matches now sort together by match quality tier (`exact phrase` → `close window` → `scattered terms`) so scattered words in a note never outrank an exact phrase match in a conversation.
- **Accurate `1%` floor for non-zero quota:** Remaining quota fractions below `0.5%` (e.g. `0.3%`) now display `1%` instead of rounding down to `0%`, reserving `0%` strictly for fully exhausted buckets.

---

## v1.3.0

**November 25, 2026**

### Model Quota Rings, Automatic Orphan Cleanup, Overlay Scroll Rail, and Notes Polish

This release brings live **Gemini** and **Other** (Claude/GPT) weekly & 5-hour quota rings right under the token meter, automatic cleanup of orphaned plugin data when chats are deleted, a zero-shift overlay scroll rail, a cleaner compact date bar, and a critical fix for note card expansion jumping. It includes **7 improvements** and **2 fixes**.

### Improvements (7)

- Added a live **Model Quota** panel directly below the token meter showing **Gemini** and **Other** weekly (`W`) and 5-hour (`5h`) remaining quota with symmetric color-coded rings (`66–100%` green, `31–65%` amber, `1–30%` red), left-aligned percentages, and concise `Resets in ...` tooltips. Refreshes live on real model steps during active work (throttled to at most once every `15s`), `2s` after a turn finishes, and passively from cache every `60s` while idle.
- Added safe automatic cleanup of orphaned per-chat data (`notes/<id>.json`, `.json.bak`, and stored chat settings/cutoffs) when conversations are permanently deleted in Antigravity, while always preserving active, archived, and draft chats.
- Replaced the left dot-rail scrollbar with a sleek `3px` auto-hiding overlay scroll rail in the right outer margin (and matched inner card scrollbars to `3px` at the same soft opacity), eliminating horizontal layout shifts and text reflows while scrolling.
- Streamlined the chat metadata card into a calmer single-row date layout (`First 22 Nov, 11:36` / `Last 24 Nov, 16:18`) to give more vertical room to quotas and notes.
- Refined **Notes** card ergonomics: swapped `Pin` and `Copy` icon order (`Pin` first) and made `Copy` appear only when a card is focused to prevent accidental clicks and reduce visual clutter.
- A single non-empty note card now cleanly collapses to 5 lines when focus leaves, while an empty chat's initial note card stays stretched to the bottom of the panel until you start writing and click away.
- Updated compatibility badge and metadata for **Antigravity App 2.0 (v2.35.1)**.

### Fixes (2)

- Fixed a bug where clicking any collapsed note card caused the card list and textarea to jump abruptly to the middle, hiding the card header above the viewport (caused by `.cards-viewport` missing `position: relative` for `offsetTop` calculations).
- Fixed subtle inertia cutoff and stutter when scrolling inside solo or expanded note cards by adding subpixel scroll accumulators and strict edge handoff checks in the unified wheel engine.

---

## v1.2.0

**November 24, 2026**

### Draggable Auto-Compact Pin, Card-First Notes, Archived & Notes Search, and Seamless Scroll

This release upgrades **Antimetro** with a draggable circular Auto-compact threshold handle right on the token meter, cross-chat search that now includes archived chats (up to `500`) and saved notes from every conversation, a streamlined card-first **Notes** & **Search** header with smooth drawer animations, unified nested wheel scrolling, and live Language Server status accuracy. It includes **8 improvements** and **3 fixes**.

### Improvements (8)

- Replaced the static Auto-compact notch on the token meter with a draggable circular handle (`10K` snap increments from `10K` to `500K`), complete with live tooltip readout while dragging, keyboard arrow adjustments, and `Escape` to cancel.
- Expanded global **Search** (`All` by default) from `200` to `500` recent local chats, including archived conversations labeled with a `· archived` badge and a faster `5s` conversation title refresh cache.
- **Search** now matches your per-chat **Notes** alongside conversation messages (tagged with a `Note` badge), covering both live unsaved notes in the current chat and saved notes across all other chats.
- Redesigned **Notes** into a cleaner card-first flow without a separate top scratchpad: when a chat has `0` or `1` note, that solo card stretches cleanly to the bottom of the panel and stays expanded until you add a second card, with a per-card save indicator right next to `Pin` and a blue accent border highlighting whichever note or search card is currently active.
- Streamlined the `Notes` / `Search` header with crisp larger action icons (`+` square-plus on the left to add a card, scan-search toggle on the right to filter strictly to `This chat`), a smooth bottom-pinned slide drawer for the search box, an inline amber match counter inside the search input next to a larger clear `×` button, and balanced card icon spacing.
- Unified wheel scrolling across expanded cards and the outer card list onto a single smooth glide curve, eliminating speed overlap, discrete jumps, and Chromium's boundary-latching pause when scrolling past the end of a long card.
- Expanding a long **Search** result now locks the best-matching phrase (`mark.is-focus`) to the center of the card from the very first frame of expansion instead of jumping after a delay.
- Animated the left overflow dot-rail scrollbar so it slides smoothly in and out without abruptly shifting card widths, tracking card expand/collapse and list changes continuously.

### Fixes (3)

- Integrated live `GetAllCascadeTrajectories` status alongside transcript background-task tracking so completed, canceled, or idle sessions no longer leave the rainbow progress bar spinning or keep **Compact now** / **Undo** locked, while hiding **Undo** during active background work and resetting it as soon as a new step runs after compaction.
- Ensured **Auto-compact** waits cleanly for the active agent turn and background tasks to finish before triggering compaction, preventing mid-turn interruptions while files are being edited.
- Reserved fixed layout space for the per-card save indicator so card icons never jitter during autosave, and excluded `__draft__` notes from server-side `All` scans so unsaved notes in brand-new chats are never duplicated in search results.

---

## v1.1.0

**November 23, 2026**

### Pinned Notes, All-Chats Search, Smart Ranking, and Native Tooltips

This release adds animated pin-to-top note cards, cross-chat search across your local history, smarter multi-word search ranking that prioritizes exact phrases and close-proximity matches, reverse-flow compaction animation, and Antigravity-style pill tooltips. It includes **6 improvements**.

### Improvements (6)

- You can now **Pin** important note cards in **Notes** so they stay anchored at the top of the list even when new cards are created (`pinned` state persisted per chat in `notes/<conversationId>.json` with full backward compatibility), with flicker-free in-place accent border transitions and smooth animated reordering when moving cards up or down.
- Added a **This** / **All** scope toggle inside **Search** to search prompts, replies, and compaction summaries either in the active conversation or across all recent local chats (up to `200` most recent transcripts), showing conversation titles and marking the active chat.
- Upgraded multi-word **Search** with proximity-aware ranking and best-window snippets: exact phrases rank first, followed by matches where all search terms appear close together (within `160` characters), then scattered matches—sorted newest-first within each tier—while snippets and expanded excerpts automatically center on the tightest window containing all matched words.
- The animated rainbow activity bar now reverses direction (flowing right-to-left) during compaction so it visually distinguishes context shrinking from normal generation.
- Replaced native browser tooltips across the side panel with crisp Antigravity-style pill tooltips that follow the active light/dark theme, stay within narrow panel bounds, and show truncated chat titles in `All` search only when needed.
- Improved **Search** responsiveness by immediately cancelling in-flight `All`-chats disk scans whenever you change the query or switch back to `This`, expanded the conversation title response cap to `8 MB`, and updated `plugin.json` version metadata, installers, and unit tests for `v1.1.0`.

---

## v1.0.1

**November 23, 2026**

### Multi-word Search, Notes Ergonomics, and Core Reliability

This release brings multi-word out-of-order search, keyboard shortcuts, and visual card truncation cues, along with Linux `musl` portability and core reliability fixes. It includes **8 improvements** and **11 fixes**.

### Improvements (8)

- **Search** now matches multiple words in any order across a message (or exact phrases when wrapped in quotes `"..."`), highlighting every matched term.
- You can now press `Ctrl+Enter` (`Cmd+Enter` on macOS) in the top **Notes** field to save the current note as a card below.
- You can now press `Ctrl+F` (`Cmd+F` on macOS) anywhere inside the Antimetro panel to switch directly to **Search** and focus the search box.
- Collapsed 5-line note cards now show a subtle bottom fade when a card contains additional lines of text inside.
- Added visual status indicator and explanatory tooltips when a conversation reaches the per-chat note limit (`200` cards or `256 KB`).
- Improved transcript search and live polling efficiency by filtering search matches on the fly without holding non-matching messages in memory and avoiding per-poll step vector clones.
- Linux release binaries are now statically linked (`x86_64-unknown-linux-musl`) so they run out of the box on any Linux distribution regardless of the system `glibc` version.
- Added smooth layout wrapping for narrow side panels, full `plugin.json` metadata (`version`, `author`, `homepage`, `repository`), and hardened loopback/header validation.

### Fixes (11)

- Fixed an issue where creating the first note card with `+` or returning to a conversation could render collapsed note cards as a single line (`22px`) instead of up to 5 lines.
- Fixed an issue where note and search card heights did not recalculate when resizing the side panel horizontally or when loading a chat while the **Search** tab was active.
- Fixed an issue where clicking **Undo** right after an automatic compaction could re-trigger **Auto-compact** 1 second later.
- Fixed an issue where a transient error during **Auto-compact** in a conversation with no prior checkpoints could prevent **Auto-compact** from firing on subsequent turns.
- Fixed an issue where clicking dots in the left dot-rail scrollbar could fail to scroll after switching chats, deleting/adding cards, or running a new search with the same dot count.
- Fixed an issue where canceled (`Stop`) or errored agent steps could leave the progress bar animating in the busy state and keep **Compact now** / **Undo** disabled.
- Fixed an issue where `/compact` commands carrying large metadata wrappers (`> 1 KB`) or preceded by `<CONTEXT_SUMMARY>` could be counted as regular user messages.
- Fixed an issue where clicking directly from an expanded top note into a lower card could interrupt the top card's smooth collapse animation.
- Fixed an issue on Windows where user profile paths containing apostrophes could break `Install.bat`, and removed the 1-second gap after `taskkill` so running Antigravity instances cannot lock `antimetro.exe` during updates or uninstallation.
- Fixed an issue where theme auto-detection could miss light or dark mode if Antigravity provides `--background` as a computed `rgb(...)` value rather than a hex string.
- Fixed an issue where exceeding `500` stored chats evicted a random chat instead of the oldest entry, ensured draft notes are deleted only after successful promotion to a new chat, and added `.json.bak` backups before resetting corrupted note or settings files.

---

## v1.0.0

**November 22, 2026**

### Initial Release

First public release of **Antimetro** for Antigravity App 2.0 (tested on `v2.34.0`), built in pure Rust with zero external crates (`0` dependencies).

- Live context window token counter (`cache_read_tokens + input_tokens`) with 3 semantic health zones (`0–200K` green, `200K–300K` amber, `300K–512K` red) and animated rainbow flow while the model is busy.
- Full-session token delta (`+N / session` across tool calls and `-N / session` freed tokens right after compaction).
- 1-click **Compact now** with active-turn and post-compaction lock plus 1-click **Undo** (`RevertToCascadeStep` with `conversationOnly: true`) and native Antigravity completion sound.
- Per-chat **Auto-compact** (`Auto-compact after [ 250 ] K`) remembered individually for each conversation.
- Per-chat **Notes** with Zed-style auto-save, standalone 5-line block cards (`+`), smooth click-to-expand editing, left dot-rail scrollbar, two-step delete confirmation, and empty-chat draft promotion.
- In-chat **Search** across user prompts, model replies, and compaction summaries, including pre-compaction history (`before compact`).
