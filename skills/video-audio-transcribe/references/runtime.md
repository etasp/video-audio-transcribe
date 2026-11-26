# Runtime requirements

## Required software

- Python 3.10 or later
- `yt-dlp` for online media downloads
- `faster-whisper` for speech recognition
- `ffmpeg` for MP3 extraction and as the fallback decoder when PyAV rejects `metadata_errors`

Look for `yt-dlp` in the current environment and in relevant existing project runtimes before asking to install it. A Hypit project may have a managed copy under `work/hypit-state/programs/yt-dlp/`. Verify the executable with `--version` and pass its path via the process-level `YTDLP_CMD` setting. This also works when the tool is absent from the global PATH.

Create a virtual environment and install Python dependencies from the skill directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Install `ffmpeg` with the operating system package manager. Examples:

```bash
brew install ffmpeg
sudo apt install ffmpeg
```

Do not run either command without user approval.

## Browser playback for transcription

For Douyin transcription, open the share URL in the normal browser first and confirm it resolves to the requested video. Use this workflow for other sites when `yt-dlp` is unavailable or reports only a session requirement. If the site provides a close button on a login or HD upsell prompt, use it and check whether the guest player actually plays. A loaded title or video element alone does not establish playback access. Hand off if the browser requires sign-in, CAPTCHA, or personal verification, and stop on rate limits or explicit access denial.

If the site offers a download control, use it. When the user wants a transcript and the site permits recording, guest playback can supply the speech as heard in the normal player. Seek to the beginning, record the playing audio at normal speed with the browser's media-capture capability, and stop at the end of the requested video or if playback becomes restricted. Use a single recording of the target player. Keep it in the task's working directory. Do not fetch hidden media URLs, export browser credentials, or work around capture restrictions.

Before transcribing a recording, verify that it contains non-silent audio, covers the requested playback range, and tracks the player's duration. Use FFmpeg to decode when needed. If playback stops early, treat the recording as partial and report the covered range.

## Whisper model storage

The first transcription downloads the selected model. Later runs reuse the local Hugging Face cache. Model sizes and download times vary. Do not delete the cache unless the user asks.

The default endpoint is `https://huggingface.co`. To use a mirror explicitly:

```bash
python scripts/transcribe.py input.mp4 --hf-endpoint "https://example-mirror.invalid"
```

If the mirror fails and official fallback is permitted, add `--fallback-to-official`.

## Hardware defaults

The script defaults to CPU with `int8`, which works on common computers. CUDA users may choose a compatible device and compute type supported by their faster-whisper/CTranslate2 installation.
