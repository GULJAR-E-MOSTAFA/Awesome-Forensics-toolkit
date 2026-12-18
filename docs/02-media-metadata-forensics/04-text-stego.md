# Text Files / Plaintext Steganography

[← Back to Media & Metadata index](./README.md) · [← Video Forensics](./03-video-forensics.md)

```bash
cat -A file.txt                 # show whitespace, tabs ($), line endings
xxd file.txt | head             # check for BOM, zero-width chars, non-ASCII
hexdump -C file.txt | grep -i "e2 80"   # zero-width space/joiner Unicode ranges
```

## Whitespace steganography (SNOW)

```bash
stegsnow -C file.txt                 # decode (if encrypted: -p "password")
```

## Zero-width character stego

Paste the text into an online zero-width character decoder (search "zero width steganography decoder"), since these characters are invisible but present in the raw bytes.

## Acrostic / pattern

Read the first letter of each line or word; check for an obvious pattern (every 3rd word, last word of each sentence).

## Unicode homoglyphs

Letters that look identical but are different code points.

```bash
python3 -c "print([hex(ord(c)) for c in open('file.txt').read()])"   # inspect code points
```

## Base-N / binary / Morse embedded as text

Identify with `file`, then decode via CyberChef Magic or:

```bash
echo "01100110 01101100 01100001 01100111" | python3 -c "import sys; print(''.join(chr(int(b,2)) for b in sys.stdin.read().split()))"
```

**Next:** [Document & Generic Metadata →](./05-document-metadata.md)
