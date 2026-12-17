# DevArt Gallery for Joomla

Professional image gallery package for Joomla 6, designed for editorial, news, magazine, and high-performance websites.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-1.3.4-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-red)

---

## Overview

DevArt Gallery is a modern Joomla 6 gallery package for stable image gallery management, legacy gallery compatibility, migration workflows, and lightweight frontend rendering.

It is designed for editorial, magazine, newspaper, portal, and high-traffic Joomla websites that need a clean, secure, reliable, and migration-friendly gallery workflow without unnecessary frontend bloat.

Version **1.3.4** fixes fresh-install schema migration warnings by loading schema helpers before migrate when the component namespace is not autoloaded yet.

Built specifically for Joomla 6 and PHP 8.3+. Also smoke-tested on Joomla 7.0.0-alpha1-dev; official support remains Joomla 6+ only.

---

## What's New in 1.3.4

- Fresh install schema migration loads `GallerySchemaHelper`, `IndexSchemaHelper`, and `TaxonomySchemaHelper` via `require_once` before use
- Removes class-not-found / schema migration failed warnings on clean install
- `preflight()` still does not preload schema helpers, so updates keep the new helper definitions for the request

---

## What's New in 1.3.3

- All Galleries ignores array `start` / `limitstart` query values instead of HTTP 500 (GL-01)
- Single gallery ignores array `id` and falls back to the menu gallery id instead of HTTP 500 (GL-02)
- `GalleryResolver` path/`type` `whereIn()` binds use `ParameterType::STRING` (P2)
- Database queries use `createQuery()` instead of deprecated `getQuery(true)` (GL-03)
- Site `InputHelper::intOrZero()` with PHPUnit coverage for scalar request normalization

---

## What's New in 1.3.2

- First-party code licensed under GNU GPL version 3 or later (`GPL-3.0-or-later`)
- Full GPL-3.0 license text shipped in the package ZIP and every inner extension ZIP
- GitHub repository renamed to `devart-gallery`; update/info/changelog URLs updated
- Administrator dashboard external hubs: GitHub, JED, and Demo, plus support note

---

## What's New in 1.3.1

- Thin Rating host plugin `plg_content_devartgalleryrating` on gallery detail (`com_devartgallery.item`)
- Site `RatingHostHelper` dispatches `onContentAfterDisplay` for managed galleries only (`id > 0`)
- Panel gated by Rating Settings **Enable Gallery** (default Off); soft-fail if Rating is missing
- Managed gallery delete notifies Rating `purgeForItem`
- Installer enables the host on first install only (preserves enabled state on update)

Requires `com_devartrating` **1.0.38+**. Legacy path-only galleries (`id` 0) are not rateable. Stars do not appear on All Galleries, modules, or `{gallery}` shortcodes.

---

## What's New in 1.3.0

- Flat gallery **Categories** and **Tags** (admin CRUD, Manage Photos assignment, All Galleries / module filters)
- Stronger **ACL** for Categories/Tags mutations (no `core.manage` bypass)
- SEO / routing: native HTTP 404, canonical slug 301, dedicated menu bare routes, lightbox accessibility
- Upload reports selected/uploaded counts and grouped skip reasons
- Cache correctness: versioned `?v=` URLs; incomplete-thumb exclusion without wiping unrelated cache groups
- Performance indexes and safer thumbnail / gallery-tag mapping behaviour
- Safer administrator error toasts (no raw filesystem/SQL paths)
- Fifteen packaged locales (en-GB curated; el-GR curated; others English-fallback parity)

Image-level tags (per photo) remain backlog.

---

## What's New in 1.2.9

- Manage Photos keeps the current page after Save text (alt/caption), cover changes, and bulk delete
- Admin photos-per-page default is owned by Gallery Options (default 50; no longer follows Global `list_limit`)
- Gallery cover photo: choose a photo, or keep the default folder icon (All Galleries + module Galleries layout)
- Save text / cover no longer redirect to the component dashboard

---

## What's New in 1.2.8

- All Galleries menu: optional **Include legacy galleries** (default No; active first, then legacy)
- All Galleries pagination with configurable page size (12–100, default 48)
- Legacy catalog links open by path under the same menu Itemid
- Menu field labels in all packaged locales
- Removed the silent 200-row hard cap on the All Galleries listing

Catalog order: active → legacy; managed galleries use admin ordering; title is the tie-breaker.

After install/update: existing All Galleries menu items stay active-only until Include legacy is enabled.

