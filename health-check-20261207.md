# Weekly Health Check — 2026-12-07 10:00:01 UTC

## Verdict

🟡 **4 informational note(s):**
- ℹ️ DB: table active_sessions is empty
- ℹ️ DB: table ambient_noise_log is empty
- ℹ️ DB: table volunteer_social_active is empty
- ℹ️ Backups: ad-hoc files total 8.43GB (threshold: 1GB)

---

## System

| Metric | Value |
|--------|-------|
| Uptime | up 7 weeks, 6 days, 12 hours, 13 minutes (since 2026-10-12 21:46:48) |
| Memory | 990MB / 3915MB used (2925MB available, 25%) |
| Swap | 130MB / 511MB (25%) |
| Disk | 44G / 79G (59%, 31G free) |
| Load avg | 0.00 0.00 0.00 (2 CPUs) |

## Network

| Check | Value |
|-------|-------|
| Unexpected public ports | none |
| SSH password auth | no |
| UFW firewall | Status: active |
| TLS cert expires | 53 days (Jan 30 08:58:29 2027 GMT) |
| HSTS header present | yes |
| Pending security updates | 0 |

## Services

| Service | Status |
|---------|--------|
| shelter-app | active |
| rover | active |
| caddy | active |
| pm2 processes | 0 |

## Top 5 Processes by Memory

```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
rover    1637561  0.5  8.6 44155324 346764 ?     Ssl  Dec06   9:53 openclaw
shelter  1297825  0.3  4.4 22461876 179588 ?     Ssl  Nov19  98:32 /usr/bin/node dist/server.js
shelter  1294849  0.0  3.1 22420784 126112 ?     Sl   Nov19  14:37 node /home/shelter/shelter-pilot/server/dist/server.js
root     1606778  0.0  0.7  91388 31652 ?        S<s  Dec03   0:54 /usr/lib/systemd/systemd-journald
caddy        794  0.0  0.7 1340768 31204 ?       Ssl  Oct12  47:42 /usr/bin/caddy run --environ --config /etc/caddy/Caddyfile
```

## HTTP Health Probes

| Endpoint | Status |
|----------|--------|
| API (localhost:3000) | 200 |
| Dashboard | 200 |
| Staff PWA | 200 |
| Matcher | 200 |

## Database (36 tables)

| Table | Rows |
|-------|------|
| active_sessions | 0 |
| activity_archive | 37124 |
| adoptable_status_snapshot | 378 |
| adopter_preferences | 52 |
| adoption_applications | 358 |
| ambient_noise_log | 0 |
| animal_bio_drafts | 48 |
| animal_bios | 854 |
| animal_bios_history | 1464 |
| animal_media | 4269 |
| animal_metadata | 1724 |
| behavior_notes | 172 |
| daily_activities | 1395 |
| daily_feeding | 371 |
| dashboard_events | 32 |
| dashboard_stories | 12 |
| featured_rotation_queue | 272 |
| featured_rotation_state | 1 |
| featured_slots | 6 |
| feeding_archive | 46877 |
| feeding_audit | 35921 |
| followup_eval_audit | 3 |
| intake_alert_recipients | 3 |
| matcher_audit | 3312 |
| overnight_intakes | 13 |
| profile_quality_scores | 171 |
| searcher_daily_metrics | 225 |
| sm_push_audit | 36 |
| staff_notifications | 7 |
| volunteer_commitments | 11 |
| volunteer_declines | 1 |
| volunteer_social_active | 0 |
| volunteer_social_log | 5 |
| volunteer_timeclock | 1656 |
| volunteers | 640 |
| wellbeing_alerts | 195308 |
| **DB file size** | **106.0MB** |

## Scheduler Freshness

| Scheduler | Latest | Stale | Weight |
|-----------|--------|-------|--------|
| Feeding archive (midnight ET) | 2026-12-05 | 2d | CRITICAL |
| Activity auto-close (23:55 ET) | 2026-12-06 | 1d | CRITICAL |
| SM photo sync (2am ET) | 2026-12-07 07:00:02 | 2h | CRITICAL |
| Adoptable check (9am ET) | 2026-12-06T14:00:00.914Z | 20h | CRITICAL |
| Generic bio (9:30am ET) | 2026-12-06T13:30:00.168Z | 0d | INFORMATIONAL |
| Searcher snapshot (00:10 ET) | 2026-12-06 | 1d | INFORMATIONAL |

