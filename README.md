# Video Grabber release artifacts

- `video-grabber-youtube.zip`: extension with YouTube stream detection and the optional yt-dlp native host integration.
- `video-grabber-no-youtube.zip`: extension without YouTube extraction, YouTube cookies access, or native-host integration.
- `video-grabber-youtube.crx` and `video-grabber-no-youtube.crx`: Chrome-signed install packages for the matching ZIPs.
- `host/`: platform-specific native-host installer archives used by the YouTube-enabled extension. The Windows archive includes a WinGet-based script for Python, yt-dlp, ffmpeg, and Deno.

The CRX packages use separate private signing keys in the local, Git-ignored `release/keys/` directory. Keep both PEM files backed up securely; each matching key is required to produce future updates with the same extension ID. The private keys are not committed.

Rebuild both extension ZIPs from the repository root with:

```sh
python3 scripts/build-extensions.py
```
