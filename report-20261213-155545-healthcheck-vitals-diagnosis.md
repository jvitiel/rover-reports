# Health-Check Vitals Lines — Diagnosis

## 1. Ownership and permissions

```
$ ls -la /home/shelter/scripts/health-check.sh
-rwxr-xr-x 1 root root 25268 Jul  9 20:08 /home/shelter/scripts/health-check.sh
```

Owner: root:root. World-readable, world-executable. [VERIFIED]

Rover write access: **NO** — `test -w` returned false. [VERIFIED]

Root crontab line: **CANNOT VERIFY** — `sudo crontab -l` requires a password rover doesn't have. Script comment at line 3 says "Runs Monday 10am UTC via root crontab." Not found in /etc/crontab, /etc/cron.d/, or shelter/rover user crontabs. No systemd timer. No OC cron job. The state file's last `date` field is `2026-12-07` (a Monday), consistent with weekly Monday execution. [INFERRED: runs from root crontab, unverifiable from rover user]

## 2. Code that builds the three Vitals lines

### Data gathering (lines 64–80, 185–186)

```bash
# Line 64–66: Memory
MEM_TOTAL=$(free -m | awk '/^Mem:/{print $2}')
MEM_USED=$(free -m | awk '/^Mem:/{print $3}')
MEM_AVAIL=$(free -m | awk '/^Mem:/{print $7}')

# Lines 77–80: Disk
DISK_PCT=$(df -h / | awk 'NR==2{print $5}' | tr -d '%')
DISK_USED=$(df -h / | awk 'NR==2{print $3}')
DISK_TOTAL=$(df -h / | awk 'NR==2{print $2}')
DISK_AVAIL=$(df -h / | awk 'NR==2{print $4}')

# Lines 185–186: DB
DB_SIZE=$(stat -c%s "$DB" 2>/dev/null || echo "0")
DB_SIZE_MB=$(echo "scale=1; $DB_SIZE / 1048576" | bc)
```

### Delta helper (lines 46–54)

```bash
delta() {
  local cur="$1" prev="$2" unit="$3"
  if [ -n "$prev" ] && [ "$prev" != "null" ]; then
    local d=$((cur - prev))
    if [ "$d" -gt 0 ]; then echo "${cur}${unit} (↑${d})";
    elif [ "$d" -lt 0 ]; then echo "${cur}${unit} (↓$((-d)))";
    else echo "${cur}${unit} (→)"; fi
  else echo "${cur}${unit}"; fi
}
```

### Telegram message assembly (lines 585–593)

```bash
TG_MSG="${TG_VERDICT}

📊 Vitals
Disk: $(delta $DISK_PCT "$PREV_DISK_PCT" "%") used (${DISK_AVAIL} free)
Memory: $(delta $MEM_AVAIL "$PREV_MEM_AVAIL" "MB") free
DB: $(delta ${DB_SIZE_MB%.*} "$PREV_DB_SIZE" "MB") (${TABLE_COUNT} tables)
HTTP: API ${HTTP_API} | Dash ${HTTP_DASHBOARD} | Staff ${HTTP_STAFF} | Matcher ${HTTP_MATCHER}
${GATE_STATUS}
Services: shelter-app ${SVC_SHELTER} | caddy ${SVC_CADDY} | rover ${SVC_ROVER}"
```

## 3. Per-line analysis

### 3a. Disk

| Item | Detail |
|------|--------|
| Source command | `df -h /` — root mount (`/dev/sda`) |
| Number shown | `DISK_PCT` = Use% column (integer, e.g. 59); `DISK_AVAIL` = Avail column (human, e.g. 31G) |
| Baseline | `PREV_DISK_PCT` read from state file `/home/shelter/scripts/.health-check-state.json`, field `disk_pct` |
| Arrow logic | `→` if current == previous; `↑N` if current > previous (disk usage grew by N percentage points); `↓N` if current < previous |
| Example output | `59% (→) used (31G free)` — means 59% this week, same as last week |

[VERIFIED — all from lines 46–54, 77, 80, 588]

### 3b. Memory

| Item | Detail |
|------|--------|
| Source command | `free -m`, awk column `$7` on the `Mem:` row |
| What column 7 is | **"available"** (Linux MemAvailable), NOT "free" |
| Number shown | `MEM_AVAIL` in MB (integer) |
| Baseline | `PREV_MEM_AVAIL` from state file field `mem_avail` |
| Arrow logic | Same delta() — `↑N` means N more MB available than last week, `↓N` means N fewer, `→` means same |
| Example output | `2925MB (↑372) free` — 2925 MB available this week, 372 MB more than last week |
| Label issue | Line says "free" but the value is Linux "available" (MemAvailable = free + reclaimable buffers/cache). Current actual free is 799MB; available is 2586MB. |

[VERIFIED — lines 66, 589; `free -m` column 7 is "available" confirmed by current output header]

### 3c. DB

| Item | Detail |
|------|--------|
| Source command | `stat -c%s /home/shelter/shelter-apps/data/shelter.db` → bytes, then `scale=1; bytes / 1048576 | bc` → MB with one decimal |
| Number shown | `${DB_SIZE_MB%.*}` — the integer part only (bash parameter expansion strips decimal) |
| Table count | `TABLE_COUNT` = count of rows from `SELECT name FROM sqlite_master WHERE type='table' AND name != 'sqlite_sequence'` |
| Baseline | `PREV_DB_SIZE` from state file field `db_size_mb` (stored as integer: `${DB_SIZE_MB%.*}`) |
| Arrow logic | Same delta() — `↑N` means N MB larger than last week, `↓N` means smaller, `→` means same |
| Example output | `106MB (↑4) (36 tables)` — 106 MB this week, grew 4 MB since last week, 36 tables |

[VERIFIED — lines 185–186, 190–198, 549–557, 590]

### State file (baseline for all three)

Path: `/home/shelter/scripts/.health-check-state.json`

Current contents:
```json
{
  "date": "2026-12-07",
  "mem_avail": 2925,
  "disk_pct": 59,
  "db_size_mb": 106,
  "grok_video_count": 492,
  "tables": ["active_sessions","activity_archive",...]
}
```

Written at end of each run (lines 549–558). Next run reads it for week-over-week comparison. Single-week lookback only — no history beyond one prior value. [VERIFIED]

## 4. Current totals

```
$ df -h /
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda         79G   44G   31G  60% /

$ free -m
              total        used        free      shared  buff/cache   available
Mem:           3915        1329         799           0        2073        2586
Swap:            511         270         241

$ ls -la /home/shelter/shelter-apps/data/shelter.db
-rw-r--r-- 1 shelter shelter 113983488 Dec 13 19:49 /home/shelter/shelter-apps/data/shelter.db
```

113983488 bytes = 108.7 MB (the script would report 108 after `%.*` truncation). [VERIFIED]

## 5. Downstream consumers

```
$ grep -rn "Vitals\|Disk:\|Memory:" /home/shelter/scripts /home/rover/scripts 2>/dev/null
```

Hits are ONLY in:
- `health-check.sh` itself (lines 85, 87, 587–589) — the active script
- `health-check.sh.bak-pre-alerting` — dead backup
- `health-check.sh.bak-pre-rebuild` — dead backup

**No other script or consumer parses the Vitals section or the Telegram text.** A format change to the Vitals block is safe — nothing downstream depends on the current wording. [VERIFIED]