## Backups

| Tier | Count | Most Recent |
|------|-------|-------------|
| weekly-*.tar.gz | 15 | weekly-20261207.tar.gz |
| data-*.tar.gz | 15 | data-20261207-031501.tar.gz |
| shelter-*.db | 16 | shelter-2026-12-07.db |
| media-*.tar.gz | 5 | media-20261206.tar.gz (1d ago) |
| Ad-hoc (non-tiered) | 13 | 8635.4MB total |

## Grok Resumption

| Check | Value |
|-------|-------|
| grok_imagine video count | 492 |
| Prior count (state file) | 492 |
| Resumption detected | no |

## Security

| Check | Value | Expected |
|-------|-------|----------|
| shelter-secrets.json mode | 600 | 600 |
| rover groups |  rover adm systemd-journal shelter | no sudo |
| /etc/sudoers.d/rover | EXISTS | EXISTS |
| World-writable data dirs | none | none |

## Forms (444 sweep)

| File | Mode | Owner |
|------|------|-------|
| seizure_record.py | 444 | shelter:shelter |
| health_assessment.py | 444 | shelter:shelter |
| volunteer-application.pdf | 444 | shelter:shelter |
| blank-spanish.pdf | 444 | shelter:shelter |
| volunteer-application-es.pdf | 444 | shelter:shelter |
| blank-english.pdf | 444 | shelter:shelter |

## Crontabs

### Root
```
# ALL SCHEDULES BELOW ARE UTC. This cron (Vixie 3.0pl1-184ubuntu2) does NOT
# honor CRON_TZ. Verified 2026-07-09 against 7 days of backup mtimes.
# Daily SQLite backup at 03:00 UTC (11:00pm ET)
0 3 * * * /home/shelter/scripts/backup-sqlite.sh
# Weekly error log summary — Monday 9am UTC
0 9 * * 1 /home/shelter/scripts/weekly-error-summary.sh
# Weekly staging sync - Sunday 02:30 UTC (Sat 10:30pm ET)
30 2 * * 0 /home/shelter/scripts/staging-sync.sh
# Daily data backup at 03:15 UTC (11:15pm ET)
15 3 * * * /home/shelter/scripts/backup-data.sh
# Daily combined snapshot at 03:30 UTC (11:30pm ET)
30 3 * * * /home/shelter/scripts/backup-weekly.sh
# Weekly media backup - Sunday 03:45 UTC (Sat 11:45pm ET)
45 3 * * 0 /home/shelter/scripts/backup-media.sh
# Prune Rover reports older than 7 days - daily 08:00 UTC (4am EDT / 3am EST)
0 8 * * * /home/shelter/scripts/rover-reports-prune.sh
# Auto-close volunteer timeclock shifts >8 hours old, hourly at :05
5 * * * * curl -sS -X POST http://localhost:3000/api/volunteers/timeclock/auto-close >> /var/log/timeclock-auto-close.log 2>&1
# Weekly health check - Monday 10:00 UTC (6am ET)
0 10 * * 1 /home/shelter/scripts/health-check.sh
# Archive old OC sessions before weekly restart — Sunday 2:40am UTC
40 2 * * 0 find /home/rover/.openclaw-rover/agents/main/sessions/ -maxdepth 1 -name "*.jsonl.reset.*" -mtime +7 -exec mv {} /home/rover/.openclaw-rover/agents/main/sessions/archive/ \;
# Weekly OC restart to clear accumulated session memory — Sunday 2:45am UTC
45 2 * * 0 systemctl restart rover >> /var/log/rover-restart.log 2>&1
```

### Rover
```
*/15 * * * * /home/rover/scripts/memory-snapshot.sh
0 4 * * * /home/rover/scripts/screenshots-retention.sh >> /home/rover/screenshots-retention.log 2>&1
0 6 * * * sudo -u shelter python3 /home/shelter/shelter-apps/scripts/score-profiles.py >> /home/shelter/logs/score-profiles.log 2>&1
```

---
*Generated by /home/shelter/scripts/health-check.sh*
