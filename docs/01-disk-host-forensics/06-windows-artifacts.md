# Windows Artifacts (most important)

[← Back to Disk & Host Forensics index](./README.md) · [← Timeline Analysis](./05-timeline-analysis.md)

Step-by-step commands (assuming mounted at `/mnt/disk`):

```bash
# Registry
rip.pl -r /mnt/disk/Windows/System32/config/SOFTWARE -p winver
rip.pl -r /mnt/disk/Users/USER/NTUSER.DAT -p userassist
rip.pl -r /mnt/disk/Users/USER/NTUSER.DAT -p recentdocs
rip.pl -r /mnt/disk/Windows/System32/config/SYSTEM -p usbstor
rip.pl -r /mnt/disk/Windows/System32/config/SAM -p samparse

# Event logs
evtx_dump.py Security.evtx | grep -A5 "4624"
chainsaw hunt /mnt/disk/Windows/System32/winevt/Logs/ -s sigma/ --mapping mappings/sigma-event-logs-all.yml
hayabusa csv-timeline -d /mnt/disk/Windows/System32/winevt/Logs/ -o hayabusa.csv

# Prefetch / MFT (Eric Zimmerman tools, via Wine/Windows)
PECmd.exe -d Prefetch\ --csv out\
MFTECmd.exe -f '$MFT' --csv out\

# Browser history
sqlite3 History "select datetime(last_visit_time/1000000-11644473600,'unixepoch'),url from urls order by last_visit_time desc limit 50;"

# Windows password hashes (CTF)
samdump2 SYSTEM SAM
hashcat -m 1000 hashes.txt rockyou.txt
```

## Artifact location reference

| Artifact | Location | What it reveals |
|---|---|---|
| Registry hives | `C:\Windows\System32\config\` (SAM, SYSTEM, SOFTWARE, SECURITY), `NTUSER.DAT`, `UsrClass.dat` | Users, installed programs, USB devices, run history |
| Event Logs | `C:\Windows\System32\winevt\Logs\*.evtx` | Logins (4624/4625), process creation (4688), services (7045), PowerShell (4104) |
| Prefetch | `C:\Windows\Prefetch\*.pf` | Which program ran, when, and how many times |
| $MFT / $UsnJrnl | Disk root | File creation/deletion/rename |
| LNK / Jump Lists | `...\Recent\`, `AutomaticDestinations` | Recently opened files |
| Shellbags | `NTUSER.DAT`, `UsrClass.dat` | Which folders were browsed |
| Amcache / ShimCache | `Amcache.hve`, SYSTEM hive | Executed programs, SHA1 |
| SRUM | `C:\Windows\System32\sru\SRUDB.dat` | App usage, network usage |
| Recycle Bin | `$Recycle.Bin\SID\$I*`, `$R*` | Original name/time of deleted files |
| Browser | Chrome `...\Default\History` (SQLite) | URLs, downloads, searches |

## Important Event IDs

`4624` successful logon · `4625` failed logon · `4648` explicit credential use · `4672` admin privilege · `4688` new process · `4698` scheduled task · `7045` new service · `1102` log cleared · `4104` PowerShell script block.

**Next:** [Linux Artifacts →](./07-linux-artifacts.md)
