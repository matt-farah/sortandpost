<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-dark.svg">
    <img src="docs/brand/logo-light.svg" alt="" height="110">
  </picture>
</p>

# sortandpost.photos

**Take your photos from 'living on my hard drive' to organized and posted to social media all locally and open sourced.**

sortandpost.photos helps you sort through all the photos you have taken, edit them using your favorite editing app, and post them to social media. 

sortandpost.photos has a privacy by design focus that can be run completely locally and offline, and never sends your data to anyone else. You can choose to sync your photos between computers using OneDrive, Google Drive, or another file-syncing service. 

sortandpost.photos believes that you should be in charge of your files. sortandpost.photos will never lock you into using our product. Most data is stored in the EXIF data of the files and can be moved to another organization software. Also sortandpost.photos never change your file structure that you already have. 

<img src="docs/library.png" alt text="image of software running" style="width:50%; height:auto;">


## Features
- **Your file system** sortandpost.photos never moves your folders from your existing structure. Organize your files how you like and let sortandpost help you find the best ones
- **Works fully offline** sortandpost.photos works fully offline. You can rate and sort your photos and even create draft posts offline.
- **Keyboard shortcuts.** Arrow keys to move, `1`–`5` to rate, `0` to clear, `f` to flag. This can help you move through your library quickly
- **AI tagging you approve.** A local machine learning model called CLIP is used to suggest tags for your photos that you can approve. This feature can be disabled at any time.
- **Ratings and tags stay with your files** Ratings and tags are applied to the EXIF data on your photos so it can be imported into other software and you won't lose data
- **Multi-computer, no server.** Sync your library using your own method *i.e. Google Drive, OneDrive, Dropbox* and sortandpost.photos keeps your information in sync between your PC, Mac, and Linux computers
- **Stacks** RAW+JPEG pairs and similarly-named files stack together. The files share ratings and tags and are recognized by having similar pixels in the images.
- **Collections** Create collections to put together a project images for a book, a social media post, or just for fun
- **Post to social media** through a scheduling service (robopost, Postiz, Zernio, Upload-Post). These apps all have free tiers to try out and their free tiers may meet your needs. Try them all and see what fits best.
- **Safe deletes.** "Delete" moves files into a recoverable trash with one-click undo.
- **Rate Photos** A rating page that chooses random photos for you to look through and rate quickly using your keyboard or mouse
- **Achievements** An optional achievements feature to help motivate you to organize and sort your photos


## Install

### macOS app

