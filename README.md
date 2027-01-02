# Awesome Video & Subtitle Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of practical open-source utilities, FFmpeg recipes, browser tools, and AI video inpainting apps for subtitle editing, localization, and removing hardcoded captions.

## Contents

- [Check Soft vs. Hardcoded Subtitles](#check-soft-vs-hardcoded-subtitles)
- [Open-Source Subtitle Editors & CLI](#open-source-subtitle-editors--cli)
- [Browser-Side Free Utilities (Zero Upload)](#browser-side-free-utilities-zero-upload)
- [AI Hardcoded Subtitle & Text Removers](#ai-hardcoded-subtitle--text-removers)
- [Speech-to-Text & Auto Captioning](#speech-to-text--auto-captioning)
- [Essential FFmpeg Subtitle Recipes](#essential-ffmpeg-subtitle-recipes)

---

## Check Soft vs. Hardcoded Subtitles

- **[subclean-cli](https://github.com/lisiyuan2027/subclean-cli)** — Zero-dependency Node.js CLI to inspect MP4/MOV tracks for soft vs. hardcoded subtitles, shift timestamps, and convert SRT/VTT.
- **[Puriora Soft vs. Hardsub Inspector](https://puriora.com/tools/video-subtitle-checker)** — 100% local browser MP4/MOV track inspector that prints a lossless FFmpeg strip command when soft subtitles exist.
- **[MediaInfo](https://mediaarea.net/en/MediaInfo)** — Detailed technical metadata reader for video, audio, and text streams.

## Open-Source Subtitle Editors & CLI

- **[Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit)** — Feature-rich open-source editor for SRT, ASS, VTT, and timing sync.
- **[Aegisub](https://github.com/Aegisub/Aegisub)** — Industry-standard typesetter and ASS subtitle editor for anime and localization.
- **[FFsubsync](https://github.com/smacke/ffsubsync)** — Automatically synchronize subtitles with speech audio tracks.
- **[Autosubsync](https://github.com/oseiskar/autosubsync)** — Automated subtitle synchronization using trained speech detection.

## Browser-Side Free Utilities (Zero Upload)

- **[Puriora Free SRT / VTT Editor & Time Shifter](https://puriora.com/tools/srt-subtitle-editor)** — Edit cues, shift timing (+/- ms), strip HTML/ASS/SDH tags, and convert SRT ↔ WebVTT ↔ TXT locally in browser.
- **[Puriora TikTok / Reels / Shorts Safe Zone Checker](https://puriora.com/tools/subtitle-safe-zone-checker)** — Preview 9:16 vertical videos behind accurate platform UI overlays so captions never get covered.
- **[Puriora Video Frame Extractor](https://puriora.com/tools/video-frame-extractor)** — Extract native-resolution PNG/JPG stills and 6-frame storyboards locally in HTML5 Canvas.
- **[Puriora SRT / VTT to Clean Transcript (.TXT) Converter](https://puriora.com/tools/srt-to-txt-converter)** — Strip timestamps, cue indices, and tags into clean paragraphs or transcripts locally.
- **[Puriora Subtitle Reading Speed (CPS/WPM) & Overlap QA Checker](https://puriora.com/tools/subtitle-reading-speed-checker)** — Validate SRT/VTT files against Netflix & YouTube QA specs and auto-fix overlapping timestamps in 1 click.
- **[Puriora Video Aspect Ratio & Subtitle Crop-Loss Calculator](https://puriora.com/tools/video-aspect-ratio-calculator)** — Compute even-pixel 16:9 / 9:16 / 4:5 dimensions and measure frame area lost when cropping subtitles.
- **[Puriora Subtitle Style & FFmpeg force_style Previewer](https://puriora.com/tools/subtitle-style-previewer)** — Live 16:9 / 9:16 subtitle typography studio with Netflix/TikTok/YouTube/Anime presets, PNG mockup export, and exact FFmpeg `force_style` command generator.
- **[Puriora Dual-Language / Bilingual SRT & VTT Subtitle Merger](https://puriora.com/tools/bilingual-subtitle-merger)** — Align and merge two SRT/VTT subtitle tracks into synchronized dual-language subtitles with optional line color tinting.
- **[Puriora Universal Subtitle Format Converter (ASS/SBV/VTT/SRT/LRC)](https://puriora.com/tools/subtitle-format-converter)** — Auto-detect and convert anime `.ass`/`.ssa`, YouTube `.sbv`, `.vtt`, `.lrc`, and `.srt` subtitles cleanly in browser with override-tag stripping.

## AI Hardcoded Subtitle & Text Removers

- **[Puriora Video Subtitle Remover](https://puriora.com/video-subtitle-remover)** — Browser-based temporal AI video inpainting studio (Auto detection + Manual Box, MP4/MOV/MKV up to 1 hr / 4 GiB, preserves 16:9 & 9:16 framing and original audio, 40 free credits with watermark-free MP4 export).
- **[Video-Subtitle-Remover (VSR)](https://github.com/YaoFANGUK/video-subtitle-remover)** — Open-source local Python/PyTorch tool for removing hardcoded video subtitles on local GPUs.
- **[ProPainter](https://github.com/sczhou/ProPainter)** — Research-grade propagation and transformer-based video inpainting framework.

- **[VidTidy Subtitle Remover](https://vidtidy.cn/tools/subtitle-remover)** — Online AI cleanup for your own/authorized videos: remove burned-in subtitles/watermarks, replace subtitles in 12 languages, HD enhancement (14 tools, API + remote MCP). 50 free credits on signup; subtitle removal 60 credits/min (min 30), failed jobs refunded.

## Speech-to-Text & Auto Captioning

- **[OpenAI Whisper](https://github.com/openai/whisper)** — Robust multilingual speech recognition and SRT generation.
- **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** — CTranslate2-powered fast Whisper inference.
- **[WhisperX](https://github.com/m-bain/whisperX)** — Word-level timestamp alignment and speaker diarization.

## Essential FFmpeg Subtitle Recipes

```bash
# 1. Check if a file contains soft subtitle tracks
ffprobe -v error -select_streams s -show_entries stream=index,codec_name:stream_tags=language -of csv=p=0 input.mkv

# 2. Strip all soft subtitle tracks losslessly (zero re-encoding)
ffmpeg -i input.mp4 -c copy -sn output-clean.mp4

# 3. Extract the first soft subtitle track to SRT
ffmpeg -i input.mkv -map 0:s:0 subtitles.srt

# 4. Burn an SRT file into video pixels (hardsub)
ffmpeg -i input.mp4 -vf "subtitles=subtitles.srt" -c:a copy output-hardsub.mp4
```

## Contributing

Pull requests adding genuinely useful open-source or creator subtitle tools are welcome!
