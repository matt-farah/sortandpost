# sortandpost — build progress & resume notes

_Last updated: 2026-12-01 (dependency bump from a Duet scan: source-map-js / tar (Tailwind tool), watchdog 7, open-clip-torch 4; **3.0.2** = V3.1 #1–#8: PR to `main` + builds, Windows handoff below; V3.1: drag to reorder photos in a collection, a photo opened from a collection browses it, filter by collection in the library, week arrows in the post scheduling grid, dependency security bump + CI finding, drag to reorder photos in a post, time picker fix, delete returns to the photo you came from; 2026-11-07 V3.1 started: Select all + the bulk toolbar on collection pages; before that 2026-10-20 search matches file names / folders with CLIP on; before that file saved over in place keeps rating/tags/collections; before that **v3.0.0 (beta) released** — macOS, Windows, Linux; before that the new logo, cat personas, in-app updates, help page, profile picture, alt text, post queue, V3 P7 Linux AppImage, rename to sortandpost.photos, stress-test fixes S1–S10)._
_Working branch: `version-3.1` (V3.1 work, off `main`). V3 shipped as 3.0.0 (beta); P8 pywebview (stretch) not started._

> **▶️ Next:** 3.0.2 (V3.1 #1–#8): merge the `version-3.1` → `main` PR, build macOS + both
> AppImages from merged `main` (`dist/release-3.0.2/`), Windows on the Windows machine (handoff
> below). No tag / release / `latest.json` until the user says so. V3.1 stays open for more
> items, stacked on `version-3.1`. Still open from V3: a real packaged old → new update on each
> OS, Linux on a real desktop (V3Plan.md → P7 checklist), a real Synology / Docker Desktop on
> Windows, the Apple Developer ID decision, brew / winget, P8 pywebview (stretch).

## 🔄 2026-12-01 — Dependency bump (Duet scan), branch `deps-2026-12`

- **tools/tailwind**: lockfile only — `source-map-js` 1.2.1 → 1.3.0 (high: crafted source map
  hangs the process) and `tar` (high, GHSA-25mm-r35j-6hgm, found by `npm audit`). Dev-only;
  rebuilt `tailwind.css` is byte-identical.
- **open-clip-torch 3.3.0 → 4.2.2** (floor `>=4.2`). No code change. ViT-B-32 /
  laion2b_s34b_b79k embeddings checked old vs new on 12 sample photos + 4 prompts: min cosine
  0.9999999, max abs diff ~8e-6, same HF cache → **no `--reembed` needed**. New transitive deps
  (tiktoken, requests, urllib3, charset-normalizer) aren't imported on our path — PyInstaller
  specs unchanged. torch unchanged (2.14).
- **watchdog 6.0.0 → 7.1.1** (floor `>=7.0`). `_ScopeFilter` drops a folder's new `attrib`
  events like its `modified` ones; `_EventHandler.on_events_lost` (watchdog 7.1: inotify /
  Windows queue overflow) queues a full pass.
- **nicegui 3.17.1 → 4.x** deferred to its own PR (ToDo.md).
- User browser-checked on :8090 (CLIP search, model cache check, watcher add/remove).

## 🔄 2026-11-15 — 3.0.2: V3.1 #1–#8 PR + builds

- `__version__` 3.0.1 → **3.0.2**: ships select-all in a collection (PR #97, merged to `main` after
  the 3.0.1 tag) and V3.1 #1–#8 (time picker, delete returns to the photo you
  came from, drag reorder in posts, dependency security bump, week arrows, filter by collection,
  collection-ordered browsing, drag reorder in collections). The docs keep calling this "V3.1".
- Builds come from merged `main`: `packaging/macos/build.sh` (replaces the prod
  `dist/sortandpost.app` — quit it from the tray first) and `packaging/linux/build.sh --arch
  aarch64|x86_64` in the Lima VM, staged in `dist/release-3.0.2/` + `SHA256SUMS.txt`.

### Windows build handoff for 3.0.2 (for the agent on the Windows machine)

1. `git fetch; git checkout main; git pull`. Check `src\sortandpost\__init__.py` says
   `__version__ = "3.0.2"` and that HEAD is the merge commit of the 3.0.2 PR
   ("3.0.2: V3.1 fixes and features").
2. Prereqs: uv, PowerShell 7, Inno Setup 6 (`winget install JRSoftware.InnoSetup`). `build.ps1`
   downloads + sha256-checks the pinned exiftool 13.59 zip itself.
3. `uv sync --locked --extra dev --extra desktop`, then `$env:HF_HUB_OFFLINE=1; uv run pytest`.
   Report any failure before building.
4. `pwsh packaging\windows\build.ps1` → `dist\sortandpost-3.0.2-setup.exe` +
   `dist\sortandpost-3.0.2-win-x64.zip`.
5. Smoke test the installer **over the existing 3.0.1 install** (with 3.0.1 running: its
   close-and-wait logic must stop the tray first, never replace files under a running app):
   - the app relaunches and Settings → Overview shows 3.0.2;
   - drag to reorder photos in a post and in a collection; the library's Collection filter;
     open a photo from a collection and step ‹ › through that collection;
   - schedule grid week arrows; delete a photo after stepping → returns to the previous photo;
   - Quit from the tray exits cleanly (the #91 Quit-hang regression).
6. Report both files' sha256 (`Get-FileHash -Algorithm SHA256`). **Do not create a tag or a
   release and don't upload anything** — leave the files in `dist\`. If a 3.0.2 release is
   made later, upload only those two files (`gh release upload v3.0.2 …`); the Mac then
   re-signs `latest.json` with all 4 assets (Release process step 6 below).

## ☑️ 2026-11-15 — V3.1 #8: drag to reorder photos in a collection

- The collection grid uses the post composer's SortableJS bridge, now shared as
  `posts_ui.use_sortable()` (mounts the vendored file once + adds the bridge / CSS). Tiles carry
  `data-hash`; the grid is `data-sp-sortable` when it holds 2+ photos. `_reorder` checks the drop
  with `posts.reorder` against the members shown *now* (a change in another tab refuses it), saves
  via `reorder_collection`, and re-renders (badges renumber; a refused drop snaps back).
- Bridge additions (posts get them too): `[data-sp-nodrag]` in the filter (the selection checkbox
  never starts a drag) and a capture-phase click guard for 300 ms after a drop (a drop never
  follows a tile's link or toggles selection). Link + image are `draggable=false`.
- ← → / ✕ buttons kept. Gate green (+ Playwright link-tile tests in `test_post_reorder.py`, a
  drag-path test in `test_collections.py`); user hands-on tested and signed off. **All V3.1
  items #1–#8 done**; next is the `version-3.1` → `main` PR (ask first).

## ☑️ 2026-11-15 — V3.1 #7: a photo opened from a collection browses that collection

- Collection tiles link to `/photo/<hash>?coll=<id>&corder=1`. `photo_detail` then takes prev/next
  from `_collection_order` (the collection's own order minus photos missing here), read fresh each
  load and never through the library view cache. `corder=1` is carried by the arrows, stack
  filmstrip and "Make top" via `link_query`.
- Delete with no earlier photo in the trail returns to `/collections/<id>`; a deleted collection id
  falls back to the library view.
- Gate green (+ `test_collection_order_follows_the_collection_and_skips_missing`); user hands-on
  tested and signed off.

## ☑️ 2026-11-15 — V3.1 #6: filter by collection in the library

- `LibraryQuery.coll` (collection id): URL param `coll=`, chip (named via `chips(coll_names)`),
  summary, and a `resolve_view` filter (a stack matches when any member is in the collection).
- `/` toolbar: a bookmark icon button + popover select listing collections with photo counts.
  `_load_library` drops an unknown id (deleted collection in an old URL / saved search) and
  returns the cleaned `lq`, so the page never crashes on it. #7 reuses this `coll=` param.
- Gate green (+ `test_coll_param_round_trips_and_chips`); user hands-on tested and signed off.

## ☑️ 2026-11-15 — V3.1 #5: week arrows in the post scheduling grid

- `posts.schedule_slots(..., start_days=)` starts the 7-day grid any number of days out (never
  before today); minutes stay stable per post + day whichever way you page.
- `posts_ui._slot_grid`: ‹ › arrows + the date range above the grid; the week lives in
  `state["week"]` (opens on the week holding the chosen time). Paging refreshes only the grid, so
  the custom Date/Time inputs aren't rebuilt (#1 fix intact). `_custom_on` checks the slots of the
  chosen time's own week, so a pick in a later week still reads as a quick-pick.
- Gate green; user hands-on tested and signed off.

## ☑️ 2026-11-15 — V3.1 #4: dependency security bump + CI finding (branch `fix/dep-audit`)

- **CI cost:** nothing to fix. The repo is public, so Actions on standard runners is free; the
  runs were red only because `uv audit` failed (the three test jobs passed). No `tools/ci.sh`
  was added; it would only buy faster feedback.
- **Fix:** `uv.lock` bumps for the packages `uv audit` flagged: Pillow 12.3.0 → 13.0.0,
  setuptools 84.0.0 → 84.2.1, certifi → 2026.10.23, filelock → 4.2.10, opentelemetry-api →
  1.45.2. `uv audit` is clean. `pyproject.toml` is unchanged (`Pillow>=10.3`; the lock ships).
- **Don't do a blanket `uv lock --upgrade`:** it moved ~60 packages and broke
  `tests/test_library_roots_editor.py` (NiceGUI "slot ... has been deleted"); the cause wasn't
  tracked down. Upgrade only the packages an advisory names, or do a full refresh as its own PR.
- Gate: ruff, format, mypy, full pytest, alembic autogenerate empty. Hands-on browser check on
  Pillow 13 (thumbnails, previews, rating, settings) signed off by the user.

## ☑️ 2026-11-15 — V3.1 #3: drag to reorder photos in a post (branch `feat/post-drag-reorder`)

- SortableJS 1.15.6 (MIT) vendored in `src/sortandpost/resources/js/` (from the npm tarball,
  `integrity` checked against the registry; sha256 pinned in `tests/test_post_reorder.py`),
  served at `/_sp/js/Sortable.min.js?v=<hash>` by `register_post_pages`, loaded only on
  `/posts/{id}`. Ships via `collect_data_files` / Docker `COPY src/` with no spec change.
- Bridge `posts_ui._SORT_JS`: a MutationObserver attaches Sortable to `[data-sp-sortable]`
  (set only on an editable post with > 1 photo); on drop it reads the order, **puts the tile
  back** (Vue owns those nodes) and dispatches `sp-reorder`. `_reorder` unwraps
  `e.args["detail"]`, `posts.reorder` accepts only a rearrangement of the same photos, then
  save + refresh photos / alt text / Instagram preview. ← → kept (now also refresh the IG preview).
- Bug found by a headless smoke against the real app: NiceGUI delivers `{"detail": [...]}`, so
  every drop snapped back until the handler unwrapped it.
- `CONTRIBUTING.md` "Vendored JS": `uv audit` / Dependabot don't cover it; how to update.
  Browser-tested by the user on :8082.
- Open, unrelated: `uv audit` now flags Pillow (fix 13.0.0) and setuptools (fix 84.1.0).

## ☑️ 2026-11-15 — V3.1 #2: delete returns to the photo you came from (branch `version-3.1`)

- The ‹ › / ← → arrows and the stack filmstrip add a `from=<hash>,<hash>…` trail (oldest
  first, capped at 10, `app._parse_trail`) to the photo URL; `_photo_url(h, link_query, trail)`
  builds it. The trail is separate from `link_query` (the canonical view string / cache key).
- After a photo-page delete, `_delete_return_target` opens the latest trail photo that still
  exists, wasn't deleted with it (`whole_stack`) and isn't missing here, with the shorter
  trail; none left → the library with the same filters. Make-top keeps the trail.
- Bug found in the browser test: prev/next still stepped onto the deleted photo (the cached view
  order kept it). `_apply_bulk_delete` now calls `_forget_in_views(result.purged)`. An Undo
  doesn't re-add the photo to an already-cached order until it expires (30 min) or the library
  reloads.
- Collection tiles link to `/photo/<hash>` with no view or trail, so a delete there still goes
  to the library (not changed). Tests: `tests/test_photo_trail.py`. Browser-tested by the user.

## ☑️ 2026-11-15 — V3.1 #1: custom time picker no longer snaps back (branch `version-3.1`)

- `posts_ui` "When": every Date / Time `change` rebuilt the whole section, including the
  `type=time` input being edited, so the hour reset. Split into `_slot_grid` (grid + buttons)
  and `_when_summary` refreshables; a custom edit refreshes only those two
  (`_set_when(rebuild_inputs=False)`) and sets `custom_time` so the inputs stay open. Pick /
  clear still rebuild everything. Browser-tested by the user on :8082.

## ☑️ 2026-11-07 — V3.1: Select all + bulk actions in collections (branch `feat/collection-bulk-select`)

- The library's bulk toolbar was closures inside the `/` page; it is now `app._BulkToolbar`
  (same buttons, read-only / Docker branches, confirms), with `on_flagged` / `on_deleted`
  hooks for the page and an `extra` slot. The pill is sized to its buttons (it wrapped at
  half the viewport once a button was added).
- `/collections/{id}`: hover checkbox per tile, shift / ⌘-click, **Select all** button, ⌘/Ctrl+A,
  Esc; the toolbar + **Remove from collection**. Compose = selection in collection order,
  collection name as title, notes as caption. A redraw (reorder / remove / delete) keeps the
  selection of photos still there (`_GridSelection.set_order`). The position badge moved to
  bottom-left. The page's keys stand down while the "Add photos" picker is open; ⌘A works there too.
- `/`: **Select all** beside the count + ⌘/Ctrl+A = the whole filtered view.
  `_SELECT_ALL_GUARD_JS` stops the browser also highlighting page text (fields keep their own ⌘A).
- `/help` lists the new keys. Tests: `tests/test_grid_selection.py` (incl. the guard in Chromium).
  Full suite, ruff, format, mypy green; `uv audit` reports existing dependency advisories
  (certifi, setuptools, …) — a separate bump. Browser-tested by the user on :8090.

## 🔎 2026-10-20 — Search by file name / folder (branch `feat/filename-search`)

- With CLIP on, a text query only ran `semantic_search`; the plain matcher (`text_match`)
  ran only with `clip.enabled: false`, and it stripped `_` / `%` from terms (`IMG_1234` →
  `img1234`), so filename search never worked.
- Now `resolve_view` shows `text_match` hits first (every term in the file name / folders,
  an applied tag or the camera; filters applied; library order), then the CLIP results not
  already shown. Without CLIP (not installed / model won't load) the plain matches still show,
  with a notice.
- `text_match`: LIKE wildcards escaped (`escape="\\"`); a path matches only on its part below
  the deepest library root (this device's + other devices', `missing.below_root`), so a word in
  `~/Pictures` doesn't match every photo. Placeholder: "Search photos or file names — …".
- Tests in `tests/test_library_view.py`; full suite, ruff, format, mypy, `uv audit` green.
  Browser-tested by the user on :8081.

## 🔁 2026-10-20 — A file saved over in place (branch `fix/replaced-file-carryover`)

- Found in prod: 4 ★5 photos showing twice, one copy with no path. Each JPEG had been saved
  over (edited / re-exported) with new pixels → a new photo; `_upsert_path` moved the path row
  to it, leaving the old photo pathless. The sweep set `missing_since`, but V3 P9's
  `missing_here_clause` needs a judged path, so the old one still showed. Two of the edits had
  also dropped the XMP rating, so the new versions came in unrated.
- Fix 1 (`missing.py`): a pathless photo with `missing_since` is missing here, reason
  **file replaced**; the photo page shows "Was at …" + **Open the new version**.
- Fix 2 (`indexer/replaced.py`): a brand-new photo at a path that held another one takes its
  rating (if the file brought none), tags (not `to-edit`) and collections; `changes` rows for
  the DB part. One-time `backfill` (meta flag) for older pairs — on a copy of the prod DB it
  carried 3 (the Oct-12 ones) and skipped `1845dafa` (its "new" version pre-dated it).
- Tests: `tests/test_replaced.py` (4); full suite, ruff, format, mypy green. Browser-tested by
  the user on :8090 (rotate in place with / without the rating stripped).

## 🚀 2026-10-19 — v3.0.0 (beta) released

- **https://github.com/matt-farah/sortandpost/releases/tag/v3.0.0**, title
  "sortandpost.photos 3.0.0 (beta)", a normal release marked Latest (not a pre-release, so the
  updater sees it). The repo is still private until launch day; installed apps can't reach the
  manifest until then (they just show "couldn't check").
- PR #90 bumped `__version__` to 3.0.0. PR #91 (Windows: `timeout_graceful_shutdown=5` so
  Quit can't hang on a reset browser connection) landed during the release, so every
  platform was rebuilt from it. Tag `v3.0.0` = `2987247`.
- Tests on `2987247`: full suite on macOS (1095 passed, 13 skipped), on Linux arm64 in the Lima
  VM on `bf3724b` (1082 passed, 26 skipped; the only later change is #91), Windows in its own
  session, CI green on #90 / #91; ruff, format, mypy, `uv audit`, `alembic check` clean.
- Builds: `sortandpost-3.0.0-arm64.dmg` (ad-hoc signed), `-aarch64.AppImage`,
  `-x86_64.AppImage`, `-setup.exe`, `-win-x64.zip`. Each was smoke-tested on clean data dirs
  (boots to `/welcome`, stops cleanly). The rebuilt Mac app
  stopped 0.2 s after SIGTERM with a tab open. x86_64 AppImage smoke runs in an amd64
  container from a copy with bytes 8–10 zeroed (Rosetta binfmt refuses AppImage magic).
- `latest.json` + `.sig` list all four platforms and verify after download; `SHA256SUMS.txt`
  covers the five files. Staging folder: `dist/release-3.0.0/`.
- Package-manager values (for later):
  - Homebrew cask: `version "3.0.0"`, `sha256 "fbec2067d929a650e41ef0ab8106db99850cfc1869a0b1d2a4f7cc176f20634a"`
  - winget: `InstallerSha256: E47B345AB7B8065EDE301CAF9D2AA8C9117E53D8F326C09211AFB0ADD88288CE`

## 🖼️ 2026-10-19 — New logo everywhere (branch `feat/logo`)

- The user's polaroid + paper-plane logo (light / dark SVGs) replaces the Pillow-drawn coral
  star. Both SVGs are now **see-through** in the photo area: the card is one even-odd path with
  the photo cut out, so the background shows behind the plane.
- `tools/logo/render.py` (Playwright Chromium rasterizes, Pillow derives) writes
  `resources/logo/` (bundled) + `docs/brand/` (README + website kit with a `<head>` snippet);
  a test keeps the shared files identical.
- App icon (`.icns` / `.ico` / AppImage PNG via `desktop.icon.render_icon`): the light logo on a
  white rounded tile in the macOS grid margin. Tray: macOS **template** image (pystray subclass
  `tray._icon_class`, also sharp on Retina), Windows light / dark from the taskbar setting,
  Linux dark.
- Web UI: adaptive `favicon.svg` via `ui.run(favicon=…)` (both runs), `/apple-touch-icon.png`
  (open path, also linked from `/login`), header logo swapping on `body--dark`. The header's
  season glyph is **removed** (cleaner; the season still drives the colours).
- README: `<picture>` logo following GitHub's theme.
- Gate: full suite green, ruff, format, mypy, `uv audit` clean. User reviewed the header and an
  icon preview sheet; the real Dock / tray need the next desktop build.

## 🐈 2026-10-19 — Cat personas: Tugs / Percival (branch `feat/cat-personas`)

- Achievements personas Angel / Devil → **Tugs** (the sweet cat) / **Percival** (the grumpy
  cat). Art: Unsplash illustrations by Brenda Carolina Ortiz Diaz, resized to 512×512 PNG
  (`Tugs.png` keeps alpha, `Percival.png` opaque) in `resources/achievements/` +
  `dev-notes/achievements/`; `Angel.png` / `Devil.png` deleted.
- Mode ids are now `tugs` / `percival` (`profiles.MODES`); a `profile.json` saying `angel` /
  `devil` loads as the new ones (`_LEGACY_MODES`). An older app reads `percival` as unknown →
  its default; accepted for the beta.
- Achievement "Devil Mode" → **Percival Mode** (paw icon); table columns Desc Tugs / Desc
  Percival. The slug changed, so `achievements._RENAMED_KEYS` maps old `devil-mode` unlocks /
  reveals onto `percival-mode` when device files are read (no rewrite, no double unlock).
- `/achievements`: the persona is twice the size in the page head (`sp-ach-persona-xl`,
  capped at 30vw on phones) and the reveal dialog (14rem). `/help` gets a **Credits** section
  (`help_ui.ART_CREDITS`): a card per cat with the Unsplash attribution links.
- `dev-notes/copy/` export not regenerated: it was already stale (≈400-line drift); refresh
  separately.
- Gate: full suite green (+ legacy-mode and renamed-key tests), ruff, format, mypy,
  `uv audit` clean. User click-through: OK.

## 🔄 2026-10-19 — In-app updates (branch `feat/in-app-updates`)

- New `sortandpost.update` package + `update_ui`, specified in docs/architecture.md → "Updates".
  Daily check of `releases/latest/download/latest.json` (on by default; Settings → Overview →
  Updates toggle / `SORTANDPOST_NO_UPDATE_CHECK=1`). The manifest is **Ed25519-signed**: the
  public key is in `update/pubkey.py`, and the private key is in
  `~/.sortandpost-release/update-signing-key.pem` (user has a copy in their password manager).
  Downloads are sha256-checked.
- Banner on `/` + Settings card: What's new, **Update & restart**, Skip this version.
  - Install: the server shuts down cleanly and exits **77**; then the tray launches a detached
    helper and ends.
  - The helpers: macOS DMG → `ditto` + swap; Linux AppImage swap; Windows `setup.exe
    /VERYSILENT /RELAUNCH=1` (new `[Run]` entry in the .iss).
  - The result is shown on the next boot.
- Install-source detection (`update/source.py`): direct / brew (cask `auto_updates true`) /
  winget update themselves; apt / zip / Docker / source get a hint only.
- `db.meta.SCHEMA_VERSION` (1) is stamped by the writer. A library stamped higher keeps an
  older app read-only (`sync.manager.NeedsUpdate`; header "update this computer to edit").
- `tools/release/make_manifest.py`: `keygen` / `build` (writes + signs `latest.json`, prints
  brew cask + winget values) / `verify`. `cryptography` is now a direct dependency.
- Gate: full suite green (30 new in `test_update.py`, incl. a real DMG swap and an AppImage
  swap); ruff, format, mypy, `uv audit` clean; Tailwind rebuilt. User click-through
  (banner / notes / Settings, against a local test feed): OK.
- **Not yet tested:** a real packaged old → new update on macOS / Windows / Linux. Do it with
  the first two public releases. Builds without this code need one manual update.

## ⌨️ 2026-10-19 — Keyboard shortcuts help page (branch `feat/help-page`)

- New `/help` page (`help_ui`): every shortcut in cards by where it works — Everywhere, Library
  grid, Photo page, Rate, the collection "Add photos" picker — with key caps. `SECTIONS` is the
  one list; keep it in step with the `ui.keyboard` handlers in `app`.
- Opened from a header ⓘ icon (tooltip "Keyboard shortcuts (?)") or `?` anywhere outside a text
  field (a plain document listener, `HELP_KEY_JS`; the grid's `ui.keyboard` is untouched).
- Gate: full suite green (5 new in `test_help.py`, incl. headless-Chromium checks of the `?`
  key); ruff, format, mypy clean. User click-through: OK.

## 🙂 2026-10-17 — Profile picture (branch `feat/profile-picture`)

- New `profiles` module (the profile moved out of `achievements`): `profile.json` gains a stable
  `id` (uuid, written on first save) and `avatar` (a digest). **SaaS seam**: everything goes
  through `ProfileStore` / `profile_store(...)`; `FileProfileStore` is the only implementation,
  a hosted build swaps in an account-keyed one. Still one profile per library (user's call).
- Pictures: `sync/profile/avatars/<sha256>.webp`, content-addressed + write-once, pruned to the
  current + 4 newest. Always a fresh 512×512 WebP (upright, sRGB, no EXIF/GPS/ICC) rendered in a
  one-shot worker process; uploads capped at 25 MB / 100 MP. `post_export.upright_srgb` shared.
- UI (`profile_ui`): Settings / wizard "You" step — picture beside the name box, Upload… /
  Choose from library (best-rated first) / Remove; photo page **Use as profile picture**; crop
  dialog with drag-to-move + zoom (user asked for drag instead of sliders). Header chip shows
  the picture (avatar-only chip when achievements are Off). Served at `/profile-avatar/<digest>.webp`.
- Gate: full suite green (13 new in `test_profiles.py`); ruff, format, mypy, `uv audit` clean;
  Tailwind rebuilt. User click-through: OK.

## ♿ 2026-10-16 — Alt text on posts (branch `feat/alt-text`)

- Per-photo alt text in the composer (**Alt text** panel, `Post.alt_texts` by pixel hash).
  A spec capability (`alt_text`, `alt_text_networks`), so shared code never names a vendor.
  Zernio: `mediaItems[].altText`. Upload-Post: `<network>_alt_text` (JSON array / repeated `[]` /
  `|`-separated / single string per network). Postiz: `alt` on each image (found in its source,
  PR #851; only Bluesky / Mastodon / Tumblr read it). robopost: none, panel disabled.
- Alt text is only sent when a chosen channel's network gets it. Warnings for networks it
  misses and for network length limits.
- User ask: if a provider refuses it, offer a resend without. A 4xx create that carried alt
  text is logged `alt_text=True` → post page card **Send again without alt text** (`omit_alt`;
  **Include it again** undoes). Note: Postiz's ValidationPipe doesn't whitelist, so an old
  server most likely ignores `alt` instead of refusing. No provider verified live yet (user's
  Postiz server is down).
- Gate: full suite green (13 new in `test_alt_text.py`, 2 in `test_send_post.py`); ruff,
  format, mypy, `uv audit` clean. User click-through: OK.

## ✈️ 2026-10-16 — Background post sending + "Send when online" (branch `feat/post-queue`)

- Drafts were already local (`sync/posts/<id>.json` + cached channel list), so composing worked
  offline; sending didn't. Now every confirmed send is **queued** (new status `queued`) and sent
  by one background worker (`post_queue`): the dialog closes at once and the status bar toasts
  the outcome on any page, with "sending…" / "N posts queued" in the status bar.
- **Send when online** (confirm dialog): probes the provider first and waits while it can't
  be reached ("Waiting to go online", retried every 30 s, **Try now** / **Cancel queue**). A
  connection lost before the create call goes back to the queue. A plain Send fails fast offline.
- Decisions (user): a queued scheduled post whose time passed is **held** ("Needs a new time"),
  never sent late. The **editing machine** sends, whichever machine queued the post. Another
  device's queued posts wait 90 s after this machine becomes the editor (its writes must
  sync first: no double post). Handover / shutdown wait for a send in flight.
- A never-opened connection (`NO_CONNECTION`: connect error / connect timeout) is now a definite
  "not created", even on create, so Upload-Post (inline upload) no longer ends up "Sending…"
  (outcome unknown) when you're offline. An unknown create outcome is still never re-sent.
- Gate: 1032 passed / 13 skipped (14 new in `test_post_queue.py`); ruff, format, mypy,
  `uv audit` clean. User click-through: held post, background send, offline fail, wait-online.

## 🐧 2026-10-16 — V3 P7: Linux AppImage (branch `feat/linux-appimage`)

- **`packaging/linux/build.sh [--arch x86_64|aarch64]`** → `dist/sortandpost-<ver>-<arch>.AppImage`
  (2.0.0: aarch64 273 MB, x86_64 305 MB). PyInstaller onedir + pinned appimagetool / type2
  runtime, built in a digest-pinned `ubuntu:22.04` container (glibc 2.35 floor; `--no-container`
  for CI). Bundles the same pinned exiftool Perl tarball as macOS (system perl runs it).
- **Desktop layer on Linux** (`desktop/_linux.py`): tray backend picked before pystray loads —
  AppIndicator (bundled PyGObject 3.50, pinned `<3.52` for GLib 2.72) when a StatusNotifier host
  is on the bus, XEmbed `xorg` when an X tray host exists, else headless. **Settings → Overview →
  Desktop app → Quit** (every OS, needed with no tray; server exits 76, tray follows). SIGTERM /
  SIGHUP = clean stop. Start at login = XDG autostart entry → `$APPIMAGE`. `binaries.host_env()`
  gives xdg-open / Reveal / exiftool the host's env, not the bundle's. A Linux no-keyring message
  on the posting settings. `--version` flag.
- **Tested in Lima** (arm64 natively, x86_64 in an amd64 container): launch / single instance,
  first-run wizard + CLIP download + index (JPEG / HEIC / CR2), rating → `XMP:Rating`, RAW
  untouched, search, delete → put back (no system-Trash offer), Quit from Settings + SIGTERM
  (final publish + lock release), autostart on/off, second machine → Take over editing,
  Wayland-only (weston headless). Then the user's click-through from the Mac browser.
- **Fixed during the click-through:** with no xdg-utils the browser launch went through
  Python's `webbrowser` with the bundle's libraries (`gio: undefined symbol`) — `open_path`
  now tries `gio open` / `$BROWSER` / browsers itself; and a restart moved to port 8081
  because the old server's TIME_WAIT connections made `port_free` say 8080 was busy — it now
  binds with `SO_REUSEADDR` like uvicorn. **That one affects macOS too** (ships with the next
  desktop rebuild).
- Gate: Mac 1018 passed / 13 skipped, Linux VM 1008 / 23; ruff, format, mypy, alembic check,
  `uv audit` clean.

## 🏷️ 2026-10-16 — V3 P5b closed + rename to sortandpost.photos (branch `feat/copy-rewrite`)

- **P5b was already applied** in `f741b0f` (2026-10-14) and never logged. Checked every edited
  CSV row against the code: all present except #8 (replaced by #12's Go back / Continue anyway
  dialog) and #177 (marked "delete", removed).
- **Display name → sortandpost.photos** (the user bought the domain): header, browser tab +
  welcome titles, wizard / restart / login-page / posts / data-folder texts, the tray tooltip +
  menu + quit messages, the CLI "not set up" message, macOS `CFBundleDisplayName` + copyright + DMG
  volume name, Windows version info + installer name + shortcuts (an upgrade deletes the old
  `sortandpost.lnk` shortcuts), README / CONTRIBUTING / SECURITY / docker.md / architecture titles.
- **Identifiers stay `sortandpost`** (package, CLIs, env vars, data folders, `.db` / `.app` / `.exe`
  / installer file names, keychain service, bundle id, LaunchAgent / Run value, tray window title +
  mutex): renaming them would break login items (absolute `.app` path), saved keys and existing
  data. Recorded under "Naming" in docs/architecture.md.

## ✈️ 2026-10-16 — V3.md #10: compose a post from the photo page (branch `feat/compose-from-photo`)

- `posts_ui.photo_posts_row` (was `posted_note`): a **Posts** panel with **Compose post**
  (`compose_button` with just this photo, titled "Post · <date>"; in a stack, the photo shown) and
  a chip per post the photo is in. Not gated, like the bulk toolbar's ✈.
- Placed beside Collections rather than next to Reveal / Open (those are per-file Paths rows,
  hidden under Docker and for missing files).
- Both panels now sit **under the photo, exactly as wide as it**: the image and panels share the
  `.sp-photo-left` column, and `.sp-photo-panel` uses `contain: inline-size` so chips wrap instead
  of widening it. Post links became chips styled like the collection chips. (Tried a separator
  and full-width cards first; the user preferred photo-width.)

## 🗂️ 2026-10-16 — V3.md #12: removing a folder in onboarding (branch `feat/onboarding-remove-folder`)

- Removing a folder already worked (a ✕ on each row of `_library_roots_editor`, the editor the
  wizard and Settings → Library share). In testing nobody noticed the icon-only button, and
  a folder's problem showed only in a tooltip.
- Each row now has a labelled **Remove** button (amber on a folder that can't be found) and a
  "Removed … (its files are untouched)" toast. A missing folder says so on its row (`_root_problem`:
  "Not found on this computer. Check the path, or remove it…" / the Docker mount hint).
- Wizard **Next** opens a dialog naming every folder it can't reach (**Go back** /
  **Continue anyway**). Before, it was a toast, and only when *no* folder could be reached.
- Test: `tests/test_library_roots_editor.py` (user_simulation). Tested hands-on as a fresh
  machine (scratch `SORTANDPOST_PREF_DIR` / `LOCAL_DIR`).

## 🔄 2026-10-16 — V3.md #9: Start setup over (branch `feat/reset-onboarding`)

- **Start setup over** (Settings → Library → Shared library folder, behind a confirm):
  `onboarding.reset_this_machine` deletes `local/onboarding.json` + `onboarding_started.json`
  and the pointer (`launcher_pref.forget_pointer`), then `_restart_app("/welcome")`. Keeps
  `device.json` (same device id if it rejoins), the working DB and all of `sync/`; re-picking
  the same folder runs the wizard as a joined library. Offered only for a `shared` /
  `remembered` pointer source (not a real `APP_DATA` or `.env`).
- The Shared library folder card moved from Sync & storage to the top of **Library**
  (`_settings_card(anchor=…)`); Overview shows "Library <path> · Change" linking to it.
- **Fix found in the click-through:** after the restart, the old tab's NiceGUI reconnect
  reloaded `/settings`, which setup mode didn't serve (404). `run_setup` now redirects every
  app page (`_is_gated`) to `/welcome`; `/achievements` joined `_GATED_PREFIXES`.
- Tests: `test_forget_pointer`, `test_start_setup_over_forgets_only_this_machines_choice`.
  Tested hands-on as a fresh machine (scratch `SORTANDPOST_PREF_DIR` / `LOCAL_DIR`).

## 🛡️ 2026-10-16 — S10: the small ones (branch `fix/s7-add-folder-validation`)

- **Live conflict merge** — `SyncManager.merge_arrived_copies` on the sync tick (every
  `_LIVE_MERGE_EVERY_SEC` = 60 s while `writes_open`): conflict copies unchanged for
  `_LIVE_MERGE_SETTLE_SEC` (30 s) are merged with `_merge_conflicts(copies, live=True)` — the
  working DB is always the base (never swapped under the running app), the published DB is
  left out. An always-on writer no longer sits on another machine's edits until a restart.
- **Delete dialogs** (photo page + bulk) say "This moves N files out of M folders" and list up
  to 4 folders (host spelling) — `deletion.files_to_move` via `app._delete_preview`, off the
  event loop.
- **Put back** — progress stage `restoring` ("Putting back n/N" in the status bar, cleared in a
  `finally`), a "Putting back…" toast, and the grid reload waits 3 s so the summary toast is
  readable (the instant reload wiped it — why it "never appeared").
- **Read-only keys** — 1-5 / 0 / `f` on the photo page and `/rate` toast "read-only — … ignored".
- **Orphaned workers** — `procwatch.pool_worker_init` (every `ProcessPoolExecutor`: decode,
  isolated decode, post export) watches the parent (`parent_alive_check`, moved from
  `desktop.control`) and `os._exit`s ~2 s after it dies; the resource tracker then exits too.
- **Late toasts** — `app._notify_late` for 18 after-await `ui.notify` calls: no more
  "parent element this slot belongs to has been deleted" ERRORs.
- **Stale paths** — `sweep_presence(prunable=…)` deletes an absent `photo_paths` row (+ its
  `scan_state`) when the photo has a present copy elsewhere and `scan._really_gone` says the
  path is under an online, non-empty root with nothing there. Missing photos keep every row
  (constraint #8); an unplugged drive's duplicates are kept.
- Tests: live merge + read-only no-op, SIGKILL'd parent's worker exits (failed without the fix),
  rename prunes / offline + empty root don't, put-back progress, `files_to_move`. Hands-on:
  delete dialog + undo signed off; live merge / read-only keys / kill -9 trusted to tests.

## 🛡️ 2026-10-16 — S9: tag-create race (branch `fix/s7-add-folder-validation`)

- **`db.tags.get_or_create_tag(session, name, *, kind, facet)`**: select, else
  `INSERT … ON CONFLICT(name) DO NOTHING` + re-select — two sessions (two tabs, or the indexer
  importing file keywords while the user tags) both creating a tag no longer lose one action to
  `UNIQUE constraint failed: tags.name`. Replaces the select-then-add in `db.tags`,
  `clip.tagging` (keeps its facet back-fill), `indexer.reconcile` and `db.deletion` put back.
  `sync.merge` left alone (its target DB has no concurrent writer).
- **`add_manual_tag`** inserts the `photo_tags` row insert-or-ignore on `uq_photo_tag`: a lost
  race returns `False` with no `changes` row. The indexer-vs-user race on one photo + one tag
  is accepted.
- 3 new tests (`_RacedSession` commits a second session between the check and the insert; both
  race tests failed with the S9 `IntegrityError` before the fix). Hands-on: app booted for
  two-tab flagging; signed off.

## 🛡️ 2026-10-16 — S8: photo page tags wrap; tag names capped (branch `fix/s7-add-folder-validation`)

- **Overflow**: the info column is `items-start`, so the tag / suggestion / collection rows sized
  to their content and never wrapped — now `w-full`. A pill's name truncates with "…"
  (`app._tag_pill_label`; > 30 chars repeats it in a wrapping tooltip, capped at 300). The
  photo page lists 60 tags, then "+N more" (`_TAGS_SHOWN`).
- **Phone**: the photo page row was 484px on a 390px screen (image shrank to nothing) for any
  photo — below 640px the info column now goes under the image (`.sp-photo-main` CSS).
- **Tag names** (`tag_names.MAX_TAG_NAME_LEN` = 100, `is_valid_new_tag_name`): new tags only —
  `add_manual_tag`, `tags.yaml`, and **file keywords on import** (`reconcile._reconcile_keywords`
  normalizes whitespace, skips control chars / > 100 with a log line). An older long tag is
  still written to files (`embeddable_keywords` checks safety only). Trade-off: a skipped
  keyword isn't in the DB, so a later tag edit rewrites the file without it.
- **Typing a tag** (`app._tag_input`, photo page + bulk toolbar; both now go through
  `_typed_tag_name`, the bulk box had no checks): `maxlength=100` and a `90/100` … `100/100`
  hint from 90 characters.
- 4 new tests. Hands-on tested: 300 tags + a 3000-char tag on one photo (desktop + phone width),
  the counter in both boxes.

## 🛡️ 2026-10-16 — S7: Add folder checks the folder (branch `fix/s7-add-folder-validation`)

- **`library_roots.check_new_root`** → `RootCheck(root, error, warning, replaces)`, used by the
  Add folder dialog (Settings + wizard share `app._library_roots_editor`) and the "your other
  computer's folders" suggestions. Normalizes the path (`~`, trailing `/`, `..`, quotes).
- **Refused** (message in the dialog): relative path, a file, `/` / drive / home / home's
  parent, anything inside the app's own folders (`app._app_data_dirs`: `local/`, `sync/`, the
  per-machine folder), a duplicate (`lib` vs `lib/`, a symlink), a folder inside a root.
- **Warned** (button becomes "Add anyway", reset on edit): a folder that isn't there now
  (offline drive, constraint #8); one that contains existing roots — they're replaced on save.
- **Docker**: only the mount point is checked (absolute, not `/`, not under app data, no
  duplicate / nesting); not mounted yet is normal.
- **Scanner** (`scanner.walk_roots`): a full walk skips a saved root nested in / equal to
  another, or inside app data, so older `library.json` files stop double-walking.
- 9 new tests. Hands-on tested: every refusal / warning / replace case in Settings → Library.

## 🛡️ 2026-10-16 — S6: first scan never rewrites a file's rating (branch `fix/s6-duplicate-rating-writeback`)

- **First index only reads** (`reconcile_metadata(first_index=…)`, set by `persist_decoded`
  when the path was never indexed with these pixels): no DB -> file write, and a file `0`
  never clears a DB rating.
- **Newest copy wins**: on a first index, a file-sourced DB rating is beaten only by a copy
  newer than every other present copy (`_newest_other_copy_ns`), so scan order doesn't matter.
- **Out-of-range file ratings** (`EmbeddedMetadata.rating_unsupported`): `-1` reads as
  unrated, `> 5` as 5★, and reconcile never writes into that file.
- 6 new tests (2 end-to-end with real exiftool, failing before the fix). Hands-on tested: a
  fresh library with 3 copies rated 2/4/3 (newest = 4) + `-1` / `99` files -> 4★ / unrated /
  5★, every file byte-identical after the scan.
- Noted for later: V3.md #12, add / remove photo folders in the onboarding wizard.

## 🛡️ 2026-10-15 — S4 + S5: startup never bricks, folder picks are checked (branch `fix/s4-startup-bricks`)

- **Saved folder unavailable** (`config.LibraryUnavailable`): missing -> never recreated as an
  empty library; an `OSError` while opening it -> same. The web app starts in setup mode with
  "Your library folder isn't available" (path, reason, Try again, auto-reopen when a missing
  folder comes back, another-folder picker unless `APP_DATA` set it); the CLIs print and exit 1.
- **Broken `config.yaml`** (`AppConfig.load_lenient`): bad YAML -> defaults; a bad value ->
  that setting's default only; copy in `sync/snapshots/config-broken-<sha8>.yaml`; banner on
  `/` + Settings → Sync & storage row.
- **Folder picker** (`onboarding.inspect_folder`): resolves `..`, refuses a target this user
  can't create / write (`/etc`, `/`, `/Users/sortandpost`) or a path through a file;
  `app._adopt_sync_dir` turns a late `mkdir` failure into a toast (S5).
- 11 new tests. Hands-on tested: missing NAS folder (picker messages, Try again, auto-reopen
  on mkdir) and a config.yaml with two bad values.

## 🛡️ 2026-10-15 — S3: failed exiftool writes are failures (branch `fix/s3-exiftool-write-failures`)

- `ExiftoolClient._commit` counts exiftool's summary instead of substring-matching
  `"image files updated"` (which matched `0 image files updated`): a write succeeds only with
  ≥ 1 file updated / unchanged and none "weren't updated due to errors".
- **The user is told:** `metadata.collect_write_failures` (per thread) + `app._io_write` around
  the UI write paths -> a warning toast "Saved in the library, but couldn't write it into
  <file> (the file is read-only or in use)". The DB change still lands.
- 4 regression tests (read-only file raises for rating / keywords / restamp and stays
  byte-identical; collector; unchanged = success; `set_rating` saves + reports). Hands-on
  tested with a `chmod 444` sample.

## 🛡️ 2026-10-15 — S2: one undecodable file no longer aborts a scan (branch `fix/s2-undecodable-file-scan`)

- `DecompressionBombError` (not an `OSError`) is a `DecodeError` in `load_image` / RAW previews;
  the inline decode (small + watchdog passes) catches any exception per file, so the rest of
  the pass, the presence sweep and tombstones still run.
- **Worker deaths:** in-flight files are recorded `decode: worker crashed` (never retried in the
  app process), finished ones kept, the pass continues on a fresh pool; later passes decode a
  suspect only in a one-worker throwaway pool (`scan._decode_isolated`).
- 3 regression tests (fail before, pass after). Not hands-on tested (indexer-only).

## 🛡️ 2026-10-15 — S1: unmergeable conflict copies (branch `fix/s1-unmergeable-conflict-copy`)

- **Merge tolerates newer / broken copies:** unknown `changes` ops (filtered in SQL — the ORM
  raised `LookupError`), rate values outside 0–5, rows for photos neither side has are skipped
  and counted (`MergeSummary.skipped_rows`). Each source commits on its own; one that still
  fails is rolled back alone (`failed`) and moved to `sync/snapshots/unmergeable/`, as is a
  copy that fails `quick_check`. `/settings` lists them ("⚠ Couldn't merge").
- **No zombie writer:** `SyncManager._become_writer` — if merge / reconcile / verify fails after
  the lock is written, release it, stay read-only (header: "couldn't open the library for
  editing", reason in `/settings`), retry after 60 s. Writable ⇒ heartbeat thread running.
- `db merge` CLI exits 1 and leaves the copy in place on failure. Hands-on tested.

## 🖱️ 2026-10-15 — Photo page: prev / next buttons (branch `feat/photo-side-arrows`)

- Round ‹ / › buttons pinned to the screen's left and right edges on `/photo/{hash}` move like
  ← / → (same resolved view, `location.replace`; hidden at either end). The photo row is
  padded so they never cover it. Keys and buttons share `_go`. Hands-on tested.
- Tried first and dropped: mouse-wheel paging over the photo (would be annoying).

## 🐛 2026-10-15 — Issues.md sweep (branch `fix/issues-list-2026-10-15`)

- **Duplicate collections:** `DuplicateNameError` on create / rename with a taken name
  (case-insensitive); dialogs warn; the add-to menu's "New collection…" reuses the existing one.
- **Settings → Posting:** provider toggle → dropdown; Upload size "Reset to defaults"
  (2048 px / 90, from `PostingConfig`).
- **Quit → Trash:** a notice when the Trash refuses files (cause was `local/` in Synology,
  fixed 2026-10-08); Settings' flush warns with the reason.
- **SQL `disk I/O error`:** closed — the 2026-10-08 root cause, none since the move.
- All open Issues.md items closed. Hands-on tested (except the packaged-app Quit notice).

## 🧪 2026-10-15 — Docker full test, helper shelved; Docker ships as **experimental**

- **Full sandbox test** (scratch copies of `browser_test_data` + sample photos, port 8090):
  join wizard, re-index by pixel hash (0 new / 0 thumbs / 0 re-embeds), all pages, rating →
  DB fan-out + one EXIF write, publish, Docker ↔ native Mac handover both ways, clean stop
  (release + final publish), password mode on `0.0.0.0`, `indexer --once`, `db snapshot`.
- **Fixed:** a new container seeded its roots from `config.yaml` (another machine's paths →
  scanned nothing); it now registers `/library` (host = `SORTANDPOST_HOST_LIBRARY_DIR`).
  `ServerGuard` is added last so it wraps the onboarding redirect (a foreign Host got a 307 +
  cookie on `/`). The wizard no longer says "Last used on <this machine>".
- **Helper shelved:** the host file-manager helper is removed for the first release (too much
  setup). Under Docker, copy buttons copy each file's **network path** (per-folder `network`
  in Settings → Library; `\\nas\share\…` on Windows, `smb://…` elsewhere), with a
  clipboard fallback for plain-http LAN origins. Bulk toolbar: copy paths.
- **Docker is listed as experimental** for the release.
- **Open:** `indexer --once` / `--reembed` ignore the write lock (only continuous mode checks
  it) — proposed: refuse if another machine holds it, or if this device's own lock heartbeat
  is fresh (the app is running). Cosmetic: a new lock's `db_generation` lags until the first
  heartbeat.

## 🐳 2026-10-15 — V3 P6a–c: Docker validate, server login, helper (branches `v3-p6a/b/c-…`)

- **P6a Docker:** first real `docker compose up --build` end to end (CLIP on CPU, wizard,
  39 photos indexed, EXIF rating through the bind mount, delete → trash → put back, a
  watchdog scoped pass, an online-only stub detected). Image installs from `uv.lock`
  (`[tool.uv.sources]`: Linux torch/torchvision from PyTorch's CPU index; mac/Windows pins
  unchanged), deps-only layer, digest-pinned bases, non-root via
  `packaging/docker/docker-entrypoint.sh` (`PUID`/`PGID`, re-owns only `/data/local`),
  `GET /healthz` + healthcheck. Under Docker the scan always skips online-only stubs and the
  banner says "Always keep on this device" (no Download & index). `uv audit` joins the gate.
- **P6b login** (`sortandpost/auth.py`, `ServerGuard` pure-ASGI middleware, so static mounts and
  socket.io are gated): `SORTANDPOST_PASSWORD` / `_FILE` → scrypt hash, HMAC session cookie
  `sp_session_<port>` keyed by `local/session_secret` (also NiceGUI's `storage_secret`, L1),
  5 failures / 5 min limit, header sign-out. Always on: Host allowlist (loopback +
  `SORTANDPOST_ALLOWED_HOSTS`, else a password is required) and same-origin check for
  websocket / non-GET. `HOST` default → `127.0.0.1`. Caddy HTTPS example in Docker.md.
  Security.md H1, M1, L1, L2, L3 fixed. Tests: `test_auth.py` (17).
- **P6c helper:** `/open` only runs the default app or the saved Open-with app (M2), `/listdir`
  confined to roots + home + drive/app folders, `/health` lists nothing, runs on macOS's
  python 3.9 (was a `match` syntax error). `packaging/helper/` (launchd installer, `.bat`),
  Settings → File-manager helper card (Docker only). Docker.md: always-on NAS + bind-mount
  performance sections. Tests: `test_helper.py` (24).
- **Tested:** P6a in the container, P6b natively (login / logout / cross-origin 403 /
  thumbs 401) and in Docker, P6c helper card + `/listdir` refusal in a browser.
  **Not tested:** Synology `PUID`/`PGID`, Windows, a real Reveal click through the helper.

## 🔁 2026-10-14 — V3 P6d: editing checkout, Docker ↔ desktop (branch `v3-p6d-editing-checkout`)

- **Problem:** an always-on Docker writer renews the lock forever, so every desktop app stayed
  read-only. **Fix:** request → grace → grant → take, through `sync/` files only
  (`sync/handoff.py`, `SyncManager.request_edit / incoming_request / deny / maybe_hand_over`).
  The header has **Take over editing** / **Keep editing** / **Cancel** / **Ask again** buttons
  (`app._edit_lock_controls`); a tab reloads when its machine gains or loses editing.
- **Lock changes** (`sync/lock.py`): `handoff_to` / `handoff_generation` (grant, or release
  `""` on quit, which no longer deletes the lock), `denied_*`; `lock_status()` makes a
  taker wait until its synced DB reaches the handoff generation (or the handoff goes
  stale). `heartbeat()` steps down when another live lock replaced ours and leaves a
  conflict copy for the merge. A free lock is left for a machine that's asking.
- **Write guard** (`changelog.set_write_guard`): `record_change` / delete / put back raise
  `ReadOnlyError` ("Not saved" toast) once this machine isn't the writer. Indexer stops between
  files on handover (`app._stop_indexer`); the indexer CLI hands over too.
- **Docker:** compose mounts `SYNC_DIR` → `/data/sync` and `local/` on its own volume
  (`LOCAL_DIR`), `hostname: DEVICE_NAME`, port bound to `127.0.0.1` (`BIND`).
  `sync/online_only.py` + banner: under Docker, online-only files in `sync/` (they read as
  I/O errors in the container — tested with OneDrive Free Up Space).
- **Tested live:** Docker ↔ native Mac on a shared folder and on OneDrive. Handover is about 33 s, a
  rating carries across, quitting returns the lock to Docker in about 2 s, EXIF writeback through
  the bind mount works. Tests: `test_sync_handoff.py` (12), `test_sync_online_only.py` (3).
- **Next:** P6a Docker validate + harden (incl. "Download & index" under Docker), P6b login.

## 🔎 2026-10-14 — V3 P10: Rebuild AI index button (branch `v3-p10-rebuild-ai-index`)

- **Settings → AI search & tagging → Rebuild AI index** (lock-gated, confirm dialog). It only files
  a request on `indexer.service.REBUILD` (`RebuildControl`); the indexer loop thread runs
  `scan_clip_once(reembed=True)` between cycles, never beside a normal CLIP pass (a re-embed
  deletes the matrix). Pause / Quit stop it between batches; the ordinary CLIP pass resumes.
- **Mismatch banner** on `/` (and a line in the Settings card) when a CLIP pass hits `ModelMismatch`
  (`REBUILD.mismatch`, cleared after a good pass / rebuild), with the same button.
- Removed the CLI hint label; `--reembed` error texts point at the button (CLI flag stays).
- Download button renamed "Download AI Tagging Model (CLIP)" (copy CSV updated).
- Test: `test_rebuild_request_runs_a_reembed_on_the_indexer_thread`. User-tested in the browser.
- **Next:** below the two-week cut line — P6a Docker validate + harden.

## 🔎 2026-10-14 — V3 P9: missing photos judged per computer (branch `v3-p9-missing-photos`)

- **Bug confirmed** (`tests/test_missing.py::test_unscoped_sweep_marks_the_other_computers_photos_missing`):
  a full scan's `sweep_presence` judged every shared `photo_paths` row, so machine B marked
  A-only photos absent + set the shared `missing_since` (and hid them from B's grid).
- **New `sortandpost.missing`**: `PathScope` (this computer's roots + other devices' roots from
  `sync/devices/*/library.json`, `library_roots.other_device_roots`). A path is *mine* (under my
  roots), *another device's* (left alone), or an *orphan* (under nobody's roots, e.g. a removed
  folder — judged by whoever scans). The sweep takes `judged=` and only touches mine + orphans.
  **Missing here** = has a judged path, none present (SQL `missing_here_clause`, substr prefix
  match, case-sensitive). `missing_since` keeps its shared "no copy anywhere" meaning.
- Grid / filters / dedup / camera list / Rate / collections use "missing here" (fallback to
  `missing_since` when no scope is configured — tests, scripts). A-only photos show in B's grid
  (user's choice). Known limitation (accepted): identical root spellings on two machines can't
  be told apart.
- UI: ⋯ filter → **Missing photos only** (one by one, no stack collapsing / badges), tile pill +
  photo-page reason **folder offline / file gone / folder removed** with a hint; paths on
  another computer say "(another computer)" without Reveal/Open. Status bar shows
  "N missing (folder offline)" only while a root is offline; Overview "missing" tile removed.
- **Indexer re-checks roots** every `root_check_sec` (5 s): a folder coming back / going away /
  added re-arms the watchdog observer and runs a full pass at once (before: watched only roots
  present at start, so a re-plugged drive waited for the 15-min full scan).
- User-tested on `browser_test_data` with scratch folders (offline drive, deleted file, fake
  second device). +13 tests.

## ✍️ 2026-10-14 — Onboarding + settings copy pass

- Applied the reviewed wording in `copy/onboarding_settings.csv` (`new_text` column) to
  `/welcome`, `/settings` and the posting page: "sortandpost.photos" branding, "database"
  instead of "library" for the shared folder, plainer indexing / AI / delete / trash text.
  Strings only — no behavior change. User-tested on a fresh-install boot.
- Removed the "This setup keeps this computer's private files…" note from Settings (no longer
  needed). Posting intro prefix is now "sortandpost.photos" for every provider; Robopost's
  `about` dropped "clean".
- Stat tile "CLIP embeddings" is now "Machine suggested tags".
- Pattern for future copy passes: edit `new_text` in the CSV, then apply by matching string
  nodes via `ast` (many are implicit-concat / f-strings), rewrap to 100 cols, `ruff format`.

## 🪟 2026-10-10 — Windows Reveal fixes (user-tested on the rebuilt Windows app)

- **Reveal opened Documents**: `["explorer", "/select,<path>"]` made Popen quote the whole
  `"/select,C:\a b"`, which Explorer can't parse once the path has a space, so it opened
  Documents (OneDrive-redirected here). `reveal._explorer_select` now passes the raw command
  line `explorer /select,"<path>"`; same fix in `tools/sortandpost_helper.py`.
- **Bulk Reveal opened one window per file**: `_win_select_grouped` never worked — ctypes
  truncated the 64-bit PIDLs (no `restype`) and the call faulted into the fallback. Now typed,
  COM-initialised on the calling thread, and the HRESULT is checked: one window per folder with
  every file selected. (The Docker host helper still opens one window per file on Windows.)

## 🛟 2026-10-08 — Prod crash fix: working files out of sync folders + boot recovery

- Prod (a legacy single-folder install inside Synology Drive) stopped booting: Synology evicted
  `local/sortandpost.db-journal` before uploading it → `disk I/O error` on every open. Fixed
  by hand, then prod moved to the split layout (Issues.md has the full write-up).
- **Shipped** (user-tested on a simulated Synology install): `cloud_folders`, `relocate`
  (automatic move of `local/` out of a sync folder at startup), `sync.recovery` (boot
  recovery before any DB open, merging salvaged unpublished edits), daily snapshots
  (`snapshot_every_hours`) + Settings "Back up now", `/` banners. New DMG built from it.

## 🚧 2026-10-05 — V3 started (`V3Plan.md`)

- **P0 done**: `V3.md` items numbered + phase-tagged and linked to `V3Plan.md`;
  `Achievements/Achievements.md` typos / empty row / Y-N case fixed (text and points untouched).
- **P1a done** (user-tested): `post_export.fit_and_pad` / `IgSpec` / `is_instagram_ratio`
  (exactly 4:5, 1:1, 1.91:1; 9:16 for a Story; ~1.5% tolerance) / `resolve_ig_spec` /
  `upright_sizes`; `export_jpeg(..., ig=)` and `export_key(..., ig=)`. `Post.ig_format/ig_border/
  ig_color` live in `network_settings["instagram"]` (`format`, `border` 0-100 px, `padColor`),
  never sent to robopost. Composer: format toggle (Story only for STORIES), border slider,
  native color picker + hex field, live CSS preview.
- **P1b done** (user-tested: a real Bluesky + Instagram split draft): `posts.plan_send` →
  `SendGroup`s — other channels first, then Instagram with `IgSpec`-sized uploads (cached as
  `media_cache["<hash>#ig"]`); one create to every channel when all photos already have an IG
  ratio. Each create is a `Post.parts` entry (`sending → sent | failed`, its `channel_ids`),
  `sending` saved before its export and until the create answers; a failed/unknown first part
  stops the send. Retries go only to `unsent_channels`; `resolve_interrupted` settles just the
  part in doubt (legacy no-parts posts keep the old path). "Partly sent" = `failed` with a sent
  part (editable, sent channels locked, counts as posted). Confirm dialog lists the creates in order.
- **Schedule quick-pick done** (user request, user-tested): the composer's "When" is a
  Buffer-style grid — today + 6 days × `posts.SLOT_HOURS` (9 / 12 / 17 / 19 local), one minute
  per day (1-29, `slot_minute` seeded by post id + date, so stable), past slots greyed;
  "Pick a date & time" opens the old date/time inputs (auto-open for an off-grid time).
- **P2 done** (user-tested): `clip.enabled` (shared `config.yaml`, default on). Off = `scan_clip_once`
  returns `ClipStats(disabled=True)`, the in-app/standalone indexer skips CLIP, text search falls back to
  `search.filters.text_match` (file path, applied tag, camera; every term must match, library order),
  Subject filter stops matching suggestions, `/review` + nav + status-bar count + photo-page ghost pills
  hidden. Wizard step "AI search" (new library) + Settings → "AI search & tagging" switch with a confirm
  that can run `clip.model.delete_cached()`; startup deletes this machine's weights when the flag is off.
  Also fixed: "Download / verify CLIP model" failed in a process launched with `HF_HUB_OFFLINE=1`
  (huggingface_hub caches it in `constants.HF_HUB_OFFLINE` at import) — `_try_load` now patches the constant.
  Known quirk: `local/models` is shared by all libraries on a machine, so an off library deletes weights an
  on library needs (re-downloads). Pre-existing: `_GRID_RESTORE_JS` timeout TypeError on reload (app.py ~1656).
- **P3a + P3b done** (user-tested, built together): `sortandpost.achievements` (engine) +
  `achievements_ui` (page, header chip, toasts, profile editor). Definitions parsed from a bundled
  copy of `Achievements/Achievements.md` (`resources/achievements/`, test keeps it identical; Angel/Devil
  art beside it). Count triggers computed from existing state (photos, rated photos one per stack,
  collections, posts sent to ≥1 channel); "not on first day" = earliest `first_indexed_at` is today.
  Unlocks + reveals in per-device `sync/devices/<…>/achievements.json`, union = truth (no merge);
  profile (name + Angel/Devil/Off) in `sync/profile.json`. Background check every 10 s (+ `poke()` after
  ratings / new collections). New unlocks are **sealed**: the toast doesn't name them (Reveal button),
  the header chip shows "N new", `/achievements` shows glowing cards clicked open one at a time into a
  reveal dialog, and **points only count once revealed**. Konami on `/achievements` (opens its reveal
  directly), "github" in the `/` search, Devil mode from Settings. Settings → Profile & achievements;
  wizard step "You" (new library, or joined with no profile). No nav-bar entry — the 🏆 chip links there.
  Also: "Reader" devil text fixed ("…looked at the GitHub!").
- **P5a done**: `tools/export_copy.py` (AST walk from the `/settings` + `/welcome` page functions
  through everything they call) → `copy/onboarding_settings.csv` (295 strings; `new_text` column;
  rows matched back on `text`, not line). User is editing it; P5b applies it.
- **P4a done** (user-tested live against a self-hosted Postiz + robopost regression): new
  `sortandpost.posting` package — `ProviderSpec` (declarative: auth placement, endpoints, JSON
  paths, errors, rate limits, timeouts, capabilities, base-URL rules, per-network `FieldSpec`s) +
  one `build_payload` per provider; one shared `ApiClient`; generic `ratelimit` (whole send
  checked up front, log in `local/<provider>.json`, `posting.rate_limit_overrides`). robopost
  and Postiz are spec modules; top-level `robopost.py` removed. `secrets_store` keyed by spec
  (`get_key/set_key/clear_key/cached_key`); robopost's keychain item unchanged. `Post.provider`,
  parts carry `provider` + `remote_post_ids`, media cache entries carry `provider` (legacy files
  load as robopost). Settings → Posting: provider toggle, per-spec key row / server address
  (autosaves; Cloud / Self-hosted presets; http only to LAN hosts) / rate-limit line / connection
  test that names the server. Composer renders per-network fields from the spec, flags channels
  not in the active provider ("Clear them"). Found live: Postiz took > 60 s to answer a create
  (it was created) → generic `create_timeout_s`, Postiz 180 s. Also fixed a circular import when
  `sortandpost.posting` is imported first. Tests: `test_posting_client.py` (every check × every
  spec), `test_ratelimit.py`, `test_postiz.py`, send-path provider tests.
- **P4b done — Zernio instead of Buffer** (user-tested; branch `v3-p4b-zernio`). Buffer's API
  (GraphQL, relaunched May 2026) has **no upload endpoint**: media must be a public HTTPS URL, which
  a local-only app can't provide → skipped. Zernio (free: 2 accounts) added as a spec module
  `posting/zernio.py`. Shared code got three *generic* spec fields (no vendor branches):
  `upload_style="presigned"` (+ `upload_put_url`, `presign_fields`: presign call, then a PUT to
  storage with a separate client that never carries the API key), `idempotency_header`
  (`CreateRequest.idempotency_key`, a fresh uuid per create; creates are still never retried),
  `channel_require` (list only active accounts). Verified live 2026-10-05: auth = `GET /v1/accounts`
  (no auth-check endpoint; bearer key), presign → PUT → `publicUrl` serves the image, channel-less
  draft (`isDraft`), scheduled post to a Bluesky channel (`status: scheduled`). **Not verified live:**
  first comment (`platformSpecificData.firstComment`, instagram/facebook/threads/linkedin/youtube),
  Instagram Story (`contentType: story`), Pinterest `boardId`/`link`/`title`. Zernio dedups an
  identical post (same account + text + media) for 24 h with a 409 → status hint. Free plan 60
  req/min → `rate_limits["upload"] = 50/min` (one presign per photo).
  Tests: `test_zernio.py`; `test_posting_client.py` runs every check on Zernio plus presigned-PUT
  and idempotency tests (its fake server now handles two ops on one route).
## P4c — Upload-Post (branch `v3-p4c-upload-post`)

- Fourth posting provider (`posting/upload_post.py`). It did **not** fit presigned uploads: photos go
  inside the create (multipart), and there are no drafts. New generic spec fields: `upload_style="inline"`,
  `drafts`, `single_account`, `parse_channels`, plus `Channel.account`. Schedule-only in the composer.
  Facts + what's unverified: CLAUDE.md "Upload-Post facts". Verified live with a Bluesky post scheduled
  for 2026-11-05 (deleted afterwards in the Upload-Post web UI).
- Tests: `test_upload_post.py`; the shared client suite skips upload/channel checks that don't apply.
- Not done: cancel a scheduled job from the app; first comment / Story / Pinterest live checks.
- **Next: P5b** (apply the copy CSV).

## 🔑 2026-10-05 — Keychain freeze fixed; version 2.0.0

- Issues.md "the whole app freezes while a macOS Keychain prompt is open": `/settings` read the
  robopost key on the event loop. Now every keychain call (`get` / `set` / `clear`, backend
  name) runs via `run.io_bound`; `secrets_store` caches the read per process (a lock makes
  concurrent first readers share one prompt; a denied read is cached until restart or a save).
  Settings → Posting renders "Checking the keychain…" then fills in; the compose page's
  send checks use `cached_robopost_key()` and load it off-loop. `post_send` was already off-loop.
- Test: `tests/test_keychain_off_loop.py` — a keyring that blocks like an open prompt; the panel
  renders under `nicegui.testing.user_simulation` and shows `••••1234` once released (fails on
  the old code). Cache: one read, save / remove / env var need none.
- `__version__` → **2.0.0**. Rebuild + GitHub release still wait on the ToDo.md decisions.

## 🏷️ 2026-10-05 — Photo-page tags: ✕ on CLIP tags; a stack's tags live on its top photo

- ✕ on every applied tag. On an approved CLIP tag it calls `clip.tagging.unapprove`: drops the
  `photo_tags` row, rejects the prediction (so it isn't re-suggested), `tag_remove` +
  `clip_reject` change rows; merge already replays both (test in `test_sync_merge.py`).
- In a stack, tags live on **one member only**, `app._tag_home` = `stacks.embed_target` (the
  top photo; the JPEG when the top is a RAW). Photo-page add / approve / reject and bulk tag
  act there and write only its file, so tagging never changes the top. Remove clears every
  member (DB only for the hidden ones) — cleans up tags the old fan-out spread. The photo page
  shows the tag home's tags, with a note on hidden members. Ratings still fan out.
- "Make this the top photo" moves the tags first (`db.tags.move_tags`: keeps each tag's
  source, skips the `to-edit` marker, `tag_add` / `clip_approve` + `tag_remove` rows) and
  rolls the move back if the file write fails.
- Hands-on tested by the user.

## 🥇 2026-10-03 — "Make this the top photo" (PR #47)

- Photo page: a button beside a stack's filmstrip (`app._apply_make_top`). It rewrites that
  photo's own rating + keywords into its file (`ExiftoolClient.restamp` always rewrites,
  writing unrated as an explicit `XMP:Rating=0`), so its mtime becomes the stack's newest and
  it becomes the top photo and embed target; `photo_paths` is refreshed. Never writes a RAW.
- Use: fix stacks whose original got bumped to the top by the old fan-out writes. The stale
  ratings already embedded in those originals stay there. Hands-on tested.

## 🗂️ 2026-10-03 — Stacks write only the top photo's file (PR #46)

- Ratings / tags still go to every stack member in the DB, but only the stack's embed target
  is written: its newest member that can carry metadata (`stacks.embed_target`; for RAW+JPEG
  the JPEG). Covers the photo page, bulk rate / tag, `/rate`, `/review` (`app._file_exif`).
  Writing every member changed the originals' mtimes and flipped the stack's top photo.
- The indexer's reconcile no longer writes a DB rating back into a non-target member's file
  (`reconcile_metadata(write_back=False)`, folder-scoped `build_stacks`).
- Photo-page arrows: the page finds itself as its top photo or any stack member
  (`library_view.locate`) and re-resolves the view once if the cached order has none of them
  (Issues.md: arrows went dead after re-rating). Tests: `tests/test_stack_file_writes.py`,
  `test_locate_finds_a_stack_whose_top_photo_changed`. Hands-on tested.

## 🏷️ 2026-10-02 — Photo-page tags (Issues.md "shows no tags")

- `/photo/{pixel_hash}` gets a **Tags** section in the info column (facts → tags → Paths):
  applied pills (✕ on manual tags), dashed ghost pills for pending CLIP suggestions (✓ approve,
  ✕ dismiss, score tooltip), and an add-tag input. `_photo_tag_state` + `_apply_photo_tag`
  (`app.py`) run via `run.io_bound` and reuse `add_manual_tag` / `remove_manual_tag` /
  `approve` / `reject`: `changes` row + keyword re-embed into the file, read-only mode hides
  the controls. No schema change.
- Collections chips are now rounded-square with a larger font so they read differently from tags.
- `tailwind.css` rebuilt for the new classes. Hands-on tested by the user.
- Not done: ✕ on CLIP-approved tags; tags fan out to stack members (photo page = one photo).

## 🔒 2026-10-02 — Security review; C1 + H2 fixed (`Security.md`)

- Full review written up in **`Security.md`** (severity + status per finding). Docker-release
  work (login, bind to localhost, Host/Origin checks, pinned builds) planned in **`Docker.md`**;
  README now warns to run only on trusted networks.
- **C1 fixed** — a tag name with a line break became extra exiftool `-stay_open` arguments
  (reproduced: `-Directory=` moved a photo out of the library, `-if` ran a shell command).
  `ExiftoolClient._execute` refuses `\n`/`\r`/NUL in any arg; new `sortandpost.tag_names`
  normalizes/validates names in `add_manual_tag` + `load_vocab`; `embeddable_keywords` drops
  unsafe names from older/merged rows.
- **H2 fixed** — delete / tombstone sweep moved any `photo_paths` path. Now only files under
  this machine's library roots that still hold the deleted pixels (size+mtime, else re-hash);
  `delete_photos` / `apply_pending_tombstones` take `roots`.
- Accepted: H1 (no login on `0.0.0.0` source/Docker runs, until the Docker release), H3 (sync
  folder trusted; single-user). M1/M2/L1–L3 deferred. Hands-on tested by the user.
- Found while testing: the photo page has never shown tags → Issues.md.

## 🍎 2026-09-30 — macOS rebuild on the locked deps; release prep

- `packaging/macos/build.sh` from `main` (uv-locked) → `dist/sortandpost.app` (659 MB),
  `dist/sortandpost-1.1.0-arm64.dmg` (260 MB), ad-hoc signed, signature verifies. Frozen
  `--serve` smoke: scan of 411 files + CLIP on MPS fine. **Not for release**: still 1.1.0
  (already a GitHub release) and it has the Keychain freeze below.
- **Found: Keychain freeze** — `/settings` (`posts_ui.py:784` `_key_row`) calls
  `get_robopost_key()` → `keyring` → `SecItemCopyMatching` **on the event loop**. A rebuilt
  ad-hoc app has a new signature, so macOS shows a Keychain access prompt, and every page
  hangs until it's answered (`sample <pid>` showed the uvloop thread in
  `SecKeychainItemCopyContent`). Dev runs never prompt (stable Python binary). Deferred by the
  user to the next build. Fix plan: keychain reads off-loop (`run.io_bound`, "Checking
  keychain…" placeholder), cache the key in memory per process, a test that `/settings`
  renders while a read hangs. Also check `posts_ui.py:600` (send dialog) and `post_send.py`.
  A Developer-ID-signed app keeps the Keychain "Always Allow" across updates; ad-hoc doesn't.

### Release process (GitHub) — used for 3.0.0 (beta), 2026-10-19
1. Repo `matt-farah/sortandpost`, public from launch (2026-10-20). Apple Developer Program
   ($99/yr) for Developer ID + notarization (`SORTANDPOST_SIGN_ID` + `NOTARY_PROFILE`;
   `build.sh` already handles both) — user deciding later. Windows ships unsigned
   (SmartScreen "More info → Run anyway").
2. Release PR: bump `__version__` (plain X.Y.Z — the updater and the Windows spec reject
   pre-release strings; "beta" goes in the release title only), release notes.
3. Full suite on macOS + Linux (Lima VM, `xvfb-run -a`) + Windows, from merged `main`.
4. Build each platform from merged `main`: `.dmg` on the Mac, both AppImages via
   `packaging/linux/build.sh --arch aarch64|x86_64` in the VM, `setup.exe` + `win-x64.zip`
   on Windows. Smoke-test each (clean data dirs: wizard, quit, relaunch).
5. `git tag -a vX.Y.Z` → push → `gh release create vX.Y.Z --latest` (never `--prerelease`:
   `releases/latest` skips them) with the files + `SHA256SUMS.txt` and per-platform install
   notes (macOS 15+: Gatekeeper → Privacy & Security → Open Anyway when unsigned).
6. **Update manifest** (in-app updates; the signing key lives on the Mac only): gather every
   platform's file in one folder, `uv run python tools/release/make_manifest.py build --dist
   <folder> --notes notes.md`, `verify`, upload `latest.json` + `latest.json.sig`. When
   Windows builds on another machine, it `gh release upload`s its two files only; the Mac
   then downloads them, re-runs `build` (4 assets) and re-uploads with `--clobber`.
7. Later: brew cask (own tap, `auto_updates true`) / winget (`wingetcreate update`) from
   the values `make_manifest.py build` prints; a `.deb` + apt repo; optional GitHub Actions
   build on tag.

## 📦 2026-09-30 — `uv.lock` adopted on every build (P6 open question)

- `uv.lock` was committed (`eb028d2`) but unused on the Mac: no `uv` installed, a pip-built
  3.13 `.venv` 27 packages off the lock (huggingface-hub 1.31 vs **2.0**, filelock 3 vs 4,
  nicegui 3.16 vs 3.17, sqlmodel 0.0.42 vs 0.0.44…). The Mac and Windows apps shipped
  different dependency sets.
- Now: `brew install uv`; `.python-version` → **3.13** (what the venv + both apps actually
  run); `playwright` declared in the `dev` extra (an exact sync would have removed it);
  `.venv` synced with `uv sync --locked --extra dev --extra desktop`. `build.sh` /
  `build.ps1` require `uv` and sync `--locked` (fail on a stale lock) unless `PYTHON` is set.
- Verified on the new versions: full pytest (Playwright tests ran), mypy, real CLIP offline
  load on MPS + `check_cached` / `ensure_downloaded` under huggingface-hub 2.0; user
  click-through. Docker still `uv pip install --torch-backend=cpu .` (lock's Linux torch is
  CUDA) — left for V3.

## 📋 2026-09-30 — V2 P8: targeted subtree rescan (`V2.md` #15)

- `indexer/service.py`: `_Debouncer` now collects event paths into a `PendingScan`
  (`paths` or `full`; > 500 paths → full). `_ScopeFilter` maps each watchdog event to a
  scope path or drops it: outside roots, hidden, excluded names (incl. ancestors), under
  `paths.roots()` (our own thumbnail / DB writes), existing non-images, dir "modified". A
  vanished path is kept whatever its name (Windows reports a deleted folder as a file event).
  Resolved FSEvents paths are mapped back onto a symlinked root's spelling (else duplicate
  `scan_state` keys).
- Loop: a due full pass clears pending events first; otherwise a ready `PendingScan` runs
  scoped, doesn't reset the full timer, and is requeued if paused / quit mid-pass.
- `scan_once(scope=…)`: `scanner.collapse_scope` (drop outside-root + nested paths; a root
  → full) + `iter_scoped_files`; per-path `ScanState` lookups instead of loading all rows.
  `sweep_presence(scope=…)` judges only `photo_paths` at/under the scope and re-checks their
  photos **plus** photos whose `primary_path` is in scope (an edited file moves its unique
  `photo_paths` row to the new hash). `ScanStats.scoped` shows in the log line.
- Tests: debouncer, filter (noise, symlinked root), scoped scan / sweep / move / edit /
  exclusions, a real-watchdog loop test. Hands-on tested by the user 2026-09-30.
- Trade-off: a missed event now waits for the next full pass (≤ 15 min).

## 📋 2026-09-30 — V2 #24: grid modifier-click selection (`V2.md` #24)

- `_thumb_cell` (`app.py`): a JS click handler on the tile link — shift / cmd / ctrl-click
  `preventDefault()`s and emits to `_GridSelection.tile_click` (shift = range from the anchor,
  cmd/ctrl = toggle); plain clicks still navigate. `click()` takes an explicit `shift` so the
  tile path doesn't depend on the keyboard-tracked `shift_down`.
- Hands-on tested by the user (2026-09-30). Headless: cmd + shift + plain verified; Ctrl-click
  on macOS is a right-click (no `click` event) — Windows Ctrl-click not yet tried.
- Linux AppImage (P7) moved to V3 (`V2Plan.md`, `V3.md`).

### Fixed: white flash between photo-page navigations
Firefox (Windows + Mac) flashed the whole window white on ~1 in 3 arrow-key navigations;
Safari ~1 in 10. Cause: NiceGUI's head script injects the theme CSS before Vue mounts, so
`body{background-color:var(--sp-bg)}` painted the `:root` light default (`#faf8f4`) until the
`body--dark` / `sp-season-*` classes arrived at mount (Chromium holds that paint, so headless
never showed it). `themes.first_paint_css`, emitted per page in `<head>` by `_header`, sets
the `<html>` background, `color-scheme` and `--sp-bg` (`html:root` outranks the `:root`
default). Reproduce the pre-mount state headless by aborting the vue / quasar / nicegui.js
requests. No in-place swap needed. Hands-on tested 2026-09-30 (Firefox + Safari).

## 🪟 2026-09-30 — V2 P6: Windows pass (#19) + Windows `.exe` (`V2.md` #5, #19)

The user installed and click-tested the Windows app (wizard, restart, tray Quit with the
Recycle Bin question, installing over a running copy) and signed off. 609 tests pass on
Windows (24 skipped: POSIX-only paths). ruff / format / mypy clean; `alembic check` empty.

- **Packaging** (`packaging/windows/`): `build.ps1` → onedir `sortandpost.exe` (605 MB),
  `sortandpost-1.1.0-win-x64.zip` (218 MB), Inno Setup `sortandpost-1.1.0-setup.exe`
  (155 MB, per-user, no admin). exiftool 13.59's Windows zip, sha256-pinned. torchvision's
  `*.pyd` + codec DLLs added explicitly (the `.so` fix's Windows twin). Unsigned.
- **Tray on Windows** (`desktop._windows`): logoff / shutdown (`WM_QUERYENDSESSION` /
  `WM_ENDSESSION`), a handle-based parent watch, Start at login via `HKCU\…\Run`, the Quit
  question on its own thread, installer close via window title + mutex. Details in
  CLAUDE.md → "Desktop app → Windows".
- **Found in the user's click-test:**
  - The wizard's restart `os.execv` spawns a new process on Windows; the tray lost its
    server (no Quit question, dead Pause). Now the server exits 75 and the tray restarts it.
  - The installer ran over a running copy and deleted its `cacert.pem`, which every tray
    httpx call loaded (`SSL_CERT_FILE`) → Quit crashed. Now: one env-free loopback client,
    tray calls tolerate any error, and the installer closes the app or refuses.
  - A `MessageBoxW` opened inside pystray's menu callback took no input.
- **Windows pass — real bugs the suite found:**
  - Sync publish: `os.fsync` on a read-only fd fails on Windows (write handle now; no dir
    fsync). Sync pull: the working DB couldn't be replaced while pooled connections held
    it (dispose before replace). `replace_file` retries sharing violations ~3 s.
  - `hydrate._under_roots` matched with `/`, so "Download & index" did nothing on Windows.
  - The scanner followed junctions (possible endless walk).
  - The shared exiftool idle timer could fire a tick early on Windows' clock and never
    re-arm.
  - **All platforms:** sqlmodel 0.0.45 (2026-09-21) made `datetime` columns reject naive
    values; EXIF `taken_at` is naive. Pinned `sqlmodel<0.0.45`.
- Test-only fixes: POSIX-path reveal tests skipped on Windows, a `dir_link` fixture
  (junction on Windows), `/etc/passwd` → an OS-absolute path, etc.

### Windows dev setup (from the P6 kickoff)

**Working conventions** (these live in the Mac's Claude memory, which doesn't travel):
- Models: Sonnet or Opus only, never Haiku. Plan in Opus (plan mode), then implement
  with the model the phase is assigned.
- Every feature ends with the CLAUDE.md "Development workflow": quality gate → boot the
  app → the user clicks through it → sign-off → PROGRESS.md / V2.md / V2Plan.md → commit →
  PR per phase.
- Don't commit the user's own `Issues.md` edits unless asked.
- Prod on the Mac runs from the repo working tree on :8080 against a Synology Drive
  folder. The Windows machine may join that **same** shared folder as a second device
  (that's the P4 "join" flow). It's fine to test with, but it's real data: use a scratch
  shared folder for destructive tests.

**Set up the dev environment (PowerShell):**
```powershell
winget install Python.Python.3.13 astral-sh.uv OliverBetz.ExifTool Git.Git
git clone https://github.com/matt-farah/sortandpost; cd sortandpost
uv sync --extra dev --extra desktop       # pyobjc is skipped off macOS
uv run pytest -q; uv run ruff check .; uv run mypy src
```
- `browser_test_data/` is **not in git** (it's in the Mac's `.git/info/exclude`). Make a
  scratch one instead:
  `$env:SORTANDPOST_PREF_DIR="$PWD\scratch\prefs"; $env:SORTANDPOST_LOCAL_DIR="$PWD\scratch\local"`,
  then run `uv run python -m sortandpost` and do the wizard. Pick a scratch shared folder
  and a folder of sample photos (JPEG + HEIC + a RAW if possible).
- Desktop flow from source: `uv run python -m sortandpost --tray`.

**P6 checklist** (✅ done — see the P6 entry above):
1. **Windows pass (#19)** on the native app:
   - rawpy / pillow-heif decode
   - `send2trash` (delete → "Move all to system Trash", the Recycle Bin)
   - Explorer reveal / open of multiple files (P1), including `SHOpenFolderAndSelectItems`
   - the "Open with" app picker on `.exe` files (P2)
   - Windows rating tags (`write_windows_compat_tags`: stars visible in Explorer
     Properties)
   - `%LOCALAPPDATA%\sortandpost` split layout
   - The process pool (spawn) and exiftool `-stay_open` on Windows.
2. **Tray on Windows:** `desktop/` already has Windows branches:
   - `runtime.py`'s `msvcrt` lock
   - `tray._ask`'s `MessageBoxW`
   - `os.startfile`
   - pystray's win32 backend, which calls menu callbacks on its own thread (check that
     `_on_main`'s direct call is safe).

   Still to do:
   - **Start at login:** `login_item.py` is macOS-only; add a Startup-folder shortcut or
     an `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` value.
   - **Parent watch:** `os.getppid()` does work on Windows, but a Windows process is
     *not* re-parented when its parent dies, so `control.start_parent_watch` never fires
     there. Use a parent-handle check (`psutil.pid_exists` / `OpenProcess`) instead.
   - **Shutdown:** SIGTERM is `TerminateProcess` on Windows, which is **not** clean. So
     the `/quit` control call is the only clean path there, and the SIGTERM fallback
     leaves a stale lock.
   - **Logoff / shutdown:** logging off or shutting down Windows needs
     `WM_QUERYENDSESSION` handling, or it's an unclean stop.
3. **`.exe` packaging:** add `packaging/windows/`, modelled on `packaging/macos/`:
   - a PyInstaller onedir spec that bundles `exiftool.exe` + `exiftool_files/` from
     exiftool.org's `exiftool-<ver>_64.zip` (sha256 on exiftool.org/checksums.txt). The
     bundle layout needs `binaries.exiftool_path()`'s `exiftool/exiftool.exe`.
   - the torchvision `*.pyd` op libraries: the macOS spec's explicit `.so` fix likely has
     a `.pyd` equivalent.
   - `console=False`, an `.ico` from `desktop.icon.render_icon`, and ideally an Inno Setup
     / MSIX installer (code signing is out of scope, the same as the ad-hoc macOS build).
   - winget publishing is a ToDo.md item after P6.

---

## 🖥 2026-09-29 — V2 P5: macOS app + menu-bar tray + lifecycle (`V2.md` #5)

The user tested the packaged app (menu, Pause/Resume, second launch opens the browser,
Quit → clean exit) and signed off. 632 tests pass (+19: `tests/test_desktop.py`, plus the
pause/interrupt tests in `test_indexer_service.py`). ruff / format / mypy are clean, and
`alembic check` is empty (no schema change).

- **Two processes, one executable.** The tray (`desktop.tray`, pystray + PyObjC) supervises
  the server child `<exe> --serve` (`desktop.supervisor`).
  - The tray takes the single-instance `app.lock` and writes `runtime.json` (0600), both
    in `default_local_root()`, and picks `127.0.0.1:8080` (next free up to 8099).
  - The server mounts a token-gated `/_desktop/{status,pause,resume,flush-trash,quit}`
    (`desktop.control`) only when the tray launched it.
  - A **parent watch** shuts the server down cleanly if the tray dies (verified with
    `kill -9` on the tray: the final publish runs and the lock is released).
  - Menu-bar only (`LSUIElement`). Reopening from Finder opens the browser.
  - Start at login is a LaunchAgent running `open -a …app`, offered only in the packaged
    app.
- **Browser URL = `http://sortandpost.localhost:<port>`.** `*.localhost` resolves to
  loopback with no setup (checked with the macOS resolver + Chromium). The user asked about
  `https://sortandpost.local`, and about a path on their own domain with an existing
  certificate. Both were scoped and rejected for now:
  - `.local` + HTTPS needs a hosts-file edit and a keychain-trusted certificate (admin
    prompts), with no security gain on loopback.
  - A public-domain certificate would need its private key shipped in the app, or a
    certificate-issuing service we'd have to run. It's also broken by routers that block
    public names pointing at private addresses, and it fails offline.
  - A path can't route to the local machine. Best use of the domain: a website
    `/local` → `http://sortandpost.localhost:8080` redirect later (ToDo "Build website").
- **Shutdown fixed:** `manager.stop` (final publish) was registered *before* the indexer's
  stop hook, so a quit mid-scan could publish while the indexer still wrote.
  - Now there's one ordered hook, `app._shutdown_all`: indexer stop + join (60 s), then
    `manager.stop`, then exiftool. `_start_indexer_thread` refuses once shutting down.
  - `scan_once` / `scan_clip_once` take `interrupt=` and stop between files (CLIP: between
    batches). An interrupted scan **skips the presence sweep**, so unseen paths aren't
    marked missing.
  - Pause (`State.indexer_paused`, tray) uses the same path, and the status bar shows
    "indexing paused".
- **Quit + managed trash:** if "Recently deleted" has photos, Quit shows a native alert:
  "Move N deleted photos to the Trash? — Move to Trash / Keep". Only the button moves them
  (constraint #1 text updated). Logout goes through `applicationShouldTerminate` → the same
  clean stop with no dialog.
- **Bundled exiftool:** `sortandpost.binaries.exiftool_path()` resolves in order:
  `$SORTANDPOST_EXIFTOOL`, then the bundle's `exiftool/exiftool`, then `PATH`. All four
  hard-coded `"exiftool"` lookups now go through it. The bundle ships Image-ExifTool 13.59
  (the Perl distribution, sha256-pinned in `build.sh`, run by `/usr/bin/perl`).
- **First-run CLIP download:** a new progress stage `downloading_model` ("Downloading the AI
  model (~600 MB, one time)…"), shown when `ClipModel.weights_present()` is false.
- **Build:** `packaging/macos/build.sh` → `dist/sortandpost.app` (657 MB) +
  `sortandpost-1.1.0-arm64.dmg` (259 MB).
  - Ad-hoc signed. Developer ID signing + notarization are scripted behind
    `SORTANDPOST_SIGN_ID` / `NOTARY_PROFILE`.
  - Icon rendered from `desktop.icon` (Pillow → iconutil).
  - `pyproject` gains the `desktop` extra.
- **Gotchas found:**
  - torchvision ≥ 0.29 ships `_C_stable.so` / `image_stable.so`, which PyInstaller's hook
    misses. The frozen server died with "operator torchvision::nms does not exist", so the
    spec adds them explicitly.
  - `multiprocessing.freeze_support()` must come first in `__main__.main` (the spawn pool
    re-runs the executable). With it in place, the frozen app's process pool indexed fine.
  - The server child logs without a console handler, and `server-output.log` (last run
    only) catches import-time crashes.
- **Frozen app verified headless:**
  - Cold start about 6 s to the setup page.
  - The frozen re-exec restart after picking a folder works.
  - Wizard → 14 photos indexed via a 2-worker pool, a rating imported by the bundled
    exiftool, CLIP on MPS.
  - A rating typed in the browser was written to the file.
  - SIGINT (the logout path) and tray Quit both gave server exit 0, the publish, and the
    lock released.

## 📋 2026-09-28 — V2 P4: first-run onboarding (`V2.md` #23)

User browser-tested as three simulated machines (A new library, B joining it, C new again)
and signed off. All tests pass (+24 in `tests/test_onboarding.py`); ruff / format / mypy
clean; no schema change.

- **Design decision — split local/sync layout.** Found that the user's prod app-data folder
  lives inside Synology Drive with `local/` synced too; a second machine picking it would
  share `device.json` (same device_id → the lock sees itself → two writers) and the working
  SQLite file. So the wizard asks only for the **shared** folder (= `sync/`); machine data
  goes to `<OS app-support>/sortandpost/libraries/<name>-<hash8>/` — one per shared folder,
  so switching libraries can't publish one library's working DB into another. CLIP weights
  shared in `<…>/sortandpost/models`. `Paths` gained `split()` / `for_sync_dir()`;
  `Paths(app_data=…)` (env `APP_DATA`, Docker, `.env`, the old pointer) is unchanged.
- **Resolution** — `Env.resolve_paths()` / `paths_source()` replace `resolved_app_data()` /
  `app_data_source()`: env → shared (`{"sync_dir"}` pointer) → legacy `{"app_data"}` pointer
  → `.env` → none. None = setup mode (no more silent `./appdata`); CLIs raise
  `NoAppDataFolder`. Alembic's `env.py` now uses the same resolution.
- **Setup mode** (`app.run_setup`) serves only the folder step; `onboarding.inspect_folder`
  recognises an existing library (itself, a legacy app-data folder's `sync/`, or a
  `sortandpost/` child), otherwise new library (in `<folder>/sortandpost` if the folder has
  other files). Then **auto-restart**: `app.shutdown()` (on_shutdown hooks run — verified
  `ui.run` returns) + `os.execv` of the same command; the page polls until the server went
  down and came back. Also used by Settings → **Shared library folder** → Save & restart.
- **Wizard** (`/welcome`, vertical Quasar stepper in `sp-wizard` card): library data → photo
  folders (other devices' folders that exist here offered one-click; `_library_roots_editor`
  got `rescan=False` + `suggestions=`) → new library only: scanning (speed + excludes) and
  stacks & deleting (editors got `autosave=True`) → look → Ready summary → Start. Gate: HTTP
  middleware redirects page GETs to `/welcome` while `State.onboarding_pending`; the indexer
  (in-app, lock-watch promotion, standalone CLI) waits for `local/onboarding.json`.
- **Upgrades** — single-folder installs with an existing `device.json` are auto-marked done
  (prod never sees the wizard). Split layout: missing marker always means unfinished.
  Fresh native machines don't seed the template's `/library`.
- **Folder browser** works natively now (no helper needed), starting from home, the cloud
  drives (`onboarding.cloud_folder_candidates`) and `/Volumes`, and flags a folder that is a
  sortandpost library. Auto-discovery by crawling cloud drives was tried and dropped:
  Synology's File Provider took 34 s for 186 folders.
- **User feedback applied:** stacking on by default for new libraries (template
  `stacking.enabled: true`; existing configs unchanged), and `/` reloads itself while the
  first scan fills an under-one-page library (`_reload_as_photos_arrive`) — it was blank
  until a manual refresh. Empty state now says "Looking for your photos…".
- Not done: the host helper (`tools/sortandpost_helper.py`) still takes `--app-data` (Docker
  only, always single-folder). Prod's synced `local/` can be moved off Synology by picking
  its `sync/` in Settings → Shared library folder (fresh device id; confirm photo folders once).

---

## 📋 2026-09-28 — V2 P3-C: `/settings` in categories (`V2.md` #10, part C)

User browser-tested (dev on :8081) + signed off. All tests pass; ruff / format / mypy clean;
no schema change. Branch stacked on P3-B.

- **Layout** (`settings_page` in `app.py`): sticky left rail of anchor links (hidden under
  900px wide) + a content column of categories, each `_settings_section(key)` — an anchored
  heading + an auto-fit 2-column grid (`sp-settings-grid`) of `_settings_card(title, icon,
  wide=)` panels. Categories (`_SETTINGS_SECTIONS`): Overview (stat tiles + Indexing progress /
  "Run indexer pass now"), Library, Indexing & AI, Appearance & apps, Posting, Deleting,
  Sync & storage.
- **Editors** no longer render their own bold title (the card does); the descriptions stay.
  Posting card is "Posting with {SERVICE_NAME}". Appearance gets a "Mode" label over the
  Light/Dark/System toggle.
- **Read-only mode:** lock-gated panels (excluded folders, online-only, indexing speed,
  stacking, deletion scope, recently deleted) now render their card with a "Read-only — X
  holds the write lock" note instead of vanishing. Not browser-tested in read-only mode yet.
- Sync status drops the rows now shown elsewhere (library roots, photo counts, CLIP model /
  embeddings / predictions) and sizes its label column to content.
- Not built (from the plan): a horizontal category chip row for narrow windows — the rail just
  hides and the page is one column. Add it if narrow use comes up.

---

## 📋 2026-09-28 — V2 P3-B: compact filter bar + group-by in the toolbar (`V2.md` #10, part B)

User browser-tested (dev on :8081) + signed off. All tests pass; ruff / format / mypy clean;
no schema change. Branch stacked on P3-A.

- **`library_view.py`**: `DEFAULT_GROUP = "month"` — no `group` param now means grouped by
  month; `FLAT = "flat"` is the explicit ungrouped grid (`?group=flat`). `LibraryQuery.chips()`
  → `FilterChip(icon, label, without)` per active filter (per value for cameras / tags).
- **`app.py`**: `_filter_bar` rewritten — search box, then an `sp-toolgroup` of icon-only
  `_filter_button`s (★ rating chips, camera checkboxes, date range, folder select, tag select +
  any/all, ⋯ more) tinted with a count badge when active; `_group_by_control` menu button
  (Month / Day / Folder + section sort / Camera / Flat, plus collapse/expand-all; disabled with
  a tooltip during a text search); saved searches + clear. Counter row now also holds the
  removable filter chips (`_filter_chips`). Tooltips sit above buttons (`_tip_above`) so they
  don't cover the popover. NiceGUI buttons default to `color=primary` — pass `color=None` for
  an untinted one.
- User-requested wording: "Detected duplicates" + "Show missing files" with explanatory hints;
  "Posted with {SERVICE_NAME}" where `robopost.SERVICE_NAME = "Robopost"` (more posting APIs
  planned — keep the service name a variable).
- Tests: default Month / `group=flat` round-trip, chips.

---

## 📋 2026-09-28 — V2 P3-A: seasonal themes (`V2.md` #10, part A)

User browser-tested (dev on :8081) + signed off. All tests pass; ruff / format / mypy clean;
no schema change.

- **`themes.py`** (new): the user's four palettes verbatim (`PALETTES`), per season × light/dark
  design tokens (`TOKENS`, derived shades commented), `season_for` (meteorological, N.
  hemisphere), `resolve_season`, `theme_css()` keyed on `<body>` class `sp-season-<s>`.
- **`prefs.py`**: `get_season` / `set_season` — per-machine, default `"auto"`.
- **`app.py`**: color values moved out of `_THEME_CSS` into tokens (fallback kept on `:root`);
  `_header` applies the season class + season glyph, nav links get icons, status bar / focus
  ring / toggles follow the season; `/settings` → Appearance gets five swatch cards (live).
  Hard-coded `text-gray-*` / `bg-gray-*` swept to `sp-muted` / `sp-faint` / `sp-placeholder`.
- **Gotcha:** Quasar's `.text-white !important` lives in NiceGUI's `quasar_importants` cascade
  layer, which beats unlayered `!important`; the on-primary override sits in `@layer theme`
  (for `!important`, the earliest layer wins). Also `--q-primary` is set inline on `<body>` by
  Quasar, so the season's override needs `!important`.
- **`tests/test_themes.py`**: season boundaries, palettes verbatim, WCAG contrast for all 8 looks.
- Docs: CLAUDE.md "Theming" section.
- Known nit: the header's season glyph updates on the next page load, not on the swatch click.

---

## 📋 2026-09-28 — V2 P2: choose the "open with" app (`V2.md` #22)

User browser-tested on macOS native + signed off. 564 tests pass; ruff / format / mypy clean;
no schema change.

- **`prefs.py`**: `get_open_with_app` / `set_open_with_app` — per-machine app path in
  `local/ui_prefs.json` (never synced; app paths differ across machines).
- **`/settings` → "Open with"**: an input + "Browse…" that fills it from a real directory+file
  listing (`_list_local` in `app.py`) — a macOS `.app` bundle shows as a selectable leaf, not
  something you navigate into. "Save" / "Use system default" round-trip through `prefs.py`.
- **One click, no menu**: `_open_with_button` (shared by the library's bulk toolbar and the
  photo page's Paths list) opens with the saved app when one is set, the OS default otherwise —
  no extra confirmation step. (First cut showed a menu offering both, every time; dropped after
  user feedback — picking a custom app should just work.)
- **`reveal.py`**: `open_with_app` / `open_multiple_with_app` (macOS: `open -a <app> …`;
  Windows/Linux: run the app with the paths as argv).
- **`tools/sortandpost_helper.py`**: `/reveal` + `/open` accept an optional `app` field;
  `/listdir` accepts `?files=1` to also list files (not just directories), plus `/Applications`
  (macOS) / Program Files (Windows) as extra starting points — Docker gets the same picker.
- **Considered and reverted:** a real native OS "choose an application" dialog (`osascript` /
  PowerShell `OpenFileDialog` / zenity-kdialog, plus a `/pick_app` helper endpoint) — it worked,
  but the user asked to go back to the in-app web-based browser for consistency across
  native/Docker and simpler docs. Don't re-propose a native file-picker dialog here without
  asking first.
- **Bonus, from hands-on testing feedback:** the library's "marked for editing" filtered view
  (`mark=1`) now pre-selects every flagged photo on load (`library()` in `app.py`), so bulk
  actions need no manual checkbox clicking first.

---

## 📋 2026-09-28 — V2 P1: bulk reveal / open selected photos (`V2.md` #21)

User browser-tested on macOS native + signed off. 548 tests pass; ruff / format / mypy clean;
alembic autogenerate empty (no schema change).

- **Library bulk toolbar** (`app.py`) gets two new buttons for the current selection —
  reveal in file manager, open in default app — working on any selected photos including ones
  reached by filtering to the "marked for editing" tag. Read-only sessions get them too (no DB
  write involved).
- **`reveal.py`**: `reveal_multiple_in_file_manager` / `open_multiple_in_default_app`. macOS
  batches every path into one AppleScript `tell Finder to reveal {…}` call; Windows groups by
  parent folder via `SHOpenFolderAndSelectItems` (ctypes, guarded by a literal
  `sys.platform == "win32"` check so mypy skips it on macOS/Linux, same idiom as
  `cpu.lower_process_priority`), falling back to one Explorer window per file if that fails;
  Linux tries the running file manager's D-Bus `org.freedesktop.FileManager1.ShowItems` via
  `dbus-send` and falls back to opening each distinct parent folder.
- **`tools/sortandpost_helper.py`** (Docker host agent): `/reveal` and `/open` now also accept
  a `paths: [...]` body (existing single-`path` form untouched), capped at 100 paths per
  request, same allowed-roots check per path, skips any that don't exist rather than failing
  the whole batch.
- Duplicates resolve to one present path per photo via the existing `post_export.resolve_sources`
  (reused, not reimplemented).
- **Confirm-dialog thresholds** (tuned after hands-on testing found 25 too conservative for
  reveal, which is one OS call regardless of count): reveal confirms above 200 selected; open
  confirms above 25 (it can spawn one process/window per file on Windows/Linux, no OS batching
  there the way `open path1 path2 …` gives macOS).
- **Follow-up logged, not built here:** `V2.md` #24 — the grid's shift-click only range-selects
  when the click lands on the tile's small checkbox, and Cmd/Ctrl-click opens a new tab instead
  of adding to the selection (native `<a>` behavior). Needs a JS-level modifier check on the
  tile's click.

---

## 📋 2026-09-28 — V2 P0: docs housekeeping (`V2.md`)

Docs only, no code changes.

- `V2.md`: #14 (in-app indexer lock re-check) was already dropped — confirmed already
  implemented via `_start_lock_watch()` (`app.py`, see `V2Plan.md` "Finding from the code
  survey"). Numbered the three new items the user added: **#21** open/reveal multiple
  selected/flagged photos, **#22** choose the "open with" app, **#23** user onboarding.
  Carved out a **"Backlog — fix if it bites"** section for #12 (group-by scroll race), #17
  (ANN index > 25k), #18 (dHash on flat images) — low-priority, revisit only if they actually
  bite.
- `V2Plan.md`: marked P0 done.

---

## 🏷️ 2026-09-27 — v1.1.0 (PR #26, tagged + released)

533 tests pass (new: `test_tailwind_css.py`, `test_key_focus_guard.py`); ruff / format / mypy
clean; alembic check empty (no schema change). User browser-tested + signed off.

- **Grid freeze fixed (see Issues.md):** NiceGUI's in-browser Tailwind compiler rescanned the
  whole DOM on every mutation, so the infinite-scroll grid got quadratically slower until the
  tab froze, dropped its websocket and reload-looped. Now `ui.run(tailwind=False)` and the app
  serves a prebuilt `src/sortandpost/resources/tailwind.css` at `/_sp/tailwind.css?v=<hash>`
  (`_add_tailwind_css` in `app.py`). **After adding/changing Tailwind classes in `src/`, run
  `tools/tailwind/build.sh` (needs Node) and commit the CSS**; `test_tailwind_css.py` fails if
  it's stale (skipped without `tools/tailwind/node_modules`) or if a NiceGUI upgrade changes the
  bundled Tailwind version (then bump `tools/tailwind/package.json`). NiceGUI's `dark` variant
  and headwind override are reproduced in `tools/tailwind/input.css`.
- **Keyboard shortcuts no longer go dead** after Esc out of a filter dropdown / the search box
  (`_KEY_FOCUS_GUARD_JS`).
- **Photo page:** a plain `<img>` sized to fit the viewport, so portrait photos don't overflow.

---

## 🏷️ 2026-09-25 — v1.0.0

V1 is done and tagged `v1.0.0` (GitHub release). P7 merged as PR #24.

### Versioning
- The version lives in **one place**: `__version__` in `src/sortandpost/__init__.py`.
  `pyproject.toml` reads it (`dynamic = ["version"]` + `[tool.hatch.version]`), and the header
  shows it next to the app name.
- Semver: **1.0.x** = bug fixes, **1.x.0** = small features/changes, **2.0.0** = V2.
- To release: bump `__version__` in the fix/feature PR (or a release PR), merge, then
  `git tag -a vX.Y.Z -m ... && git push origin vX.Y.Z` and `gh release create vX.Y.Z`.
- After a bump, the dev venv's package metadata updates on `pip install -e . --no-deps`
  (the header reads `__version__` directly, so it's right either way).

---

## 📮 2026-09-25 — V1 P7: robopost composer

520 tests pass (61 new); ruff / format / mypy clean; alembic autogenerate empty (no schema
change — posts are JSON in `sync/posts/`). User browser-tested from the UI with a live
robopost account (draft + scheduled post) and signed off.

- **Back end:** `robopost.py` (httpx client: auth, channels, upload, create; typed
  `RobopostError` with friendly text; `apikey=` redacted everywhere incl. a filter on the
  httpx/httpcore loggers; https only, redirects never followed), `posts.py` (one
  `sync/posts/<id>.json` per post, atomic writes, conflict copies ignored, corrupt files moved
  aside; `validate` + `build_payload`; `posted_hashes` cached on the folder mtime),
  `post_export.py` (clean sRGB JPEG, no EXIF/GPS/ICC, via `load_image`, in a spawn process
  pool), `post_send.py` (validate → `sending` → export → upload (cached) → create →
  `scheduled`/`sent_draft`; unknown create outcome stays `sending` for a manual resolve),
  `secrets_store.py` (keyring; env var wins; no plaintext fallback). Config: `posting:
  {export_long_edge, export_quality}`.
- **UI (`posts_ui.py`):** `/posts` list; composer (photo strip with reorder/remove + "Add from
  collection", caption seeded from collection notes, first comment, channels grouped by
  network with IG/FB post type + Pinterest title/link, date+time in the browser's time zone,
  inline errors/warnings, confirm dialog, history, interrupted-send banner, Duplicate/Delete);
  Settings → Posting (write-only key, Test connection & load channels, upload size + quality);
  "Compose post" on collections, ✈ in the bulk toolbar, ✈ tile badge, "In posts:" on the photo
  page, `posted=1|0` filter under More filters.
- **Found in live testing (both fixed + pinned by tests):** robopost's paths are
  slash-sensitive (`/auth`, `/channels/`, `/medias/upload`, `/scheduled_posts`) and the wrong
  form 307s to **plain http with the key in the URL**; `image_object_ids` needs the upload's
  `storage_object_id`, not `id` (a wrong id is silently accepted → post with no image). 5xx on
  create is now treated as an unknown outcome.
- **Decisions:** API key in the OS keychain (user asked; see CLAUDE.md "Posting"); sent posts
  are frozen (Duplicate to re-send); drafts editable in read-only mode but sending needs the
  lock; Pinterest link optional; no alt text (API has none).
- **Test data:** live test posts were scheduled on Bluesky for 2026-10-25 and deleted by the
  user in robopost. `browser_test_data/sync/posts/` holds their (sent) records.

---

## ✅ 2026-09-24 — V1 P6: RAW/HEIC no-write audit

All tests pass (`test_raw_heic_audit.py`, 8 tests); 457 total tests; ruff / format / mypy
clean; no schema change. No bugs found (audit passed). Test-only phase — no browser test.

- **Test suite `test_raw_heic_audit.py`:** audits constraints #1/#2 (RAW files never written to or
  beside) and #3 (pixel_hash stable across EXIF writes) using real CR2 and HEIC fixtures from
  `~/Downloads/sampleImages` (skipped when absent, e.g. inside Docker). Every RAW test snapshots
  the **whole library folder** (every file's sha256 + mtime, hidden files included) before and
  after, and asserts the listing is identical and only the expected files changed:
  - `test_raw_cr2_not_modified_by_rating`: `set_rating()` with exiftool active.
  - `test_stacked_rating_writes_jpeg_but_not_raw`: the real UI path — `_apply_rating` with
    stacking on, on the JPEG of a RAW+JPEG pair → the RAW gets the rating in the DB only, the
    JPEG gets it embedded, the CR2 is untouched.
  - `test_bulk_rating_and_bulk_tag_skip_raw`: `_apply_bulk_rating` + `_apply_bulk_tag` on the
    RAW of the pair → fans out to the JPEG (embedded), RAW DB-only.
  - `test_raw_cr2_not_modified_by_manual_tag`: `add_manual_tag()` with exiftool active.
  - `test_raw_cr2_not_modified_by_clip_approval`: the real `approve()` with exiftool active.
  - `test_heic_rating_round_trip`: rate HEIC → rating reads back, written in place (no new
    files), pixel_hash unchanged.
  - `test_heic_pixel_hash_stable_across_rating_writes`: ratings 1–5 then clear → pixel_hash
    unchanged each time.
  - `test_raw_files_are_correctly_identified`: sanity check the fixture is RAW.
- **Result:** all constraints verified; no bugs found in the rating/tag write paths with RAW/HEIC.
  (RAW is guarded three times: `is_raw` skip in each embed helper, `can_embed_metadata`, and
  `ExiftoolClient._guard_writable`.)

---

## 📈 2026-09-24 — V1 P5: undo last delete + "Recently deleted"

All tests pass (new: `test_undelete.py`, rewritten `test_trash.py`, 3 merge tests); ruff /
format / mypy clean; alembic check empty (no schema change). User browser-tested + signed off.

- **Decision (user):** managed trash on **every** OS — `<APP_DATA>/local/trash/<batch>/`
  (never synced), a short-lived "oops" buffer, not a history. macOS blocks reading `~/.Trash`
  without Full Disk Access, so OS-Trash undo was impossible.
- **`trash.py` rewritten:** one batch per delete — `files/<seq>/<original name>`,
  `thumbs/<hash>.webp`, `manifest.json` (v2: items with `pixel_hash`, `reason`
  `delete|tombstone`, saved per-photo user state). `list_batches`, `find_batch`, `put_back`
  (refuses an occupied path or a missing folder; never mkdirs under a library root), and
  `flush_to_system_trash` (macOS/Windows; kept standalone for a future on-quit cleanup).
- **`db/deletion.py`:** `capture_photo_state` before purge (rating, tags, prediction states),
  `restore_photo_state`, `lift_tombstone` (+ `changes` **`op=restore`**, new `ChangeOp`).
- **`undelete.py` (new):** `put_back_batch` — files back → lift tombstones → re-index those
  paths immediately (under `_INDEX_LOCK`) → re-insert saved state. CLIP re-embeds next pass.
- **`sync/merge.py`:** `_replay_deletes` settles `unindex` vs `restore` LWW by `sort_key` over
  the unioned log (an older conflict-copy `unindex` can't re-bury a put-back photo).
- **UI:** status-bar "Undo delete (N)" for 5 min after a delete (any page); `/settings` →
  "Recently deleted" (batches with thumbs via `/trash-thumb/{batch}/{hash}`, Put back, Move all
  to system Trash). CLAUDE.md constraint #1 + Deletion section updated.
- **Known gap:** after a flush to the system Trash, the app can't restore it and a file moved
  back by hand stays tombstoned (no un-tombstone UI). Linux/Docker has no flush.

---

## 📈 2026-09-24 — V1 P4: per-photo `/review`, facet grouping, shared exiftool

436 tests pass (+8); ruff / format / mypy clean; no schema change. User browser-tested +
signed off.

- `/review` groups tag panels under facet headings (vocab order, facet-less tags under "Other").
  Each tag panel pages its pending photos (48 at a time, best score first, loaded on first open)
  with per-photo ✓ / ✗; a decision removes the tile in place and updates the counts. Bulk
  approve/reject-all kept. `clip.tagging` gained `facet_sections`, `pending_for_tag`,
  `is_pending`; `pending_groups` now returns counts only (no `sample_hashes`).
- `metadata/shared.py`: `SharedExiftool` / `EXIFTOOL` — one lazily-started, lock-serialized
  `-stay_open` client with a 2-minute idle close, closed on app shutdown. Rating, bulk rating,
  bulk tag and review all use it via `app._exif(settings)` instead of spawning one per action.
- Per-photo decisions still emit `clip_approve` / `clip_reject` `changes` rows (constraint #4).

---

## 📈 2026-09-24 — V1 P3: live scan / CLIP progress

428 tests pass (+6); ruff / format / mypy clean; no schema change. User browser-tested +
signed off.

- **`indexer/progress.py` (new)**: thread-safe in-memory `ProgressTracker` (module singleton
  `PROGRESS`) holding a frozen `ProgressSnapshot(stage, done, total, current, started_at)`;
  stages `discovering` / `indexing` / `embedding` / `idle`. `label()` → `Indexing 120/4,300`,
  `fraction`, and a naive linear `eta_seconds()`.
- `scan_once` / `scan_clip_once` write it: discovery reports every 25 files (total unknown →
  indeterminate bar), indexing reports per decoded file (`total = len(todo)`), embedding per
  CLIP batch (`total = len(candidates)`). The public wrappers call `PROGRESS.finish()` in a
  `finally`, so a raising pass can't leave a stale "running" state.
- **UI**: the status bar gets a live chip + thin bar (own 1 s timer; the DB-totals tick stays
  at 5 s), and `/settings` gets an "Indexing progress" panel (label, bar, current file).
- **Caveat:** progress lives in the indexing process's memory. The in-app indexer (default)
  is visible; a standalone `python -m sortandpost.indexer` isn't, and the UI shows only the
  DB totals then.

---

## ⚙️ 2026-09-24 — V1 P2: CLIP CPU control (slow / fast)

`clip.speed: slow | fast` (default `slow`). 422 tests pass (+19); ruff / format / mypy
clean; no schema change. User browser-tested + signed off.

- **`cpu.py` (new)**: pure policy, no torch. `default_workers(speed)` (slow
  `max(1, round(0.3 × cores))`, fast `cores − 1`), `clip_profile(speed, batch_size)` →
  `CpuProfile(threads, batch_size, lower_priority)` (slow caps the batch at 8, but respects
  a smaller configured one), `lower_process_priority()` (`os.nice(10)`; Windows via
  `ctypes.SetPriorityClass`, no `psutil`), `set_thread_priority()` (Linux per-thread only).
- `AppConfig.worker_count()` follows the speed unless `indexer.workers` is an int.
  `ClipModel.profile()` + `apply_cpu_profile()` replace the hard-coded
  `torch.set_num_threads`. `scan_clip_once` snapshots the profile once per pass, so a
  Settings change applies from the *next* pass. The decode pool gets
  `initializer=lower_process_priority` when slow.
- **Priority is best-effort:** CLIP runs in the app process, so we never renice the whole
  process (it would slow the web UI). Off Linux the CLIP thread isn't reniced; slow there
  = fewer threads + small batches. On Linux, slow → fast can't raise priority back
  without privileges until restart.
- **Settings → "Indexing speed"** toggle + help text + amber warning on Fast (writer only).
- **Measured** (402 photos, 8-core Mac, CLIP on MPS, cold index): slow 161.9 s (scan ~75 s,
  CLIP ~84 s) vs fast 123.9 s (scan ~37 s, CLIP ~83 s). Fast only helps the scan; CLIP on
  MPS is bound by single-threaded decode, so overlapping decode with inference is the next
  lever (not done).

---

## 🔎 2026-09-24 — V1 P1: search merged into the library, filter bar

`/search` is gone as a page (it redirects); `/` is library + search. 403 tests pass
(+48); ruff / format / mypy clean; no schema change. User browser-tested + signed off.

- **`library_view.py` (new)**: `LibraryQuery` = every filter + view param, round-trips
  through the URL (`stars=u,4,5`, repeated `camera=` / `tag=`, `dates=`, `folder=`,
  `tagmode`, flags, `group`). `resolve_view()` → ordered representative hashes; used
  by both the grid and `/photo` prev/next (fixes the `Issues.md` arrow-key bug).
  `parse_date_range` accepts `2025`, `2025-2026`, `20260103-20260210`, `2025-06`, open
  ends. Choices helpers for camera / folder (root-relative labels) / tags by facet.
- **`PhotoFilter`** gained `stars_in` (0 = unrated), exact `cameras`, `folder` (prefix
  on present `photo_paths`, subfolders included), `tag_suggestions` (tags also match
  pending/approved predictions). `grouping._camera_label` → public `camera_label`.
- **Saved searches** now store `{name, query}`; legacy `/search` fields are converted on
  load (`stars` minimum → set). Dropdown in the filter bar.
- **UI**: selects apply on every pick; dates are a Quasar range calendar (applies once
  the range is complete). The photo page's order is a 30-min snapshot of what the grid
  showed (`_VIEW_CACHE` in `app.py`), so rating a photo out of an "unrated" filter
  doesn't break ←/→.
- **Gotcha:** restart the dev server by port (`lsof -ti :8080 | xargs kill`) — `pkill -f
  "python -m sortandpost"` misses the `Python` process and the new server dies on bind.

---

## 🗺️ 2026-09-24 — V1 scoped

Roadmap docs reorganized: `Features.md` → `InitialFeatures.md` (history), the old
`V2.md` → `V1Features.md` (trimmed to the V1 scope), the deferred items → a new `V2.md`
(original item numbers kept), and `Issues.md` for bugs found in use.
**`V1Plan.md` is the resume point:** phase order P0–P7, which Claude model to use for
each phase, and a status checklist. P1 (search merged into the library + filter bar)
is next.

---

## 🛠️ 2026-09-10 — Real-library test fixes: indexer concurrency, stuck-file retry, notify-after-navigate

**Found during the user's first real-world run** (their own Synology-synced photo
library, ~2,465 files, native `.venv` on a MacBook Air), not the sample library.
`339 tests pass` (+1); ruff + ruff format + mypy clean.

- **Concurrent `scan_once`/`scan_clip_once` corrupted nothing but spammed
  `IntegrityError: UNIQUE constraint failed` on `scan_state.path` /
  `embedding_rows.pixel_hash`.** The always-on background indexer thread and a
  manual "Run indexer pass now" / "Save & rescan" / "Download & index" click
  each open their own `Session` and do get-or-create writes; nothing serialized
  them against each other. Added a process-wide `_INDEX_LOCK`
  (`indexer/scan.py`) shared by both entry points — only one pass runs at a
  time in this process now. The per-file error handling already recovered
  gracefully, so no data was lost, just noisy logs.
- **A file that failed to decode 3 times was abandoned forever, even after it
  was fixed.** `needs_reindex` (`indexer/pipeline.py`) checked the
  `attempts >= _MAX_ATTEMPTS` cap *before* checking whether the file's
  size/mtime had changed, so a Synology-sync file caught mid-download (14 real
  photos hit this) would never be retried once the download finished and the
  bytes became valid. Reordered so a stat change always forces a retry
  regardless of error history. New regression test
  (`test_corrupt_file_recovers_once_content_changes_past_max_attempts`) fails
  on the old ordering.
- **`ui.notify(result)` after a multi-minute rescan threw `RuntimeError: The
  parent element this slot belongs to has been deleted`** if the user
  navigated away from `/settings` before the scan finished — the same
  ambient-slot-context gotcha as bulk-delete (see PR history). Applied the
  established fix (`client = ui.context.client` captured at page-build time,
  post-await work wrapped in `with client:`) to the four long-running
  handlers: "Run indexer pass now", the two "Save & rescan" buttons, and
  "Download & index recorded files".
- Verified live: killed and cold-started the real-instance process twice
  (once per fix batch) against the same real-library `APP_DATA` — lock
  reacquired cleanly both times, reconcile scan matched exactly where it left
  off (`0 new, 0 errors`), CLIP embeddings intact (`0 newly embedded`, row
  count unchanged), web UI back on `:8080` within seconds.
- Added `V2.md` #20: live scan/CLIP progress counters for `/settings` (today's
  status bar only shows DB totals, not "X of Y scanned right now") — requested
  by the user off the back of this test.

---

## 🚀 2026-09-10 — Native-first runtime + real CLIP validated (PR #13)

**Merged to `main`.** `338 tests pass`; ruff/format/mypy clean; alembic empty.

**Decision.** Docker was the assumed runtime but never actually run in this
project — every test session has been a native `.venv` run. For a personal
desktop tool it's the wrong default: Docker Desktop is a heavy dependency,
bind-mount scans are slow on mac/Windows, CLIP can't use MPS in the container,
and "Reveal in Finder" needs the out-of-container helper. **Native is now the
primary runtime; Docker is reframed as the server / NAS / headless option**
(both still supported — the codebase already runs both). Full v2 backlog in
`V2.md` (repo root), including "flesh out Docker for NAS/server".

**CLIP device auto-detect.** `clip/model.py` `_resolve_device()`: `device:
"auto"` → `cuda` / Apple `mps` / `cpu`. Default flipped `cpu` → `auto` in
`ClipConfig` + `config.default.yaml` + `CLAUDE.md`. Docker still lands on cpu
(no passthrough). Encoders use the resolved `self.device`.

**First real CLIP run, ever.** Installed `torch` 2.14 + `open-clip-torch` +
`watchdog` into `.venv`; indexed the ~300-photo sample library on **MPS**:
model loads on `mps`, 0 errors, embeddings finite + L2-normalized, semantic
search returns differentiated sensible hits, `/review` + photo-page suggestion
chips populate. **Boots and serves fully offline** (`HF_HUB_OFFLINE=1`) from
the cached weights in `<APP_DATA>/local/models/` (~577 MB, ViT-B-32
laion2b_s34b_b79k). `watchdog.*` moved into the `follow_imports=skip` mypy
group (no stubs).

**Social media post composer → v2.** The one remaining `Features.md` item is
deferred; v1 is the "organize" half.

---

## ☁️ 2026-09-10 — Online-only (cloud placeholder) file handling (PR 2 of 2)

**Committed on `scaffold` (PR `scaffold → main`).** `330 tests pass` (+10);
ruff + ruff format + mypy clean; `alembic revision --autogenerate` empty on a
fresh DB (new `scan_state.online_only` column absorbed by `0001_baseline`).
Verified headless + a live native run against `browser_test_data` with a real
8 MB sparse stub (`st_blocks == 0`) in `~/Downloads/sampleImages` — banner,
`/settings` editor, skip↔download toggle, "Download & index", zero JS errors.
Finishes the plan `~/.claude/plans/recursive-doodling-frost.md` (Part C).

**Why.** The photo library lives in a cloud-sync folder; OneDrive / Drive /
Dropbox / iCloud leave placeholder stubs whose bytes download only on open. The
`decode` stage would silently hydrate every file on a first scan of a dehydrated
library (hundreds of GB).

- **`src/sortandpost/indexer/placeholder.py`** (new) — `is_online_only(st)`, a
  no-open check on the `os.stat_result` the scanner already has: macOS
  `st_flags & SF_DATALESS` (0x40000000); POSIX `st_blocks == 0 and st_size >
  4096`; Windows `st_file_attributes & (OFFLINE | RECALL_ON_OPEN |
  RECALL_ON_DATA_ACCESS)`. Any doubt → `False` (decode as before).
- **`IndexerConfig.online_only: Literal["skip", "download"] = "skip"`** (+
  `config.default.yaml`, CLAUDE.md). Threaded through `PipelineConfig` →
  `DecodeJob` → `decode_local` (`online_only_mode`); `decode_local` returns early
  with `DecodedFile(online_only=True)` and no decode when a stub is met in
  `skip` mode.
- **`pipeline.persist_decoded`** — new `IndexOutcome.online_only`; sets
  `scan.online_only=True`, `stages_done=STAT`, **does not bump `attempts`** (it's
  a deferral, not a failure). Success path clears the flag. `needs_reindex`
  returns `True` while the flag is set (cheap re-check each pass).
- **`ScanState.online_only: bool = Field(default=False, index=True)`** — no
  migration (baseline `create_all`). `ScanStats.online_only` counter +
  `__str__`.
- **`src/sortandpost/indexer/hydrate.py`** (new) — `hydrate_online_only(settings)`:
  bounded read (1 MiB chunks, 64 MiB cap) of every recorded stub under this
  device's `container_roots` to trigger the sync client's fetch, then clears the
  flag + stat fast-path; caller rescans. `HydrateStats(requested/hydrated/failed)`.
- **`db/browse.online_only_count()`**.
- **`app.py`** — dismissible `/` banner (count + "Download & index", writable
  only) before the empty-state check; `_online_only_editor` in `/settings`
  (skip/download `ui.toggle` → `config.yaml`, one-shot "Download & index recorded
  files"); "Online-only" info row; `_run_hydrate_pass` helper (hydrate +
  `_run_index_pass`).
- **Tests** — `test_placeholder.py` (7), `test_hydrate.py` (2: flag-clear +
  rescan indexes; `OSError` keeps the flag), `test_indexer.py`
  (`is_online_only` monkeypatched: recorded not indexed, `attempts == 0`, 2nd
  pass no `attempts++`, clearing the detector indexes it), `test_browse.py`
  (`online_only_count`).

**Known limits** (carried from the plan): the POSIX `st_blocks == 0` heuristic
can false-negative (just hydrates, as before); `online_only` `ScanState` rows
union across machines so the count can double-count (advisory only); a roots
change isn't *watched* until an indexer restart (same as `exclude_dir_names`).

---

## 📁 2026-09-10 — Per-device library folders + Settings picker + host file-manager helper (PR 1 of 2)

**Committed on `scaffold` (PR `scaffold → main`).** `320 tests pass` (+29);
ruff + ruff format + mypy (gated + `library_roots.py` + `helper.py` +
`tools/sortandpost_helper.py`) clean; alembic autogenerate empty (no schema
change). Verified headless + a live native run against `browser_test_data` +
the helper agent — add/remove folders, de-quoting, native-vs-Docker dialog,
`/health` + `/listdir` + host-path reveal buttons, Save & rescan — zero JS
errors. **PR 2 = online-only / placeholder files** (still to build; plan file
`~/.claude/plans/recursive-doodling-frost.md`).

**Why.** Library lives in a cloud-sync folder that mounts at a different path on
every machine; `library_roots` was one shared value in `sync/config.yaml`
(wrong cross-platform), hand-edited, and "Reveal in Finder" was dead under
Docker.

**Per-device roots** — new `src/sortandpost/library_roots.py`:
- `LibraryRoot(container, host, label)` — `container` = what the scanner walks
  (a bind-mount target under Docker; the real folder natively), `host` = the
  real per-machine path for display / copy / reveal.
- Stored in `sync/devices/<slug(hostname)>-<device_id[:8]>/library.json` (rides
  the sync tool, but a device only writes its own subfolder — no conflict copy).
  `device_dir()` matches by the `-<id8>` suffix so a hostname change still
  adopts the folder. `paths.devices_dir`.
- `load_roots` / `save_roots` (atomic), tolerant of corrupt / bare-list /
  legacy-string. `container_roots()`, `to_host_path()` (longest-prefix swap,
  Windows-separator aware), `compose_volume_line()`, `clean_path()` (strips
  wrapping quotes/space — users paste `'…'` from a shell), `running_in_docker()`
  (`/.dockerenv` / cgroup).
- `config.py`: `Settings.library_roots` + `hostname`; `resolve()` seeds the
  per-device file **once** from `AppConfig.library_roots` on first run after
  upgrade, then that file is canonical. `Settings.set_library_roots()` for the
  test fixtures. `load_device()` returns `(id, hostname)`.
- Consumers (`indexer/scan.py`, `indexer/service.py`, `/settings` row) →
  `container_roots(settings.library_roots)`.

**Host helper agent** — `tools/sortandpost_helper.py` (stdlib only, ~240 lines):
- `ThreadingHTTPServer` on `127.0.0.1` (`--app-data <host path>`, `--port`
  41847). **`_Server` overrides `server_bind`** to skip `socket.getfqdn()` —
  that reverse-DNS lookup hangs for many seconds on macOS.
- Writes `local/helper.json` `{port, token, os, heartbeat_at}` (rewritten every
  60 s); the container reads it via the `/data` mount. `src/sortandpost/helper.py`
  `read_helper_info()` (stale after 150 s).
- Endpoints (all need `X-SP-Token`; CORS reflects only `localhost`/`127.0.0.1`
  origins): `/health`, `/reveal`, `/open`, `/listdir` (native FS browser; dir
  names only, dotfiles hidden). `/reveal` + `/open` are confined to the `host`
  roots from `sync/devices/*/library.json`; subprocess = argv array, never a
  shell.

**`app.py`**:
- `_header` injects `window.__spHelper = {port, token}` (or `null`) + a 🖥 chip
  when connected (`_current_helper`, `_inject_helper`).
- `_library_roots_editor` in `/settings` — rows with a scanned / not-found
  badge + remove; **Add folder** dialog: native run shows just the host-path
  field (+ **Browse** via the helper's `/listdir` when up); Docker run adds the
  mount-point field + a live `ui.code` compose snippet. Save persists to the
  per-device file; **Save & rescan** (writable only) also runs `_run_index_pass`.
- `_path_row` shows/copies `to_host_path(pp.path, roots)` (+ a `container: …`
  caption); Reveal / Open call the helper client-side (`_helper_action_js` →
  `{ok, error}` → `ui.notify`), falling back to the native openers, then to
  copy-only.

**Bug fixed (pre-existing) — `indexer/scanner.py._walk` aborted the whole scan
on one unreadable entry.** Only `iterdir()` was guarded; a per-entry
`is_symlink()` / `is_dir()` raising `PermissionError` (a macOS SIP data-vault
under `/Library`, a locked mount) propagated out and killed `scan_once`. Now
each entry is in its own `try/except OSError` → skip it, keep walking. Surfaced
when a native user accidentally set a root's `container` to `/library` (→
macOS `/Library`).

**Docs**: `CLAUDE.md` (app-data layout + a "Library folders are per-device" +
"File-manager helper" section), `docker-compose.yml` (multi-mount pattern +
helper note), `.env.example`, `config.default.yaml`.

**Tests** (+29): `test_library_roots.py` (round-trip, corrupt/legacy, dedupe,
`device_dir` stale-hostname adopt, `to_host_path` POSIX+Windows+passthrough,
`clean_path`), `test_helper.py` (in-process server: `/health` no-auth, token
401/403, `/reveal` argv + outside-roots 403 + relative 400, `/listdir` dirs-only
+ dotfiles + PermissionError, `read_helper_info` staleness), `test_scanner.py`
(unstatable entry skipped not fatal), fixture switch in 4 indexer test files.

**Not done / follow-ups**: PR 2 online-only files; the Browse dialog is tall
with lots of empty space; `run_indexer` still fixes the `watchdog` roots at
startup (a roots change triggers an immediate `scan_once` + the timer, but new
roots aren't *watched* until restart — same as `exclude_dir_names`).

---

## 🎨 2026-09-10 — Features.md: Design pass (first cut)

**Committed on `scaffold` (PR `scaffold → main`).** `291 tests pass` (no new —
CSS/UI strings only); ruff + ruff format + mypy (41 gated files incl. `app.py`)
clean; alembic autogenerate empty (no schema change). Verified with headless
Chromium against `browser_test_data` — `/`, `/?group=day|folder`, `/collections`
(+ detail), `/search`, `/settings`, `/rate`, `/photo/{hash}` in **both** light
and dark — zero JS/console errors.

**Decisions** (asked): aesthetic = **warm editorial** (paper backgrounds, an
old-style serif for display type); scope = **restyle, keep layouts** (no sidebar,
no page restructure — lower risk to the fragile scroll-restore / keyboard code);
accent = **indigo / violet** (`#4f46e5`), amber kept only for the keyboard-focus
ring + edit flag. User signed off on the first cut ("looks good, ship it"),
detailed feedback to come later.

**`app.py` only:**

- New module constant **`_THEME_CSS`**, added via
  `ui.add_css(_THEME_CSS, shared=True)` next to `_GRID_KB_CSS`. Design tokens on
  `:root` / `body.body--dark`: `--sp-bg` (`#faf8f4` / `#1b1815`), `--sp-surface`,
  `--sp-surface-2`, `--sp-border`, `--sp-text` + `-dim` + `-faint`, `--sp-shadow`
  + `-lg`. Component classes: `.sp-display` (serif stack — Iowan Old Style →
  Palatino → Georgia; **system fonts only**, no webfont fetch), `.sp-muted` /
  `.sp-faint`, `.sp-appbar`, `.sp-nav` / `.sp-nav-active`, `.sp-chip`,
  `.sp-statusbar`, `.sp-card`, `.sp-section-header`, `.sp-empty`, plus a
  `.q-btn-toggle` restyle (warm surface / dim text inactive, solid indigo active,
  `border-radius: 0` on the inner buttons so the active one doesn't overflow the
  rounded group — fixes the "stark white toggle in dark mode" note).
- **`ui.colors(...)`** now called at the top of `_header` (page context): indigo
  `primary` + matching `secondary`/`accent`/`positive`/`negative`. Flows into
  every `color=primary` button, `ring-primary`, `bg-primary`, `.sp-nav-active`.
  Quasar's `.q-layout__section--marginal` (which paints header + footer
  `bg-primary`) is overridden by `.sp-appbar` / `.sp-statusbar` (specificity
  `(0,2,0)` + `!important`).
- **`_header`** rebuilt: warm translucent blurred bar + hairline bottom border
  (was solid `bg-primary` blue), serif wordmark that links to `/`, tiny dim
  version, nav as quiet `.sp-nav` pill links with an indigo active state,
  read-only/writable rendered as an uppercase `.sp-chip`.
- **`_status_bar`** footer: `.sp-statusbar` (warm dark `#201b15`) replacing
  `bg-gray-800 text-gray-200`.
- **`_empty_state(icon, title, hint="")`** helper (centred icon + serif title +
  hint) replaces the bare `ui.label("No …").classes("m-4 text-gray-500")` at:
  library `total == 0`, `/collections` empty, `photo_detail` not-found,
  `collection_detail` not-found.
- Targeted class swaps (no structure change): group-by `_group_header` →
  `.sp-section-header` + serif label; collections `_card` → `.sp-card`, `_mosaic`
  placeholders → `var(--sp-surface-2)`; bulk toolbar pill → warm `rgba(32,27,21,.96)`;
  `collection_detail` title + `settings_page` ("Settings" h2 added) → `.sp-display`;
  a handful of `text-gray-400/500` counters → `.sp-muted` / `.sp-faint`.

**NiceGUI notes (this round):**

- `ui.header` / `ui.footer` get their default colour from Quasar's
  `.q-layout__section--marginal { background: var(--q-primary); color:#fff }` (in
  `quasar.unimportant.css`, specificity `(0,1,0)`) — **not** from a class NiceGUI
  adds. Override with a `(0,2,0)` selector like `.sp-appbar.q-header`.
- `ui.colors()` needs a page/slot context — call it inside a per-page function
  (`_header`), not in `build_ui` (which runs once at startup, no context).
  `ui.add_css(..., shared=True)` is the opposite — fine in `build_ui`, global.
- NiceGUI 3.16 dark mode = Quasar's `body.body--dark` class (also drives the
  UnoCSS `dark:` variant). Token overrides key off `body.body--dark`.
- The deep-in-the-grid `bg-gray-100/200` tile placeholders were left alone
  (behind photos, near-invisible) — `_THEME_CSS` does **not** retint Tailwind/
  UnoCSS utility classes wholesale (specificity war, fragile); it swaps at call
  sites and adds semantic `.sp-*` classes instead.

**Not done / follow-ups:** the user will send detailed feedback later — likely
card definition strength, how far the serif leans, header density, accent
weight, input/field styling, `/search` + `/review` + `/photo` fit. Photo-page
layout + `/review` grid density untouched this pass.

---

## 🧭 2026-09-10 — Features.md: Library group-by mode

**Committed on `scaffold` (PR `scaffold → main`).** `291 tests pass` (+19);
ruff + ruff format + mypy (gated paths + `grouping.py` + `app.py`) clean;
alembic autogenerate empty (read-only projection, no schema change). Verified
across many headless-Chromium runs against a throwaway full index of the sample
library (RAW + HEIC included, no dir excludes) so every mode has multiple
sections — all four modes, all four folder sorts, per-section + all collapse /
expand, keyboard skip-collapsed, sticky offset, back/forward persistence — zero
JS/server errors.

**Decisions** (asked): facets = **day / month / folder / camera**; folder
sub-sort = **newest / oldest / A-Z / Z-A** (user-picked); persistence =
**URL param only** (`?group=…&folder_sort=…`) — nav link + fresh visit start
flat, back/forward keeps the grouped view. Collapse was added after review;
its state rides in `history.state` (not the URL).

**New module** `src/sortandpost/grouping.py` (pure logic, no DB/UI imports):

- `GroupRow` NamedTuple (`pixel_hash`, `taken_at`, `primary_path`,
  `camera_make/model`, `file_mtime_ns`) + `PhotoGroup` (`key`, `label`,
  `sublabel`, `hashes`).
- `parse_mode` / `parse_folder_sort` (tolerant query-param → enum).
- `group_photos(rows, mode, *, folder_sort, today)` — assumes `rows` already in
  the page's display order (newest-first); day/month insert headers in place
  with Today/Yesterday labels + trailing "No date"; camera groups by make+model
  (label de-dupes a repeated make) ordered by each group's newest photo,
  "Unknown camera" last; folder keyed on the parent dir (handles `\` and `/`),
  header = leaf name + full-path sublabel, ordered by max `file_mtime_ns`
  (newest/oldest) or name (az/za).
- `db/browse.list_group_rows(session)` — `GroupRow`s in `list_photos` order
  (reuses it with a large limit; no multi-column `select()` typing pain).

**`app.py` — `/` page (`library(group="", folder_sort="")`):**

- `if mode`: `list_group_rows` → `group_photos` → `rep_ids` re-ordered into
  section order; `group_bounds` / `key_hashes` / `_seg_starts`+`_seg_keys` +
  `_key_for_index(i)` (bisect) map a flat index back to its section.
- Scaffold: flat mode keeps the one `grid`; grouped mode builds, per section, a
  **sticky clickable header** (`_group_header`, chevron via `_style_chevron`
  using `.style(replace=…)` so the rotate clears on expand) + its own
  `_photo_grid()` in `group_grids`.
- `_render_tiles(container, hashes)` factored out of `append_batch`; the batch
  loop splits its slice by section and skips folded ones (still advances
  `loaded`, so scroll walks past them).
- Collapse: `collapsed: set[str]`, `_toggle_group` / `_rebuild_section`
  (drops the section's tiles + registry entries, redraws the already-reached
  ones on expand) / `_repaint_header` / `_set_all_collapsed`. Collapse-all /
  Expand-all buttons (`unfold_less` / `unfold_more`) by the group toggle.
- `_move_focus` steps the keyboard ring over folded sections in the travel
  direction (bails if nothing open that way).
- `_GRID_SAVE_JS` / `_GRID_RESTORE_JS` carry `c` = sorted collapsed keys
  (via `window.__spCollapsed`); the restore block re-folds them before the
  catch-up loop so back/forward lands right.
- `_GRID_COLS_JS` now reads the resolved `grid-template-columns` track count of
  the fullest `.nicegui-grid` (was a first-row DOM walk — broke on full-width
  headers / per-section grids).
- New: `import bisect`, `import json`. `_GRID_KB_CSS` +
  `scroll-margin-top: 4.5rem` on grid cells so a keyboard-focused tile isn't
  parked under the app header / a sticky section header.

**NiceGUI gotchas (new this round):**

- `Element.style("…")` **merges** properties — a later call can't unset an
  earlier `transform`. Use `.style(replace="…")` to fully swap.
- `getComputedStyle(el).transform` is `matrix(1,0,0,1,0,0)` (not `"none"`) for
  `rotate(0deg)` — test the matrix `a` term, not `!== 'none'`.
- `ui.header` (Quasar `q-header`) renders **60 px** tall here → sticky section
  headers use `top-16` (64 px), not `top-12`.

**Not done / follow-ups:** the infinite-scroll "race to the end" when a big
section is collapsed (see NEXT SESSION #4); a design pass on the white
`ui.toggle` buttons in dark mode.

---

## 🗂️ 2026-09-10 — Features.md: Collections

**Committed on `scaffold` (PR `scaffold → main`).** `276 tests pass` (+24);
ruff + ruff format + mypy (gated paths + `collections.py`/`app.py`) clean;
alembic autogenerate empty (collections are JSON, no schema change). Verified
across many headless-Chromium runs against `browser_test_data` (create + notes +
add via photo pages + detail reorder/remove + rename + delete + bulk-toolbar
add + the picker's checkbox model + keyboard nav + scrolling + the square
mosaic) — zero JS/server errors.

**Decisions** (asked): storage = **`sync/collections.json`** (rides along like
`tags.yaml`, not conflict-merged — a two-machine simultaneous edit yields a
sync-tool conflict copy); photo order = **manual / insertion order**; surface =
**dedicated `/collections` index + `/collections/{id}` detail pages + nav
entry**. Collections editing is **not** write-lock-gated (same as saved
searches).

**New module** `src/sortandpost/collections.py` (mirrors `searches.py`):

- `Collection` dataclass — `name`, `id` (`secrets.token_hex(8)`), `notes`,
  ordered de-duplicated `photos` (pixel_hash list), `created_at`/`updated_at`.
  `__post_init__` de-dupes + `clean_name`s + stamps timestamps.
- `clean_name(raw)` — strips C0/C1/DEL control chars, collapses whitespace runs,
  trims, caps `NAME_MAX_LEN = 120`. Applied on create / rename / load. (A
  semicolon etc. is fine — `json.dumps` escapes everything; the point is control
  chars + length.)
- `load_collections` — tolerant (bad JSON → **moves the file to
  `collections.json.corrupt-<ts>`** and returns `[]`, never silently
  overwrites; bare-list JSON, nameless/unknown-key rows all handled).
  `save_collections` = atomic `.json.tmp` → replace, `sort_keys`, `indent=2`.
- CRUD: `get_collection` / `collections_containing` / `create_collection` /
  `rename_collection` / `set_collection_notes` / `delete_collection` /
  `add_to_collection` (append, skip dupes, keep order, returns #added) /
  `remove_from_collection` / `reorder_collection` (permutation; unknowns
  ignored, leftovers kept in old relative order). All name-sort the list.
- `paths.collections_file` → `sync/collections.json`.

**`app.py`**

- Nav: `("/collections", "Collections")` (2nd, after Library).
- `/collections` — `_card` per collection: a **clickable `<div>`** (NOT
  `ui.link` — NiceGUI's `<a>` collapses to ~2 px around a block child, which was
  clipping the preview), a **square 2×2 mosaic** of the first up-to-4 members
  built from plain `aspect-square` divs with CSS `background-image` (q-img
  ignores an outer `aspect-ratio`; muted filler for empty slots; icon
  placeholder at 0), then the **name + count underneath** in a white footer.
  Hover-delete button uses `.on("click.stop", …)` so it opens the confirm
  dialog instead of navigating. "New collection" dialog → **Create** /
  **Create & add photos** (the latter → `/collections/{id}?add=1`).
- `/collections/{coll_id}` (optional `add: int = 0`) — back link, title + meta,
  **[Add photos · Rename · Delete]**, then the **photo grid at the top**
  (`_member_tile`: order badge + hover remove / move-earlier / move-later,
  re-renders in place), then a "N missing or deleted — Remove them" row, then
  the **Notes section at the bottom** (`ui.textarea`, save on blur + button).
  `?add=1` auto-opens the picker via `ui.timer(0.4, …, once=True)`.
- **Add-photos picker** (`_add_photos_dialog`) — maximized dialog, card
  `flex h-full flex-col`, grid inside a plain **`overflow-y-auto` div**
  (`min-height:0` so the flex child can scroll — NOT `ui.scroll_area`, which
  moves content with a transform and defeats native `scrollIntoView`).
  Candidates = `list_photo_ids` minus current members, capped `_PICKER_CAP =
  500`. Reuses the library's `_GridSelection` (hover checkbox, click /
  shift-click ranges) + a live "N selected" + a primary ring on selected cells.
  Keyboard: `_key` on a `ui.keyboard(ignore=["input","select","textarea"])`
  (dropping `"button"` from the default — otherwise a button keeping focus after
  the click kills every shortcut), arrows move a gold `.kb-focus` ring
  (`_GRID_KB_CSS` extended to `.sp-pick.kb-focus::after`, same `#fbbf24` border
  as the library), `↑/↓` jump a row via `_cols()` **measured once and cached**
  (per-press JS roundtrips timed out under fast presses → fell back to 1),
  `scrollIntoView` targets the **raw DOM node**
  (`document.querySelectorAll('.q-dialog .sp-pick')[idx]` — `getElement(id).$el`
  isn't the `<div>` for a plain `ui.element`), Space/Shift+Space select,
  Enter adds, Esc cancels. After `dialog.open()` a JS snippet blurs the trigger
  `<button>` so focus lands on the dialog.
- Bulk toolbar: icon-only **Add to collection** button (`_collection_add_button`,
  `label=None`) → menu of collections + "New collection…"; adds the selected
  representatives (no stack fan-out — collections are hand-curated), clears the
  selection. Shown in read-only mode too.
- Photo page: a **Collections** panel — chips for every collection containing
  the photo (click → detail, ✕ → `remove_from_collection`) + the same
  `_collection_add_button` (labelled).

**Tests** — `tests/test_collections.py` (+24): CRUD round-trips, order
preservation, dedupe, reorder-permutation-with-leftovers, `collections_containing`,
name-sort, `clean_name` (control chars / whitespace / length / keeps `;`),
create+rename sanitize, semicolon/quotes/backslash round-trip through the file,
corrupt-file backup + recovery, bare-list JSON, coerce drops nameless / non-str
photos, add-to-missing is a noop.

**Not done / follow-ups**: drag-to-reorder on the detail page (buttons only for
now); a picker filter box for very large libraries (capped at 500, falls back to
the bulk toolbar); Collections is the intended base for the **robopost.app
social composer** (next).

---

## 🎯 2026-09-09 — Features.md: `/rate` swipe-triage page (first of "Other pages")

**Uncommitted.** `252 tests pass` (+2); ruff + format + mypy (gated paths) clean;
alembic autogenerate empty (no model changes). Verified in a real browser
(headless Chromium against `browser_test_data`): card renders the large preview +
meta + star widget, `1`–`5` rates and auto-advances with the counter updating,
`f` toggles the flag (on/off, "added/removed from edit list"), advancing shows
the next photo's own flag state, no JS errors.

**Decisions** (asked): interaction = **keyboard + big buttons** (no drag-swipe
gesture); card source = **fresh random batch per visit** (skipped photos can
resurface on a later visit; no persistent skip list).

- New `db/browse.py` helpers: `unrated_count(session)` and
  `unrated_photo_ids(session, *, limit=60, exclude=())` — present photos with no
  `ratings` row or `stars == 0`, `ORDER BY random()`, `exclude` drops
  hashes already pulled this page load.
- `app.py`: `("/rate", "Rate")` in `_PAGES`; `@ui.page("/rate")` `rate_page()`.
  In-memory `queue` / `seen` / `idx`, `_load_more()` pulls another batch on
  demand (excluding `seen`), `_current()` skips hashes that went missing/deleted
  since the pull. `_render()` rebuilds one card: `ui.image` needs a concrete
  width (`w-full max-w-2xl` + `max-height: 78vh` + `fit=contain`) or Quasar's
  `q-img` collapses to zero height. `1`–`5` → `_rate()` (`io_bound(_apply_rating)`
  → `unrated_count` re-query → advance on `stars >= 1`), `→`/`S`/`Space` →
  `_step(1)`, `←` → `_step(-1)` (disabled at idx 0), `f` → toggles the
  `_edit_flag_button` switch held in `flag_holder[0]`. Space page-scroll
  suppressed via the shared one-time capture-phase guard (same as the grid).
- Read-only: banner, `rating` readonly, `_edit_flag_button` returns `None`;
  skip/back still work.

---

## 🔖 2026-09-09 — Features.md: saved searches

**Uncommitted.** `250 tests pass` (+12); ruff + format + mypy clean; alembic
autogenerate empty. Verified in a real browser: save with filters → runs +
persists across reload; pill re-runs; delete removes it in place + from the file;
sorts by name.

**Decisions** (asked): storage = **synced `sync/searches.json`** (rides along
like `tags.yaml`, not conflict-merged — a simultaneous two-machine edit yields a
sync-tool conflict copy, kept for manual recovery; deliberately lighter than the
DB + `changes` log). Scope = **full `/search` state** (query + all filters).

- New `src/sortandpost/searches.py` — `SavedSearch` dataclass (fields == the
  `/search` query params) with `query_string()` / `summary()` / `is_empty()`;
  `load_searches` / `save_searches` / `add_search` (replace-by-name,
  case-insensitive; keeps the list name-sorted) / `remove_search`. Tolerant of a
  corrupt file, a bare-list JSON, nameless/unknown-key rows.
  `paths.saved_searches_file` → `sync/searches.json`.
- `/search` (`app.py`): a `bookmark_add` button → name dialog → `add_search` →
  navigate to the new query. A `saved_row` (always rendered, even on the empty
  landing) of pill rows: a name button (`ui.navigate.to(query_string())`, tooltip
  = `summary()`) + a `×` delete button; `_delete` re-renders in place. `_apply`
  was refactored to build a `SavedSearch` and reuse `query_string()` (one
  URL-builder). `_current(name)` snapshots the live widget values.

---

## 🌗 2026-09-09 — Features.md: dark / light / system theme

**Uncommitted.** `238 tests pass` (+7); ruff + format + mypy clean. Verified in a
real browser: toggling Dark flips `<body>`, persists across navigation and a full
reload, writes `local/ui_prefs.json`; System follows the OS.

- `/settings` → **Appearance** → a `System / Light / Dark` `ui.toggle`
  (`_theme_editor`, works in read-only too).
- New `src/sortandpost/prefs.py` — `local/ui_prefs.json` (a small dict; never
  synced, so a laptop and desktop each keep their own). `get_theme` /
  `set_theme`, corrupt/unknown → `"system"`. `paths.ui_prefs_file`.
- `State.theme` loaded once in `build_ui`; `_header` (called by every page) now
  creates `ui.dark_mode(_THEME_TO_DARK[State.theme])` and **returns** it so
  `settings_page` can drive it live. `None` = follow the OS.
- Not a full dark-theme design audit (that's the "Design pass" item) -- the
  Quasar `ui.toggle`'s unselected buttons render white, a bit stark on dark.

---

## ⌨️ 2026-09-09 — Features.md: grid keyboard nav (finishes the shortcuts item)

**Uncommitted** — `src/sortandpost/app.py` only. `231 tests pass`; ruff + format
+ mypy clean (`app.py` too). Verified in a real browser: ring moves with the
arrows, hover overlays appear on the target, Space selects without scrolling
(keyboard-focus and mouse-hover paths both), Shift+Space ranges, Esc clears,
digits/`f`/Enter act on the target.

- **"Target" tile** = the keyboard-focus ring if the arrows have been used, else
  the tile under the mouse (`hover_hash` tracked via per-tile
  `mouseenter`/`mouseleave`). `Space` toggles its selection (`sel.click`, so
  Shift+Space extends a range like shift-click); `1`–`5`/`0` rate, `f` flag,
  `Enter` open, `Esc` clears the ring + selection.
- **Ring**: `← →` step one tile, `↑ ↓` step a row — column count measured live
  from the grid DOM (`_GRID_COLS_JS`) so it follows the responsive `auto-fill`
  reflow. Moving the ring past the load cursor calls `append_batch()`; it never
  fights scroll-restore (`if restoring: return`, and the hover path paints with
  `scroll=False`).
- **Highlight**: one shared `ui.add_css(_GRID_KB_CSS, shared=True)` — `.kb-focus`
  on the tile `<a>` draws an amber border via `::after` (a `ring`/`outline` sits
  *behind* the opaque thumbnail) and forces every `.kbreveal` child (the stars /
  flag / checkbox overlays, which are otherwise `group-hover:opacity-100`) to
  full opacity. `_paint_focus` just toggles that one class.
- **`Space` page-scroll**: a one-time capture-phase `keydown` `preventDefault`
  for Space, skipped while an INPUT/TEXTAREA/SELECT/BUTTON is focused.
- **Gotcha fixed**: the page had two `ui.keyboard` elements (old shift-tracker +
  new nav) and NiceGUI only fires one — merged into a single `_grid_key` that
  also keeps `sel.shift_down` current.
- `_grid_rating` / `_grid_flag` gained registries (`set_value` / `toggle`) so the
  keys reuse each tile's own write path; `_thumb_cell` threads them + `on_hover`.
  `ui.run.io_bound`'s `R | None` now guarded in the two delete handlers, so
  `app.py` is mypy-clean.

---

## ⌨️ 2026-09-09 — Features.md: photo-page keyboard shortcuts

**Uncommitted** (same working tree as the bulk-delete change below). `231 tests
pass` (no new tests — pure UI glue, verified in a real browser: ←→/`j``k` change
the photo URL, `3` lights `★★★` + fires the write, `0` → "rating cleared", `f`
toggles the flag switch; no JS/server errors). `ruff` + `ruff format` + `mypy`
clean — and `app.py` is now **mypy-clean too** (added `if result is None:`
guards for `run.io_bound`'s `R | None`, which also cleared the delete-feature
warnings).

`/photo/{hash}` only (grid keyboard nav is deferred — it needs a focus system
that touches the fragile infinite-scroll / scroll-restore code):

- `←` / `k` → previous, `→` / `j` → next, in the **grid's representative order**
  (`list_photo_ids` minus hidden stack members); clamped at both ends; a
  filmstrip member maps back to its stack rep first. `ui.navigate.to` (Back
  retraces).
- `1`–`5` set the rating, `0` clears — via `star_widget.set_value(...)`, so it
  runs the exact same `_apply_rating` path as a click.
- `f` toggles the edit flag via `flag_switch.set_value(...)`.
- Ignores key-repeat and Ctrl/Alt/Meta chords; read-only mode leaves the
  rating/flag keys inert (the widgets are `None`). A `← → move · 1-5 rate · 0
  clear · f flag` hint sits under the star widget.

Implementation: `_star_widget` / `_edit_flag_button` now **return** their
`ui.rating` / `ui.switch` (or `None` in read-only) so the page's
`ui.keyboard(on_key=...)` handler can drive them. `KeyEventArguments` /
`KeyboardKey` from `nicegui.events`; `key.number` covers the digits (0 included).

---

## 🗑️ 2026-09-09 — Features.md: bulk delete (move-to-trash + cross-machine tombstones)

**Uncommitted.** `231 tests pass` (+14); `ruff` + `ruff format` + `mypy` clean;
`alembic --autogenerate` still empty (the new `tombstones` table is absorbed by
the `0001` baseline `create_all`, per the pre-release schema policy). Verified in
a real browser (headless Chromium against a throwaway 6-photo library + fresh
`APP_DATA`): bulk-toolbar Delete removes 2 tiles **in place** (no reload, no
scroll jump), files land in `local/trash/<ts>/` with a `manifest.json`, the
photo-page "Delete photo" navigates home; **0 server errors** after the
slot-context fix below.

**Decision — CLAUDE.md hard constraint #1 gained a second exception**: an
explicit, user-invoked "Delete photos" *moves* files to a recoverable location.
Never an `unlink`, never under a library root, never automatic. Also added a
"Deletion" subsection to the Sync model + a `tombstones` row to the schema list +
a `deletion:` block to the `config.yaml` template.

**New modules**

- `sortandpost.trash` — `move_to_trash(paths, *, local_dir, now) -> TrashResult`.
  OS Trash via `send2trash` on macOS/Windows; a managed
  `<APP_DATA>/local/trash/<ts>/` folder + `manifest.json` everywhere else (Linux
  desktop / headless / Docker — where `send2trash` would drop a `.Trash-<uid>`
  on the *library* filesystem). `restore_managed()` reverses it. `send2trash` is
  a new dep, guarded (not in the lightweight venv; managed backend is used in
  tests + on this Mac).
- `sortandpost.db.deletion` —
  - `delete_photos(session, *, pixel_hashes, paths, clip_model, thumb_sizes,
    device_id, now, trash_files=True, emit_change=True) -> DeleteResult`: trash
    present files → purge `photos/photo_paths/ratings/photo_tags/predictions/
    embedding_rows/scan_state` → delete content-addressed thumbnails → compact
    the CLIP matrix (`EmbeddingStore.remove_many`, new) + re-point
    `embedding_rows` → `record_change(unindex)` → upsert a `Tombstone`.
  - `apply_pending_tombstones(...)`: the lazy / cross-machine path — for every
    `Tombstone.applied == False`, purge this machine's derived rows and (if
    asked) move this machine's still-present copy of the file to trash. Called
    at the end of every `scan_once`.

**Schema**: `Tombstone(pixel_hash pk, deleted_at, deleted_by_device, applied)`.
No migration (baseline `create_all`).

**Wiring**

- `sync/merge.py`: `unindex` replay now writes a `Tombstone(applied=False)` on
  every machine (still sets `missing_since` for interim visibility).
- `indexer/pipeline.persist_decoded`: a tombstoned `pixel_hash` is **not**
  re-indexed (`IndexOutcome.tombstoned`); the post-scan sweep trashes the file.
- `indexer/scan.scan_once`: runs `apply_pending_tombstones(trash_local_files=
  True)` after the presence sweep; `ScanStats` gained `tombstoned` /
  `tombstones_applied`.
- `app.py`: bulk-toolbar **Delete** (confirm dialog: count + trash destination +
  stack-scope note) and photo-page **Delete photo**; both read-only-aware.
  Deleted tiles are dropped from the grid via a new `cell_registry` on
  `_thumb_cell` (no reload → the tombstoned tiles are always above the
  infinite-scroll load cursor, so no re-render/dupe). `/settings` →
  `_deletion_editor` (stack-scope select). Config `DeletionConfig.stack_scope`
  (`"selected"` default | `"whole_stack"`).

**Bug found + fixed — NiceGUI "parent slot deleted" on the delete handler.**
After `await run.io_bound(...)` + `element.delete()` of the tiles, the ambient
slot context is stale, so `ui.notify` / `ui.navigate` inside the dialog handler
threw `RuntimeError: The parent element this slot belongs to has been deleted.`
Fix: capture `client = ui.context.client` at page build and wrap the post-await
UI work in `with client:`. Also reorder the dialog `_go` to `await work; then
dialog.close()`.

**Tests** (+14 files / cases): `test_trash.py` (managed move + manifest + missing
file + same-second append + restore), `test_deletion.py` (full purge, `unindex`
+ tombstone, embedding compaction + re-point, delete-of-missing, lazy
`apply_pending_tombstones` + idempotency, scanner resurrection guard, managed
trash is recoverable), `test_clip_store.py::remove_many` (compact + rowmap +
noop), `test_sync_merge.py` (`unindex` replay writes the tombstone).

**Not done / follow-ups**: an in-app "undo last delete" affordance (the managed
manifest already supports it; OS-Trash restore is manual); a `/settings` view of
the local trash folder; verifying the two-machine lazy-trash path in a live
two-container run (unit-tested only).

---

## 🎨 2026-09-09 — Features.md rounds 1–3: library UX, bulk editing, marked-for-editing

New user-facing feature work driven by `Features.md` (new file, untracked).
**All of this session's work is uncommitted** — working-tree edits to `app.py`
et al. plus untracked `src/sortandpost/{stacks,reveal,db/ratings,db/tags,db/flags}.py`
and their tests. `217 tests pass; ruff + ruff format + mypy clean.` Verified in a
real browser this time — Playwright headless Chromium against a live app
(`APP_DATA=<repo>/browser_test_data`, ~300 photos, `library_roots` →
`~/Downloads/sampleImages`); scratch repro scripts were in the session scratchpad
and have been removed.

**Backend modules added (each: DB write + `changes` row in one txn, hard
constraint #4; exiftool mirror off the event loop, hard constraint #7):**

- `sortandpost.db.ratings.set_rating` — the UI's single rating write path
  (`ratings` row + `rate` change + `XMP:Rating` / Windows-compat mirror). +6 tests.
- `sortandpost.db.tags.{add,remove}_manual_tag` — manual keyword add/remove
  (`photo_tags` source=`manual` + `tag_add`/`tag_remove` + `XMP:Subject` union).
  `RESERVED_TAG_NAMES` + `embeddable_keywords()` strip workflow-only tags before
  any file write (mirrored in `clip.tagging._embed_keywords`). +6 tests.
- `sortandpost.db.flags` — the **"marked for editing" queue**. Stored as a
  reserved manual tag `to-edit` so it rides the changes log / conflict merge and
  filters via `PhotoFilter.tags_all` for free, but is **never** embedded into a
  photo file. `set_edit_flag` / `edit_flagged_hashes` / `edit_flag_count` /
  `clear_all_edit_flags`. +8 tests.
- `sortandpost.stacks` — **read-time image stacking** (no schema change, no
  re-index). Same-parent-folder only; two modes (`raw_jpeg` pairs,
  `similar_names` — `img.jpg` / `img copy.jpg` / `img (1).jpg` / `copy img.jpg`);
  newest mtime is the representative. `build_stacks(session, cfg) -> StackIndex`.
  Config `stacking.{enabled,raw_jpeg,similar_names}` (default off), toggle on
  `/settings`. Grid + `/search` collapse to the representative with a `⧉ N`
  badge; the photo page shows a stack filmstrip; ratings/flags fan to every
  member. +25 tests.
- `sortandpost.reveal` — `reveal_in_file_manager` / `open_in_default_app`
  (macOS `open -R`, Windows `explorer /select,`, Linux `xdg-open`), native runs
  only. +6 tests.

**Config:** `IndexerConfig.exclude_dir_names` (case-insensitive, any depth — the
scanner prunes matching dirs; excluded photos go `missing`, not purged, and
revive when un-excluded) and `StackingConfig`. `db/browse.list_photo_ids()`.

**`app.py` (the big diff — ~950 lines):**

- `/` grid rebuilt: **infinite scroll** (80/batch, appends near the bottom, live
  header counter, no more `?page=`) replacing the pager; **full-bleed responsive
  grid** (`repeat(auto-fill, minmax(220px, 1fr))`) on `/`, `/search`, `/review`.
- **Scroll-position restore across back/forward** (hard-won — see the dedicated
  note below): position lives in `history.state.spGrid`, `scrollRestoration =
  'manual'`, a retry-loop `_scroll_to_js`, and the per-tick save must keep
  running even after all tiles are loaded.
- **Bulk select + toolbar**: hover checkbox per tile + shift-click ranges
  (`_GridSelection`), floating toolbar with ★1–5 / clear / tag input / flag /
  unflag; every write fans to stack members.
- **Clickable star widget on each grid tile** — top row by the checkbox,
  hover-only, desaturated amber; rate straight from the grid.
- **Marked-for-editing UI**: clickable ⚑ in each tile's top-right corner (solid
  amber + persistent when set, dim + hover-only when not); bulk flag/unflag that
  repaint visible tiles live (a `pixel_hash -> set(on)` registry threaded through
  `_thumb_cell`); a "Mark for editing" switch on the photo page; a live
  "⚑ N marked for editing" quick link on the library header →
  `/search?mark=true`, with a **"clear all"** button (confirm dialog) shown
  whenever ≥1 is flagged; a "⚑ to edit" checkbox on `/search`.
- Photo page: `← Back` / `← Back to library` use `history.back()`; **Paths**
  panel with Copy path always + Reveal / Open (native).
- `/settings`: excluded-folders chip editor (Save & rescan) + stacking toggles.

**Features.md status:** done — rating widget, back-nav, responsive grid, infinite
scroll, bulk rate/tag, marked-for-editing, grid hover rating, exclude
subfolders, image stacking, file-path exposure. Not started — dark/light mode,
bulk **delete** (needs a `CLAUDE.md` hard-constraint-#1 carve-out + `send2trash`;
decisions already taken: move to system Trash, full cleanup incl. embedding
compaction), design pass, keyboard nav on the photo/grid pages, saved searches,
swipe-triage page, robopost social composer.

---

### Grid scroll-restore mechanism (don't regress this)

Position for the `/` grid lives in **`history.state.spGrid` = `{n: loaded, y:
scrollY}`**, written every 0.3 s by the page tick — which **must keep writing
even after `done`** (all tiles loaded); stopping there was the "jumps to a fixed
mid-page spot near the bottom" bug. On back/forward, `_GRID_RESTORE_JS` reads it,
rebuilds `n` batches, then `_scroll_to_js` re-applies `scrollTo(0, y)` on a 50 ms
loop for up to 8 s (grid rows stream in over the websocket, so the document is
still growing — a single `scrollTo` lands short), stopping once on-target or once
the height has been stable a while. `history.scrollRestoration = 'manual'` so the
browser doesn't also guess. Filmstrip cells navigate with `location.replace` (not
real links) so hopping stack members never grows history.

---

### Local dev / browser testing

`.venv` carries only light deps (added `nicegui`, `rawpy`, `pillow-heif`,
`playwright` + `playwright install chromium`) — **no torch**, so CLIP degrades
gracefully (`clip_available()` / `ClipModelUnavailable`; semantic search +
auto-tag are inert locally, filters still work). Run the app natively:

```
APP_DATA=<repo>/browser_test_data PHOTO_LIBRARY=~/Downloads/sampleImages \
  .venv/bin/python -m sortandpost        # http://localhost:8080
```

`browser_test_data/` is git-excluded (`.git/info/exclude`) and holds ~300
indexed photos + thumbnails. No browser tool in-session — drive the running app
with headless Playwright scripts when a UI change needs real-browser
verification. `.env` in the repo points `APP_DATA` at a stale scratchpad and a
`/library` root that doesn't exist on this Mac — ignore it, pass env explicitly.

---

## ✅ 2026-09-09 — cross-machine Docker test: read-only promotion + stale-engine fix

Ran the real thing across containers: **machine 1** fresh-indexed 286 photos
(scan 46 s + CLIP 89 s), published to `sync/` at `db_generation 5`, clean stop.
A `cp -Rp m1/sync → m2/sync` stood in for the third-party sync tool. **Machine 2**
(own fresh `local/`, weights pre-seeded like a new install) came up **operational
in ~2 s, zero rebuild**: `0 indexed / 286 unchanged`, `0 newly embedded`, working
DB `gen 5` identical to m1, thumbnails + semantic search served straight off the
synced `sync/`. Single-writer lock verified: a 2nd instance on the same `sync/`
boots read-only and does not steal a live lock.

**Bug found + fixed — stale DB engine after a file swap (`27841a3`).**
`pull_published` / conflict-base swap / snapshot restore all `os.replace()` the
working DB. The long-lived SQLAlchemy engine (shared with the web app) kept
`QueuePool` connections bound to the old, now-unlinked inode — so a read-only
instance that pulled a newer DB on start **browsed stale/empty data**, and
**crashed with `attempt to write a readonly database`** the instant it promoted
to writable and published. `SyncManager._reset_working_engine()` now
`engine.dispose()`s after each of those four replacements (pool recycles, engine
object stays valid, next connection opens the current file). +1 regression test
driving read-only → pull → promote → publish through a shared engine.

**Read-only → writable auto-promotion (`3fc13f1`).** The web app captured
`manager.mode` once at boot and never called `manager.refresh()`, so an instance
that started read-only stayed read-only (and never indexed) until restart, even
after the lock freed. New `_start_lock_watch()` daemon thread calls
`manager.refresh()` every `lock_heartbeat_sec`, re-applies the mode to `State`,
and starts the in-process indexer on promotion (`_start_indexer_thread` is now
idempotent). Verified live: on machine 2's clean shutdown, machine 3 logs
`write-lock state changed: read-only -> writable` within the heartbeat interval,
starts indexing, and writes ratings — no restart.

161 tests pass; ruff + format clean. (Pre-existing: 5 mypy `untyped-decorator`
warnings on the NiceGUI `@ui.page` handlers.)

---

## ✅ 2026-09-09 — CLIP model reuse + two-machine sync test

**CLIP per-cycle reload — fixed (`e204775`).** `run_indexer` rebuilt the CLIP
architecture and re-read the safetensors weights on *every* loop cycle,
including no-op cycles (the loop wakes every few seconds behind a Docker bind
mount from phantom `watchdog` events) — ~2–4 s of wasted CPU per idle wake.
`run_indexer` now builds one `ClipModel` and threads it through
`scan_clip_once(..., model=…)` (`ClipModel.load()` was already a no-op after the
first call). The app passes its **process-wide** `State.get_clip_model(settings)`
so search + the indexer share a single ~600 MB copy instead of two; the
standalone `python -m sortandpost.indexer` builds its own. The `/settings`
"Run indexer pass now" button reuses the shared model too. +1 regression test
(`test_loop_loads_the_clip_model_once_across_many_cycles`).

**Two-machine sync — end-to-end integration test (`bdcd38b`).** `test_sync_merge`
already covered `merge_all` at the function level; the new
`test_two_machines_with_separate_sync_dirs_converge` drives the full
`SyncManager` startup path: two independent `APP_DATA` trees, each with its own
`local/` + `sync/`, a fake sync tool that cross-delivers each side's DB into the
other's `sync/` as a conflicted copy, then a restart on each side. Asserts both
machines converge to identical ratings (LWW picks the newer device's edits +
imports the rating that existed on only one side), an identical unioned
`changes` log (3 rows), an equal `db_generation`, and that the conflict copies
are consumed + archived (not re-merged). A second sync round asserts
`change_key` de-dup holds across rounds — no double-applied mutations.

159 tests pass; ruff + format clean. (Pre-existing: 5 mypy `untyped-decorator`
warnings on the NiceGUI `@ui.page` handlers in `app.py` — unchanged by this work.)

---

## ✅ 2026-09-09 — 286-photo Docker index (timing) + `/settings`/pages check

Ran the real app (`docker run`, source overlaid, `HF_HUB_OFFLINE=1`, CLIP
weights pre-seeded) against `~/Downloads/sampleImages` (286 × 26 MP Fujifilm
X-S10 JPEGs), **fresh DB**.

**First-index timing** (8-core Docker Desktop VM, warm library cache):

| phase | wall time | outcome |
|-------|-----------|---------|
| scan (decode/hash/thumbnail/EXIF, 7 workers) | **63 s** | 286 photos, 572 thumbnails, 0 errors — browsable |
| CLIP pass (embed + zero-shot score) | **97 s** | 286 embeddings, 739 predictions, 0 errors |
| **total first index** | **~160 s** | |

Next indexer cycle: 286 unchanged via fast path in ~1 s; CLIP 0 new. Steady.

**App surface** (HTTP + in-container calls — no browser, extension declined):

- `/` 200 (120 tiles + pager: 120/120/46 = 286), `/photo/{hash}` 200 with EXIF
  panel (camera `X-S10`, `6240×4160`), `/search` 200, `/review` 200 (108 KB,
  sample thumbs for 19 pending-tag groups), `/settings` 200.
- Semantic search (real ViT-B-32): ranked distinct results per query, scores
  ~0.1–0.24 (real photos, flatter than the synthetic set).
- Zero-shot: 739 pending predictions, 19 tags (portrait ×208, night ×99,
  one person ×81, …) — plausible for a portrait-heavy Fuji set.
- `HF_HUB_OFFLINE=1` → CLIP loads from the local cache with **no** HF network
  call (mitigates the offline half of the per-cycle-reload finding; the reload
  itself still happens — ~1 s from disk now).

**Bug found + fixed — `Rating=0` mass-import.** Every Fuji JPEG embeds a literal
`Rating: 0`. Old `_reconcile_rating` treated `0` as "a rating" and, with no DB
row, imported it → **286 spurious `ratings` rows + 286 `rate` `changes` rows** on
a clean index of unrated files (bloats the merge-driving `changes` log and the
`/settings` audit count). Fix (`indexer/reconcile.py`): `not file_stars` (None
*or* 0) means "unrated" — no import / no change row when there's no DB rating.
An explicit `0` from a file *newer* than an existing DB rating still imports (=
user cleared the star in Lightroom); an older `0` still pushes the DB rating
back out. +3 reconcile tests. 157 pass; ruff + mypy clean.

---

## ✅ 2026-09-09 (later still) — process-pool indexer (spec gap #1)

CLAUDE.md hard constraint #7 / the "Indexer pipeline" section want a
`ProcessPoolExecutor` for decode/hash/CLIP; the scan was single-threaded. Done
for the `scan_once` path (the genuine bottleneck — decode + `pixel_hash` +
`dhash` + thumbnail-encode of full-res JPEGs):

- **New `sortandpost.indexer.workers`** — `decode_local()` / `decode_file()`
  (worker entry) run stages 2-4 and return a picklable `DecodedFile` (hash,
  dims, phash, thumbnails written). No DB, no exiftool handle. `DecodeJob`
  carries only primitives so a `spawn` worker has zero shared state.
- **`pipeline.persist_decoded()`** — the DB half (stage-3 identity, stage-5
  metadata read, stage-6 reconcile, `scan_state` bookkeeping). Runs on the main
  process only (owns the `Session` + the `-stay_open` exiftool). `index_file()`
  is now `fast-path check → decode_local → persist_decoded` for the serial path.
- **`scan_once(settings, *, workers=None)`** — main thread does the fast-path
  filter (one `scan_state` query) then feeds a bounded pool
  (`_decode_stream`, ≤ `2·workers` in flight so peak memory is flat); results
  are persisted + committed serially as they land. `workers=1` (or `< 8` files
  needing work) → inline, no pool. `workers` overrides `config.indexer.workers`
  (`auto` = `cpu-1`).
- **Resilience**: a `BrokenProcessPool` (spawn can't re-import `__main__`,
  sandbox limits, …) is caught — the scan finishes the remaining files inline
  instead of dying. Single-worker crashes on one file are recorded as that
  file's `scan_state.error` and retried next pass (≤ 3 attempts), pool intact.
- Idempotency/resumability preserved: fast-path cache unchanged; thumbnails are
  still content-addressed + write-once (safe from N workers); a worker-written
  thumbnail with no committed DB row is just re-confirmed next pass.
- **Tests**: +3 in `test_indexer.py` (parity vs inline, corrupt-file isolation
  under the pool, `BrokenProcessPool` → inline fallback). 154 pass; ruff +
  mypy + `alembic --autogenerate`-empty all still clean.

**Measured** (Docker Desktop, 8-core VM, 286 × ~17 MB / ~40 MP JPEGs, fresh
index, CLIP deferred so not counted):

| workers | `scan_once` wall time |
|---------|-----------------------|
| 1 (serial) | 146 s |
| auto (7) | 102 s — 1.44×, 0 errors, identical output (286 photos / 572 thumbs) |

Modest in Docker because (a) 7 workers contend on the library read over
virtiofs, and (b) the now-serial tail — 286 × (`exiftool` round-trip + rating
reconcile + `synchronous=FULL` commit) — dominates. Native (no virtiofs) should
widen the gap. **Next optimisation** (separate change): batch stage-5 into one
`exiftool.read_batch` per wave, and commit every N files instead of per-file
(still resumable — re-scan redoes ≤ N idempotent files).

Still open from the earlier findings: CLIP model reloaded every indexer cycle
(`scan_clip_once` not handed a cached model); parallelising the CLIP-pass decode
(torch already multithreads inference, so lower ROI — left for later).

---

## ✅ 2026-09-09 (later) — Docker `compose up --build` integration test

Docker Desktop (Apple Silicon, aarch64, 8 CPU / 8 GB) got installed mid-session.
Ran the real thing against the scratch 6-file JPEG library + a fresh
`APP_DATA`.

**Dockerfile fixes made this session** (both now committed as part of testing):
1. **Wheel-build ordering** — `RUN uv pip install .` ran before `COPY src/`, so
   hatchling had no package to build. Now `src/`, `migrations/`, `alembic.ini`
   are copied before a single combined install step. Also added
   `--torch-backend=cpu` (keeps the image off the ~2 GB CUDA wheel).
2. **`LICENSE` not copied** — `pyproject.toml` has `license = { file = "LICENSE" }`
   and hatchling reads it at wheel-build time → `OSError: License file does not
   exist: LICENSE`. Added `LICENSE` to the `COPY` line.

After those two, everything passed:

- **Image builds clean** — 1.61 GB, all 79 deps incl. `torch==2.14.0+cpu`,
  `nicegui==3.16.0`, `open-clip-torch==3.3.0`, `rawpy`, `pillow-heif`, `watchdog`.
  (Versions drifted well past the `pyproject` floors; the NiceGUI 3.x drift that
  was flagged as a risk did **not** bite — 0 errors anywhere.)
- **App boots**: bootstrap → `init_db` → `SyncManager` acquires the write lock
  (writable mode, lock file with live heartbeat, `pid 1`, container hostname) →
  `NiceGUI ready on :8080` → in-app indexer thread runs.
- **All 5 pages return HTTP 200** with valid NiceGUI SSR HTML: `/`, `/search`,
  `/review`, `/settings`, `/photo/{hash}` (5 photo links on `/`).
- **Index**: 6 JPEGs → 5 photos (byte-dup deduped), 10 thumbnails, `phash`.
- **EXIF reconcile** in-container imported `b.jpg`'s rating + keywords (written
  by the earlier native test) with `rate` / `tag_add` change rows.
- **CLIP**: downloaded `ViT-B-32 / laion2b_s34b_b79k` to the mounted cache
  (`/data/local/models`, via `OPEN_CLIP_CACHE_DIR` / `HF_HOME`), embedded all
  photos, wrote 40 zero-shot predictions (8/photo), 0 errors.
- **`sync/` published**: `sortandpost.db` (gen 2), `embeddings/img_*.npy` +
  `text_*_<vocabhash>.npy` + `rowmap.json`, `thumbnails/`, `.sortandpost.lock`;
  `local/publish_state.json` written; 60 s publish interval honored.
- **Semantic search** (real model, in-container): text→image cosine ranking with
  sane scores (~0.34 for on-topic, ~0.16 for absent concepts); `similar_to`
  ranks the other photos and excludes the query itself.
- **`/review` approve** (`app.approve`): `photo_tags(source='clip')` +
  **union** of manual + approved keywords embedded into the file (verified with
  host `exiftool`: `Subject: beach, landscape, sunset`) + `clip_approve` change
  row + `prediction.state → approved`.
- **`watchdog`**: dropping `/library/watch_test.jpg` triggered a debounced
  rescan within ~seconds → indexed + embedded (7 seen, 1 new).
- **`docker compose run --rm indexer --reembed`**: rebuilt 6 embeddings + 47
  predictions, 0 errors, kept the earlier approval (deletes pending only).

**Finding (non-blocking) — CLIP model reloaded every indexer cycle.**
`indexer/service.py::_run_cycle` calls `scan_clip_once(settings)` with no cached
`model=`, so `scan_clip_once` builds a fresh `ClipModel` and calls `.load()`
**every cycle** (~1 s weights-from-disk + an HTTP `HEAD` to huggingface.co), even
on idle cycles with nothing to embed — observed 7 loads / 7 HF requests in
~3.5 min. The `model=` param on `scan_clip_once` exists for exactly this. Impact:
needless CPU/network churn, and the indexer effectively **requires network to HF
every cycle** even with weights cached locally (works against the "locally-run,
no cloud service" goal; would fail air-gapped). Fix: build the `ClipModel` once
in `run_indexer`, thread it through `_run_cycle` → `scan_clip_once(..., model=…)`;
optionally set `HF_HUB_OFFLINE=1` once weights are present. The web-app path
already caches on `State.clip_model` and is fine.

**Not exercised this pass** (no assets / needs a second machine / needs a real
browser): RAW read-only + HEIC decode (library was JPEG-only), two-machine sync
+ read-only banner, real browser interaction (button clicks, keyboard nav,
infinite scroll), snapshot/restore recovery in-container.

The app is currently **running** (`docker compose up -d app`, port 8080).
`docker compose down` to stop it. `.env` points at the scratch library.

---

## ✅ 2026-09-09 — native (no-Docker) integration test

Ran the non-heavy-dep paths end to end against a real ~6-file JPEG library and a
scratch `APP_DATA`, using the real `exiftool` 13.55 on PATH. Quality gate still
clean: **151 tests pass**, `ruff check`, `ruff format --check`, `mypy` all green,
`alembic upgrade head` + `--autogenerate` diff still empty.

Verified live (not just unit tests):

- **Step 1** — `Settings.resolve()` bootstraps `local/` + `sync/`
  (`device.json`, `config.yaml`, `tags.yaml`); `AppConfig` round-trips.
- **Step 2** — metadata engine: `write_rating(4)` → `XMP:Rating` + `IFD0:Rating`
  + `IFD0:RatingPercent 75` + `XMP-microsoft:RatingPercent 75`;
  `write_keywords` → `XMP:Subject` + `IPTC:Keywords`. **`pixel_hash` stable
  across the EXIF write** (hard constraint #3); mtime bumps as intended.
- **Step 3** — `indexer --once`: 6 files → 5 `photos` / 6 `photo_paths` (a
  byte-identical copy at a second path deduped to one `pixel_hash`, both
  `present`), 10 thumbnails written content-addressed under
  `sync/thumbnails/<hh>/`, `phash` populated, `scan_state.stages_done = 63`
  (BROWSABLE complete, CLIP bit clear). Second run: 5 unchanged via fast-path.
- **Step 4** — `SyncManager.start()` → writable + `.sortandpost.lock` (device,
  heartbeat, pid, `db_generation`); `publish()` → atomic `sync/sortandpost.db`,
  `db_generation` bumped in the `meta` row **and** the lock; `stop()` releases
  the lock. `python -m sortandpost.db snapshot` → `sync/snapshots/*.db.zst`.
- **Step 6** — re-index after the exiftool write imported `b.jpg`'s rating as a
  `ratings` row (`source='file'`) + a `rate` change row, and the two keywords as
  `manual` tags + `tag_add` change rows (file mtime newer ⇒ file wins, additive).

Still **unverified** (need Docker or the heavy deps): CLIP embed / semantic
search / zero-shot tagging (`torch`, `open-clip-torch`), all NiceGUI pages,
RAW decode (`rawpy`), HEIC decode (`pillow-heif`), `watchdog` FS events, and the
image build itself.

**Dockerfile bug spotted by inspection (fix before `docker compose up --build`):**
the first `RUN uv pip install --system --no-cache .` runs *before* `COPY src/`,
so hatchling has no `src/sortandpost` to build the wheel from and the layer
fails. Install deps only first (e.g. `uv pip install --system --no-deps`-style
or a deps-only manifest / `--no-install-project`), then `COPY src/`, then
`uv pip install --system --no-cache -e . --no-deps`.

---

## Quality gate (run before every commit)

```bash
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/mypy src
.venv/bin/pytest

# alembic must stay clean (throwaway DB, then delete the generated file):
SORTANDPOST_DB_URL="sqlite:////tmp/sp_alembic_check.db" .venv/bin/alembic upgrade head
SORTANDPOST_DB_URL="sqlite:////tmp/sp_alembic_check.db" .venv/bin/alembic revision --autogenerate -m "should be empty"
#   -> confirm `def upgrade(): pass`, then:
rm migrations/versions/*should_be_empty.py /tmp/sp_alembic_check.db
```

**Schema policy**: no incremental Alembic migrations yet. New columns / tables are absorbed by
the `0001_baseline` `create_all`; after any model change, re-check the autogenerate diff is
empty.

## Handy commands

```bash
python -m sortandpost.indexer                   # continuous (write lock, timer + FS events)
python -m sortandpost.indexer --once            # one scan pass + the deferred CLIP pass
python -m sortandpost.indexer --reembed         # rebuild the matrix + re-score (keeps approve/reject)
python -m sortandpost.db snapshot
python -m sortandpost.db restore <path-to-.db-or-.db.zst>
python -m sortandpost.db merge <path-to-conflict-copy.db>
```

_(The original 2026-09-09 scaffold notes — build-order table, step-5 plan, "open threads" —
were removed 2026-10-05; everything in them is built. See git history before that date.)_