---

## What's New in 1.2.7

- Folder image scans match uppercase extensions (`.JPG`, `.PNG`) on case-sensitive filesystems
- Frontend on-demand thumbnail creation refuses oversized decodes that would exceed memory (falls back to original URL)
- Large folder galleries read metadata only for the display-limited file set
- All Galleries / module gallery links reuse listing aliases (no per-row alias query)
- GalleryResolver uses fewer path lookups with per-request memoization
- Crop thumbs skip `getimagesize` for dimensions; stem uniqueness uses one scandir per directory per request
- Component params read via `ComponentHelper` (no raw `#__extensions` queries)

After install/update: normal use. Optional: run **Tools → Prewarm thumbnails** once if you wiped thumb cache.

---

## What's New in 1.2.6

- Module layout **Scatter**: organic table-style photo prints (tilt, density, frame, shadow; limit 3–16, default 6)
- Print size follows the effective thumbnail width (e.g. Settings **400**)
- Each print keeps the real thumb/source aspect ratio — no forced portrait crop on landscape images
- Defaults tuned for mid spacing (density 22, tilt 50)

After install/update: choose layout **Scatter** on a module. For mixed portrait/landscape galleries, prefer thumbnail mode **Width only**. Existing module instances may keep older Density values — set **22** for the new mid spacing.

---

## What's New in 1.2.5

- Atomic unique upload filenames (`fopen` exclusive create) and release of empty claim files on failed processing
- Index rebuild upserts first, then deletes orphans (no wipe-first empty window)
- Bulk photo delete removes DB rows only after confirmed filesystem unlink
- Tools Prewarm / stale cleanup walk galleries by id cursor (no hard 500-gallery ceiling)
- Thumbnail names include original extension + short source identity (replacements and same-stem different extensions no longer share a stale cache entry)
- Cleanup preserves uppercase source extensions on case-sensitive filesystems; unreachable thumbs cleaned with a 24h grace period
- Same-hash legacy thumb adoption (mtime-safe); concurrent create lock; Options `frontend_thumb_create_budget`

After install/update: run **Tools → Prewarm thumbnails**, then **Cleanup** (or leave the weekly Scheduled Task enabled). Module size overrides use separate cache folders and need a page view or Prewarm to fill.

---

## What's New in 1.2.4

- Namespaced `plg_task_devartgallery` with auto-created weekly Scheduled Task for stale thumb retention
- Per-image alt text and caption (admin + frontend / module / content plugin)
- Shared thumbnail path helpers; expanded PHPUnit coverage
- Transparent PNG watermark opacity; JPEG EXIF orientation with memory guard
- Component admin manifest renamed to `devartgallery.xml` (fixes Joomla Database “One Problem”)
- CSRF/post-only admin mutations, thumb prewarm tooling, and related hardening from the 1.2.4 cycle

After install/update: run **Tools → Prewarm thumbnails** and confirm the weekly Scheduled Task is enabled.

---

## What's New in 1.2.3

- Frontend menu lookup no longer filters by `MenuItem::client_id`
- Avoids PHP 8.x `Undefined property … client_id` warnings from `AbstractMenu::getItems()`

---

## What's New in 1.2.2

- Replaced deprecated `AbstractView::get()` with direct model calls in all site/admin HtmlView classes (scheduled removal in Joomla 7.0)
- Replaced `Table::getDbo()` with `getDatabase()`; `Factory::getCache()` with `CacheControllerFactoryInterface`; `Factory::getDate()` with CMS `Date`
- Models use `Factory::getApplication()->getInput()` instead of public `$app->input`
- Admin controllers keep BaseController `$this->input` / `$this->app` (correct Joomla 6 controller API)

---

## What's New in 1.2.1

- Module layout **Galleries (folder grid)**: all published active galleries as folder icon + title
- Frontend menu type **All Galleries** (`view=galleries`) as catalog and SEF routing parent
- Settings: **All Galleries menu item** (`canonical_menu_item`) binds listing Itemid for gallery URLs
- Gallery links route under the listing menu (`/menu-alias/{id}-{alias}`); Home Itemid no longer drops gallery id

---

## What's New in 1.2.0

