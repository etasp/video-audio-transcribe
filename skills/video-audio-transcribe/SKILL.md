---
name: video-audio-transcribe
description: Download supported online media or process local video and audio files, extract MP3 on request, and transcribe speech into timestamped TXT or SRT with faster-whisper. Supports yt-dlp downloads and audio capture from normal browser playback when permitted.
---

# Video Audio Transcribe

Use this skill as a media-processing building block. Keep downloading, audio extraction, transcription, and editorial cleanup as separate stages so failures remain recoverable.

## Select the shortest workflow

1. For speech transcription from a Douyin share or video URL, start with [ordinary browser playback](references/runtime.md#browser-playback-for-transcription) when browser access is available.
2. For an explicit media download, or another online URL, use `scripts/download_video.py` with an existing `yt-dlp`. For transcription, use browser playback if the downloader is unavailable or reports only a session requirement.
3. For a local video when the user requests MP3, run `scripts/extract_audio.py`.
4. For transcription, pass the local video or audio file directly to `scripts/transcribe.py`. Preserve the raw timestamped result as the evidence copy and apply requested uncertainty markers to the delivered TXT and SRT at the same timestamps.

Do not extract MP3 merely to feed Whisper; faster-whisper can read common video containers directly.

## Prepare the runtime

Before the first run, read [references/runtime.md](references/runtime.md). Do not silently install dependencies. Ask before installing packages or system software.

## Download online media

```bash
python scripts/download_video.py "<URL>" --output-dir "<DIR>"
```

Use `--cookies-from-browser chrome` only when the target site requires the user's authenticated session and the user has approved access. Never enable browser cookies for every site by default. A cookie or session file must never be committed, copied into the skill, or printed.

For a custom filename:

```bash
python scripts/download_video.py "<URL>" --output-dir "<DIR>" --filename "<NAME>"
```

Stop automated attempts on CAPTCHA, security verification, rate limits, or explicit access denial. If only the downloader needs a session, open the ordinary browser page to establish what guests can access. Hand off when normal browser access requires the user to sign in or verify. Read [references/privacy-and-rights.md](references/privacy-and-rights.md) before authenticated downloading or capturing browser audio.

## Extract MP3 when requested

```bash
python scripts/extract_audio.py "<VIDEO>" --output-dir "<DIR>" --bitrate 192k
```

This requires `ffmpeg`. Preserve the original video unless the user explicitly asks to remove it.

## Transcribe speech

```bash
python scripts/transcribe.py "<MEDIA>" --output-dir "<DIR>" --model small --language auto --format both
```

- Use `small` for routine work.
- Use `medium` or `large-v3` only when accuracy justifies extra download and compute time.
- Use `--language zh` or another language code when known.
- The default model source is the official Hugging Face endpoint. For a user-approved mirror, pass `--hf-endpoint`; use `--fallback-to-official` only when network policy permits official fallback.
- Run long transcriptions in a persistent/background session and report progress.

## Clean the transcript

Treat Whisper output as a draft. You may add punctuation, merge broken lines, and fix only obvious errors supported by context. Do not silently invent missing speech or guess uncertain names, figures, brands, tickers, medical terms, or legal terms. Flag uncertain passages and retain the timestamped source for review.

## Deliver results

Report:

- source file and generated files;
- detected language and media duration;
- model used;
- any download, audio, or recognition limitations;
- terms or figures that require manual verification.
