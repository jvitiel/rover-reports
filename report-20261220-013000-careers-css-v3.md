# Careers CSS v3 Replacement Report

**Date:** 2026-12-20 01:28 UTC
**Scope:** Replaced 1 file (`css/careers.css`) in 4lg-theme on SiteGround. No other changes.

---

## Step 0 — SHA-256 Verification

| Check | Hash | Match |
|-------|------|-------|
| Expected | 802e9c24d8cad0bbeacac7bd3ab78df561d46a71833292d0188d7adc7f6b733f | — |
| Received (local) | 802e9c24d8cad0bbeacac7bd3ab78df561d46a71833292d0188d7adc7f6b733f | ✅ |
| Placed (remote) | 802e9c24d8cad0bbeacac7bd3ab78df561d46a71833292d0188d7adc7f6b733f | ✅ |

## Step 1 — Backup

```
css/careers.css.bak-20261220-012819
```

## Step 2 — Upload

Overwritten via SCP. Remote SHA-256 verified. ✅

## Step 3 — Cache Purge

`wp sg purge`: Dynamic cache purged successfully. ✅

## Step 4 — Served Output

- **HTTP status:** 200 ✅
- **Robots meta:** `<meta name="robots" content="follow, noindex"/>` ✅

## What Changed (v2 → v3)

- Switched from hardcoded colors (#2e7d32 green, #b00020 red) to theme design tokens (`var(--color-brand)`, `var(--color-charcoal)`, `var(--color-stone)`, `var(--color-rose)`, etc.) with fallbacks matching current theme values
- Buttons now use brand orange (`var(--color-brand, #c4753b)`) instead of green, matching the rest of the site
- Font families reference theme tokens (`var(--font-display)`, `var(--font-body)`)
- Added focus-visible outlines using brand color
- Added hover states on buttons and accordion toggles
- Fixed process-prose list padding (`.careers-page ul:not(.career-list)`)
- Refined border colors, border-radius, and spacing to match theme aesthetic
- Thank-you box and applying-for indicator use brand-glow warm tone instead of green
