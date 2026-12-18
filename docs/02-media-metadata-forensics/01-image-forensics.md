# Photo / Image Forensics

[← Back to Media & Metadata index](./README.md)

## First pass (always)

```bash
file img.jpg
exiftool img.jpg
exiftool -a -u -g1 img.jpg         # every tag, including unknown, grouped
identify -verbose img.jpg          # ImageMagick: dimensions, colorspace, properties
strings -n 6 img.jpg | grep -iE "flag|ctf|\{"
xxd img.jpg | head -5              # confirm magic bytes
binwalk img.jpg
```

## GPS and camera metadata

```bash
exiftool -gps:all img.jpg
exiftool -GPSLatitude -GPSLongitude -c "%.6f" img.jpg
exiftool -Make -Model -DateTimeOriginal -Software img.jpg
exiftool -ThumbnailImage -b img.jpg > thumb.jpg      # extract embedded thumbnail
```

> If GPS tags are stripped but a thumbnail survives, the thumbnail may still hold GPS data or show the uncropped original image — extract and check it separately.

## Broken or edited headers

```bash
# JPEG starts FF D8 FF, ends FF D9
# PNG starts 89 50 4E 47 0D 0A 1A 0A, ends with IEND chunk
xxd img.jpg | head
xxd img.png | head
pngcheck -v img.png           # validates PNG chunk structure, flags corruption
hexedit img.png               # fix a wrong height/width field (hex edit) to reveal hidden pixel rows — or: bless img.png (GUI)
```

## Visual / forensic inspection

```bash
gimp img.png &                                 # inspect Colors > Info > Histogram, each channel separately
convert img.png -channel R -separate r.png     # split into channels for manual review
```

**Error Level Analysis (ELA):** upload to FotoForensics or Forensically (29a.ch) to spot regions that were edited or pasted in.

**Compare two near-identical images:**

```bash
compare a.png b.png diff.png     # ImageMagick: visual diff
cmp -l a.png b.png | wc -l       # byte-level diff count
```

## Steganography (images)

```bash
steghide extract -sf img.jpg                        # try empty passphrase first
stegseek img.jpg /usr/share/wordlists/rockyou.txt    # fast steghide cracker
zsteg -a img.png                                     # all LSB methods, PNG/BMP
zsteg -E b1,r,lsb,xy img.png                         # extract one specific channel/order
foremost -i img.jpg -o out/                          # carve embedded files
binwalk -e img.jpg                                   # extract appended/embedded files
outguess -r img.jpg out.txt                          # JPEG stego
stegsolve                                            # GUI: step through bit planes, Data Extract
```

**StegSolve workflow:** open the file → cycle Red/Green/Blue plane 0–7 → try "Random colour map" → if a pattern appears, use File → Save, or Analyse → Data Extract with the right bit/plane/order.

**QR / barcode hidden in an image:**

```bash
zbarimg img.png
```

**Online all-in-one:** Aperi'Solve (runs binwalk, zsteg, exiftool, strings together), StegOnline.

**Next:** [Audio Forensics →](./02-audio-forensics.md)
