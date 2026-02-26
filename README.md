# AutoSubAI

Generate high-quality subtitles from YouTube videos using `yt-dlp` and OpenAI Whisper.

AutoSubAI downloads audio from any YouTube video and automatically generates subtitle files in `.vtt` format using Whisper models. It supports multiple model sizes and optional English translation.

---

## 🚀 Features

* Download audio directly from YouTube
* Generate subtitles using OpenAI Whisper
* Multiple model options (`tiny` → `large`)
* Optional translation to English
* Simple CLI interface
* Outputs standard `.vtt` subtitle files

---

## 📦 Installation

### 1. Requirements

* Python 3.7 or newer
* `ffmpeg` installed on your system

### 2. Install AutoSubAI

```bash
pip install git+https://github.com/Rishabhjain2003/AutoSubAI.git
```

### 3. Install FFmpeg

#### Ubuntu / Debian

```bash
sudo apt update
sudo apt install ffmpeg
```

#### macOS (Homebrew)

```bash
brew install ffmpeg
```

#### Windows (Chocolatey)

```bash
choco install ffmpeg
```

---

## ▶️ Usage

Generate subtitles from a YouTube video:

```bash
autosubai "https://www.youtube.com/watch?v=VIDEO_ID"
```

---

### Select a Whisper Model

Available models:

```
tiny
tiny.en
base
base.en
small
small.en
medium
medium.en
large
```

Example:

```bash
autosubai "https://www.youtube.com/watch?v=VIDEO_ID" --model medium
```

---

### Translate to English

```bash
autosubai "https://www.youtube.com/watch?v=VIDEO_ID" --task translate
```

---

### View All Options

```bash
autosubai --help
```

---

## 🧠 How It Works

1. Downloads video audio using `yt-dlp`
2. Processes the audio with Whisper
3. Generates a `.vtt` subtitle file
4. Saves the output locally

---
