# 🎬 yt-dlp GitHub Notes

## 1️⃣ Basic & Quality Downloads

```bash
# Basic download
yt-dlp URL

# Best quality video + audio
yt-dlp -f best URL

# Best separate video + audio, then merge
yt-dlp -f bestvideo+bestaudio URL
```

---

# 2️⃣ Format Selection & Listing

```bash
# List all available formats
yt-dlp -F "URL"

# Download specific video + audio formats
yt-dlp -f 140+400 "URL"
```

---

# 3️⃣ File Naming & Metadata

```bash
# Custom file name
yt-dlp -o "%(title)s.%(ext)s" URL

# Embed thumbnail
yt-dlp --embed-thumbnail -o "%(title)s.%(ext)s" "URL"

# Add metadata
yt-dlp --add-metadata URL

# Embed chapters
yt-dlp --embed-chapters URL

# Save video information JSON
yt-dlp --write-info-json URL
```

---

# 4️⃣ Audio Extraction & Conversion

```bash
# Extract audio only
yt-dlp --extract-audio "URL"

# Convert audio to MP3
yt-dlp -x --audio-format mp3 "URL"
```

---

# 5️⃣ Subtitles

```bash
# Download auto-generated subtitles
yt-dlp --write-auto-sub URL
```

---

# 6️⃣ Output Formats & Merging

```bash
# Merge output into MKV container
yt-dlp --merge-output-format mkv URL
```

---

# 7️⃣ Speed & Download Control

```bash
# Limit download speed to 1 MB/s
yt-dlp --limit-rate 1M URL

# Start live stream download from beginning
yt-dlp --live-from-start URL

# Wait 60 seconds between downloads
yt-dlp --sleep-interval 60 URL

# Use Axel external downloader (multi-threaded)
youtube-dl --external-downloader axel \
--external-downloader-args "-n 10 -a"
```

---

# 8️⃣ Downloading Clips

```bash
# Download specific section (5 min to 10 min)
yt-dlp --download-sections "*00:05:00-00:10:00*" URL
```

---

# 9️⃣ Examples

```bash
# List formats
yt-dlp --list-formats "https://example.com/video"

# Download specific HLS stream
yt-dlp -f hls-2367 "https://example.com/video"

# Download 1080p format
yt-dlp -f 1080p "https://example.com/video"
```

---

# 🔟 Useful Extras

```bash
# Download playlist
yt-dlp PLAYLIST_URL

# Download playlist but skip already downloaded videos
yt-dlp --download-archive archive.txt PLAYLIST_URL

# Download only first 5 videos from playlist
yt-dlp --playlist-end 5 PLAYLIST_URL

# Download thumbnail only
yt-dlp --write-thumbnail --skip-download URL

# Simulate download without downloading
yt-dlp --simulate URL

# Update yt-dlp
yt-dlp -U
```

---

# ⚡ Recommended Setup

Install latest yt-dlp:

```bash
pip install -U yt-dlp
```

Install FFmpeg (required for merging/audio conversion):

- Windows → Download FFmpeg and add to PATH
    
- Linux:
    

```bash
sudo apt install ffmpeg
```

- macOS:
    

```bash
brew install ffmpeg
```

---

# 📌 Tips

- Use `-F` before downloading to inspect available formats.
    
- `bestvideo+bestaudio` usually gives the highest quality.
    
- MP4 is most compatible; MKV supports more codecs/features.
    
- Some sites may require cookies/login export.
    
- FFmpeg is required for merging, clipping, and audio conversion.