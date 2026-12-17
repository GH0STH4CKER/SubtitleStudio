# 🎬 SubtitleStudio

**Free captions for your videos, with no time limit and no subscription.** SubtitleStudio is a Windows desktop app that generates, edits, translates, styles and burns subtitles into your videos. It supports **English and Sinhala**, works **offline** with local AI models, and can also use your own **free Gemini key** for fast cloud transcription.

<p align="center">
  <a href="https://github.com/GH0STH4CKER/SubtitleStudio/releases">
    <img src="https://img.shields.io/badge/Download-Windows%20Installer-635BFF?style=for-the-badge&logo=windows&logoColor=white" alt="Download SubtitleStudio for Windows">
  </a>
  <a href="https://github.com/GH0STH4CKER/SubtitleStudio/releases">
    <img src="https://img.shields.io/badge/View-All%20Releases-222222?style=for-the-badge&logo=github" alt="View all releases">
  </a>
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9pns2x0qz6hw?referrer=appbadge&mode=full" target="_blank" rel="noopener noreferrer">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get SubtitleStudio from the Microsoft Store"/>
  </a>
</p>

<p align="center">
  <strong>Windows 10 / 11 · 64-bit · Version 3.4</strong>
</p>

<!-- ============================================================
     SCREENSHOT PLACEHOLDER
     Replace the link below with a screenshot of the new interface.
     Tip: on GitHub, drag the image into the editor (Edit this file) and it will give you a link.
     ============================================================ -->
<!-- old ss<img width="1919" height="1107" alt="SubtitleStudio_SS" src="https://github.com/user-attachments/assets/7b78be38-abbf-4a91-bd8e-734f591d9b85" />-->
<img width="1920" height="1024" alt="Screenshot of UI" src="https://github.com/user-attachments/assets/a088935d-cb88-43ea-9c58-0ce64d438f2a" />


---

## 📺 Video tutorial

<video src="https://github.com/GH0STH4CKER/SubtitleStudio/raw/refs/heads/main/bandicam%202026-12-06%2019-28-56-175%20(1).mp4" controls width="730"></video>



https://github.com/user-attachments/assets/44857792-2d15-48c4-a5cf-de6936b812ad


