# Quick Decision Tree for Media Challenges

[← Back to Media & Metadata index](./README.md) · [← Geolocation / GEOINT](./06-geolocation-osint.md)

1. **What file type?** `file` + `exiftool` first, always.
2. **Photo**: EXIF GPS → if none, read the scene → reverse image search → confirm on map. Also run `steghide` / `zsteg` / `binwalk` in parallel. → [Image Forensics](./01-image-forensics.md)
3. **Audio**: spectrogram first (Sonic Visualiser), then DTMF/Morse/SSTV, then `steghide` / `strings`. → [Audio Forensics](./02-audio-forensics.md)
4. **Video**: extract frames → treat as photos; extract audio track → treat as audio; check subtitle/extra streams. → [Video Forensics](./03-video-forensics.md)
5. **Text**: check whitespace/zero-width chars → check for encoding (base64/hex/binary) → check acrostic pattern. → [Text Stego](./04-text-stego.md)
6. **Any file with metadata**: `exiftool -a -u -g1` to see absolutely everything, including odd custom tags that sometimes hold the flag directly. → [Document Metadata](./05-document-metadata.md)
7. **Still stuck**: run `binwalk -e` on the raw file regardless of type — flags are often simply appended after the normal end-of-file marker.

---
[↑ Back to Media & Metadata index](./README.md) · [↑ Back to main README](../../README.md)
