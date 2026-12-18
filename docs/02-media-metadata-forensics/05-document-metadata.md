# Metadata (Documents, Generic Files)

[← Back to Media & Metadata index](./README.md) · [← Text Stego](./04-text-stego.md)

```bash
exiftool file.ext                        # works across most file types
exiftool -all file.ext                   # force-dump everything, even unusual tags
exiftool -Author -CreateDate -Software -Producer file.pdf
```

## PDF

```bash
pdfinfo doc.pdf
pdftotext doc.pdf - | grep -i flag
strings doc.pdf | grep -i flag
pdfimages -all doc.pdf img_       # extract embedded images
qpdf --qdf --object-streams=disable doc.pdf decoded.pdf   # decompress streams for grep
```

## Office (DOCX/XLSX/PPTX are ZIPs)

```bash
unzip file.docx -d out/
cat out/docProps/core.xml           # author, dates, revision
grep -ri flag out/word/document.xml out/word/comments.xml
olevba file.doc                     # legacy .doc macro extraction
```

## Any file, generic metadata sweep

```bash
file file.ext
stat file.ext
md5sum sha256sum file.ext           # compare against known hashes if given
```

**Next:** [Geolocation / GEOINT →](./06-geolocation-osint.md)
