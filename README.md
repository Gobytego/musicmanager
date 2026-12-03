# GoByteGo Music Manager

**GoByteGo Music Manager** (v0.62) is a Linux desktop application built with Python and PyQt6 for managing an offline music library and syncing it to a Digital Audio Player (DAP). It combines a music player, YT audio downloader, playlist builder, album art editor, ID3 tag editor, and `rsync`-based library sync tools in one interface.

---
## Screenshots
![Music Player](/musicplayer.png)

View screenshots of all tabs and Mini Player mode in **[screenshots.md](screenshots.md)**.

## Features

### 🎵 Music Player
* **Library & Playlist Browsing:** Play local audio files (`.mp3`, `.flac`, `.wav`, `.ogg`, `.m4a`) or load saved `.m3u`/`.m3u8` playlists from your local folder or mounted DAP.
* **Now Playing Display:** Shows embedded album art, song title, artist, album, and filename.
* **Queue Management:** Add tracks or full playlists to the Up Next queue, shuffle, remove individual tracks, or clear the queue.
* **Mini Player Mode:** Collapse the interface into a compact player with `Ctrl+M`.
* **Session Persistence:** Automatically saves your queue, active track, playback position, volume, and repeat state on exit, with an optional **Auto-Play on Startup** setting.
* **Keyboard Shortcuts:**
  * `Space` — Play / Pause
  * `←` / `→` — Previous / Next Track
  * `↑` / `↓` — Navigate Queue / Browser
  * `Enter` — Play Highlighted Track
  * `+` / `-` — Volume Up / Down
  * `M` — Mute / Unmute
  * `Ctrl+M` — Toggle Mini Player

### ⬇️ Downloader
* **Batch Downloading:** Paste multiple URLs (one per line) to download best-quality audio as MP3 using `yt-dlp`.
* **Firefox Cookies Support:** Optional toggle to pass Firefox cookies for age-restricted or private videos.
* **Auto-Detect Metadata & Art:** Pulls Artist, Album, and Year from YouTube metadata and fetches high-resolution cover art from Deezer, iTunes, or YouTube thumbnails.
* **Chapter & Tracklist Splitting:** Automatically splits videos with chapters, or prompts you to paste a timestamped tracklist to slice a single file into individual tracks via `ffmpeg`.
* **Auto-Tagging & Organization:** Embeds ID3v2.3 tags and 500×500 square JPEG cover art, then moves finished tracks into `~/Downloads/gobytego/Music/Artist/Album/`.

### 📋 Playlist Manager
* **Side-by-Side Builder:** Filter your library on the left, check tracks to add them to the drag-and-drop ordered queue on the right.
* **Import & Edit:** Load existing `.m3u`/`.m3u8` playlists, import your current Music Player queue directly into a playlist, shuffle, or delete playlists.
* **DAP-Friendly Export:** Save playlists to your local playlist folder or directly to your mounted DAP root with a configurable card music folder prefix (e.g., `Music/Artist/Album/Track.mp3`) and `\r\n` line endings.

### 🖼️ Album Art Manager
* **Library Audit:** Scans album folders and flags missing or partial cover art (`[No Art]`, `[Partial Art]`) with a **Show Missing Art Only** filter.
* **Online & Local Sources:** Search Deezer and iTunes for covers, load a local image file, or edit existing embedded artwork.
* **Built-In Cover Editor:** Center crop to square, rotate 90° clockwise, convert to grayscale, and resize to `500x500` (DAP Standard), `800x800`, `1000x1000`, or original size.
* **Batch Embed / Strip:** Embeds the processed JPEG cover into every MP3 in the selected album folder, or removes embedded art in one click.

### 🏷️ Tag Editor
* **Album-Wide & Per-Track Editing:** Edit Artist, Album, Year, and Genre for the whole folder alongside an editable table for each track's Track # and Song Title.
* **Quick Tools:** Auto-fill titles and track numbers from filenames, sequentially number tracks (`01`, `02`, ...), or apply Title Case to all song titles.
* **Optional File Renaming:** Optionally rename MP3 files to `## - Title.mp3` with automatic filename sanitization when saving tags.

### ⚙️ Settings & Library Management
* **Configured Paths:** Set paths for your Source Library, DAP Sync Destination, Backup Destination, and Local Playlist Destination (stored in `~/.config/gobytego/musicmanager.json`).
* **Clean Filenames:** Recursively strips invalid filesystem characters, junk text, and duplicate track number prefixes across your library.
* **Fix Track Numbers:** Scans MP3 filenames and updates ID3 `TRCK` tags to match.
* **One-Way Sync (`rsync`):** Sync your Source Library to your DAP or Backup Drive with a live progress window and an optional safe unmount prompt for removable drives.
* **Sync Playlists to DAP:** Copies all local `.m3u`/`.m3u8` playlists straight to the root of your mounted DAP.
* **Customizable Tabs:** Reorder tabs via drag-and-drop or hide tabs you don't use (Settings is always visible).

---

## Requirements

### System Dependencies
* `python3`
* `yt-dlp`
* `ffmpeg`
* `rsync`
* `zenity` or `yad` *(optional, for native launcher popups)*

### Python Packages
* `PyQt6` (including `PyQt6.QtMultimedia`)
* `mutagen`

---

## Installation & Usage

1. Download `musicmanager.sh` from this repository.
2. Make the launcher executable:
   ```bash
   chmod +x musicmanager.sh
3. Add musicmanager.sh to any launcher or run it from your terminal
4. First launch it will warn you if you do not have all dependencies installed and which ones you will need
   Usually just need to install yt-dlp and python3-pyqt6 (the install for this varies from distro to distro)
