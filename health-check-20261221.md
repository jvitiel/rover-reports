# Weekly Health Check — 2026-12-21 10:00:01 UTC

## Verdict

🟡 **3 informational note(s):**
- ℹ️ DB: table active_sessions is empty
- ℹ️ DB: table ambient_noise_log is empty
- ℹ️ DB: table volunteer_social_active is empty

---

## System

| Metric | Value |
|--------|-------|
| Uptime | up 9 weeks, 6 days, 12 hours, 13 minutes (since 2026-10-12 21:46:48) |
| Memory | 1501MB / 3915MB used (2414MB available, 38%) |
| Swap | 230MB / 511MB (45%) |
| Disk | 48G / 79G (65%, 27G free) |
| Load avg | 0.00 0.00 0.00 (2 CPUs) |

## Network

| Check | Value |
|-------|-------|
| Unexpected public ports | none |
| SSH password auth | no |
| UFW firewall | Status: active |
| TLS cert expires | 39 days (Jan 30 08:58:29 2027 GMT) |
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
rover    2281936  0.7 11.7 54726736 469968 ?     Ssl  Dec20  14:59 openclaw
shelter  2300516  0.0  3.8 22379616 155376 ?     Sl   Dec20   0:03 node
shelter  2173945  0.1  3.7 39642916 151704 ?     Sl   Dec19   2:39 2.1.353-c6b40d2
shelter  2073907  0.2  3.3 22410280 135432 ?     Ssl  Dec18   7:49 node
shelter  2097689  0.0  3.2 39634716 129188 ?     Sl   Dec19   2:52 2.1.353-c6b40d2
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
| activity_archive | 39821 |
| adoptable_status_snapshot | 335 |
| adopter_preferences | 52 |
| adoption_applications | 395 |
| ambient_noise_log | 0 |
| animal_bio_drafts | 66 |
| animal_bios | 885 |
| animal_bios_history | 1499 |
| animal_media | 4432 |
| animal_metadata | 1790 |
| behavior_notes | 189 |
| daily_activities | 1247 |
| daily_feeding | 325 |
| dashboard_events | 32 |
| dashboard_stories | 12 |
| featured_rotation_queue | 286 |
| featured_rotation_state | 1 |
| featured_slots | 6 |
| feeding_archive | 49282 |
| feeding_audit | 38508 |
| followup_eval_audit | 3 |
| intake_alert_recipients | 3 |
| matcher_audit | 3583 |
| overnight_intakes | 13 |
| profile_quality_scores | 188 |
| searcher_daily_metrics | 239 |
| sm_push_audit | 36 |
| staff_notifications | 7 |
| volunteer_commitments | 7 |
| volunteer_declines | 10 |
| volunteer_social_active | 0 |
| volunteer_social_log | 6 |
| volunteer_timeclock | 1800 |
| volunteers | 664 |
| wellbeing_alerts | 204549 |
| **DB file size** | **112.1MB** |

## Scheduler Freshness

| Scheduler | Latest | Stale | Weight |
|-----------|--------|-------|--------|
| Feeding archive (midnight ET) | 2026-12-19 | 2d | CRITICAL |
| Activity auto-close (23:55 ET) | 2026-12-20 | 1d | CRITICAL |
| SM photo sync (2am ET) | 2026-12-21 07:00:02 | 2h | CRITICAL |
| Adoptable check (9am ET) | 2026-12-20T14:00:00.535Z | 20h | CRITICAL |
| Generic bio (9:30am ET) | 2026-12-20T13:30:00.461Z | 0d | INFORMATIONAL |
| Searcher snapshot (00:10 ET) | 2026-12-20 | 1d | INFORMATIONAL |

## Backups

| Tier | Count | Most Recent |
|------|-------|-------------|
| weekly-*.tar.gz | 15 | weekly-20261221.tar.gz |
| data-*.tar.gz | 17 | data-20261221-031501.tar.gz |
| shelter-*.db | 17 | shelter-2026-12-21.db |
| media-*.tar.gz | 6 | media-20261220.tar.gz (1d ago) |
| Ad-hoc (non-tiered) | 15 | 174.7MB total |

## Grok Resumption

| Check | Value |
|-------|-------|
| grok_imagine video count | 493 |
| Prior count (state file) | 493 |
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

Schedules and program names only.

### Root
```
0 3 * * * /usr/local/sbin/4lg/backup-sqlite.sh
0 9 * * 1 /usr/local/sbin/4lg/weekly-error-summary.sh
30 2 * * 0 /usr/local/sbin/4lg/staging-sync.sh
15 3 * * * /usr/local/sbin/4lg/backup-data.sh
30 3 * * * /usr/local/sbin/4lg/backup-weekly.sh
45 3 * * 0 /usr/local/sbin/4lg/backup-media.sh
0 8 * * * /usr/local/sbin/4lg/rover-reports-prune.sh
5 * * * * curl POST
0 10 * * 1 /usr/local/sbin/4lg/health-check.sh
40 2 * * 0 /usr/sbin/runuser find mv
45 2 * * 0 systemctl
30 4 * * * /usr/local/sbin/4lg/nightly-heartbeat.sh
```

### Rover
```
*/15 * * * * /home/rover/scripts/memory-snapshot.sh
0 4 * * * /home/rover/scripts/screenshots-retention.sh
0 6 * * * sudo python3 /home/shelter/shelter-apps/scripts/score-profiles.py
```

---
*Generated by /usr/local/sbin/4lg/health-check.sh*
