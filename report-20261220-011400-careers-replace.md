# Careers Theme Files Replacement Report

**Date:** 2026-12-20 01:14 UTC
**Scope:** Replaced 3 files in 4lg-theme on SiteGround. No other changes.

---

## Step 0 — SHA-256 Verification of Received Files

| File | Expected | Received | Match |
|------|----------|----------|-------|
| page-careers.php | 04faaa65...db6ae6 | 04faaa65af3ec4b04f029a863893ce48f146d8cfd57716e96eeec76b40db6ae6 | ✅ |
| careers.js | 3e1c6d82...72981 | 3e1c6d825f672d705bc83e90e0dcd92ef6e9df4e7f57078b14d3318d06972981 | ✅ |
| careers.css | 67c89b9c...91bf3d | 67c89b9cfc6e31ecdd85a3076af406e4af7242550f3a0165da2efe208591bf3d | ✅ |

## Step 1 — Backups

```
page-careers.php.bak-20261220-011343
js/careers.js.bak-20261220-011343
css/careers.css.bak-20261220-011343
```

## Step 2 — Upload + Remote Verification

All 3 remote SHA-256 checksums match source. ✅

## Step 3 — Syntax Check

`php -l page-careers.php`: No syntax errors detected. ✅

## Step 4 — Cache Purge

`wp sg purge`: Dynamic cache purged successfully. ✅

## Step 5 — Served Output Verification

| Check | Result |
|-------|--------|
| HTTP status | **200** ✅ |
| robots meta | `<meta name="robots" content="follow, noindex"/>` ✅ |
| `class="site-main"` present | Yes ✅ |
| `id="careers-form"` present | Yes ✅ |

## Changes in This Update

- **page-careers.php:** `<main>` now uses `class="site-main careers-page"` (was `class="careers-page"`) — picks up theme's standard `max-width: 1200px` centering.
- **careers.css:** Added `margin-top: 52px` on `.careers-page.site-main` to clear the fixed header, with admin-bar calc adjustments. Job cards restyled as collapsible accordions.
- **careers.js:** Job cards render as WAI-ARIA accordion (collapsed by default, `aria-expanded` toggle).
