# Implementation Report — Phases 1–3

**Branch:** `feat/audit-phases-1-3` (production branch `main` untouched; not deployed)  
**Date:** 2026-12-24

---

## 1. Phase 1 — Launch-Critical Fixes
- **Root Entry Point (`index.html`):** Created `index.html` as an exact copy of `clinic.html` so both `/` and `/clinic.html` serve identically.
- **Crawl & Index Files:** Created `robots.txt` (`Allow: /` + Sitemap reference) and `sitemap.xml` (covering `/` and `/clinic.html`).
- **Canonical & Social Metadata:** Uncommented `<link rel="canonical" href="https://YOUR-DOMAIN/">`, added `<meta property="og:url" content="https://YOUR-DOMAIN/">`, and updated `og:image` / `twitter:image` and JSON-LD `image` to `https://YOUR-DOMAIN/assets/stage-recognition.webp`. *(Replace `YOUR-DOMAIN` with your live domain at launch.)*
- **Structured Data Expansion:** Expanded JSON-LD `availableService` to cover all 17 listed clinic care areas, preserving all verified clinic, doctor, and Google Maps `5.0 / 5` rating details.

## 2. Phase 2 — Design & Functionality
- **Complete Language Toggle (`Both | EN | ਪੰਜਾਬੀ`):** Added `.en-only` wrappers on English-only text and Punjabi labels (`.pa`) on navigation items, hero lead, About, Services cards, Doctor bio, and Gallery captions so all three toggle states (`Both`, `EN`, `ਪੰਜਾਬੀ`) switch cleanly.
- **Doctor Profile Image Positioning:** Updated `.doctor-card img` (`assets/practitioners-two.webp`, `800×1067`) to `aspect-ratio: 4/3.8; object-fit: cover; object-position: center 20%` so faces and turbans have clean headroom.
- **Modal Focus Trapping & Keyboard Navigation:** Added `trapFocus(container, e)` for `Tab` / `Shift+Tab` inside `#lightbox`, `#legalModal`, and `#askPanel`, alongside existing `Escape` closing and focus restoration.
- **Service Card UX & Fallback:** Clicking **Enquire / Book →** on any service card pre-selects `#fConcern`, scrolls to `#appointment`, and focuses `#fName`; added a `<noscript>` fallback list of all 17 care areas.
- **Click-to-Load Google Maps (`#contact`):** Added `#mapBox` with `#loadMapBtn` so the Google Maps embed `<iframe>` for `9R56+4FR, Shahbajpur, Punjab 143415` loads only on click, avoiding third-party iframe overhead on initial load.

## 3. Phase 3 — Performance & Security
- **Image Backup & WebP Conversion:** Backed up all 7 original `.jpg` files to `assets-backup/`, converted the 6 referenced images to `.webp` via Pillow (`quality=82, method=6`, EXIF-transposed), and removed unused `assets/practitioners-three.jpg` from `assets/` (preserved in `assets-backup/practitioners-three.jpg`).
  - Total `assets/` size reduced from **1,865,686 bytes (~1.78 MB)** to **825,920 bytes (~806 KB)** (**55.7% reduction**).
- **JavaScript Safety & Resilience:**
  - Replaced dynamic `msgBox.innerHTML` and `legalBody.innerHTML` with safe DOM node creation (`createElement` + `textContent`).
  - Replaced `istNow()` locale-string re-parsing with deterministic `Intl.DateTimeFormat().formatToParts()`.
  - Added `execCommand("copy")` fallback in `#copyAddress`.
- **Security Headers & Asset Caching:** Added `<meta name="referrer" content="strict-origin-when-cross-origin">` in `<head>`, plus `_headers` (Cloudflare Pages / Netlify) and `vercel.json` (Vercel) with `CSP`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, and `Cache-Control: public, max-age=31536000, immutable` for `/assets/*`.

---

## Files Created or Modified
- **Modified:** `clinic.html`, `assets/*` (converted to `.webp`; unused `practitioners-three.jpg` removed from `assets/`)
- **Created:** `index.html`, `robots.txt`, `sitemap.xml`, `_headers`, `vercel.json`, `assets-backup/*.jpg`, `IMPLEMENTATION_REPORT.md`, `POST_IMPLEMENTATION_TEST_REPORT.md`, `UPDATED_IMPROVEMENT_ROADMAP.md`