1. Download the macOS version from [Releases](https://github.com/matt-farah/sortandpost/releases)

   <img src="docs/install/macosrelease.png" alt="Download dmg">

2. Drag the app into your Applications folder

   <img src="docs/install/macosinstall.png" alt="Drag to app folder">

3. Run the application. It will start a server in your system tray and then prompt you for onboarding in your browser.

   <img src="docs/install/macostrayicon.png" alt="System tray icon">

4. Organize your photos and get them posted!

   <img src="docs/install/macosrunning.png" alt="Image of software running" width="40%">

### Windows app
1. Download `sortandpost-<version>-setup.exe` from [Releases](https://github.com/matt-farah/sortandpost/releases)

    <img src="docs/install/windowsrelease.png" alt="Download exe">

2. Follow the prompts to install the EXE file
3. Run the application. It will start a server in your system tray and then prompt you for onboarding in your browser.

    <img src="docs/install/windowstrayicon.png" alt="System tray icon">

4. Organize your photos and get them posted!

   <img src="docs/install/windowsrunning.png" alt="Image of software running" width="40%">

### Linux app (AppImage)
1. Download the appimage from releases (x86_x64 or aarch64 - ARM)

    <img src="docs/install/linuxx86release.png" alt="Download appimage x86">    
    <img src="docs/install/linuxarmrelease.png" alt="Download appimage arm">  
2. Make the file executable and install
    ```bash
    chmod +x sortandpost-*.AppImage
    ./sortandpost-*.AppImage
    ```
3. The server will run in your system tray and be accessible as a website on your PC. Tray icons look different on various distros. This is a screenshot of what the site looks like running on a linux machine.

   <img src="docs/install/linuxrunning.png" alt="Image of software running" width="40%">
    

### Docker (experimental — server / NAS / headless)

**To be updated with new instructions and screenshots**

For an always-on box that indexes 24/7 while you browse from a laptop. CLIP runs
CPU-only in the container and bind-mount scans are slower on macOS/Windows — use
the native path for a desktop.

```bash
cp .env.example .env          # set PHOTO_LIBRARY, SYNC_DIR, DEVICE_NAME, PORT
docker compose up --build     # http://localhost:8080 (this computer only; BIND=0.0.0.0 opens it up)
docker compose run --rm indexer --once
```

`SYNC_DIR` is the shared library folder, the same one your desktop apps pick. The
container's own working files go in a Docker volume (or `LOCAL_DIR`), never in the
synced folder. Two common setups:

- **Synology NAS**: run it in Container Manager with `SYNC_DIR` set to the shared
  folder on the NAS. Your computers reach the same folder through Synology Drive.
- **An always-on Mac or PC**: run Docker Desktop with `SYNC_DIR` inside Google Drive or
  OneDrive. Set that folder to **Always keep on this device** (OneDrive) or **Mirror
  files** (Google Drive). Docker can't download online-only files, so the app shows a
  warning if it finds any (in the shared folder or among your photos).

The container runs as user `1000:1000`, not root. On a Linux host or a Synology, set
`PUID` / `PGID` in `.env` to the owner of your photo and shared folders (`id <user>`), or
rating writes and the shared folder will fail with "permission denied". Docker Desktop
on a Mac or PC works with the default. `docker ps` shows the container as `healthy` once
the web UI answers.

**Opening photos under Docker.** A container can't open Finder or File Explorer, so the
photo page's copy button copies the file's path instead. Give each library folder its
**network path** in **Settings → Library** (e.g. `\\nas\photo` or `smb://nas.local/photo`)
and it copies a path your other computers can open: `\\nas\photo\…` on Windows (paste in
Explorer's address bar), `smb://nas/photo/…` on a Mac (Finder → Go → Connect to Server).
[docs/docker.md](docs/docker.md) covers the always-on NAS setup and bind-mount speed.

**Editing from a desktop app while Docker runs.** Only one computer edits at a time, and
Docker usually holds editing. In the desktop app, click **Take over editing** in the top
bar. Docker hands over in about 30 seconds, unless someone using Docker clicks **Keep
editing**. When you quit the desktop app, Docker takes editing back. Docker's own page
has the same button.

## Updates

The desktop app will automatically check for updates and prompt you to install them. 

Docker will have to update the image, but will notify you when a new release is published.

## Contributing

Feel free tos submit bug reports, issues, feature requests, and pull requests. 

See [CONTRIBUTING.md](CONTRIBUTING.md) for the dev setup and checks, and [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## Repository layout

| Path | What's there |
|------|--------------|
| `src/sortandpost/` | The app (web UI, indexer, sync layer, CLIP, posting, desktop tray) |
| `tests/` | pytest suite |
| `migrations/` | Alembic migrations for the SQLite schema |
| `packaging/` | Docker entrypoint, macOS `.app` / DMG, Windows installer and Linux AppImage builds |
| `tools/` | Dev helpers (Tailwind CSS build, UI copy export) |
| `docs/` | Architecture spec, Docker / NAS setup, security review |
| `dev-notes/` | Planning notes, roadmaps, progress log and issue history from development |
| `CLAUDE.md` | Instructions for Claude Code (imports `docs/architecture.md`) |

## Building from source (any OS)

Runs directly on your machine: native filesystem speed, GPU CLIP (Apple MPS /
CUDA), and "Reveal in Finder / Explorer" works.

```bash
# 1. one external tool
brew install exiftool           # macOS   (Linux: apt install libimage-exiftool-perl; Windows: winget install exiftool)

# 2. install
uv sync                         # or: pipx install .

# 3. run it
uv run python -m sortandpost                # http://localhost:8080
```

The first launch opens a short **welcome wizard**: pick a shared folder (ideally inside
your cloud drive), your photo folders, and a few preferences. Nothing is scanned until you
finish. On another computer, pick the same shared folder — your library, ratings, tags and
settings carry over, and you only confirm that computer's photo folders. Machine-only files
(working database, logs, trash) stay in `~/Library/Application Support/sortandpost`
(`%LOCALAPPDATA%` on Windows, `~/.local/share` on Linux). The CLIP model (~600 MB) downloads
once on first scan — do that before going offline.

Setting `APP_DATA=<folder>` instead keeps the older single-folder layout
(`<folder>/local` + `<folder>/sync`; sync only `sync/`) and skips the folder step.

One-shot index (also runs continuously inside the app):

```bash
uv run python -m sortandpost.indexer --once
```

## License

[MIT](LICENSE)
