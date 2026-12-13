# Health-Check Staged Edits — Disk threshold + total decimal

## Changes applied to /home/rover/staging/health-check.sh.proposed

### 1. Disk critical flag (line 98)

Before:
```
[ "$DISK_PCT" -gt 60 ] && flag_critical "Disk: ${DISK_PCT}% used (threshold: 60%)"
```
After:
```
[ "$DISK_PCT" -ge 90 ] && flag_critical "Disk: ${DISK_PCT}% used (threshold: 90%)"
```

### 2. DISK_TOTAL_G computation (lines 85–86)

Before:
```
DISK_TOTAL_G=$(echo "scale=0; $DISK_TOTAL_MB / 1024" | bc)
```
After:
```
DISK_TOTAL_G=$(echo "scale=1; $DISK_TOTAL_MB / 1024" | bc)
case "$DISK_TOTAL_G" in .*) DISK_TOTAL_G="0${DISK_TOTAL_G}" ;; esac
```

### 3. test-vitals.sh updated to match (line 28)

Same scale=0→scale=1 change + leading-zero guard.

## Test output

### Run A (real values, no disk baseline)

```
📊 Vitals (vs last week)
Disk: 60% full — 30.4G free of 78.1G · no baseline yet · 🟢
Memory: 2.4G available of 3.8G (35% in use) · 378MB less available than last week · 🟢
DB: 108.7MB · grew 2.7MB this week · 36 tables
```

### Run B (fake crisis: 92% disk, 8% memory available)

```
📊 Vitals (vs last week)
Disk: 92% full — 6.3G free of 80.0G · 5.6G less free than last week · 🔴
Memory: 0.3G available of 3.8G (93% in use) · 187MB less available than last week · 🔴
DB: 108.7MB · grew 2.7MB this week · 36 tables
```

## Verification

### bash -n

```
exit=0
```

### grep confirmation

```
85:DISK_TOTAL_G=$(echo "scale=1; $DISK_TOTAL_MB / 1024" | bc)
86:case "$DISK_TOTAL_G" in .*) DISK_TOTAL_G="0${DISK_TOTAL_G}" ;; esac
98:[ "$DISK_PCT" -ge 90 ] && flag_critical "Disk: ${DISK_PCT}% used (threshold: 90%)"
652:  if [ "$DISK_PCT" -ge 90 ]; then echo "🔴";
```

### sha256sum

```
a95ba4d45b2a959df6ba557d368ecc4d9f7817aa30931ea00ec197f85b7cd919  /home/rover/staging/health-check.sh.proposed
```

### Full diff