- Administrator **Tools** hub with dedicated **Settings** (Frontend Display + Thumbnail Cache)
- Settings hover styles: zoom, rise, color overlay (colour/opacity), drop shadow, border
- Module layouts: **Slider**, **Showcase panels**, **Stage** (plus Default grid inheriting Settings)
- Module thumb override, Full width, Gallery Display tab; Slider/Stage dedicated image limits
- Options Paths: Joomla Media folder picker for Legacy and Active directories
- Path normalisation for Media picker values; Use Global thumb mode fully inherits Settings
- Full language packs regenerated for all supported locales (machine translation; Greek curated)

---

## What's New in 1.1.5

- Thumbnail mode **Width only (proportional height)** for masonry-friendly thumbnail cache
- Thumbnail Mode options simplified to Fixed size and Width only
- Existing galleries inherit Component Options again (baked-in thumb copies cleared once on update)
- Thumbnail media cache cleared once during that inheritance repair
- Gallery menu items default to **Use Global** for Display settings
- Fixed menu items baking `frontend_mode=normal` and blocking Options Masonry on the frontend

---

## What's New in 1.1.4

- Fixed Active gallery hub failing to open for upload, scan, and settings
- Fixed managed gallery materialization (`ParameterType::INTEGER` bind fix)
- Fixed Active galleries incorrectly shown as Legacy read-only
- Fixed upload and Scan Existing Photos `No Gallery Selected` / `Invalid request` errors
- Fixed legacy gallery photo pagination
- Fixed Joomla 6 `Folder::files()` fatal on legacy photo lists
- Fixed upgraded sites with legacy required `relative_path` column
- Fixed empty gallery alias fallback for upload filenames
- Galleries Index no longer opens gallery edit links

---

## What's New in 1.1.3

- Follow-up hotfix for sites that updated to an early 1.1.2 build before schema and Active index rebuild fixes were complete
- Consolidates galleries/index schema migration hardening and Active index rebuild fixes
- Active index rebuild indexes first-level folders on disk even when managed gallery rows cannot be created yet
- Improved Active directory path resolution and clearer zero-result diagnostics
- Recommended update for all 1.1.2 installations; run **Rebuild Active Index** once after update

---

## What's New in 1.1.2

- Added installer migration for the missing `galleries.description` column
- Fixed administrator Galleries view error: `Unknown column 'g.description' in 'SELECT'`
- Hardened schema migration with preflight execution and fallback ALTER statements

---

## What's New in 1.1.1

- Administrator Dashboard rebuilt with Slider-style action cards (New Gallery, Galleries, Options)
- Galleries Index remains as a secondary action above stats and info panels
- Eight new packaged languages: Czech, Dutch, Polish, Russian, Ukrainian, Japanese, Turkish, Chinese (Simplified)
- Fifteen locales total (including Greek, French, German, Spanish, Italian, Portuguese, and English)
- Offline Argos translation pipeline with placeholder-safe gap fill

---

## What's New in 1.1.0

- Administrator Galleries, Index, and Dashboard rebuilt to match DevArt Widgets
- Gallery hub with Overview, Photos, and Settings tabs
- Packaged languages: Greek, French, German, Spanish, Italian, Portuguese
- Package-only update channel (`pkg_devartgallery`) at repository root
- Security, ACL, upload, path, and pagination hardening
- Frontend safety caps for module and content plugin image rendering

---

## Features

### Active Managed Galleries

- Create and manage galleries from the Joomla administrator
- Upload JPG, PNG, and WEBP images
- Automatic optimized image processing
- Configurable output quality and resizing
- Strict filename sanitization
- Manage Photos interface with pagination
- Scan Existing Photos support
- Optional per-gallery watermark support
- Automatic gallery image indexing
- Publishing state management

### Tools and Settings

- Administrator Tools hub with Settings and Options cards
- Dedicated Settings for Frontend Display and Thumbnail Cache
- Options keep Paths & Migration, Upload Processing, thumbnail format/quality/retention, Uninstall, and Permissions
- Media folder pickers for Legacy and Active gallery directories

### Thumbnail Cache System

- Dedicated thumbnail cache architecture
- Separate thumbnail storage from original gallery images
- Per-gallery thumbnail settings with global defaults
- Automatic thumbnail generation for newly uploaded images
- On-demand thumbnail generation for existing galleries
- Thumbnail cache versioning and staged cleanup
- High-traffic and Cloudflare/CDN friendly

### Legacy Gallery Compatibility

- Read-only legacy gallery indexing
- Supports existing folder-based historical galleries
- Portable path-based gallery references
- Safe compatibility mode without modifying archive folders

### Shortcode Support

Legacy example:

`{gallery}oldgallery{/gallery}`

Active gallery examples:

