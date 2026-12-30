# DL-MP4

A small Windows desktop app that downloads MP4 video or extracts MP3 audio. Paste a page URL, pick a folder, and choose a format. DL-MP4 runs [yt-dlp](https://github.com/yt-dlp/yt-dlp) with [aria2c](https://aria2.github.io/) in the background and shows progress and errors in the activity log.

<p align="center">
  <img src="docs/media/app-window.png" alt="DL-MP4 ready to download sample.mp4 with the MP4 button beside Download" width="640">
</p>

## Requirements

- Windows
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [aria2c](https://aria2.github.io/) on `PATH`
- `ffmpeg` and `ffprobe` on `PATH` for MP3 extraction and for MP4 downloads that require merging or remuxing
- [Rust](https://www.rust-lang.org/tools/install) (edition 2024) only if you build from source

### Install yt-dlp and aria2 with WinGet

Run these commands in PowerShell before opening DL-MP4.

```powershell
winget install --id yt-dlp.yt-dlp --exact
winget install --id aria2.aria2 --exact
```

WinGet automatically installs `yt-dlp.FFmpeg` with yt-dlp, which provides both `ffmpeg` and `ffprobe`. The aria2 package provides the `aria2c` command.

Open a new PowerShell window and check that all four commands are on `PATH`.

```powershell
Get-Command yt-dlp, aria2c, ffmpeg, ffprobe
```

If DL-MP4 was open during installation, restart it so it picks up the updated `PATH`.

## Features

- Dark window with a single folder field, a URL field, and a live activity log
- One-click switch between MP4 video and MP3 audio that remembers your choice between sessions
- Folder picker, plus a typed path if you already know where the file should go
- Remembers the last usable folder in `%APPDATA%\dl-mp4\folder.txt` and falls back to Downloads when that path is missing
- Accepts one URL, or a `.txt` file with one URL per line
- Strips matching wrapping quotes from pasted paths and URLs
- Streams yt-dlp output into the log without opening a console window
- Embeds the app icon on Windows

## Screenshots

On first launch, DL-MP4 opens with your Downloads folder and MP4 selected. The examples below use a local test server and a demo folder. Use your own URLs and folder paths when following along.

<p align="center">
  <img src="docs/media/screenshots/empty-state.png" alt="Empty DL-MP4 window pointing at V:\Demo\Downloads" width="640">
</p>

The activity log shows a completed MP4 download.

<p align="center">
  <img src="docs/media/screenshots/single-download.png" alt="Activity log after yt-dlp saved the video into V:\Demo\Downloads and exited 0" width="640">
</p>

With MP3 selected, the log shows yt-dlp extracting audio from the first of two videos in the queue.

<p align="center">
  <img src="docs/media/screenshots/batch-from-txt.png" alt="MP3 selected with queue.txt in the URL field and the first MP3 destination in the activity log" width="640">
</p>

## Usage

1. Open the app.
2. Leave the folder as Downloads, type a path, or click **Browse**.
3. Paste a page URL, or the path of a `.txt` file that lists URLs.
4. Check the button next to **Download**. It shows the selected format. Click **MP4** to switch to MP3 audio, or **MP3** to switch back to MP4 video.
5. Click **Download** and watch the activity log. For a batch, the selected format applies to every URL in the file.

### Single URL (MP4)

<p align="center">
  <img src="docs/media/gifs/single-url.gif" alt="Entering the sample video URL and downloading it as an MP4 into V:\Demo\Downloads" width="640">
</p>

Values used in the clip:

| Field | Value |
| --- | --- |
| Folder | `V:\Demo\Downloads` |
| URL | `http://localhost:8080/sample.mp4` |

yt-dlp writes the MP4 into Downloads, and the log ends with `yt-dlp exited with exit code: 0`.

### Browse for a folder

<p align="center">
  <img src="docs/media/gifs/browse-folder.gif" alt="Using Browse to change the output folder from Downloads to V:\Demo\Music" width="640">
</p>

Click **Browse**, choose a folder in **Select a folder**, then confirm your choice. A usable choice is saved and restored the next time the app starts. If the saved folder is gone, DL-MP4 switches back to Downloads and says so in the log.

### Batch from a text file (MP3)

<p align="center">
  <img src="docs/media/gifs/batch-txt.gif" alt="Entering queue.txt, switching from MP4 to MP3, and extracting audio from both videos" width="640">
</p>

Put the path of a `.txt` file in the URL field. For audio only, switch to **MP3** before clicking **Download**. Blank lines are skipped. Each remaining line is one URL, and matching quotes around a line are removed.

`V:\Demo\Downloads\queue.txt`:

```text
http://localhost:8080/first.mp4
http://localhost:8080/second.mp4
```

The log shows two URLs read from the file. Look for an `[ExtractAudio]` line with the destination of each MP3.

### What the download command does

DL-MP4 starts `yt-dlp` with no console window and feeds the URL list on stdin:

```text
yt-dlp --newline --downloader aria2c --extractor-args generic:impersonate -P "V:\Demo\Downloads" -t mp4 -a -
```

The example uses `-t mp4` for video. When the button shows **MP3**, DL-MP4 passes `-t mp3` to extract audio instead. `-P` sets the output folder. If `yt-dlp` is missing from `PATH`, the log shows `Failed to start yt-dlp`.

## Build and run

```powershell
cargo run --release
```

The release binary is `target\release\dl-mp4.exe`. The window title is **DL-MP4**, and the default size is 640×520.

## Saved settings

### Format

DL-MP4 starts in **MP4** mode on first use. Each time you switch formats, it saves `mp4` or `mp3` to `%APPDATA%\dl-mp4\format.txt`. If the file is missing, unreadable, or contains an unrecognized value, the app defaults to **MP4**.

### Folder

The last good folder is stored as plain text:

```text
%APPDATA%\dl-mp4\folder.txt
```

Example contents:

```text
V:\Demo\Downloads
```

The file is rewritten when a download starts and when you pick a folder. A path that is not an existing directory is rejected, and the app returns to Downloads.

## Project layout

```text
dl-mp4/
├── assets/
│   └── app_icon.ico
├── build.rs
├── Cargo.toml
├── docs/
│   └── media/
└── src/
    ├── lib.rs      # saved settings, URL lists, yt-dlp process
    └── main.rs     # iced window
```
