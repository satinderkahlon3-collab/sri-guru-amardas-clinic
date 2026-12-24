# Final Visual & Functional QA Audit Report

**Branch:** `feat/audit-phases-1-3` (production branch `main` untouched; not deployed)  
**Target:** `http://localhost:8080/` (`index.html` & `clinic.html`)  
**Date:** 2026-12-24  
**Tools Used:** Playwright Core (`1.x`) + Headless Google Chrome, Google Lighthouse CLI

---

## 1. Executive Summary & Final Launch Readiness Score
- **Final Launch Readiness Score:** **9.3 / 10 (Ready for Deployment after `YOUR-DOMAIN` cutover)**
- **Console Errors:** **0** (after adding inline SVG favicon)
- **Page / JS Runtime Errors:** **0**
- **Failed Network Requests:** **0**

---

## 2. Bugs Discovered & Fixed During QA
1. **Desktop Nav Bilingual Concatenation & Button Wrap (Fixed):**
   - *Found:* At `1440×900`, `.navlinks a` rendered English + Punjabi concatenated (`Homeਮੁੱਖ`, `Aboutਬਾਰੇ`) and caused `Book Appointment` to wrap onto 2 lines.
   - *Fix:* Hid `.navlinks a .pa` unless `body.lang-pa` is active and added `white-space: nowrap; flex: none` to `.site-nav .btn-primary`.
2. **Mobile `390×844` Header Crowding & Sticky Bar Padding (Fixed):**
   - *Found:* `.lang-switch` crowded `.brand-text` and `"WhatsApp"` in `.mobile-bar` sat tight against the pill edge.
   - *Fix:* Hid `.brand-text span` below `540px`, added `text-overflow: ellipsis` on `.brand-text b`, compacted `.lang-switch` buttons on mobile, and refined `.mobile-bar` font size/padding.
3. **`/favicon.ico` 404 Console Error (Fixed):**
   - *Found:* Browser logged `404 (File not found)` for `/favicon.ico`.
   - *Fix:* Added an inline SVG `<link rel="icon">` (`SG` monogram) in `<head>`.
4. **Empty `#lbImg` `src=""` Resolution (Fixed):**
   - *Found:* `<img id="lbImg" src="">` resolved to `http://localhost:8080/` on initial load.
   - *Fix:* Initialized `#lbImg` with a 1×1 transparent GIF data URI until `openLb()` sets the clicked photo `src`.

---

## 3. Pass / Fail Test Results

### Task 1: Multi-Viewport Responsiveness (Playwright + Headless Chrome)
| Viewport | Horizontal Overflow (`scrollWidth > innerWidth`) | Service Cards Rendered | Status |
|---|---|---|---|
| `360 × 800` (Small Mobile) | `false` (`360 <= 360`) | 17 | **PASS** |
| `390 × 844` (Mobile) | `false` (`390 <= 390`) | 17 | **PASS** |
| `430 × 932` (Large Mobile) | `false` (`430 <= 430`) | 17 | **PASS** |
| `768 × 1024` (Tablet) | `false` (`768 <= 768`) | 17 | **PASS** |
| `1024 × 768` (Small Desktop) | `false` (`1024 <= 1024`) | 17 | **PASS** |
| `1440 × 900` (Desktop) | `false` (`1440 <= 1440`) | 17 | **PASS** |

*Visual Screenshots Captured:*
- Desktop (`1440×900`): `qa-screenshots/home-1440x900.png` & `qa-screenshots/full-1440x900.png`
- Mobile (`390×844`): `qa-screenshots/home-390x844.png` & `qa-screenshots/full-390x844.png`

### Task 2: Language Toggle Testing
| Mode | `body.className` | `.navlinks .en-only` | `.navlinks .pa` | Overflow | Status |
|---|---|---|---|---|---|
| `EN` | `lang-en` | `inline` | `none` | `false` | **PASS** |
| `ਪੰਜਾਬੀ` | `lang-pa` | `none` | `inline` | `false` | **PASS** |
| `Both` | `""` | `inline` | `none` (clean nav) | `false` | **PASS** |

### Task 3: Functional Testing
| Test Case | Observed Result | Status |
|---|---|---|
| Service search (`diabetes` & empty state) | Filtered to `Showing 1 of 17 care areas`; empty state visible on non-match | **PASS** |
| Service **Enquire / Book →** | Pre-selected `Diabetes management · ਸ਼ੂਗਰ ਦੀ ਸੰਭਾਲ` in `#fConcern` | **PASS** |
| Booking form validation & WhatsApp URL | Blocked empty name, short phone, bad email, Sunday date; valid submit generated `https://wa.me/919876888747?text=...` (intercepted, not sent) | **PASS** |
| Click-to-load Google Maps (`#loadMapBtn`) | Loaded `https://maps.google.com/maps?q=9R56%2B4FR,+Shahbajpur,+Punjab+143415&output=embed` | **PASS** |
| Gallery Lightbox (`Enter`, `Tab` trap, `Escape`) | Opened, kept `Tab` focus inside modal, closed on `Escape` | **PASS** |
| Legal Modal (`Privacy Policy`, `Tab` trap, `Escape`) | Opened, kept `Tab` focus inside modal, closed on `Escape` | **PASS** |
| Ask Me Assistant (`#askFab`, chip, `Escape`) | Opened, answered chip query, closed on `Escape` | **PASS** |
| Mobile Nav Drawer (`#navToggle` at `390×844`) | Opened drawer and auto-closed on `#services` link click | **PASS** |
| Copy Address (`#copyAddress`) | Clipboard API requires granted permission/HTTPS in headless Chromium; fallback runs asynchronously after Promise rejection | **PARTIAL (Headless restriction)** |

---

## 4. Lighthouse Results (Measured via Lighthouse CLI)

| Category | Mobile Score | Desktop Score |
|---|---:|---:|
| **Performance** | **98** | **100** |
| **Accessibility** | **97** | **97** |
| **Best Practices** | **100** | **100** |
| **SEO** | **100** | **100** |

### Core Web Vitals
- **Mobile:** FCP `2.0 s` · LCP `2.0 s` · TBT `0 ms` · CLS `0` · Speed Index `2.0 s`
- **Desktop:** FCP `0.6 s` · LCP `0.7 s` · TBT `0 ms` · CLS `0.018` · Speed Index `0.6 s`

---

## 5. Security & SEO Verification
- **Local Server Headers:** `SimpleHTTP/0.6 Python/3.12.10` does **not** serve `_headers` or `vercel.json` headers locally (expected for Python's dev server; production hosts like Cloudflare Pages, Netlify, and Vercel apply `_headers` / `vercel.json`).
- **CSP / Mixed Content:** All local assets and Google Fonts load cleanly over `http://localhost:8080` / `https://`; zero mixed-content warnings.
- **SEO Metadata & Schema:** `canonical`, `og:url`, `og:image`, `twitter:image`, `robots.txt`, `sitemap.xml`, and JSON-LD are all valid and configured with `https://YOUR-DOMAIN/` ready for domain cutover.

---

## 6. Remaining Items Before Deployment
1. Replace `YOUR-DOMAIN` with your actual domain in `index.html`, `clinic.html`, `robots.txt`, and `sitemap.xml`.
2. Merge `feat/audit-phases-1-3` into `main` upon your approval and deploy to Cloudflare Pages, Netlify, or Vercel so `_headers` / `vercel.json` security and caching headers take effect.
