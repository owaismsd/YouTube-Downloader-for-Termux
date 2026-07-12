# 🎬 YouTube Downloader (Termux)

A professional command-line YouTube downloader built with **Bash**, powered by **yt-dlp**, **Deno**, and **FFmpeg**.

This project provides a simple interactive terminal interface for downloading YouTube videos and playlists directly from Android using Termux.

The goal of this project is to create a lightweight but powerful Linux-style downloader experience instead of using complicated commands manually.

---

# ✨ Features

## 🎥 Single Video Download

- Download individual YouTube videos
- View available video/audio formats
- Select your preferred format ID
- Automatically merge video and audio streams
- Save downloads automatically

---

## 📚 Playlist Download

- Download complete YouTube playlists
- Choose desired video quality:

```
360p
480p
720p
1080p
Best Available
```

- Automatically organize playlist videos:

Example:

```
Downloads/
└── My Playlist/
    ├── 001 - Video Name.mp4
    ├── 002 - Video Name.mp4
    └── 003 - Video Name.mp4
```

---

## ⚡ Powered By Modern Tools

This project uses:

### yt-dlp

The main download engine.

Features:

- Fast downloads
- YouTube extraction
- Format selection
- Playlist support

---

### FFmpeg

Used for:

- Combining video and audio streams
- Media processing
- Final MP4 generation

---

### Deno

Used as the JavaScript runtime for yt-dlp:

```
yt-dlp --js-runtimes deno
```

This improves compatibility with modern YouTube extraction methods.

---

# 📱 Platform Support

Currently designed for:

✅ Android  
✅ Termux  
✅ Linux-style environments  

---

# 📦 Requirements

Before installing this project, install:

- Termux
- Python
- yt-dlp
- FFmpeg
- Deno

---

# 🔧 Installation

## 1. Install Termux packages

Update packages:

```bash
pkg update && pkg upgrade
```

Install required tools:

```bash
pkg install python ffmpeg deno
```

Install yt-dlp:

```bash
pip install yt-dlp
```

---

## 2. Enable Termux Storage

Run:

```bash
termux-setup-storage
```

Allow storage permission.

This creates:

```
~/storage/
```

where downloads will be saved.

---

## 3. Download the script

Clone the repository:

```bash
git clone https://github.com/owaismsd/YouTube-Downloader-for-Termux.git
```

Enter the folder:

```bash
cd YouTube-Downloader-for-Termux
```

---

## 4. Give execution permission

```bash
chmod +x yt
```

---

## 5. Install command globally (optional)

Move the script:

```bash
mv yt $PREFIX/bin/yt
```

Now you can run it anywhere:

```bash
yt
```

---

# 🚀 Usage

Start the downloader:

```bash
yt
```

You will see:

```
========================================
        YouTube Downloader
========================================


What do you want to download?

1. Single Video
2. Playlist
3. Exit
```

---

# 🎥 Download Single Video

Choose:

```
1
```

Enter YouTube URL:

Example:

```
https://youtube.com/watch?v=xxxx
```

The program will display available formats:

Example:

```
========== VIDEO ==========

ID       EXT      QUALITY      SIZE

18       MP4      360p        72MiB
298      MP4      1080p60     423MiB


========== AUDIO ==========

140      M4A      Medium      16MiB
251      WEBM     Best        17MiB
```

Enter the format ID:

Example:

```
298
```

The downloader will automatically merge:

```
Video + Audio
```

and create:

```
Video Name.mp4
```

---

# 📚 Download Playlist

Choose:

```
2
```

Enter playlist URL.

Select quality:

```
1. 360p
2. 480p
3. 720p
4. 1080p
5. Best Available
```

The downloader creates:

```
Downloads/
└── Playlist Name/
    ├── 001 - First Video.mp4
    ├── 002 - Second Video.mp4
    └── 003 - Third Video.mp4
```

---

# 📂 Download Location

All downloads are stored here:

```
~/storage/downloads/
```

Example:

```
Internal Storage/
└── Download/
```

---

# 🛠 How It Works

The script works in several stages:

## 1. Dependency Check

Before starting, it checks:

```
yt-dlp
ffmpeg
deno
```

If something is missing, it shows an installation message.

---

## 2. Format Extraction

The script runs:

```bash
yt-dlp -F URL
```

This retrieves all available formats.

Instead of showing the raw output, the script uses `awk` to filter useful information:

- Format ID
- Extension
- Quality
- File size

---

## 3. Download Process

For videos:

```
Selected Video Format
+
Best Audio Format
```

are downloaded.

FFmpeg then merges them into one file.

---

## 4. Playlist Organization

Playlist downloads use:

```
%(playlist)s/%(playlist_index)03d - %(title)s.%(ext)s
```

This automatically creates:

```
001
002
003
```

numbering.

---

# 🧩 Project Structure

```
YouTube-Downloader/
│
├── yt              # Main Bash script
│
├── README.md       # Documentation
│
└── LICENSE         # License file
```

---

# ⚠️ Troubleshooting

## yt-dlp not found

Install:

```bash
pip install yt-dlp
```

---

## FFmpeg missing

Install:

```bash
pkg install ffmpeg
```

---

## Deno missing

Install:

```bash
pkg install deno
```

---

## Storage permission problem

Run:

```bash
termux-setup-storage
```

---

## Download failed

Check:

- Internet connection
- Video availability
- YouTube restrictions
- yt-dlp version

Update yt-dlp:

```bash
pip install -U yt-dlp
```

---

# 🔄 Future Improvements

Possible future features:

- Interactive format selection using fzf
- Download history
- Subtitle support
- Thumbnail embedding
- Metadata embedding
- Cookie authentication
- Multiple download queue
- Configuration file
- Better progress interface

---

# 🤝 Contribution

Contributions are welcome.

Steps:

1. Fork this repository
2. Create a new branch
3. Make your changes
4. Submit a Pull Request

---

# 📜 License

This project is released under the MIT License.

You are free to:

- Use it
- Modify it
- Share it

---

# ⭐ Support

If you like this project:

- Give it a star ⭐
- Share it
- Improve it

---

Made with ❤️ using Bash, yt-dlp, FFmpeg, and Termux.
