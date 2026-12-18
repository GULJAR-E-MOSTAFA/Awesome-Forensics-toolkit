# Timeline Analysis

[← Back to Disk & Host Forensics index](./README.md) · [← File Carving](./04-file-carving.md)

### With Sleuth Kit (fast)

```bash
fls -r -m "/" -o 2048 disk.dd > body.txt
mactime -b body.txt -d -z UTC > timeline.csv
grep "2024-03-15" timeline.csv
```

### With Plaso (advanced — all artifacts together)

```bash
log2timeline.py --storage-file case.plaso disk.dd
psort.py -o l2tcsv -w timeline_full.csv case.plaso
psort.py -o dynamic -w t.csv case.plaso "date > '2024-03-15 00:00:00' AND date < '2024-03-16 00:00:00'"
pinfo.py case.plaso
```

Filter in CSV Timeline Explorer / grep / LibreOffice. Check what happened 5 minutes before and after a suspicious event.

**Next:** [Windows Artifacts →](./06-windows-artifacts.md)
