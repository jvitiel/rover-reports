# Ad-Hoc Backup Size — Diagnosis

## 1. Code that computes ad-hoc total (lines 311–318)

```bash
# Line 311 — ADHOC_COUNT (excludes *.tar.gz)
ADHOC_COUNT=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "backup.log" ! -name "*.tar.gz" 2>/dev/null | wc -l)

# Line 312 — ADHOC_SIZE (does NOT exclude *.tar.gz)
ADHOC_SIZE=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "backup.log" 2>/dev/null -exec du -cb {} + 2>/dev/null | tail -1 | awk '{print $1}')

# Lines 317–318 — threshold and flag
ADHOC_OVER_1G=$(echo "$ADHOC_SIZE > 1073741824" | bc 2>/dev/null || echo "0")
[ "$ADHOC_OVER_1G" -eq 1 ] && flag_info "Backups: ad-hoc files total ${ADHOC_SIZE_GB}GB (threshold: 1GB)"
```

**Definition of "ad-hoc":** Any file in `/home/shelter/backups/` (maxdepth 1, files only) that is NOT:
- `weekly-*`
- `data-*`
- `shelter-*` (the daily DB copies)
- `backup.log`
- For COUNT only: `*.tar.gz`

**BUG:** The ADHOC_SIZE find is missing `! -name "*.tar.gz"` that ADHOC_COUNT has. This means the count correctly excludes tarballs like `media-*.tar.gz`, but the size calculation includes them. The 8.43GB is almost entirely 5 media tarballs (~8.39GB) that should not be counted. [VERIFIED — lines 311 vs 312, exclusion mismatch]

## 2. Inventory of items counted by ADHOC_SIZE

### Items caught by ADHOC_SIZE but NOT by ADHOC_COUNT (the bug)

These are `*.tar.gz` files excluded from count but included in size:

| File | Size | Date | Type |
|------|------|------|------|
| media-20261213.tar.gz | 1.7G | 2026-12-13 | Weekly media backup tarball |
| media-20261206.tar.gz | 1.7G | 2026-12-06 | Weekly media backup tarball |
| media-20261129.tar.gz | 1.7G | 2026-11-29 | Weekly media backup tarball |
| media-20261122.tar.gz | 1.7G | 2026-11-22 | Weekly media backup tarball |
| media-20261115.tar.gz | 1.7G | 2026-11-15 | Weekly media backup tarball |
| staff-pwa-pre-cutover-20260506-235603.tar.gz | 120K | 2026-05-06 | Staff PWA pre-cutover snapshot |
| **Subtotal (bug items)** | **8.39G** | | |

### Items caught by BOTH ADHOC_COUNT and ADHOC_SIZE (true ad-hoc)

| File | Size | Date | Type | Origin |
|------|------|------|------|--------|
| shelter.db.pre-adult-intake.20260615-185251 | 21M | 2026-06-15 | Pre-migration DB snapshot | Rover, Track C adult-intake implementation [VERIFIED — memory/2026-06-15.md] |
| shelter.db.pre-bonded-pair-20260529-183219 | 15M | 2026-05-29 | Pre-migration DB snapshot | Rover, bonded-pair feature [VERIFIED — memory/2026-05-29.md] |
| shelter.db.pre-adoption-pending-20260528-215350 | 15M | 2026-05-28 | Pre-migration DB snapshot | Rover, adoption-pending feature [VERIFIED — memory/2026-05-28.md] |
| shelter.db.20260525-231837.pre-es-stories-delete.bak | 14M | 2026-05-25 | Pre-migration DB snapshot | Rover, ES stories deletion [VERIFIED — memory/2026-05-25.md] |
| staff-pwa-app.js-pre-profiler-cutover-20260524-035135.bak | 148K | 2026-05-24 | Staff PWA file backup | Rover, profiler cutover [INFERRED — filename convention] |
| backup-weekly.log | 148K | 2026-12-13 | Log file | backup-weekly.sh script [VERIFIED] |
| backup-data.log | 64K | 2026-12-13 | Log file | backup-data.sh script [VERIFIED] |
| staff-pwa-index.html-pre-profiler-cutover-20260524-035135.bak | 20K | 2026-05-24 | Staff PWA file backup | Rover, profiler cutover [INFERRED — filename convention] |
| staging-sync.log | 12K | 2026-12-13 | Log file | staging-sync.sh script [VERIFIED] |
| backup-media.log | 8K | 2026-12-13 | Log file | backup-media.sh script [VERIFIED] |
| staff-pwa-sw.js-pre-profiler-cutover-20260524-035135.bak | 4K | 2026-05-24 | Staff PWA file backup | Rover, profiler cutover [INFERRED — filename convention] |
| sync-staging-to-staff.log | 4K | 2026-04-22 | Log file | sync-staging-to-staff.sh [VERIFIED] |
| sync-staff-to-staging.log | 4K | 2026-04-20 | Log file | sync-staff-to-staging.sh [VERIFIED] |
| **Subtotal (true ad-hoc)** | **64M** | | | |

