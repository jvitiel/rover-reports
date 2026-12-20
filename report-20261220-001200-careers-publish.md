# Careers Page Publish Report

**Date:** 2026-12-20 00:12 UTC
**Page ID:** 555
**URL:** https://www.fourlegsgoodnynj.org/careers/
**Status:** publish

---

## Steps Executed

| Step | Action | Result |
|------|--------|--------|
| 1 | Write content to /tmp/careers-content.html on SiteGround | ✅ 705 bytes |
| 2 | `wp post create --post_type=page --post_status=draft --post_title='Careers' --post_name='careers' --porcelain` | ✅ PID=555 |
| 3 | `wp post update 555 /tmp/careers-content.html` | ✅ Updated |
| 4 | `wp post meta update 555 _wp_page_template 'page-careers.php'` | ✅ Updated |
| 5 | `wp post meta update 555 rank_math_robots --format=json '["noindex"]'` | ✅ Updated |
| 6 | `wp post term set 555 language en --by=slug` | ✅ Set |
| 7 | `wp post update 555 --post_status=publish` | ✅ Published |
| 8 | `wp sg purge` | ✅ Dynamic cache purged |

---

## Verification Results

### 9a. HTTP 200 + noindex

- **HTTP status:** 200 ✅
- **Robots meta tag:**
```html
<meta name="robots" content="follow, noindex"/>
```
✅ `noindex` present.

### 9b. Sitemap exclusion

Grepped `https://www.fourlegsgoodnynj.org/page-sitemap.xml` for "careers" — **not found**. ✅

The page is excluded from the Rank Math sitemap because `rank_math_robots` contains `noindex`.

### 9c. Script/style scoping

| Check | Result |
|-------|--------|
| Homepage loads `js/careers.js`? | **No** (0 matches) ✅ |
| /careers/ loads `js/careers.js`? | **Yes** (1 match) ✅ |
| /careers/ loads `css/careers.css`? | **Yes** (1 match) ✅ |

The `is_page_template('page-careers.php')` guard in functions.php correctly scopes both assets.

### 9d. Certification sentence byte-match

Server canonical source: `/opt/careers-sandbox/app/careers.js` lines 54–56.

| Cert | Server source | Served page | Match |
|------|---------------|-------------|-------|
| cert_true_complete | `I certify that the information I've provided is true and complete to the best of my knowledge, and I understand that false or incomplete information may disqualify me or, if hired, result in dismissal.` | (identical) | ✅ |
| cert_contact_references | `I authorize Four Legs Good to contact the employers and references I provide to evaluate my application.` | (identical) | ✅ |
| cert_at_will | `I understand this application is not an offer or guarantee of employment, and that employment with Four Legs Good, if offered, is at-will — either party may end it at any time, with or without cause or notice.` | (identical) | ✅ |

**All three sentences match byte-for-byte.** Verified:
- Apostrophe in "I've" is U+0027 (both sides)
- Em-dash "—" is U+2014 / `e2 80 94` (both sides)
- `diff` of extracted text files: no differences

### 9e. Polylang

```
term_id: 3  name: English  slug: en  taxonomy: language
```
✅ English assigned. Only one page with slug `careers` exists (ID 555). No Spanish translation created.

### 9f. Page details

```
ID:          555
post_title:  Careers
post_status: publish
post_name:   careers
post_type:   page
```

---

## Summary

- **Page 555** published at https://www.fourlegsgoodnynj.org/careers/
- **noindex served** in `<meta name="robots">` ✅
- **Excluded from sitemap** ✅
- **Cert sentences byte-match** server canonical copy ✅
- **Assets scoped** to careers template only ✅
- **Language set** to English, no Spanish translation ✅
- **No menu, footer, widget, or setting changes made**
- **functions.php enqueue host remains sandbox** (`careers-pilot.4lgshelterapp.duckdns.org`)