```diff
--- /home/shelter/scripts/health-check.sh	2026-07-09 20:08:57.743385604 +0000
+++ /home/rover/staging/health-check.sh.proposed	2026-12-13 21:34:24.117314249 +0000
@@ -34,11 +34,12 @@
 
 STATE_FILE="/home/shelter/scripts/.health-check-state.json"
 PREV_MEM_AVAIL="" PREV_DISK_PCT="" PREV_DB_SIZE=""
-PREV_TABLES=""
+PREV_DISK_AVAIL_MB="" PREV_TABLES=""
 if [ -f "$STATE_FILE" ]; then
   PREV_MEM_AVAIL=$(jq -r '.mem_avail // empty' "$STATE_FILE" 2>/dev/null)
   PREV_DISK_PCT=$(jq -r '.disk_pct // empty' "$STATE_FILE" 2>/dev/null)
   PREV_DB_SIZE=$(jq -r '.db_size_mb // empty' "$STATE_FILE" 2>/dev/null)
+  PREV_DISK_AVAIL_MB=$(jq -r '.disk_avail_mb // empty' "$STATE_FILE" 2>/dev/null)
   PREV_TABLES=$(jq -r '.tables[]? // empty' "$STATE_FILE" 2>/dev/null)
 fi
 
@@ -65,6 +66,7 @@
 MEM_USED=$(free -m | awk '/^Mem:/{print $3}')
 MEM_AVAIL=$(free -m | awk '/^Mem:/{print $7}')
 MEM_PCT=$((MEM_USED * 100 / MEM_TOTAL))
+MEM_AVAIL_PCT=$((MEM_AVAIL * 100 / MEM_TOTAL))
 
 SWAP_TOTAL=$(free -m | awk '/^Swap:/{print $2}')
 SWAP_USED=$(free -m | awk '/^Swap:/{print $3}')
@@ -74,7 +76,16 @@
   SWAP_PCT=0
 fi
 
-DISK_PCT=$(df -h / | awk 'NR==2{print $5}' | tr -d '%')
+# Disk: use df -B1M for integer MB, not df -h (avoids human-readable rounding)
+DISK_PCT=$(df -B1M / | awk 'NR==2{print $5}' | tr -d '%')
+DISK_USED_MB=$(df -B1M / | awk 'NR==2{gsub(/M/,"",$3); print $3}')
+DISK_TOTAL_MB=$(df -B1M / | awk 'NR==2{gsub(/M/,"",$2); print $2}')
+DISK_AVAIL_MB=$(df -B1M / | awk 'NR==2{gsub(/M/,"",$4); print $4}')
+# Human-readable G with one decimal
+DISK_TOTAL_G=$(echo "scale=1; $DISK_TOTAL_MB / 1024" | bc)
+case "$DISK_TOTAL_G" in .*) DISK_TOTAL_G="0${DISK_TOTAL_G}" ;; esac
+DISK_AVAIL_G=$(echo "scale=1; $DISK_AVAIL_MB / 1024" | bc)
+# Legacy variables kept for report-file System table and existing flag lines
 DISK_USED=$(df -h / | awk 'NR==2{print $3}')
 DISK_TOTAL=$(df -h / | awk 'NR==2{print $2}')
 DISK_AVAIL=$(df -h / | awk 'NR==2{print $4}')
@@ -82,9 +93,9 @@
 LOAD_AVG=$(cat /proc/loadavg | awk '{print $1, $2, $3}')
 CPU_COUNT=$(nproc)
 
-[ "$MEM_AVAIL" -lt 500 ] && flag_critical "Memory: only ${MEM_AVAIL}MB available (threshold: 500MB)"
+[ "$MEM_AVAIL" -lt 500 ] && flag_critical "Memory: only ${MEM_AVAIL}MB available of ${MEM_TOTAL}MB (threshold: 500MB)"
 [ "$SWAP_PCT" -gt 80 ] && flag_critical "Swap: ${SWAP_PCT}% used (threshold: 80%)"
-[ "$DISK_PCT" -gt 60 ] && flag_critical "Disk: ${DISK_PCT}% used (threshold: 60%)"
+[ "$DISK_PCT" -ge 90 ] && flag_critical "Disk: ${DISK_PCT}% used (threshold: 90%)"
 
 # --- Services ---
 SVC_SHELTER=$(systemctl is-active shelter-app 2>/dev/null || echo "unknown")
@@ -184,6 +195,8 @@
 # --- Database ---
 DB_SIZE=$(stat -c%s "$DB" 2>/dev/null || echo "0")
 DB_SIZE_MB=$(echo "scale=1; $DB_SIZE / 1048576" | bc)
+# Ensure leading zero for values < 1 (bc omits it)
+case "$DB_SIZE_MB" in .*) DB_SIZE_MB="0${DB_SIZE_MB}" ;; esac
 
 # --- Dynamic table discovery ---
 TABLE_REPORT=""
@@ -307,9 +320,10 @@
 SQLITE_COUNT=$(echo "$SQLITE_INFO" | cut -d'|' -f1)
 SQLITE_NEWEST=$(echo "$SQLITE_INFO" | cut -d'|' -f2)
 
-# Ad-hoc backups (everything else that's not weekly/data/shelter-dated)
-ADHOC_COUNT=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "backup.log" ! -name "*.tar.gz" 2>/dev/null | wc -l)
-ADHOC_SIZE=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "backup.log" 2>/dev/null -exec du -cb {} + 2>/dev/null | tail -1 | awk '{print $1}')
+# Ad-hoc backups (everything else that's not weekly/data/shelter-dated/media)
+# Keep exclusion lists on these two lines identical.
+ADHOC_COUNT=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "media-*" ! -name "backup.log" 2>/dev/null | wc -l)
+ADHOC_SIZE=$(find "$BACKUP_DIR" -maxdepth 1 -type f ! -name "weekly-*" ! -name "data-*" ! -name "shelter-*" ! -name "media-*" ! -name "backup.log" 2>/dev/null -exec du -cb {} + 2>/dev/null | tail -1 | awk '{print $1}')
 ADHOC_SIZE=${ADHOC_SIZE:-0}
 ADHOC_SIZE_MB=$(echo "scale=1; $ADHOC_SIZE / 1048576" | bc 2>/dev/null || echo "0")
 ADHOC_SIZE_GB=$(echo "scale=2; $ADHOC_SIZE / 1073741824" | bc 2>/dev/null || echo "0")
@@ -551,7 +565,8 @@
   "date": "$TODAY",
   "mem_avail": $MEM_AVAIL,
   "disk_pct": $DISK_PCT,
-  "db_size_mb": ${DB_SIZE_MB%.*},
+  "disk_avail_mb": $DISK_AVAIL_MB,
+  "db_size_mb": $DB_SIZE_MB,
   "grok_video_count": $GROK_VIDEO_COUNT,
   "tables": [$(echo "$TABLE_LIST" | sed 's/.*/"&"/' | paste -sd,)]
 }
@@ -581,13 +596,84 @@
   TG_VERDICT="🟢 Weekly health check — all clear"
 fi
 
+# --- Vitals trend helpers (plain-English, no bare arrows) ---
+vitals_disk_trend() {
+  if [ -z "$PREV_DISK_AVAIL_MB" ] || [ "$PREV_DISK_AVAIL_MB" = "null" ]; then
+    echo "no baseline yet"; return
+  fi
+  local diff_mb=$((DISK_AVAIL_MB - PREV_DISK_AVAIL_MB))
+  # Under 100MB change (0.1G) = no change
+  if [ "$diff_mb" -gt 99 ]; then
+    local g=$(echo "scale=1; $diff_mb / 1024" | bc)
+    case "$g" in .*) g="0${g}" ;; esac
+    echo "${g}G more free than last week"
+  elif [ "$diff_mb" -lt -99 ]; then
+    local g=$(echo "scale=1; $((-diff_mb)) / 1024" | bc)
+    case "$g" in .*) g="0${g}" ;; esac
+    echo "${g}G less free than last week"
+  else
+    echo "no change"
+  fi
+}
+
+vitals_mem_trend() {
+  if [ -z "$PREV_MEM_AVAIL" ] || [ "$PREV_MEM_AVAIL" = "null" ]; then
+    echo "no baseline yet"; return
+  fi
+  local diff_mb=$((MEM_AVAIL - PREV_MEM_AVAIL))
+  if [ "$diff_mb" -gt 0 ]; then
+    echo "${diff_mb}MB more available than last week"
+  elif [ "$diff_mb" -lt 0 ]; then
+    echo "$((-diff_mb))MB less available than last week"
+  else
+    echo "no change"
+  fi
+}
+
+vitals_db_trend() {
+  if [ -z "$PREV_DB_SIZE" ] || [ "$PREV_DB_SIZE" = "null" ]; then
+    echo "no baseline yet"; return
+  fi
+  local diff=$(echo "$DB_SIZE_MB - $PREV_DB_SIZE" | bc)
+  # Compare to zero: bc returns 1 for true
+  local gt_zero=$(echo "$diff > 0" | bc)
+  local lt_zero=$(echo "$diff < 0" | bc)
+  if [ "$gt_zero" -eq 1 ]; then
+    echo "grew ${diff}MB this week"
+  elif [ "$lt_zero" -eq 1 ]; then
+    local abs=$(echo "$diff * -1" | bc)
+    echo "shrank ${abs}MB this week"
+  else
+    echo "no change"
+  fi
+}
+
+vitals_disk_level() {
+  if [ "$DISK_PCT" -ge 90 ]; then echo "🔴";
+  elif [ "$DISK_PCT" -ge 75 ]; then echo "🟡";
+  else echo "🟢"; fi
+}
+
+vitals_mem_level() {
+  if [ "$MEM_AVAIL_PCT" -lt 10 ]; then echo "🔴";
+  elif [ "$MEM_AVAIL_PCT" -lt 20 ]; then echo "🟡";
+  else echo "🟢"; fi
+}
+
+# Memory available in G with one decimal
+MEM_AVAIL_G=$(echo "scale=1; $MEM_AVAIL / 1024" | bc)
+case "$MEM_AVAIL_G" in .*) MEM_AVAIL_G="0${MEM_AVAIL_G}" ;; esac
+MEM_TOTAL_G=$(echo "scale=1; $MEM_TOTAL / 1024" | bc)
+case "$MEM_TOTAL_G" in .*) MEM_TOTAL_G="0${MEM_TOTAL_G}" ;; esac
+MEM_IN_USE_PCT=$((100 - MEM_AVAIL_PCT))
+
 # Always-present vitals block
 TG_MSG="${TG_VERDICT}
 
-📊 Vitals
-Disk: $(delta $DISK_PCT "$PREV_DISK_PCT" "%") used (${DISK_AVAIL} free)
-Memory: $(delta $MEM_AVAIL "$PREV_MEM_AVAIL" "MB") free
-DB: $(delta ${DB_SIZE_MB%.*} "$PREV_DB_SIZE" "MB") (${TABLE_COUNT} tables)
+📊 Vitals (vs last week)
+Disk: ${DISK_PCT}% full — ${DISK_AVAIL_G}G free of ${DISK_TOTAL_G}G · $(vitals_disk_trend) · $(vitals_disk_level)
+Memory: ${MEM_AVAIL_G}G available of ${MEM_TOTAL_G}G (${MEM_IN_USE_PCT}% in use) · $(vitals_mem_trend) · $(vitals_mem_level)
+DB: ${DB_SIZE_MB}MB · $(vitals_db_trend) · ${TABLE_COUNT} tables
 HTTP: API ${HTTP_API} | Dash ${HTTP_DASHBOARD} | Staff ${HTTP_STAFF} | Matcher ${HTTP_MATCHER}
 ${GATE_STATUS}
 Services: shelter-app ${SVC_SHELTER} | caddy ${SVC_CADDY} | rover ${SVC_ROVER}"
```

## Deviations

None.