`{gallery}galleries2/my-gallery{/gallery}`

`{devartgallery path="galleries2/my-gallery"}`

### Content Plugin, Editor Button, and Module

- Content plugin renders gallery shortcodes in articles
- Editor button inserts shortcodes from an indexed gallery picker
- Site module displays galleries in any module position
- Module layouts: Default grid (Settings inherit), Slider, Showcase panels, Stage, Scatter
- Normal Grid and Masonry for Default grid; lightweight popup viewer
- Optional module thumbnail size override; Full width display
- Image limits with safety caps; dedicated smaller limits for Slider, Stage, and Scatter

### Menu Item Integration

Create dedicated frontend gallery pages through Joomla menu items with SEF-friendly routing.

---

## Included Extensions

Install the package only. Do not publish standalone extension ZIPs.

- `com_devartgallery` — administrator component and frontend gallery view
- `mod_devartgallery` — frontend gallery module
- `plg_content_devartgallery` — article shortcode renderer
- `plg_editors-xtd_devartgallery` — editor button for gallery insertion
- `plg_task_devartgallery` — Scheduled Task plugin for stale thumbnail retention cleanup

All extensions update together through `pkg_devartgallery`.

---

## Requirements

- Joomla 6.0+
- PHP 8.3+

---

## Installation

1. Download `pkg_devartgallery_v1.3.4.zip` from [GitHub Releases](https://github.com/devartgr/devart-gallery/releases/tag/v1.3.4)
2. Go to `System → Install → Extensions`
3. Upload the package ZIP
4. Open `Components → DevArt Gallery`
5. Configure component options
6. Enable the content plugin, editor button plugin, and module if required

---

## Joomla Native Updates

DevArt Gallery uses Joomla native package updates only.

Update identity:

- Element: `pkg_devartgallery`
- Type: `package`

Update metadata:

- Update XML: https://raw.githubusercontent.com/devartgr/devart-gallery/main/update.xml
- Changelog: https://raw.githubusercontent.com/devartgr/devart-gallery/main/changelog.xml

Once installed, later updates appear under:

`System → Update → Extensions`

Existing sites should update through Joomla Update to **1.3.4**. After major thumbnail-related upgrades, open Tools → Settings, run Prewarm thumbnails once, then Cleanup (or leave the weekly Scheduled Task enabled).

---

## Recommended Workflow

### New Galleries

1. Configure Active Gallery Directory
2. Create a gallery and upload images
3. Thumbnails generate automatically on upload
4. Insert via article shortcode, module, or menu item

### Existing Active Galleries

1. Update to 1.2.0
2. Open Tools → Settings for Frontend Mode / Thumbnail Mode (menu Display defaults to Use Global)
3. Thumbnail cache regenerates on first frontend access after mode changes

### Legacy Migration

1. Configure Legacy Archive Directory
2. Rebuild Legacy Index
3. Keep existing shortcodes
4. Legacy galleries remain read-only in the administrator hub

---

## Security Highlights

- Joomla ACL permissions with custom actions
- CSRF protection for administrator actions
- Path traversal protection and hardened gallery path checks
- Upload size, dimension, and pixel-count validation
- Strict filename policy
- XSS-safe frontend rendering
- Keep Data on Uninstall option

---

## Performance

- Thumbnail cache system
- Lightweight frontend CSS/JS
- No jQuery or heavy frontend frameworks
- Pagination for photo management
- Controlled indexing operations
- Frontend image caps for module and content plugin
- Joomla Page Cache / Cloudflare friendly

---

## Compatibility

Supported:

- Joomla 6.x
- PHP 8.3+

Not supported:

- Joomla 3 / 4 / 5
- PHP 8.2 or earlier

---

## Current Version

**1.3.4**

Release: https://github.com/devartgr/devart-gallery/releases/tag/v1.3.4

Package SHA-256:

`3aa9ef433738034fdc6dfb53080eadbc363a9b2c3e9d3265e843dd60da7fa5ad`

---

## Author

Kostas Stathopoulos — DevArt  
https://devart.gr

Repository: https://github.com/devartgr/devart-gallery

---

## Disclaimer / Limitation of Liability

This software is provided "as is", without warranty of any kind.

DevArt shall not be held liable for any damages, data loss, downtime, security issues, or other problems resulting from the use or misuse of this software.

Users are responsible for testing the software in their own environment and maintaining proper backups before installation or upgrades.

Always test on a staging environment before using in production.

---

## License

GNU General Public License version 3 or later
