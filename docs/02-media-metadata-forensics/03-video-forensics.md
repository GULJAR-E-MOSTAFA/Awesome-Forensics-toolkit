# Video Forensics

[← Back to Media & Metadata index](./README.md) · [← Audio Forensics](./02-audio-forensics.md)

## First pass

```bash
file vid.mp4
exiftool vid.mp4
ffprobe -v quiet -print_format json -show_format -show_streams vid.mp4
strings vid.mp4 | grep -iE "flag|ctf"
binwalk vid.mp4
```

## Frame extraction

```bash
ffmpeg -i vid.mp4 -vf fps=1 frame_%04d.png          # 1 frame/sec
ffmpeg -i vid.mp4 -vf fps=10 frame_%04d.png         # denser sampling for a quick flash
ffmpeg -ss 00:00:05 -i vid.mp4 -frames:v 1 single.png   # one frame at a timestamp
```

Then run image analysis ([Image Forensics](./01-image-forensics.md)) on each frame, or batch:

```bash
for f in frame_*.png; do strings -n 6 "$f" | grep -iq flag && echo "$f"; done
```

## Audio and subtitle tracks

```bash
ffmpeg -i vid.mp4 -vn -acodec copy audio.aac      # extract audio track
ffmpeg -i vid.mp4 -map 0:s:0 subs.srt             # extract subtitle track (if present)
ffprobe -v error -show_entries stream=index,codec_type -of csv vid.mp4   # list all streams
ffmpeg -i vid.mp4 -map 0:2 -c copy extra_track.mkv   # extract a hidden extra audio/video stream
```

## Visual inspection

- Look for signs, screens, reflections (in glass/eyes), license plates, and background text across frames.
- Check for single-frame flashes (a flag shown for 1 frame): extract at high fps and scan quickly.
- Reverse-search key frames the same way as photos (see [Image Forensics](./01-image-forensics.md) if stego is suspected within a frame).

**Next:** [Text & Plaintext Steganography →](./04-text-stego.md)
