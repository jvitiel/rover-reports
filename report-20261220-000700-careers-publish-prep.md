# Careers Page Publish Prep — Read-Only Diagnosis

**Date:** 2026-12-20 00:07 UTC
**Scope:** Read-only. Nothing changed.

---

## 1. Rank Math

### Installed version

```
1.0.284
```

### Per-post robots meta key

**Confirmed: `rank_math_robots`** — grep of the sitemap module shows this key used throughout (class-sitemap.php, class-post-type.php, class-taxonomy.php, class-author.php).

### Storage format

The value is a **PHP serialized array** of robot directive strings. For noindex, importers store it as:

```php
update_post_meta( $post_id, 'rank_math_robots', ['noindex'] );
```

Via wp-cli, the equivalent is:

```bash
wp post meta update <ID> rank_math_robots --format=json '["noindex"]'
```

**No existing page or post on this site has `rank_math_robots` set at all** — the DB query returned zero rows. So there is no live example to show verbatim. The Home page (ID 14) only has `rank_math_description` and `rank_math_internal_links_processed`.

### Sitemap exclusion behavior

**A noindex'd post is automatically excluded from the Rank Math sitemap.** The sitemap SQL queries explicitly filter:

```sql
WHERE (
    ( pm.meta_key = 'rank_math_robots' AND pm.meta_value NOT LIKE '%noindex%' ) OR
    pm.post_id IS NULL   -- no robots meta set = use global default (index)
)
```

So setting `rank_math_robots` to `["noindex"]` is sufficient to exclude a page from the sitemap. No additional step needed.

**Separate per-post sitemap exclusion key also exists:** `rank_math_exclude_sitemap` (found in class-post-type.php lines 284–325). This is an independent "exclude from sitemap even if indexed" toggle, but we don't need it — noindex alone handles both the meta tag and sitemap exclusion.

---

## 2. Sitemap URLs

| URL | HTTP Status |
|-----|-------------|
| https://www.fourlegsgoodnynj.org/sitemap_index.xml | **200** ✅ |
| https://www.fourlegsgoodnynj.org/page-sitemap.xml | **200** ✅ |

---

## 3. Polylang

### Default language

```
default_lang => 'en'
```

(From `wp option get polylang`)

### Language taxonomy terms

| term_id | name | slug | count |
|---------|------|------|-------|
| 3 | English | en | 39 |
| 6 | Español | es | 36 |

### How a page's language is stored

Language is stored as a **taxonomy term assignment** in the `language` taxonomy. Example for page 14 (Home):

```
term_id: 3  name: English  slug: en  taxonomy: language
```

### WP-CLI command to set a page's language to English

```bash
wp post term set <ID> language en --by=slug
```

### Does creating a page auto-create a Spanish translation?

**No.** Polylang settings show:
- `media_support` → `false`
- `browser` → `false` (no browser-based language redirect)
- `post_types` synced: only `shelter_story` and `shelter_event` (not `page`)
- The `sync` array covers meta/date/template sync for *linked translations*, not auto-creation

Creating a single English page will NOT auto-create an empty Spanish translation. Translations are manually linked in Polylang.

---

## 4. Slug availability

```bash
wp post list --post_type=page --name=careers --format=table
```

**Result: empty** — no page or post uses the slug `careers`. The slug is available.

Full published page list confirms no conflicts:

```
ID   post_title                        post_name
391  Declaración de Accesibilidad      accesibilidad
385  Accessibility Statement           accessibility
390  Términos de Servicio              terminos-de-servicio
384  Terms of Service                  terms-of-service
389  Política de Privacidad            politica-de-privacidad
383  Privacy Policy                    privacy-policy
335  Home - Español                    home-espanol
14   Home                              home
341  Eventos                           eventos
13   Events                            events
343  Historias Felices                  historias-felices
12   Happy Tails                       stories
349  Programa TNVR                     programa-tnvr
11   TNVR Program                      tnvr
347  Refugio Animal RG CARES           refugio-animal-rg-cares
10   RG CARES Animal Shelter           rg-cares
337  Acerca de Four Legs Good          acerca-de-four-legs-good
9    About Four Legs Good              about-us
345  Cómo Ayudar                       como-ayudar
...
```

---

## Summary for the publish step

To create the careers page safely:

1. `wp post create --post_type=page --post_title="Careers" --post_name=careers --post_status=publish --page_template=page-careers.php`
2. `wp post term set <ID> language en --by=slug`
3. `wp post meta update <ID> rank_math_robots --format=json '["noindex"]'`
4. Do NOT add menu/footer links or remove noindex until go-live flip.
5. SiteGround cache purge after publish (John via SG Optimizer UI).