- [Watch on Dailymotion](https://dai.ly/xc33njm)

---

---

## ✨ Features

**Generate**
- 🎥 Import MP4, MKV, MOV, AVI and M4V videos (or drag and drop them into the window).
- 🧠 **Three ways to transcribe:**
  - **Gemini (cloud):** fast, uses your own free Gemini key. Auto mode switches between free-tier models if one is busy.
  - **Whisper (offline):** `small`, `medium` or `large-v3`, running on your PC.
  - **SinhaSpeech (offline):** models fine-tuned for Sinhala.
- 🏎️ Fast mode and automatic NVIDIA GPU use when available.
- 🎵 Music / singing mode to capture vocals over music.
- 🎯 Sync words to audio, so the highlighted word follows the voice closely.
- 📥 Already have an `.srt`? Load it, check its timing against the video, and burn it in.

**Edit and translate**
- ✏️ Review and edit subtitle text and timings, add or delete lines, and use the video playhead to adjust timing.
- 🌍 **Translate subtitles** into Sinhala, English or Tamil (natural spoken or formal written Sinhala). Times never change.
- 📄 Save subtitles as `.srt` files.

**Style**
- 🎨 **8 caption styles in a live gallery:** Clean, Fade Focus, Neon, Boxed, Bold Pop, Karaoke, Aurora Glow and Minimal. Thumbnails use your own font, and one click applies a style.
- ✨ **Fade Focus** adds a smooth blur-and-fade animation as each caption comes in and out, in both the preview and the exported video.
- 🌟 Highlight the spoken word (or fill words karaoke-style) with your choice of colour.
- 🎚️ Fine-tune font, size, bold/italic, colours, outline, shadow, glow, background box, alignment and animation.
- ↔️ Drag the caption anywhere in the video preview.

**Export**
- 🎞️ Burn captions permanently into a new MP4. Your original video is never changed.
- 📐 What you see in the preview is what you get in the export, including text size and line wrapping.
- ⚙️ Automatic GPU encoding (NVIDIA, Intel or AMD) with CPU fallback.
- 💾 "Match original size" quality keeps the file about as big as the original with sharp text.

**Interface**
- 🧭 Simple sidebar: Generate, Subtitles, Translate, Style, Export.
- 🌗 Light and dark themes with smooth transitions.
- ⌨️ Shortcuts: `Ctrl+O` import video · `Ctrl+Shift+O` open SRT · `Ctrl+S` save SRT · `F11` fullscreen.

## 🔒 Privacy

| What you use | What leaves your PC |
|---|---|
| Whisper / SinhaSpeech (offline models) | **Nothing.** Video and audio are processed locally. |
| Gemini transcription | The **audio** is sent to Google using **your own API key and free quota**. |
| Subtitle translation | Only the subtitle **text** is sent to Gemini or Gemma, never the video. |

Your Gemini key is stored only on your PC.

## ⬇️ Download and install

### Windows installer (recommended)

1. Click **Download Windows Installer** above, or [download SubtitleStudio-Setup.exe directly](https://github.com/GH0STH4CKER/SubtitleStudio/releases).
2. Run `SubtitleStudio-Setup.exe` and follow the setup instructions.
3. Launch SubtitleStudio from the Start menu or desktop shortcut.

**Prefer the Microsoft Store?** Get it there with automatic updates:

<a href="https://apps.microsoft.com/detail/9pns2x0qz6hw?referrer=appbadge&mode=full" target="_blank" rel="noopener noreferrer">
  <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get SubtitleStudio from the Microsoft Store"/>
</a>

You can also visit the [Releases page](https://github.com/GH0STH4CKER/SubtitleStudio/releases) to see all versions.

**Note:** The installer includes the application. Offline speech models are downloaded the first time you use them, so you need an internet connection for that first download. FFmpeg is required for video processing, and the app can offer to download it if it is not found.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #2: INSTALLATION
     Replace YOUR_INSTALL_VIDEO_ID (same method as the main video above).
     ============================================================ -->

[![Watch: how to install](https://img.youtube.com/vi/YOUR_INSTALL_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_INSTALL_VIDEO_ID)

> 🎥 **How to install SubtitleStudio.** *(Video coming soon.)*

### Run from source (optional)

1. Clone the repository:

   ```powershell
   git clone https://github.com/GH0STH4CKER/SubtitleStudio.git
   cd SubtitleStudio
   ```

2. Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\activate
   python -m pip install --upgrade pip
   ```

3. Install the dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

4. Run the application:

   ```powershell
   python SubtitleStudioV3_4.py
   ```

To build your own installer-ready exe, use PyInstaller with the included icon:

```powershell
pyinstaller --onefile --windowed --icon SubtitleStudio.ico SubtitleStudioV3_4.py
```

## 🎞️ How to use

### 1. Import a video

- Click **Choose video** / **Import video**, or drag and drop a video into the window.

### 2. Generate captions

Open **Generate**.

- Pick the **Language**: Auto, English or Sinhala.
- Pick an **Engine**. The **Quick pick** buttons choose a good one for you:
  - **Short video:** Gemini Auto
  - **Many clips:** Gemini Flash-Lite
  - **Long Sinhala:** SinhaSpeech (offline)
  - **Long English:** Whisper large-v3 (offline)
- For Gemini, paste your free key (see [Getting a free Gemini key](#-getting-a-free-gemini-key)).
- Open **More options** for words per subtitle, characters per line, music mode and fast mode.
- Click **Generate captions**.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #3: GENERATING CAPTIONS
     ============================================================ -->

[![Watch: generate captions](https://img.youtube.com/vi/YOUR_GENERATE_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_GENERATE_VIDEO_ID)

> 🎥 **Generating captions.** *(Video coming soon.)*

### 3. Review and edit

Open **Subtitles** to fix any text or timing. Double-click a line to edit it, and use the playhead to set start and end times. Save a separate `.srt` any time with `Ctrl+S`.

### 4. Translate (optional)

Open **Translate**, load an `.srt` (or use the one you just generated), choose the language, and click Translate. Correct any line by double-clicking it, then save the `.srt` or use it in your video.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #4: TRANSLATING SUBTITLES
     ============================================================ -->

[![Watch: translate subtitles](https://img.youtube.com/vi/YOUR_TRANSLATE_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_TRANSLATE_VIDEO_ID)

> 🎥 **Translating subtitles.** *(Video coming soon.)*

### 5. Style your captions

Open **Style**.

- Choose your font and size at the top.
- Click a style card in the gallery. Hover **Fade Focus** to preview its animation.
- Choose how the spoken word is highlighted (spoken word or karaoke) and pick a colour.
- Open **Fine-tune** for outline, shadow, glow, background box, alignment, position and animation.
- You can also drag the caption directly in the video preview.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #5: STYLES AND ANIMATION
     ============================================================ -->

[![Watch: caption styles](https://img.youtube.com/vi/YOUR_STYLE_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_STYLE_VIDEO_ID)

> 🎥 **Caption styles and animation.** *(Video coming soon.)*

### 6. Export the video

- Open **Export** and choose the resolution and quality.
- Keep **Use the GPU when available** on for faster exports.
- Click **Export MP4** and choose where to save.

SubtitleStudio creates a new MP4 with captions burned in. Your original video is not overwritten.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #6: EXPORTING
     ============================================================ -->

[![Watch: export your video](https://img.youtube.com/vi/YOUR_EXPORT_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_EXPORT_VIDEO_ID)

> 🎥 **Exporting your video.** *(Video coming soon.)*

## 🔑 Getting a free Gemini key

Gemini is optional. You only need it for cloud transcription and for translation.

1. Open [Google AI Studio](https://aistudio.google.com/apikey) and sign in with a Google account.
2. Create an API key.
3. In SubtitleStudio, select a Gemini engine and paste the key into the key box (the **Get key** button opens the page for you).

Gemini works best for videos up to about 30 minutes. The free tier has request limits, so for longer videos or heavy use, choose **Auto (Fallback on Busy)** or switch to an offline model.

<!-- ============================================================
     TUTORIAL VIDEO PLACEHOLDER #7: GETTING A GEMINI KEY
     ============================================================ -->

[![Watch: get a free Gemini key](https://img.youtube.com/vi/YOUR_GEMINI_VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=YOUR_GEMINI_VIDEO_ID)

> 🎥 **Getting a free Gemini key.** *(Video coming soon.)*

## 🧠 Offline models and first-time download

Offline models are not bundled. The model you select is downloaded the first time you use it and reused afterwards.

### English: Whisper

| Model | Approx. download size | Notes |
|---|---:|---|
| `small` | 480 MB | A good starting point |
| `medium` | 1.5 GB | More accurate, but slower |
| `large-v3` | 3 GB | Most accurate, most resource-intensive |

### Sinhala: SinhaSpeech

| Model | Reported WER |
|---|---:|
| `whisper-small-sinhala-run12-best` | 15.5% |
| `whisper-small-sinhala-run11` | 16.4% |
| `whisper-small-sinhala-run10` | 17.2% |
| `whisper-small-sinhala-run13` | Untested |

Lower WER (word error rate) is better. The `run12-best` model is the recommended starting point. Selecting a Sinhala model automatically sets the spoken language to Sinhala. On first use it is downloaded and converted once for faster inference. When running from source, Sinhala models also need:

```powershell
pip install transformers torch
```

### Where are models saved?

```text
%LOCALAPPDATA%\SubtitleStudio\models
```

This normally resolves to `C:\Users\YOUR_USERNAME\AppData\Local\SubtitleStudio\models`.

## 🛠️ FFmpeg

SubtitleStudio needs FFmpeg and FFprobe for video processing. If the app cannot find them, it can offer to download them. To install manually:

1. Visit [FFmpeg Builds](https://www.gyan.dev/ffmpeg/builds/).
2. Download [ffmpeg-git-essentials.7z](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-essentials.7z).
3. Extract it with 7-Zip and open the extracted `bin` folder.
4. Copy `ffmpeg.exe` and `ffprobe.exe` into a folder named `ffmpeg` in the project directory.

The FFmpeg build must include subtitle-rendering support (libass).

## 🛠️ Troubleshooting

| Problem | What to check |
|---|---|
| FFmpeg not found | Allow the app to download it, or check that `ffmpeg.exe` and `ffprobe.exe` are available. |
| First generation takes a long time | The offline model may still be downloading, converting or loading. Wait for it to finish. |
| Model download fails | Check your internet connection, VPN/proxy or antivirus settings. |
| Gemini says the key is invalid | Paste the key again (no spaces) or create a new one at [Google AI Studio](https://aistudio.google.com/apikey). |
| Gemini is busy or says "429" / "503" | Choose **Auto (Fallback on Busy)**, wait a few minutes, or use an offline model. |
| Sinhala model asks for extra packages | When running from source, install `transformers` and `torch`. |
| Sinhala transcription is inaccurate | Try the SinhaSpeech `run12-best` model and make sure Sinhala is selected. |
| Video export fails | Check that FFmpeg is installed and supports the `ass` video filter (libass). |
| Sinhala characters do not display correctly | Choose a font that supports Sinhala, such as Nirmala UI. |
| Exported text looks slightly different from the preview | Tell us the font you used by opening an issue, so we can fine-tune it. |

## 🧰 Built with

- [Python](https://www.python.org/)
- [PySide6](https://doc.qt.io/qtforpython-6/)
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- [SinhaSpeech](https://huggingface.co/SinhaSpeech)
- [Google Gemini](https://aistudio.google.com/)
- [FFmpeg](https://ffmpeg.org/)

## 📌 Notes

- SubtitleStudio transcribes English and Sinhala speech, and can translate subtitles into Sinhala, English or Tamil.
- AI-generated subtitles and translations may contain errors. Review them before exporting.
- Offline models need an internet connection only for the first download. Transcription then runs locally.
- Gemini features use your own free quota and are subject to Google's limits and terms.
- The original input video is never overwritten during export.

## 🆕 What's new in 3.4

- Brand-new interface with a sidebar, smooth page transitions and a redesigned start screen.
- Caption style gallery with 8 presets, including the animated **Fade Focus**.
- New glow, fade and blur-in/out options in Fine-tune.
- Exported text size and wrapping now match the preview.
- Shorter Generate tab with Quick pick buttons and collapsible extra options.
- New logo and icon.
- Bug fixes: FFmpeg now closes properly with the app, and the "Get key" links work correctly.

## 🔗 Links

- **[Download Windows Installer](https://github.com/GH0STH4CKER/SubtitleStudio/releases/latest/download/SubtitleStudio-Setup.exe)**
- **[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9pns2x0qz6hw)**
- [All releases](https://github.com/GH0STH4CKER/SubtitleStudio/releases)
- [Source code](https://github.com/GH0STH4CKER/SubtitleStudio)

Created by **Dimuth De Zoysa**.
