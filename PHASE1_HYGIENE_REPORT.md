# Phase 1: Public Website Hygiene Report

**Branch:** `feat/phase1-hygiene` (branched from `feat/emerald-gold-redesign`; production untouched; not deployed)  
**Pre-Phase 1 Backup:** `scratch/backup-pre-phase1.zip` (`875,258` bytes)  
**Date:** 2026-12-24  

---

## 1. Changes Implemented
1. **Added `.vercelignore`:** Excludes `assets-backup/`, `qa-screenshots/`, `*.md`, `*.zip`, and `.git/` from public Vercel deployments.
2. **Safe `/clinic.html` → `/` `301` Redirect & Sitemap Cleanup:**
   - Added `"redirects": [{ "source": "/clinic.html", "destination": "/", "statusCode": 301 }]` in `vercel.json`.
   - Updated `sitemap.xml` to list only the canonical root `https://sriguruamardassclinic.com/`.
   - Tightened `Content-Security-Policy` `connect-src` in `vercel.json` and `_headers` to `'self'`.
3. **Font Loading & CLS Fix (`CLS: 0.298` → `0` on Mobile):**
   - Added `<link rel="preload" as="style">` for Google Fonts plus metric-matched `@font-face` fallbacks (`Fraunces Fallback` & `Jakarta Fallback`) in `clinic.html` and `index.html`.
   - Fixed `.topbar` wrapping shift on mobile (`white-space: nowrap; overflow: hidden; text-overflow: ellipsis` on `#openText`) so updating IST clinic status never pushes `<main>` downward.

---

## 2. Post-Implementation Test Results

### Google Lighthouse (Measured)
| Category | Mobile | Desktop |
|---|---:|---:|
| **Performance** | **99** | **100** |
| **Accessibility** | **97** | **97** |
| **Best Practices** | **100** | **100** |
| **SEO** | **100** | **100** |

- **Mobile CWV:** FCP `1.5 s` · LCP `1.5 s` · TBT `70 ms` · **CLS `0`** · Speed Index `1.6 s`
- **Desktop CWV:** FCP `0.3 s` · LCP `0.6 s` · TBT `0 ms` · CLS `0.017` · Speed Index `0.6 s`

### Playwright Multi-Viewport & Functional QA
- **Viewports (`360×800`, `390×844`, `430×932`, `768×1024`, `1024×768`, `1440×900`):** **0 horizontal overflow**, all **19** service cards rendered.
- **Language Toggle (`EN`, `ਪੰਜਾਬੀ`, `Both`):** **PASS** (`0` overflow).
- **Functional Checks:** Service search (`liver psoriasis`), `Enquire on WhatsApp →` (`8054410889`), Copy Address (`copyMsgVisible: true`), Click-to-load Map, Lightbox (`Enter`, `Tab`, `Escape`), Legal Modal (`Tab`, `Escape`), Ask Me panel, and Mobile Drawer all **PASS**.
- **Errors:** **0** console errors, **0** JS page errors, **0** failed network requests.