### Byte totals breakdown

| Category | Bytes | Human |
|----------|-------|-------|
| media-*.tar.gz (5 files, bug) | 9,010,220,415 | 8.39 GB |
| staff-pwa-pre-cutover tarball (bug) | 123,093 | 120 KB |
| True ad-hoc (non-tarball) | 66,756,599 | 64 MB |
| **ADHOC_SIZE total (what script reports)** | **9,077,100,107** | **8.45 GB** |

The 8.43GB in the Dec 7 report is 99% media tarballs leaking into the ad-hoc size calculation. True ad-hoc is 64MB. [VERIFIED]

## 3. Origin of each item

| File | Creator | Evidence | Tag |
|------|---------|----------|-----|
| media-*.tar.gz (×5) | backup-media.sh (weekly cron) | Naming pattern + weekly dates | [VERIFIED] |
| staff-pwa-pre-cutover-*.tar.gz | Rover | memory/2026-05-07.md: "Backup: staff-pwa-pre-cutover-20260506-235603.tar.gz (120KB)" | [VERIFIED] |
| shelter.db.pre-adult-intake.* | Rover | memory/2026-06-15.md: backup before Track C migration | [VERIFIED] |
| shelter.db.pre-bonded-pair-* | Rover | memory/2026-05-29.md: backup before bonded-pair migration | [VERIFIED] |
| shelter.db.pre-adoption-pending-* | Rover | memory/2026-05-28.md: backup before adoption-pending migration | [VERIFIED] |
| shelter.db.*.pre-es-stories-delete.bak | Rover | memory/2026-05-25.md: backup before ES stories cleanup | [VERIFIED] |
| staff-pwa-*-pre-profiler-cutover-*.bak (×3) | Rover | Filename convention + date matches profiler cutover session | [INFERRED] |
| *.log files (×5) | Various backup/sync scripts | Written by the scripts themselves | [VERIFIED] |

Note: All 4 DB snapshots are in `/home/shelter/backups/` which is correct per AGENTS.md rule 14 (snapshots must be in `/home/shelter/backups/pre-migration/` — but the rule was added 2026-07-09, after these were created). They're in the right parent dir but not the `pre-migration/` subdirectory.

## 4. When the 1GB threshold was added

health-check.sh is NOT tracked in any git repository. `/home/shelter/scripts/` is not a git repo. The file is archived inside `weekly-*.tar.gz` bundles (as part of the `scripts/` tree in `code.tar.gz`) but has no commit history. [VERIFIED]

The ad-hoc check with the 1GB threshold is present in ALL three versions:
- `health-check.sh.bak-pre-rebuild` (line 210–211) — the oldest known version
- `health-check.sh.bak-pre-alerting` (line 301–302)
- `health-check.sh` current (line 317–318)

The bug (missing `! -name "*.tar.gz"` on ADHOC_SIZE) is identical in all three versions. [VERIFIED]

Per daily logs, health-check.sh was first built on 2026-05-14/15 by Rover (memory/2026-05-15.md), staged in `/home/rover/rover/staging/`, and deployed by John to `/home/shelter/scripts/`. The ad-hoc 1GB threshold was part of the original build — no separate addition event found. No stated reason for the 1GB figure is recorded in memory or reports. [VERIFIED — memory search, no git history exists]

The `! -name "*.tar.gz"` exclusion mismatch has been present since the original build. Media backups (`media-*.tar.gz`) likely didn't exist or were small enough to stay under 1GB when the script was first written (May 2026). The flag started firing once cumulative media tarballs crossed 1GB. [INFERRED]

## 5. Are ad-hoc items backed up repeatedly?

**No.** Neither backup script archives `/home/shelter/backups/` itself:

- **backup-data.sh** archives from `/home/shelter/shelter-apps/` (data, adoption-pdfs, rg-attachments, intake-audio, intake-photos). Does NOT touch `/home/shelter/backups/`. [VERIFIED — script source lines 32–37]
- **backup-weekly.sh** archives `/home/shelter/shelter-apps` (code, minus data/node_modules) + system configs + secrets. Does NOT include `/home/shelter/backups/`. [VERIFIED — script source lines 41–55]

The files in `/home/shelter/backups/` are NOT being backed up into other backup tarballs. Each backup tier writes TO this directory but never reads FROM it. The ad-hoc pre-migration snapshots and log files exist only as single copies in this directory (plus whatever John's PC pulls at 2pm ET). [VERIFIED]
