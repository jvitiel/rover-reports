# Theme Page Layout — Read-Only Diagnosis

**Date:** 2026-12-20 01:01 UTC
**Scope:** Read-only. Nothing changed.

---

## 1. page.php — Full Contents

```php
<?php
/**
 * The template for displaying all pages
 *
 * @package FourLegsGood
 */

get_header();
?>

<main id="primary" class="site-main">
    <?php
    while (have_posts()) :
        the_post();
        the_content();
    endwhile;
    ?>
</main>

<?php
get_footer();
```

No partials — `page.php` is self-contained. It calls `get_header()`, opens `<main id="primary" class="site-main">`, outputs `the_content()`, then `get_footer()`.

The other page templates (page-events.php, page-stories.php) use the identical `<main id="primary" class="site-main">` wrapper. There is no `page-adopt.php` — Adopt uses the default `page.php` with block content.

---

## 2. .site-main Width/Centering + Padding

```css
/* style.css line 436 */
.site-main {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 var(--spacing-md, 2rem);
}
```

Breakout variants for block content:

```css
/* line 443 */
.site-main .alignfull {
    width: 100vw;
    max-width: 100vw;
    margin-left: calc(50% - 50vw);
    margin-right: calc(50% - 50vw);
}

/* line 451 */
.site-main .alignwide {
    max-width: 1100px;
    margin-left: auto;
    margin-right: auto;
}

/* line 458 — inner container inside alignfull blocks */
.site-main .alignfull > .wp-block-group__inner-container,
.site-main .alignfull > .wp-block-cover__inner-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 var(--spacing-md, 2rem);
}
```

**Key point:** `.site-main` itself has `margin: 0 auto` (centered) and `max-width: 1200px`, but **no `margin-top` or `padding-top`**. The header clearance comes from the first child element, not from `.site-main`.

---

## 3. Fixed Header & Header Clearance

### Header is `position: fixed`

```css
/* style.css line 68 */
.site-header {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 100;
    background: rgba(250, 247, 244, 0.92);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-bottom: 1px solid rgba(0, 0, 0, 0.06);
    transition: all 0.3s;
}
```

### Header height: **52px**

```css
/* line 70 */
.nav-inner {
    max-width: var(--max-width);
    margin: 0 auto;
    padding: 0 var(--spacing-md);
    display: flex;
    align-items: center;
    justify-content: space-between;
    min-height: 52px;
}
```

### How normal pages clear the header

There is **no global `body` or `.site-main` padding-top**. Instead, **every page's first visible element** carries `margin-top: 52px`. The theme has three patterns:

| Pattern | CSS selector | Rule |
|---------|-------------|------|
| Homepage hero | `.hero` (line 108) | `margin-top: 52px` |
| Subpage hero | `.page-hero` (line 123) | `margin-top: 52px` |
| Block-editor hero-split | `.hero-split` (line 595) | `margin-top: 52px` |

Admin-bar adjustments add 32px (desktop) or 46px (mobile ≤782px):

```css
/* line 51–59 */
body.admin-bar .site-header { top: 32px; }
body.admin-bar .page-hero,
body.admin-bar .hero { margin-top: calc(52px + 32px); }

@media screen and (max-width: 782px) {
    body.admin-bar .site-header { top: 46px; }
    body.admin-bar .page-hero,
    body.admin-bar .hero { margin-top: calc(52px + 46px); }
}
```

### Why careers content is cut off

`page-careers.php` uses `<main id="careers-main" class="careers-page">` — it does **not** use `.site-main`, and it has no `.page-hero`, `.hero`, or `.hero-split` as its first child. There is nothing providing the 52px top offset, so the content slides under the fixed header.

---

## 4. Standard Container Opening — Block-Editor Pages

Every non-homepage subpage (Adopt, About, Events, Stories, etc.) opens its block content with an `alignfull` hero-split:

```html
<!-- wp:columns {"align":"full","className":"hero-split"} -->
<div class="wp-block-columns alignfull hero-split">
  <!-- wp:column {"width":"50%","style":{"color":{"background":"#2C2825"}}} -->
  <div class="wp-block-column has-background" style="background-color:#2C2825;flex-basis:50%">
    <!-- wp:heading {"level":1,"textColor":"white"} -->
    <h1 class="wp-block-heading has-white-color has-text-color">Page Title</h1>
    <!-- /wp:heading -->
    <!-- wp:paragraph {"textColor":"white"} -->
    <p class="has-white-color has-text-color">Subtitle text.</p>
    <!-- /wp:paragraph -->
  </div>
  <!-- /wp:column -->
  <!-- wp:column {"width":"50%"} -->
  <div class="wp-block-column" style="flex-basis:50%">
    <!-- hero image -->
  </div>
  <!-- /wp:column -->
</div>
```

The `.hero-split` class provides:
```css
.hero-split {
    min-height: 350px;
    margin: 0;
    margin-top: 52px; /* Fixed header offset */
    gap: 0 !important;
}
```

---

## Summary — What page-careers.php Needs

1. **Header clearance:** The `<main>` or its first child needs `margin-top: 52px` (or use class `.site-main` which is the standard wrapper, though it alone doesn't have margin-top either — the hero element carries it).

2. **Container width:** Either use class `site-main` (gets `max-width: 1200px; margin: 0 auto; padding: 0 2rem`), or replicate that in `.careers-page` / `.careers-inner`.

3. **The simplest fix:** Change `<main id="careers-main" class="careers-page">` to `<main id="primary" class="site-main careers-page">` and add `margin-top: 52px` (plus admin-bar adjustments) to either `.careers-page` or `.careers-inner` in `careers.css`. Alternatively, add a `.page-hero` banner as the first element (matching the other subpages), which already carries the 52px offset.
