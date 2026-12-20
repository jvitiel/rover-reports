# Careers Theme Files Placement Report

**Date:** 2026-12-19 19:00 ET (00:00 UTC Dec 20)
**Target:** SiteGround theme `4lg-theme` at `ssh.johnv80.sg-host.com:18765`
**Theme path:** `/home/customer/www/johnv80.sg-host.com/public_html/wp-content/themes/4lg-theme/`

---

## Step 0 — SHA-256 Verification of Received Files

All 4 checksums match the provided values:

| File | Expected SHA-256 | Received SHA-256 | Match |
|------|------------------|------------------|-------|
| page-careers.php | d06af916...81de22 | d06af9164900c640913298e74710c10cc18afc1d13304788ed30b3a53581de22 | ✅ |
| careers.js | 13c57e18...89937 | 13c57e18fd32a43eb8877f81fd1038fa27a72034109f731ae32d8cdf16c89937 | ✅ |
| careers.css | cf543d0f...39cf2 | cf543d0fbef776153c3acfda30f9cafd9826058d34e3112a4d21bd5565639cf2 | ✅ |
| functions-careers-snippet.php | 1dffa2a4...0a30d | 1dffa2a47eed8ba0fde931019bff84cf7092e9d8bce600a8a7029f28cd1f330d | ✅ |

---

## Step 1 — Backup

```
functions.php.bak-20261220-000059 (70,406 bytes)
```

Backup created successfully in the theme directory.

---

## Step 2 — File Placement & Remote Verification

Files placed:
- `page-careers.php` → theme root
- `js/careers.js` → theme `js/` directory
- `css/careers.css` → theme `css/` directory (directory already existed)

**Remote SHA-256 verification (all match source):**

| File on SiteGround | SHA-256 | Match |
|---------------------|---------|-------|
| page-careers.php | d06af9164900c640913298e74710c10cc18afc1d13304788ed30b3a53581de22 | ✅ |
| js/careers.js | 13c57e18fd32a43eb8877f81fd1038fa27a72034109f731ae32d8cdf16c89937 | ✅ |
| css/careers.css | cf543d0fbef776153c3acfda30f9cafd9826058d34e3112a4d21bd5565639cf2 | ✅ |

---

## Step 3 — functions.php Enqueue Block

- Confirmed functions.php does NOT end with `?>` — appended at end of file.
- Stripped leading `<?php` from snippet before appending.
- Added a blank separator line before the block.
- Appended 53 lines (comment block + `flg_enqueue_careers_assets()` function + `add_action` hook).
- **`php -l functions.php`: No syntax errors detected.** ✅

The appended block configures `window.flg_careers` with:
- `host` → `https://careers-pilot.4lgshelterapp.duckdns.org` (sandbox)
- `jobsPath` → `/api/public/jobs`
- `applyPath` → `/api/careers/apply`
- `formVersion` → `1`

Enqueue is scoped to `is_page_template('page-careers.php')` only — no site-wide impact.

---

## Step 4 — Template Verification

- **`php -l page-careers.php`: No syntax errors detected.** ✅
- **Template Name header present:** Line 3: `* Template Name: Careers` ✅

---

## Summary

| Step | Description | Result |
|------|-------------|--------|
| 0 | SHA-256 of received files | ✅ All 4 match |
| 1 | Backup functions.php | ✅ .bak-20261220-000059 |
| 2 | Place 3 files + remote SHA-256 | ✅ All 3 match |
| 3 | Append enqueue block + php -l | ✅ No syntax errors |
| 4 | Template header + php -l | ✅ Clean |

**All steps passed. No WordPress pages created or published. No other files modified.**

Next step (separate prompt): create the WordPress page using the "Careers" template, set noindex, and do NOT add menu/footer links until go-live flip.
