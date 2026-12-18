# File Carving & Deleted File Recovery

[← Back to Disk & Host Forensics index](./README.md) · [← Disk Image Analysis](./03-disk-image-analysis.md)

```bash
foremost -t all -i disk.dd -o out_foremost/
scalpel -c /etc/scalpel/scalpel.conf -o out_scalpel/ disk.dd
photorec /d out_photorec/ disk.dd          # interactive
bulk_extractor -o out_be/ disk.dd          # email, URL, credit card, domain
binwalk -e --run-as=root file.bin          # embedded files
testdisk disk.dd                           # recover deleted partitions
```

## Carving tips

- Manual carving by header/footer: JPEG `FFD8FF` → `FFD9`, PNG `89504E47` → `IEND`, PDF `%PDF` → `%%EOF`, ZIP `504B0304`.
- Find offsets with `grep -obUaP "\xFF\xD8\xFF" disk.dd`, then cut with `dd if=disk.dd bs=1 skip=OFFSET count=SIZE of=out.jpg`.
- Use `hexedit` / `bless` to fix a broken header.

**Next:** [Timeline Analysis →](./05-timeline-analysis.md)
