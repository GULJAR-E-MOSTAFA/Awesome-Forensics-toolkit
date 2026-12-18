# Audio Forensics

[← Back to Media & Metadata index](./README.md) · [← Image Forensics](./01-image-forensics.md)

## First pass

```bash
file audio.wav
exiftool audio.mp3
strings audio.wav | grep -iE "flag|ctf"
binwalk audio.wav
steghide extract -sf audio.wav        # works on WAV, sometimes MP3
```

## Spectrogram (the most common CTF audio trick)

**Sonic Visualiser (preferred):**
1. Open the file.
2. Layer → Add Spectrogram.
3. Right-click the spectrogram layer → try different colour scales (Green, Sunset) and window sizes (smaller window = sharper text).
4. Zoom into high frequencies (text/images are often hidden above 15–20 kHz).
5. Scroll through the full duration — flags are sometimes visible for only a few seconds.

**Audacity:**
- Track dropdown → Spectrogram
- Analyze → Plot Spectrum for a static frequency view
- Effect → Reverse to check for reversed speech
- Effect → Change Speed/Tempo to check for sped-up or slowed audio
- Check left/right channels separately: Split Stereo Track, mute one

**CLI spectrogram (quick, no GUI):**

```bash
sox audio.wav -n spectrogram -o spec.png
sox audio.wav -n spectrogram -x 3000 -y 1025 -z 100 -o spec_hires.png   # higher resolution
```

## Tones and codes

```bash
multimon-ng -t wav -a DTMF audio.wav       # phone keypad tones
multimon-ng -t wav -a MORSE_CW audio.wav   # Morse code (if supported build)
```

Morse by ear/eye: look at the waveform for short/long beeps, or use an online Morse decoder (dcode.fr) after noting the dot/dash pattern.

**SSTV (Slow-Scan TV, image encoded in audio):**

```bash
qsstv            # GUI: File > Open audio, decode live or from file
# or
rx-sstv -f audio.wav
```

## Other audio tricks

```bash
exiftool audio.mp3                 # ID3 tags can hide text
strings -n 6 audio.mp3 | less
ffmpeg -i audio.mp3 -vn pcm.wav    # normalize to WAV before further analysis
```

Try password-protected steghide with passwords gathered from earlier clues:

```bash
steghide extract -sf audio.wav -p "guessed_password" .
```

**Song/voice identification:** Shazam or AudD if the audio sounds like a real track (sometimes the flag is the song title/artist).

**Next:** [Video Forensics →](./03-video-forensics.md)
